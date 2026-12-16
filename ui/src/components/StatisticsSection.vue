<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from 'vue';
import { Line } from 'vue-chartjs';
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Title,
  Tooltip,
  Legend,
} from 'chart.js';
import api from '../services/api';
import { useTaskStore } from '../stores/taskStore';

ChartJS.register(CategoryScale, LinearScale, PointElement, LineElement, Title, Tooltip, Legend);

const emit = defineEmits<{ (e: 'hide'): void }>();
const store = useTaskStore();

interface StatsData {
  dates: string[];
  commitments: number[];
  completions: number[];
  percentages: number[];
  completionsByPriority?: Record<string, number[]>;
  completions5min?: number[];
}

interface BurndownData {
  times: string[];
  counts: number[];
}

const data = ref<StatsData | null>(null);
const burndown = ref<BurndownData | null>(null);
const loading = ref(false);
let pollTimer: ReturnType<typeof setInterval> | null = null;

async function fetchStats() {
  loading.value = true;
  try {
    const tz = new Date().getTimezoneOffset();
    const [statsRes, burndownRes] = await Promise.all([
      api.get<StatsData>('/stats', { params: { tz } }),
      api.get<BurndownData>('/stats/burndown', { params: { tz } }),
    ]);
    data.value = statsRes.data;
    burndown.value = burndownRes.data;
  } catch (err) {
    console.error('Stats fetch failed:', err);
  } finally {
    loading.value = false;
  }
}

const completedTaskCount = computed(() => store.tasks.filter(t => t.completed).length);

onMounted(() => {
  fetchStats();
  pollTimer = setInterval(fetchStats, 3_600_000);
  let prevCompletedCount = completedTaskCount.value;
  watch(completedTaskCount, (newVal) => {
    if (newVal === prevCompletedCount) return;
    prevCompletedCount = newVal;
    fetchStats();
  });
});

onUnmounted(() => {
  if (pollTimer) clearInterval(pollTimer);
});

const baseChartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  animation: { duration: 400 },
  plugins: {
    legend: {
      labels: {
        color: '#a0a0a0',
        boxWidth: 20,
        boxHeight: 2,
        padding: 12,
        font: { size: 11 },
      },
    },
    tooltip: {
      backgroundColor: '#1e1e2e',
      borderColor: 'rgba(255,255,255,0.12)',
      borderWidth: 1,
      titleColor: '#ffffff',
      bodyColor: '#a0a0a0',
    },
  },
  scales: {
    x: {
      ticks: {
        color: '#a0a0a0',
        maxRotation: 0,
        autoSkip: true,
        maxTicksLimit: 7,
        font: { size: 10 },
      },
      grid: { color: 'rgba(255,255,255,0.05)' },
    },
  },
};

const PRIORITY_SERIES: Array<{ key: string; label: string; color: string }> = [
  { key: 'p1', label: 'P1', color: '#E53935' },
  { key: 'p2', label: 'P2', color: '#FB8C00' },
  { key: 'p3', label: 'P3', color: '#FDD835' },
  { key: 'p4', label: 'P4', color: '#616161' },
  { key: 'p5', label: 'P5', color: '#757575' },
  { key: 'none', label: 'No priority', color: '#9e9e9e' },
];

function hexToRgba(hex: string, alpha: number): string {
  const r = parseInt(hex.slice(1, 3), 16);
  const g = parseInt(hex.slice(3, 5), 16);
  const b = parseInt(hex.slice(5, 7), 16);
  return `rgba(${r},${g},${b},${alpha})`;
}

const countChartData = computed(() => ({
  labels: data.value?.dates.map(d => d.slice(5)) ?? [],
  datasets: [
    // Stacked completions by priority (P1 at the bottom … no-priority last)
    ...PRIORITY_SERIES.map(series => ({
      label: series.label,
      data: data.value?.completionsByPriority?.[series.key] ?? [],
      borderColor: series.color,
      backgroundColor: hexToRgba(series.color, 0.25),
      borderWidth: 1.5,
      pointRadius: 0,
      pointHoverRadius: 4,
      tension: 0.3,
      fill: true,
      stack: 'completions',
    })),
    {
      label: 'Commitments',
      data: data.value?.commitments ?? [],
      borderColor: '#32cd32',
      backgroundColor: 'transparent',
      borderWidth: 2,
      pointRadius: 0,
      pointHoverRadius: 4,
      tension: 0.3,
      fill: false,
    },
    {
      label: '5min',
      data: data.value?.completions5min ?? [],
      borderColor: '#00FFFF',
      backgroundColor: 'transparent',
      borderWidth: 2,
      pointRadius: 0,
      pointHoverRadius: 4,
      tension: 0.3,
      fill: false,
    },
  ],
}));

