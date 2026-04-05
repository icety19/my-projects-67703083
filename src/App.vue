<template>
  <div class="wrapper">
    <div class="blob b1"></div>
    <div class="blob b2"></div>
    <div class="blob b3"></div>

    <div class="container">
      <!-- Header -->
      <div class="header">
        <div>
          <p class="eyebrow">📋 Equipment Requisition</p>
          <h1 class="title">ระบบเบิกอุปกรณ์</h1>
        </div>
        <div class="stats">
          <div class="pill-stat">
            <span class="dot green"></span>
            <span>{{ items.length }} รายการ</span>
          </div>
          <div class="pill-stat">
            <span class="dot yellow"></span>
            <span>รวม {{ totalAmount }} ชิ้น</span>
          </div>
        </div>
      </div>

      <!-- Loading -->
      <div v-if="loading" class="loading">
        <div class="dots"><span></span><span></span><span></span></div>
        <p>กำลังโหลด...</p>
      </div>

      <!-- Cards -->
      <div v-else class="cards">
        <div
          class="card"
          v-for="(item, index) in items"
          :key="index"
          :style="{ animationDelay: index * 80 + 'ms' }"
        >
          <!-- Left: index + avatar -->
          <div class="card-left">
            <span class="index">{{ String(index + 1).padStart(2, '0') }}</span>
            <div class="avatar" :style="{ background: avatarColor(index) }">
              {{ item.name?.charAt(0) ?? '?' }}
            </div>
          </div>

          <!-- Name -->
          <div class="card-section name-section">
            <span class="label">ชื่อ</span>
            <span class="value name">{{ item.name }}</span>
          </div>

          <!-- Equipment -->
          <div class="card-section">
            <span class="label">อุปกรณ์</span>
            <span class="value equip">🔧 {{ item.equipment ?? '—' }}</span>
          </div>

          <!-- Amount -->
          <div class="card-section amount-section">
            <span class="label">จำนวน</span>
            <span class="value amount">{{ item.amount ?? '—' }}</span>
          </div>

          <!-- Date -->
          <div class="card-section date-section">
            <span class="label">วันที่เบิก</span>
            <span class="value date">{{ formatDate(item.date) }}</span>
          </div>

          <!-- Status -->
          <div class="card-section status-wrap">
            <span class="status-badge">✓ อนุมัติ</span>
          </div>
        </div>
      </div>

      <p class="footer">อัปเดต {{ now }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const items = ref([])
const loading = ref(true)
const now = new Date().toLocaleString('th-TH')

const totalAmount = computed(() =>
  items.value.reduce((s, i) => s + (Number(i.amount) || 0), 0)
)

const colors = [
  'linear-gradient(135deg,#f9a8d4,#f472b6)',
  'linear-gradient(135deg,#6ee7b7,#34d399)',
  'linear-gradient(135deg,#93c5fd,#60a5fa)',
  'linear-gradient(135deg,#fcd34d,#fbbf24)',
  'linear-gradient(135deg,#c4b5fd,#a78bfa)',
]
const avatarColor = (i) => colors[i % colors.length]

function formatDate(val) {
  if (!val) return '—'
  const d = new Date(val)
  return isNaN(d) ? val : d.toLocaleDateString('th-TH', {
    day: '2-digit', month: 'short', year: 'numeric',
    hour: '2-digit', minute: '2-digit'
  })
}

onMounted(async () => {
  try {
    const res = await fetch('http://localhost:5678/webhook/equipment')
    items.value = await res.json()
  } catch (e) {
    console.error(e)
  } finally {
    loading.value = false
  }
})
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;600;700;800&family=Nunito:wght@400;600;700;800&display=swap');

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

.wrapper {
  min-height: 100vh;
  background: #f0f4f8;
  font-family: 'Sarabun', sans-serif;
  position: relative;
  overflow: hidden;
}

/* Soft blobs */
.blob {
  position: fixed; border-radius: 50%;
  filter: blur(90px); opacity: 0.55; pointer-events: none;
}
.b1 { width: 520px; height: 520px; background: #bfdbfe; top: -160px; left: -160px; }
.b2 { width: 420px; height: 420px; background: #d9f99d; bottom: -120px; right: -120px; }
.b3 { width: 320px; height: 320px; background: #fbcfe8; top: 45%; right: 8%; }

.container {
  position: relative; z-index: 1;
  max-width: 960px; margin: 0 auto;
  padding: 52px 24px;
}

/* Header */
.header {
  display: flex; justify-content: space-between; align-items: flex-end;
  margin-bottom: 36px; flex-wrap: wrap; gap: 16px;
}
.eyebrow { font-size: 13px; color: #94a3b8; margin-bottom: 6px; }
.title { font-size: clamp(1.8rem, 4vw, 2.6rem); font-weight: 800; color: #1e293b; }

.stats { display: flex; gap: 10px; align-items: center; }
.pill-stat {
  display: flex; align-items: center; gap: 8px;
  background: white; border-radius: 99px;
  padding: 8px 18px; font-size: 14px; font-weight: 600; color: #334155;
  box-shadow: 0 2px 10px rgba(0,0,0,0.07);
}
.dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }
.dot.green { background: #22c55e; }
.dot.yellow { background: #f59e0b; }

/* Loading */
.loading { text-align: center; padding: 80px; color: #94a3b8; }
.dots { display: flex; justify-content: center; gap: 6px; margin-bottom: 12px; }
.dots span {
  width: 10px; height: 10px; background: #cbd5e1; border-radius: 50%;
  animation: bounce 0.6s infinite alternate;
}
.dots span:nth-child(2) { animation-delay: 0.2s; }
.dots span:nth-child(3) { animation-delay: 0.4s; }
@keyframes bounce { to { transform: translateY(-8px); opacity: 0.3; } }

/* Cards */
.cards { display: flex; flex-direction: column; gap: 12px; }

.card {
  display: flex; align-items: center; gap: 24px; flex-wrap: wrap;
  background: rgba(255,255,255,0.85);
  backdrop-filter: blur(12px);
  border-radius: 20px;
  padding: 20px 28px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.05);
  border: 1px solid rgba(255,255,255,0.9);
  animation: fadeUp 0.4s ease both;
  transition: transform 0.2s, box-shadow 0.2s;
}
.card:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 32px rgba(0,0,0,0.1);
}
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(14px); }
  to   { opacity: 1; transform: translateY(0); }
}

.card-left { display: flex; align-items: center; gap: 14px; }
.index { font-size: 12px; font-weight: 700; color: #cbd5e1; min-width: 20px; }
.avatar {
  width: 46px; height: 46px; border-radius: 14px;
  display: flex; align-items: center; justify-content: center;
  font-weight: 800; font-size: 18px; color: white; flex-shrink: 0;
}

.card-section { display: flex; flex-direction: column; gap: 3px; }
.label {
  font-size: 10px; font-weight: 600; letter-spacing: 1px;
  text-transform: uppercase; color: #94a3b8;
}
.value { font-size: 14px; font-weight: 600; color: #1e293b; }

.name-section { min-width: 100px; }
.name { font-size: 15px; font-weight: 700; }

.equip {
  display: inline-block;
  background: #eff6ff; color: #3b82f6;
  padding: 5px 14px; border-radius: 10px;
  font-size: 13px; font-weight: 600; white-space: nowrap;
}

.amount-section { min-width: 56px; }
.amount { font-size: 24px; font-weight: 800; color: #f59e0b; line-height: 1; }

.date-section { min-width: 110px; }
.date { font-size: 12px; color: #64748b; font-weight: 400; line-height: 1.5; }

.status-wrap { margin-left: auto; }
.status-badge {
  background: #dcfce7; color: #16a34a;
  border-radius: 99px; padding: 7px 18px;
  font-size: 13px; font-weight: 700; white-space: nowrap;
}

.footer {
  text-align: right; margin-top: 28px;
  font-size: 11px; color: #cbd5e1;
}
</style>
