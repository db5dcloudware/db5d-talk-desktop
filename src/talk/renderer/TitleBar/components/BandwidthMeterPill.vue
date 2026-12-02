<!--
  - SPDX-FileCopyrightText: 2026 db5D Sovereign Suite
  - SPDX-License-Identifier: AGPL-3.0-or-later
  -->

<script setup lang="ts">
import axios from '@nextcloud/axios'
import { generateUrl } from '@nextcloud/router'
import { computed, onMounted, onUnmounted, ref } from 'vue'

interface TalkHpbInfo {
	mode: 'none' | 'cohosted' | 'sidecar'
	active: boolean
	unmetered: boolean
	provider: string | null
	cycle_used_gb: number | null
	cycle_limit_gb: number | null
	label: string | null
}

interface BandwidthPayload {
	available: boolean
	now_ms?: number
	updated_at?: number
	iface?: string
	rx_bytes?: number
	tx_bytes?: number
	rx_mbps?: number
	tx_mbps?: number
	umbrella?: {
		daily_cap_gb: number
		today_tx_bytes: number
		today_gb: number
		throttled: boolean
		throttle_rate: string
	} | null
	cycle?: {
		provider: string
		mode: string
		counts_ingress: boolean
		cycle_used_gb: number
		cycle_limit_gb: number
		percent_used: number
		cycle_days_left: number | null
		cycle_ends_at: string | null
		talk_hpb?: TalkHpbInfo | null
	} | null
}

const visible = ref(false)
const isOpen = ref(false)
const payload = ref<BandwidthPayload | null>(null)
const liveTxMbps = ref<number | null>(null)
const liveRxMbps = ref<number | null>(null)
const rootRef = ref<HTMLElement | null>(null)

let prevSample: { now_ms: number, rx_bytes: number, tx_bytes: number } | null = null
let timer: ReturnType<typeof setInterval> | null = null
let disabled = false

function fmtMbps(mbps: number): string {
	const n = Math.max(0, Number(mbps) || 0)
	if (n >= 100) return `${n.toFixed(0)} Mbps`
	if (n >= 10) return `${n.toFixed(1)} Mbps`
	if (n >= 0.1) return `${n.toFixed(2)} Mbps`
	return `${Math.round(n * 1000)} Kbps`
}

function fmtGb(gb: number): string {
	const n = Math.max(0, Number(gb) || 0)
	if (n >= 1000) return `${(n / 1000).toFixed(2)} TB`
	if (n >= 100) return `${n.toFixed(0)} GB`
	if (n >= 10) return `${n.toFixed(1)} GB`
	return `${n.toFixed(2)} GB`
}

const cycle = computed(() => payload.value?.cycle ?? null)
const umbrella = computed(() => payload.value?.umbrella ?? null)
const hpb = computed(() => cycle.value?.talk_hpb ?? null)
const countsIngress = computed(() => Boolean(cycle.value?.counts_ingress))

const txMbps = computed(() => liveTxMbps.value ?? (payload.value?.tx_mbps ?? 0))
const rxMbps = computed(() => liveRxMbps.value ?? (payload.value?.rx_mbps ?? 0))
const displayRate = computed(() => {
	const arrow = countsIngress.value ? '⇅' : '↑'
	const rate = countsIngress.value ? (txMbps.value + rxMbps.value) : txMbps.value
	return `${arrow} ${fmtMbps(rate)}`
})

const cyclePct = computed(() => {
	const lim = Number(cycle.value?.cycle_limit_gb ?? 0)
	if (lim <= 0) return 0
	return Math.min(100, ((Number(cycle.value?.cycle_used_gb ?? 0)) / lim) * 100)
})

const umbPct = computed(() => {
	const cap = Number(umbrella.value?.daily_cap_gb ?? 0)
	if (cap <= 0) return 0
	return Math.min(100, ((Number(umbrella.value?.today_gb ?? 0)) / cap) * 100)
})

const severityClass = computed(() => {
	if (umbrella.value?.throttled || cyclePct.value >= 95) return 'is-danger'
	if (cyclePct.value >= 80 || umbPct.value >= 80) return 'is-warn'
	return ''
})

const quotaSummary = computed(() => {
	if (cycle.value && cycle.value.cycle_limit_gb > 0) {
		return `${fmtGb(cycle.value.cycle_used_gb)} / ${fmtGb(cycle.value.cycle_limit_gb)}`
	}
	if (umbrella.value && umbrella.value.daily_cap_gb > 0) {
		return `${fmtGb(umbrella.value.today_gb)} / ${fmtGb(umbrella.value.daily_cap_gb)}`
	}
	return '--'
})