const countChartOptions = computed(() => ({
  ...baseChartOptions,
  scales: {
    ...baseChartOptions.scales,
    y: {
      ticks: {
        color: '#a0a0a0',
        font: { size: 10 },
        precision: 0,
      },
      grid: { color: 'rgba(255,255,255,0.05)' },
      beginAtZero: true,
    },
  },
}));

const movingAvg14 = computed(() => {
  const pcts = data.value?.percentages ?? [];
  const commits = data.value?.commitments ?? [];
  return pcts.map((_, i) => {
    const start = Math.max(0, i - 13);
    const qualifying = [];
    for (let j = start; j <= i; j++) {
      if ((commits[j] ?? 0) > 3) qualifying.push(pcts[j]);
    }
    if (qualifying.length === 0) return null;
    return Math.round(qualifying.reduce((a, b) => a + b, 0) / qualifying.length);
  });
});

const todayCompletionPct = computed(() => Math.round(data.value?.percentages.at(-1) ?? 0));
const recentCompletionPct = computed(() => {
  const recent = movingAvg14.value.at(-1);
  return recent == null ? null : Math.round(recent);
});
const completionTrend = computed<'up' | 'down' | null>(() => {
  const recent = recentCompletionPct.value;
  if (recent == null) return null;
  const diff = todayCompletionPct.value - recent;
  if (diff > 0) return 'up';
  if (diff < 0) return 'down';
  return null;
});
const currentDayCommitments = computed(() => data.value?.commitments.at(-1) ?? 0);
const remainingCommitments = computed(() => {
  const planning = store.sections.find(s => s.slug === 'planning');
  if (!planning) return 0;
  const todayList = store.lists.find(l => l.sectionId === planning._id && l.name.toLowerCase() === 'today');
  if (!todayList) return 0;
  let n = 0;
  for (const c of store.cards) {
    if (c.listId !== todayList._id) continue;
    const task = store.taskById(c.taskId);
    if (!task || task.completed || task.archived) continue;
    n += 1;
  }
  return n;
});

const percentChartData = computed(() => ({
  labels: data.value?.dates.map(d => d.slice(5)) ?? [],
  datasets: [
    {
      label: 'Completion %',
      data: data.value?.percentages ?? [],
      borderColor: 'rgba(0,255,255,0.45)',
      backgroundColor: 'transparent',
      borderWidth: 1.5,
      borderDash: [5, 4],
      pointRadius: 0,
      pointHoverRadius: 0,
      tension: 0.3,
    },
    {
      label: '14d avg',
      data: movingAvg14.value,
      borderColor: '#00ffff',
      backgroundColor: 'transparent',
      borderWidth: 3,
      pointRadius: 0,
      pointHoverRadius: 4,
      tension: 0.4,
    },
  ],
}));

const percentChartOptions = computed(() => ({
  ...baseChartOptions,
  plugins: {
    ...baseChartOptions.plugins,
    legend: { display: false },
  },
  scales: {
    ...baseChartOptions.scales,
    y: {
      ticks: {
        color: '#a0a0a0',
        font: { size: 10 },
        callback: (v: number | string) => `${v}%`,
      },
      grid: { color: 'rgba(255,255,255,0.05)' },
      beginAtZero: true,
      max: 100,
    },
  },
}));

const burndownChartData = computed(() => ({
  labels: burndown.value?.times ?? [],
  datasets: [
    {
      label: 'Open commitments',
      data: burndown.value?.counts ?? [],
      borderColor: '#ba00ff',
      backgroundColor: 'transparent',
      borderWidth: 3,
      pointRadius: 0,
      pointHoverRadius: 4,
      tension: 0.3,
    },
  ],
}));

const burndownChartOptions = computed(() => ({
  ...baseChartOptions,
  plugins: {
    ...baseChartOptions.plugins,
    legend: { display: false },
  },
  scales: {
    ...baseChartOptions.scales,
    y: {
      ticks: {
        color: '#a0a0a0',
        font: { size: 10 },
        precision: 0,
      },
      grid: { color: 'rgba(255,255,255,0.05)' },
      beginAtZero: true,
    },
  },
}));
</script>

