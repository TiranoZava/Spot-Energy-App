<script setup>
import { computed } from 'vue'
import { Bar } from 'vue-chartjs'
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  BarElement,
  Tooltip
} from 'chart.js'

ChartJS.register(CategoryScale, LinearScale, BarElement, Tooltip)

const props = defineProps({
  prices: Array,
  currentHour: Number
})

function getColor(price, allPrices, isCurrentHour) {
  const sorted = [...allPrices].map(p => p.price).sort((a, b) => a - b)
  const low  = sorted[Math.floor(sorted.length * 0.33)]
  const high = sorted[Math.floor(sorted.length * 0.66)]
  const alpha = isCurrentHour ? 1 : 0.65

  if (price <= low)  return `rgba(74, 222, 128, ${alpha})`
  if (price >= high) return `rgba(248, 113, 113, ${alpha})`
  return `rgba(251, 146, 60, ${alpha})`
}

const chartData = computed(() => ({
  labels: props.prices.map(p => `${p.hour}h`),
  datasets: [{
    data: props.prices.map(p => p.price),
    backgroundColor: props.prices.map(p =>
      getColor(p.price, props.prices, p.hour === props.currentHour)
    ),
    borderColor: props.prices.map(p =>
      p.hour === props.currentHour ? '#ffffff' : 'transparent'
    ),
    borderWidth: props.prices.map(p => p.hour === props.currentHour ? 2 : 0),
    borderRadius: 4,
  }]
}))

const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
    tooltip: {
      callbacks: {
        label: ctx => ` ${ctx.raw.toLocaleString('cs-CZ')} CZK/MWh`
      }
    }
  },
  scales: {
    x: {
      grid: { display: false },
      ticks: { color: '#64748b', font: { size: 10 } }
    },
    y: {
      grid: { color: '#1e293b' },
      ticks: {
        color: '#64748b',
        font: { size: 10 },
        callback: v => `${(v / 1000).toFixed(1)}k`
      }
    }
  }
}
</script>

<template>
  <div class="chart-wrap">
    <Bar :data="chartData" :options="chartOptions" />
  </div>
</template>

<style scoped>
.chart-wrap {
  padding: 0 16px;
  height: 230px;
}
</style>