async function poll() {
	if (disabled || document.hidden) return
	try {
		const url = generateUrl('/apps/db5d_store/bandwidth')
		const { data } = await axios.get<BandwidthPayload>(url, {
			headers: { Accept: 'application/json' },
		})

		if (!data || !data.available) {
			visible.value = false
			return
		}

		if (
			prevSample
			&& data.now_ms
			&& data.now_ms > prevSample.now_ms
			&& typeof data.tx_bytes === 'number'
			&& typeof data.rx_bytes === 'number'
		) {
			const dtSec = (data.now_ms - prevSample.now_ms) / 1000
			if (dtSec >= 0.5 && dtSec <= 180) {
				const dTx = data.tx_bytes >= prevSample.tx_bytes ? (data.tx_bytes - prevSample.tx_bytes) : 0
				const dRx = data.rx_bytes >= prevSample.rx_bytes ? (data.rx_bytes - prevSample.rx_bytes) : 0
				liveTxMbps.value = (dTx * 8) / (dtSec * 1_000_000)
				liveRxMbps.value = (dRx * 8) / (dtSec * 1_000_000)
			}
		}

		if (data.now_ms && typeof data.tx_bytes === 'number' && typeof data.rx_bytes === 'number') {
			prevSample = {
				now_ms: data.now_ms,
				rx_bytes: data.rx_bytes,
				tx_bytes: data.tx_bytes,
			}
		}

		payload.value = data
		visible.value = true
	} catch (err: any) {
		const status = err?.response?.status
		if (status === 401 || status === 403 || status === 404) {
			// Non-admin or server without db5d_store bandwidth endpoint: hide gracefully & stop polling
			disabled = true
			visible.value = false
			stopPolling()
		}
	}
}

function stopPolling() {
	if (timer) {
		clearInterval(timer)
		timer = null
	}
}

function startPolling() {
	stopPolling()
	if (disabled || document.hidden) return
	void poll()
	timer = setInterval(() => {
		void poll()
	}, 5000)
}

function handleDocClick(ev: MouseEvent) {
	if (isOpen.value && rootRef.value && !rootRef.value.contains(ev.target as Node)) {
		isOpen.value = false
	}
}

function handleKeyDown(ev: KeyboardEvent) {
	if (isOpen.value && ev.key === 'Escape') {
		isOpen.value = false
	}
}

function handleVisibility() {
	if (document.hidden) {
		stopPolling()
	} else {
		startPolling()
	}
}

onMounted(() => {
	document.addEventListener('click', handleDocClick)
	document.addEventListener('keydown', handleKeyDown)
	document.addEventListener('visibilitychange', handleVisibility)
	startPolling()
})

onUnmounted(() => {
	stopPolling()
	document.removeEventListener('click', handleDocClick)
	document.removeEventListener('keydown', handleKeyDown)
	document.removeEventListener('visibilitychange', handleVisibility)
})
</script>