<template>
  <section class="stats-section">
    <div class="stats-section__header">
      <div class="stats-section__title" title="Hide Statistics" @click="emit('hide')">
        <i class="fas fa-chart-line"></i>
        <span>Statistics</span>
      </div>
      <button class="stats-section__refresh" title="Refresh" @click="fetchStats" :disabled="loading">
        <i :class="['fas', loading ? 'fa-spinner fa-spin' : 'fa-sync-alt']"></i>
      </button>
    </div>

    <div class="stats-section__body">
      <div v-if="!data && !loading" class="stats-section__empty">No data yet.</div>

      <template v-if="data">
        <div class="stats-section__summary-grid">
          <article class="stats-section__summary-card">
            <span class="stats-section__summary-label">Today's completion %</span>
            <strong class="stats-section__summary-value">
              {{ todayCompletionPct }}%
              <i
                v-if="completionTrend"
                class="fas stats-section__trend"
                :class="completionTrend === 'up' ? 'fa-caret-up' : 'fa-caret-down'"
                :style="{ color: completionTrend === 'up' ? 'limegreen' : 'orangered' }"
                :title="completionTrend === 'up' ? 'Above recent average' : 'Below recent average'"
              ></i>
            </strong>
          </article>
          <article class="stats-section__summary-card">
            <span class="stats-section__summary-label">Recent completion %</span>
            <strong class="stats-section__summary-value">{{ recentCompletionPct == null ? '—' : `${recentCompletionPct}%` }}</strong>
          </article>
          <article class="stats-section__summary-card">
            <span class="stats-section__summary-label">Current day commitments</span>
            <strong class="stats-section__summary-value">{{ currentDayCommitments }}</strong>
          </article>
          <article class="stats-section__summary-card">
            <span class="stats-section__summary-label">Remaining commitments</span>
            <strong class="stats-section__summary-value">{{ remainingCommitments }}</strong>
          </article>
        </div>

        <!-- Chart 1: Commitments + Completions -->
        <div class="stats-section__chart-wrap">
          <div class="stats-section__chart-label">Commitments &amp; Completions</div>
          <div class="stats-section__chart">
            <Line :data="countChartData" :options="(countChartOptions as any)" />
          </div>
        </div>

        <!-- Chart 2: Completion % -->
        <div class="stats-section__chart-wrap">
          <div class="stats-section__chart-label">Completion %</div>
          <div class="stats-section__chart">
            <Line :data="percentChartData" :options="(percentChartOptions as any)" />
          </div>
        </div>

        <!-- Chart 3: Today's burn-down -->
        <div class="stats-section__chart-wrap">
          <div class="stats-section__chart-label">Today's Burn Down</div>
          <div class="stats-section__chart">
            <Line :data="burndownChartData" :options="(burndownChartOptions as any)" />
          </div>
        </div>
      </template>
    </div>
  </section>
</template>

<style scoped>
.stats-section {
  display: flex;
  flex-direction: column;
  background: #02a0f022;
  border-radius: var(--radius-section);
  overflow: hidden;
  min-height: 820px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.4), 0 0 40px rgba(0, 0, 0, 0.2);
  min-width: 220px;
  flex: 1 1 0;
}

.stats-section__body {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 0 16px 16px;
  overflow-y: auto;
  flex: 1;
  min-height: 0;
}

.stats-section__header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 16px;
  flex-shrink: 0;
}

.stats-section__title {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 700;
  font-size: 1rem;
  color: var(--text-primary);
  cursor: pointer;
  transition: opacity var(--transition-default);
}

.stats-section__title:hover {
  opacity: 0.7;
}

.stats-section__refresh {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border-radius: 6px;
  color: var(--icon-ui);
  font-size: 0.8rem;
  transition: background var(--transition-default);
}

.stats-section__refresh:hover {
  background: rgba(255, 255, 255, 0.08);
}

.stats-section__refresh:disabled {
  opacity: 0.5;
  cursor: default;
}

.stats-section__empty {
  font-size: 0.85rem;
  color: var(--text-secondary);
  text-align: center;
  padding: 24px 0;
}

.stats-section__summary-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 10px;
  padding-top: 4px;
}

.stats-section__summary-card {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 10px 12px;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.stats-section__summary-label {
  color: var(--text-secondary);
  font-size: 0.72rem;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

.stats-section__summary-value {
  color: #ffffff;
  font-size: 2.5rem;
  line-height: 1.1;
}

.stats-section__trend {
  margin-left: 8px;
  font-size: 0.5em;
  vertical-align: middle;
}

.stats-section__chart-wrap {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.stats-section__chart-label {
  font-size: 0.75rem;
  color: var(--text-secondary);
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.stats-section__chart {
  width: 100%;
  height: 180px;
  position: relative;
}
</style>
