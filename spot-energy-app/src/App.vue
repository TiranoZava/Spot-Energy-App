<script setup>
import { computed } from 'vue'
import PriceChart from './components/PriceChart.vue'
import { mockPrices } from './data/mockPrices.js'

const currentHour = new Date().getHours()
const prices = mockPrices

const currentPrice = computed(() => prices[currentHour].price)

const priceLabel = computed(() => {
  const sorted = [...prices].map(p => p.price).sort((a, b) => a - b)
  const low  = sorted[Math.floor(sorted.length * 0.33)]
  const high = sorted[Math.floor(sorted.length * 0.66)]
  if (currentPrice.value <= low)  return { text: 'Levná',  cls: 'cheap'     }
  if (currentPrice.value >= high) return { text: 'Drahá',  cls: 'expensive' }
  return                                 { text: 'Střední', cls: 'medium'    }
})

const minPrice  = computed(() => Math.min(...prices.map(p => p.price)))
const maxPrice  = computed(() => Math.max(...prices.map(p => p.price)))
const cheapHour = computed(() => prices.find(p => p.price === minPrice.value).hour)
const peakHour  = computed(() => prices.find(p => p.price === maxPrice.value).hour)
</script>

<template>
  <div class="app">

    <header class="header">
      <div class="header-top">
        <h1>SpotCena</h1>
        <span class="demo-tag">DEMO</span>
      </div>
      <p class="subtitle">Spotové ceny elektřiny · ČR · dnes</p>
    </header>

    <div class="current-card">
      <div class="label">Aktuální cena ({{ currentHour }}:00 – {{ currentHour + 1 }}:00)</div>
      <div class="price-row">
        <span class="price">{{ currentPrice.toLocaleString('cs-CZ') }}</span>
        <span class="unit">CZK/MWh</span>
      </div>
      <span class="badge" :class="priceLabel.cls">{{ priceLabel.text }}</span>
    </div>

    <div class="chart-section">
      <div class="chart-title">Průběh cen dnes (CZK/MWh)</div>
      <PriceChart :prices="prices" :current-hour="currentHour" />
    </div>

    <div class="info-row">
      <div class="info-card cheap">
        <div class="info-label">Nejlevnější</div>
        <div class="info-value">{{ cheapHour }}:00</div>
        <div class="info-price">{{ minPrice.toLocaleString('cs-CZ') }} CZK</div>
      </div>
      <div class="info-card expensive">
        <div class="info-label">Nejdražší</div>
        <div class="info-value">{{ peakHour }}:00</div>
        <div class="info-price">{{ maxPrice.toLocaleString('cs-CZ') }} CZK</div>
      </div>
    </div>

    <footer class="footer">
      Zdroj dat: OTE-ČR · Ceny bez DPH a distribuce · Demo verze
    </footer>

  </div>
</template>

<style>
.app {
  max-width: 480px;
  margin: 0 auto;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  padding-bottom: 24px;
}

.header {
  padding: 28px 20px 12px;
}
.header-top {
  display: flex;
  align-items: center;
  gap: 10px;
}
.header h1 {
  font-size: 22px;
  font-weight: 700;
  color: #f6ffff;
}
.demo-tag {
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.08em;
  background: #1e40af;
  color: #93c5fd;
  padding: 2px 7px;
  border-radius: 4px;
}
.subtitle {
  font-size: 13px;
  color: #94a3b8;
  margin-top: 3px;
}

.current-card {
  margin: 8px 16px 16px;
  background: #243648;
  border-radius: 14px;
  padding: 18px 20px;
}
.label {
  font-size: 12px;
  color: #6e859f;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-bottom: 8px;
}
.price-row {
  display: flex;
  align-items: baseline;
  gap: 6px;
  margin-bottom: 12px;
}
.price {
  font-size: 36px;
  font-weight: 700;
  color: #f1f5f9;
  line-height: 1;
}
.unit {
  font-size: 14px;
  color: #94a3b8;
}
.badge {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 13px;
  font-weight: 600;
}
.badge.cheap     { background: #14532d; color: #4ade80; }
.badge.medium    { background: #935e19; color: #ffd4b1; }
.badge.expensive { background: #450a0a; color: #f87171; }

.chart-section {
  margin: 0 0 16px;
}
.chart-title {
  font-size: 11px;
  color: #94a3b8;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  padding: 0 20px 8px;
}

.info-row {
  display: flex;
  gap: 10px;
  padding: 0 16px;
  margin-top: 4px;
}
.info-card {
  flex: 1;
  background: #243648;
  border-radius: 12px;
  padding: 14px 16px;
}
.info-card.cheap  { border-left: 3px solid #4ade80; }
.info-card.expensive { border-left: 3px solid #f87171; }
.info-label {
  font-size: 11px;
  color: #6e859f;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-bottom: 4px;
}
.info-value {
  font-size: 20px;
  font-weight: 700;
  color: #f1f5f9;
}
.info-price {
  font-size: 12px;
  color: #94a3b8;
  margin-top: 2px;
}

.footer {
  margin-top: auto;
  padding: 20px 20px 0;
  font-size: 11px;
  color: #94a3b8;
  text-align: center;
}
</style>