<template>
	<div v-if="visible" ref="rootRef" class="db5d-desk-bw">
		<button
			type="button"
			class="db5d-desk-bw__pill"
			:class="severityClass"
			:aria-expanded="isOpen ? 'true' : 'false'"
			title="Vessel Bandwidth & Talk HPB Monitor (Admin)"
			@click.stop="isOpen = !isOpen">
			<span
				v-if="hpb && hpb.mode !== 'none'"
				class="db5d-desk-bw__hpb"
				:class="{ 'is-offline': !hpb.active }">
				<span class="db5d-desk-bw__dot" aria-hidden="true" />
				<span>{{ hpb.mode === 'sidecar' ? (hpb.active ? 'Talk HPB' : 'HPB Offline') : (hpb.active ? 'HPB Local' : 'HPB Idle') }}</span>
			</span>
			<span v-if="hpb && hpb.mode !== 'none'" class="db5d-desk-bw__sep">|</span>
			<span class="db5d-desk-bw__rate">{{ displayRate }}</span>
			<span class="db5d-desk-bw__sep">·</span>
			<span class="db5d-desk-bw__quota">{{ quotaSummary }}</span>
		</button>

		<div v-if="isOpen" class="db5d-desk-bw__popover" role="dialog" aria-label="Vessel Bandwidth Monitor">
			<div class="db5d-desk-bw__head">
				<span class="db5d-desk-bw__title">📡 Vessel Bit-Stream Monitor</span>
				<span class="db5d-desk-bw__meta">
					{{ cycle?.provider || 'Vessel NIC' }} · {{ countsIngress ? 'RX + TX metered' : 'TX egress metered' }}
				</span>
			</div>

			<div class="db5d-desk-bw__grid">
				<div class="db5d-desk-bw__stat is-billed">
					<div class="db5d-desk-bw__stat-label">Egress (TX)</div>
					<div class="db5d-desk-bw__stat-val">↑ {{ fmtMbps(txMbps) }}</div>
				</div>
				<div class="db5d-desk-bw__stat" :class="{ 'is-billed': countsIngress }">
					<div class="db5d-desk-bw__stat-label">Ingress (RX)</div>
					<div class="db5d-desk-bw__stat-val">↓ {{ fmtMbps(rxMbps) }}</div>
				</div>
			</div>

			<div v-if="umbrella" class="db5d-desk-bw__bar">
				<div class="db5d-desk-bw__bar-row">
					<span>Today (Point Defense)</span>
					<strong>{{ fmtGb(umbrella.today_gb) }} / {{ fmtGb(umbrella.daily_cap_gb) }}</strong>
				</div>
				<div class="db5d-desk-bw__track">
					<div
						class="db5d-desk-bw__fill"
						:class="{ 'is-danger': umbrella.throttled, 'is-warn': !umbrella.throttled && umbPct >= 80 }"
						:style="{ width: `${Math.max(2, umbPct).toFixed(1)}%` }" />
				</div>
				<div class="db5d-desk-bw__note">
					{{ umbrella.throttled
						? `🛡️ Point Defense pacing active (${umbrella.throttle_rate}) until 00:00 UTC`
						: 'Point Defense daily fair-use umbrella · resets 00:00 UTC' }}
				</div>
			</div>

			<div v-if="cycle && cycle.cycle_limit_gb > 0" class="db5d-desk-bw__bar">
				<div class="db5d-desk-bw__bar-row">
					<span>28-Day Provider Cycle</span>
					<strong>{{ fmtGb(cycle.cycle_used_gb) }} / {{ fmtGb(cycle.cycle_limit_gb) }} ({{ cyclePct.toFixed(1) }}%)</strong>
				</div>
				<div class="db5d-desk-bw__track">
					<div
						class="db5d-desk-bw__fill"
						:class="{ 'is-danger': cyclePct >= 95, 'is-warn': cyclePct >= 80 && cyclePct < 95 }"
						:style="{ width: `${Math.max(2, cyclePct).toFixed(1)}%` }" />
				</div>
				<div class="db5d-desk-bw__note">
					{{ cycle.cycle_days_left !== null ? `${cycle.cycle_days_left}d left in 28-day cycle` : '28-day provider cycle' }}
				</div>
			</div>

			<div v-if="hpb && hpb.mode !== 'none'" class="db5d-desk-bw__hpb-card" :class="{ 'is-offline': !hpb.active }">
				<div class="db5d-desk-bw__hpb-card-head">
					{{ hpb.active ? '🟢' : '🟡' }} {{ hpb.label || 'Talk HPB Active' }}
				</div>
				<div class="db5d-desk-bw__hpb-card-body">
					<template v-if="hpb.mode === 'sidecar'">
						{{ hpb.unmetered
							? 'Direct WebRTC group video/audio offload — bypasses main vessel cap.'
							: 'Direct WebRTC media routed through dedicated Talk sidecar.' }}
						<span v-if="hpb.cycle_used_gb !== null">
							Sidecar cycle: {{ fmtGb(hpb.cycle_used_gb) }}{{ hpb.cycle_limit_gb ? ` / ${fmtGb(hpb.cycle_limit_gb)}` : '' }}.
						</span>
					</template>
					<template v-else>
						Co-hosted Janus SFU active on this vessel (video streams reflect above in real time).
					</template>
				</div>
			</div>
		</div>
	</div>
</template>

<style scoped>
.db5d-desk-bw {
	position: relative;
	display: inline-flex;
	align-items: center;
	margin-inline-end: 8px;
	-webkit-app-region: no-drag;
}

.db5d-desk-bw__pill {
	display: inline-flex;
	align-items: center;
	gap: 6px;
	height: 28px;
	padding: 0 10px;
	border-radius: 999px;
	border: 1px solid rgba(255, 255, 255, 0.22);
	background: rgba(15, 23, 42, 0.65);
	color: #f8fafc;
	font-size: 11px;
	font-weight: 600;
	cursor: pointer;
	white-space: nowrap;
}

.db5d-desk-bw__pill.is-warn {
	border-color: rgba(245, 158, 11, 0.85);
	background: rgba(120, 53, 15, 0.8);
}

.db5d-desk-bw__pill.is-danger {
	border-color: rgba(239, 68, 68, 0.9);
	background: rgba(127, 29, 29, 0.85);
}

.db5d-desk-bw__hpb {
	display: inline-flex;
	align-items: center;
	gap: 4px;
	color: #86efac;
	font-weight: 700;
}

.db5d-desk-bw__hpb.is-offline {
	color: #fcd34d;
}

.db5d-desk-bw__dot {
	width: 7px;
	height: 7px;
	border-radius: 50%;
	background: #22c55e;
	box-shadow: 0 0 6px rgba(34, 197, 94, 0.85);
}

.db5d-desk-bw__hpb.is-offline .db5d-desk-bw__dot {
	background: #f59e0b;
}

.db5d-desk-bw__sep {
	opacity: 0.35;
}

.db5d-desk-bw__rate {
	color: #7dd3fc;
	font-variant-numeric: tabular-nums;
}

.db5d-desk-bw__quota {
	color: #e2e8f0;
	font-variant-numeric: tabular-nums;
}

.db5d-desk-bw__popover {
	position: absolute;
	top: calc(100% + 8px);
	right: 0;
	width: 316px;
	padding: 14px;
	border-radius: 12px;
	background: #0f172a;
	color: #f1f5f9;
	border: 1px solid rgba(148, 163, 184, 0.25);
	box-shadow: 0 18px 40px rgba(0, 0, 0, 0.5);
	z-index: 100010;
	text-align: left;
}

.db5d-desk-bw__head {
	display: flex;
	justify-content: space-between;
	align-items: center;
	gap: 8px;
	margin-bottom: 10px;
	padding-bottom: 8px;
	border-bottom: 1px solid rgba(148, 163, 184, 0.16);
}

.db5d-desk-bw__title {
	font-size: 12.5px;
	font-weight: 700;
}

.db5d-desk-bw__meta {
	font-size: 10px;
	color: #94a3b8;
}

.db5d-desk-bw__grid {
	display: grid;
	grid-template-columns: 1fr 1fr;
	gap: 8px;
	margin-bottom: 12px;
}

.db5d-desk-bw__stat {
	padding: 8px 10px;
	border-radius: 8px;
	background: rgba(30, 41, 59, 0.78);
	border: 1px solid rgba(148, 163, 184, 0.14);
}

.db5d-desk-bw__stat.is-billed {
	border-color: rgba(56, 189, 248, 0.45);
	background: rgba(14, 116, 144, 0.18);
}

.db5d-desk-bw__stat-label {
	font-size: 10px;
	text-transform: uppercase;
	color: #94a3b8;
	margin-bottom: 2px;
}

.db5d-desk-bw__stat-val {
	font-size: 14px;
	font-weight: 700;
	font-variant-numeric: tabular-nums;
}

.db5d-desk-bw__bar {
	margin-bottom: 10px;
}

.db5d-desk-bw__bar-row {
	display: flex;
	justify-content: space-between;
	font-size: 11px;
	margin-bottom: 4px;
}

.db5d-desk-bw__track {
	height: 6px;
	border-radius: 999px;
	background: rgba(148, 163, 184, 0.2);
	overflow: hidden;
}

.db5d-desk-bw__fill {
	height: 100%;
	border-radius: 999px;
	background: linear-gradient(90deg, #0ea5e9, #22c55e);
}

.db5d-desk-bw__fill.is-warn {
	background: linear-gradient(90deg, #f59e0b, #fbbf24);
}

.db5d-desk-bw__fill.is-danger {
	background: linear-gradient(90deg, #ef4444, #f97316);
}

.db5d-desk-bw__note {
	margin-top: 3px;
	font-size: 10px;
	color: #94a3b8;
}

.db5d-desk-bw__hpb-card {
	margin-top: 8px;
	padding: 9px 10px;
	border-radius: 8px;
	background: rgba(20, 83, 45, 0.35);
	border: 1px solid rgba(34, 197, 94, 0.42);
	font-size: 10.5px;
}

.db5d-desk-bw__hpb-card.is-offline {
	background: rgba(120, 53, 15, 0.35);
	border-color: rgba(245, 158, 11, 0.5);
}

.db5d-desk-bw__hpb-card-head {
	font-weight: 700;
	color: #bbf7d0;
	margin-bottom: 3px;
}

.db5d-desk-bw__hpb-card-body {
	color: #d1fae5;
}
</style>
