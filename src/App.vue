<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import SplitFlapText from './components/SplitFlapText.vue'

/*
|--------------------------------------------------------------------------
| CONFIGURAÇÃO DA VIAGEM (EDITE AS DATAS DO JAPÃO AQUI)
|--------------------------------------------------------------------------
*/
const TRIP_CONFIG = {
  destinationLabel: 'JAPÃO',
  destinationKatakana: 'ジャポン',
  destinationKanji: '日本',
  editionLabel: 'EDIÇÃO COMEMORATIVA',
  editionKatakana: 'エディサォン コメモラチーヴァ',
  originCode: 'GRU',
  originKatakana: 'サンパウロ',
  destinationCode: 'TYO',
  destinationCodeKatakana: 'トウキョウ',
  displayDayMonth: '02 DE ABRIL',
  displayDayMonthKatakana: '02 デ アブリウ',
  displayYear: '2027',
  startDate: new Date('2026-12-28T13:00:00-03:00'),
  targetDate: new Date('2027-04-02T22:30:00-03:00')
} as const

interface TimeRemaining {
  days: number
  hours: number
  minutes: number
  seconds: number
}

interface SakuraPetal {
  id: number
  left: string
  size: string
  duration: string
  delay: string
  drift: string
  opacity: number
}

/*
|--------------------------------------------------------------------------
| ESTADO
|--------------------------------------------------------------------------
*/
const timeRemaining = ref<TimeRemaining>({
  days: 0,
  hours: 0,
  minutes: 0,
  seconds: 0
})

const progress = ref(0)
const isArrived = ref(false)
const boardCycle = ref(0)

let intervalId: ReturnType<typeof setInterval> | null = null

function replayBoard(): void {
  boardCycle.value += 1
}

const PETAL_COUNT = 56

const sakuraPetals: SakuraPetal[] = Array.from({ length: PETAL_COUNT }, (_, index) => {
  const left = (((index + 0.5) / PETAL_COUNT) * 96 + ((index % 3) - 1) * 0.8).toFixed(1)
  const size = 11 + ((index * 7) % 10)
  const duration = 14 + ((index * 5) % 9)
  const delay = -((index * 1.73) % duration)
  const driftMagnitude = 28 + ((index * 11) % 35)
  const drift = `${index % 2 === 0 ? driftMagnitude : -driftMagnitude}px`
  const opacity = Number((0.34 + ((index * 3) % 7) * 0.043).toFixed(2))

  return {
    id: index + 1,
    left: `${left}%`,
    size: `${size}px`,
    duration: `${duration}s`,
    delay: `${delay.toFixed(2)}s`,
    drift,
    opacity
  }
})

/*
|--------------------------------------------------------------------------
| CÁLCULO DO COUNTDOWN
|--------------------------------------------------------------------------
*/
function clamp(value: number, min: number, max: number): number {
  return Math.min(max, Math.max(min, value))
}

function updateCountdown(): void {
  const now = new Date()
  const totalDuration = TRIP_CONFIG.targetDate.getTime() - TRIP_CONFIG.startDate.getTime()
  const elapsed = now.getTime() - TRIP_CONFIG.startDate.getTime()
  const difference = TRIP_CONFIG.targetDate.getTime() - now.getTime()

  if (totalDuration > 0) {
    progress.value = clamp((elapsed / totalDuration) * 100, 0, 100)
  } else {
    progress.value = difference <= 0 ? 100 : 0
  }

  if (difference <= 0) {
    isArrived.value = true
    timeRemaining.value = { days: 0, hours: 0, minutes: 0, seconds: 0 }
    progress.value = 100
    return
  }

  isArrived.value = false
  const totalSeconds = Math.floor(difference / 1000)

  timeRemaining.value = {
    days: Math.floor(totalSeconds / 86400),
    hours: Math.floor((totalSeconds % 86400) / 3600),
    minutes: Math.floor((totalSeconds % 3600) / 60),
    seconds: totalSeconds % 60
  }
}

/*
|--------------------------------------------------------------------------
| FORMATAÇÃO
|--------------------------------------------------------------------------
*/
const padUnit = (value: number): string => String(value).padStart(2, '0')

const formattedHours = computed(() => padUnit(timeRemaining.value.hours))
const formattedMinutes = computed(() => padUnit(timeRemaining.value.minutes))
const formattedSeconds = computed(() => padUnit(timeRemaining.value.seconds))
const formattedProgress = computed(() => progress.value.toFixed(1))
const daysLabel = computed(() => (timeRemaining.value.days === 1 ? 'DIA' : 'DIAS'))
const daysKatakana = computed(() => (timeRemaining.value.days === 1 ? 'ディア' : 'ディアス'))

/*
|--------------------------------------------------------------------------
| CICLO DE VIDA
|--------------------------------------------------------------------------
*/
onMounted(() => {
  updateCountdown()
  intervalId = setInterval(updateCountdown, 1000)
})

onUnmounted(() => {
  if (intervalId !== null) {
    clearInterval(intervalId)
  }
})
</script>

<template>
  <main class="page">
    <!-- Camada atmosférica & texturas japonesas -->
    <div class="backdrop" aria-hidden="true">
      <div class="seigaiha-pattern" />
      <div class="hinomaru-glow" />
      <div class="sakura-ambient" />

      <!-- Pétalas de sakura sutis -->
      <div class="sakura-field">
        <span
          v-for="petal in sakuraPetals"
          :key="petal.id"
          class="sakura-petal"
          :style="{
            left: petal.left,
            width: petal.size,
            height: petal.size,
            animationDuration: petal.duration,
            animationDelay: petal.delay,
            '--drift': petal.drift,
            '--petal-opacity': petal.opacity
          }"
        />
      </div>

      <!-- Silhueta minimalista do Monte Fuji no horizonte -->
      <svg
        class="fuji-horizon"
        viewBox="0 0 1440 240"
        preserveAspectRatio="none"
        fill="none"
      >
        <defs>
          <linearGradient id="fujiStroke" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" stop-color="#ffb7c5" stop-opacity="0" />
            <stop offset="35%" stop-color="#ffb7c5" stop-opacity="0.35" />
            <stop offset="55%" stop-color="#ffb7c5" stop-opacity="0.65" />
            <stop offset="72%" stop-color="#ff4d5a" stop-opacity="0.9" />
            <stop offset="88%" stop-color="#e63946" stop-opacity="0.55" />
            <stop offset="100%" stop-color="#e63946" stop-opacity="0" />
          </linearGradient>
          <linearGradient id="fujiFill" x1="0%" y1="0%" x2="0%" y2="100%">
            <stop offset="0%" stop-color="#171b2e" stop-opacity="0.48" />
            <stop offset="100%" stop-color="#07080d" stop-opacity="0" />
          </linearGradient>
        </defs>
        <path
          d="M0 220 C240 218, 520 205, 760 158 C885 132, 955 72, 1005 34 C1020 24, 1044 24, 1060 34 C1110 72, 1185 134, 1315 170 C1365 184, 1405 194, 1440 202 L1440 240 L0 240 Z"
          fill="url(#fujiFill)"
        />
        <path
          class="fuji-ridge"
          d="M0 220 C240 218, 520 205, 760 158 C885 132, 955 72, 1005 34 C1020 24, 1044 24, 1060 34 C1110 72, 1185 134, 1315 170 C1365 184, 1405 194, 1440 202"
          stroke="url(#fujiStroke)"
          stroke-width="1.6"
          stroke-linecap="round"
          vector-effect="non-scaling-stroke"
        />
      </svg>
    </div>

    <!-- Assinatura vertical editorial -->
    <aside class="kanji-rail" aria-hidden="true">
      <span class="kanji-vertical">記念旅行 · 東京</span>
    </aside>

    <!-- Cabeçalho comemorativo -->
    <header class="trip-header">
      <div class="hanko-seal" aria-hidden="true">
        <span>{{ TRIP_CONFIG.destinationKanji }}</span>
      </div>
      <div class="header-meta">
        <span class="edition-tag">
          <SplitFlapText
            :from="TRIP_CONFIG.editionKatakana"
            :to="TRIP_CONFIG.editionLabel"
            :delay="1400"
            :duration="1100"
            :cycle="boardCycle"
          />
        </span>
        <span class="destination-title">
          <SplitFlapText
            :from="TRIP_CONFIG.destinationKatakana"
            :to="TRIP_CONFIG.destinationLabel"
            :delay="1850"
            :duration="950"
            :cycle="boardCycle"
          />
        </span>
      </div>
      <button
        type="button"
        class="route-pill"
        title="Repetir transição do painel de embarque"
        @click="replayBoard"
      >
        <span>
          <SplitFlapText
            :from="TRIP_CONFIG.originKatakana"
            :to="TRIP_CONFIG.originCode"
            :delay="2200"
            :duration="850"
            :cycle="boardCycle"
          />
        </span>
        <span class="route-arrow">→</span>
        <span class="route-target">
          <SplitFlapText
            :from="TRIP_CONFIG.destinationCodeKatakana"
            :to="TRIP_CONFIG.destinationCode"
            :delay="2450"
            :duration="850"
            :cycle="boardCycle"
          />
        </span>
      </button>
    </header>

    <!-- Bloco principal do countdown -->
    <section class="countdown" aria-live="polite">
      <div class="days-container">
        <Transition name="number" mode="out-in">
          <div :key="timeRemaining.days" class="days">
            {{ timeRemaining.days }}
          </div>
        </Transition>

        <div class="days-label">
          <SplitFlapText
            :from="daysKatakana"
            :to="daysLabel"
            :delay="2800"
            :duration="950"
            :cycle="boardCycle"
          />
        </div>
      </div>

      <!-- Relógio tabular -->
      <div class="time-card">
        <div class="time-unit">
          <span class="time-digits">{{ formattedHours }}</span>
          <span class="time-caption">
            <SplitFlapText
              from="オラ"
              to="HRS"
              :delay="3150"
              :duration="750"
              :cycle="boardCycle"
            />
          </span>
        </div>

        <span class="separator" aria-hidden="true">:</span>

        <div class="time-unit">
          <span class="time-digits">{{ formattedMinutes }}</span>
          <span class="time-caption">
            <SplitFlapText
              from="ミン"
              to="MIN"
              :delay="3350"
              :duration="750"
              :cycle="boardCycle"
            />
          </span>
        </div>

        <span class="separator" aria-hidden="true">:</span>

        <div class="time-unit">
          <Transition name="number" mode="out-in">
            <span :key="formattedSeconds" class="time-digits">
              {{ formattedSeconds }}
            </span>
          </Transition>
          <span class="time-caption">
            <SplitFlapText
              from="セグ"
              to="SEG"
              :delay="3550"
              :duration="750"
              :cycle="boardCycle"
            />
          </span>
        </div>
      </div>

      <!-- Data alvo e status comemorativo -->
      <div class="date-block">
        <p v-if="isArrived" class="arrived-banner">
          <SplitFlapText
            from="シェゴウ オ グランジ ディア · いってらっしゃい"
            to="CHEGOU O GRANDE DIA · いってらっしゃい"
            :delay="3900"
            :duration="1200"
            :cycle="boardCycle"
          />
        </p>
        <p v-else class="date-text">
          <SplitFlapText
            :from="TRIP_CONFIG.displayDayMonthKatakana"
            :to="TRIP_CONFIG.displayDayMonth"
            :delay="3900"
            :duration="1150"
            :cycle="boardCycle"
          />
          <span class="date-dot">·</span>
          <span class="date-year">{{ TRIP_CONFIG.displayYear }}</span>
        </p>
        <p class="journey-percent">
          <SplitFlapText
            :from="`${formattedProgress}% ダ ジョルナーダ コンクルイーダ`"
            :to="`${formattedProgress}% DA JORNADA CONCLUÍDA`"
            :delay="4450"
            :duration="1300"
            :cycle="boardCycle"
          />
        </p>
      </div>
    </section>

    <!-- Barra de progresso da rota aérea -->
    <footer class="flight-progress">
      <div class="flight-endpoints">
        <span class="endpoint-code">
          <SplitFlapText
            :from="TRIP_CONFIG.originKatakana"
            :to="TRIP_CONFIG.originCode"
            :delay="4950"
            :duration="800"
            :cycle="boardCycle"
          />
        </span>
        <span class="endpoint-jp">
          <SplitFlapText
            from="トウキョウ · ジャポン"
            to="東京 · JAPÃO"
            :delay="5150"
            :duration="1000"
            :cycle="boardCycle"
          />
        </span>
        <span class="endpoint-code endpoint-dest">
          <SplitFlapText
            :from="TRIP_CONFIG.destinationCodeKatakana"
            :to="TRIP_CONFIG.destinationCode"
            :delay="5350"
            :duration="800"
            :cycle="boardCycle"
          />
        </span>
      </div>

      <div class="progress-container">
        <div class="progress-rail" />
        <div
          class="progress-fill"
          :style="{ width: `${progress}%` }"
        />
        <div
          class="plane"
          :style="{ left: `${progress}%` }"
          aria-hidden="true"
        >
          <svg viewBox="0 0 24 24" class="plane-svg" fill="currentColor">
            <path
              d="M21 16v-2l-8-5V3.5c0-.83-.67-1.5-1.5-1.5S10 2.67 10 3.5V9l-8 5v2l8-2.5V19l-2 1.5V22l3.5-1 3.5 1v-1.5L13 19v-5.5l8 2.5z"
            />
          </svg>
        </div>
      </div>
    </footer>
  </main>
</template>

<style scoped>
/*
|--------------------------------------------------------------------------
| CONTAINER PRINCIPAL
|--------------------------------------------------------------------------
*/
.page {
  position: relative;
  width: 100%;
  height: 100vh;
  height: 100dvh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 24px;
  color: var(--text-washi);
  overflow: hidden;
  isolation: isolate;
}

/*
|--------------------------------------------------------------------------
| BACKDROP & ELEMENTOS JAPONESES
|--------------------------------------------------------------------------
*/
.backdrop {
  position: fixed;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background:
    radial-gradient(circle at 50% 42%, rgba(230, 57, 70, 0.13) 0%, rgba(230, 57, 70, 0.03) 34%, transparent 62%),
    radial-gradient(circle at 82% 18%, rgba(255, 183, 197, 0.08) 0%, transparent 42%),
    radial-gradient(circle at 18% 82%, rgba(30, 52, 102, 0.22) 0%, transparent 50%),
    linear-gradient(180deg, #07080d 0%, #0b0e18 55%, #07080d 100%);
}

/* Padrão tradicional Seigaiha sutil em SVG */
.seigaiha-pattern {
  position: absolute;
  inset: 0;
  opacity: 0.045;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='80' height='40' viewBox='0 0 80 40'%3E%3Cg fill='none' stroke='%23f5f2eb' stroke-width='0.8'%3E%3Ccircle cx='40' cy='40' r='36'/%3E%3Ccircle cx='40' cy='40' r='26'/%3E%3Ccircle cx='40' cy='40' r='16'/%3E%3Ccircle cx='0' cy='40' r='36'/%3E%3Ccircle cx='0' cy='40' r='26'/%3E%3Ccircle cx='0' cy='40' r='16'/%3E%3Ccircle cx='80' cy='40' r='36'/%3E%3Ccircle cx='80' cy='40' r='26'/%3E%3Ccircle cx='80' cy='40' r='16'/%3E%3Ccircle cx='40' cy='0' r='36'/%3E%3Ccircle cx='40' cy='0' r='26'/%3E%3Ccircle cx='40' cy='0' r='16'/%3E%3C/g%3E%3C/svg%3E");
  background-size: 80px 40px;
  mask-image: radial-gradient(circle at 50% 48%, rgba(0, 0, 0, 0.9) 10%, transparent 78%);
}

/* Sol Nascente (Hinomaru) atrás do número */
.hinomaru-glow {
  position: absolute;
  top: 44%;
  left: 50%;
  width: clamp(260px, 42vw, 520px);
  height: clamp(260px, 42vw, 520px);
  transform: translate(-50%, -50%);
  border-radius: 50%;
  background: radial-gradient(
    circle,
    rgba(230, 57, 70, 0.22) 0%,
    rgba(230, 57, 70, 0.08) 46%,
    transparent 72%
  );
  filter: blur(18px);
  animation: sunBreathe 7s ease-in-out infinite;
}

.sakura-ambient {
  position: absolute;
  top: 12%;
  right: 12%;
  width: 280px;
  height: 280px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255, 183, 197, 0.09) 0%, transparent 70%);
  filter: blur(30px);
}

.fuji-horizon {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  width: 100%;
  height: clamp(130px, 22vh, 220px);
  overflow: visible;
}

.fuji-ridge {
  filter:
    drop-shadow(0 0 6px rgba(255, 183, 197, 0.75))
    drop-shadow(0 0 16px rgba(230, 57, 70, 0.7))
    drop-shadow(0 0 28px rgba(230, 57, 70, 0.4));
}

/* Pétalas de sakura flutuantes */
.sakura-field {
  position: absolute;
  inset: 0;
  overflow: hidden;
}

.sakura-petal {
  position: absolute;
  top: -32px;
  border-radius: 75% 15% 75% 15%;
  background: linear-gradient(135deg, #ffd6e0 0%, #ffb7c5 55%, #e63946 100%);
  opacity: var(--petal-opacity, 0.45);
  box-shadow: 0 0 12px rgba(255, 183, 197, 0.3);
  animation: sakuraFall linear infinite;
}

/*
|--------------------------------------------------------------------------
| ASSINATURA VERTICAL KANJI
|--------------------------------------------------------------------------
*/
.kanji-rail {
  position: fixed;
  right: 36px;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
  opacity: 0.22;
}

.kanji-vertical {
  writing-mode: vertical-rl;
  font-family: 'Shippori Mincho', serif;
  font-size: 13px;
  letter-spacing: 0.45em;
  color: var(--text-washi);
}

/*
|--------------------------------------------------------------------------
| CABEÇALHO COMEMORATIVO
|--------------------------------------------------------------------------
*/
.trip-header {
  position: fixed;
  top: 28px;
  left: 40px;
  right: 40px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.hanko-seal {
  width: 36px;
  height: 36px;
  border-radius: 8px;
  border: 1.5px solid rgba(255, 77, 90, 0.85);
  background: rgba(230, 57, 70, 0.14);
  box-shadow: 0 0 20px rgba(230, 57, 70, 0.22);
  display: grid;
  place-items: center;
  font-family: 'Shippori Mincho', serif;
  font-size: 13px;
  font-weight: 700;
  color: #ff6b78;
  flex-shrink: 0;
}

.header-meta {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  margin-right: auto;
}

.edition-tag {
  font-family: 'JetBrains Mono', 'Zen Kaku Gothic New', monospace;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.24em;
  color: var(--accent-gold);
}

.destination-title {
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 0.22em;
  color: var(--text-washi);
}

.route-pill {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 7px 14px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.09);
  backdrop-filter: blur(12px);
  font-family: 'JetBrains Mono', 'Zen Kaku Gothic New', monospace;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.14em;
  color: var(--text-mist);
  cursor: pointer;
  transition:
    border-color 0.2s ease,
    background-color 0.2s ease;
}

.route-pill:hover {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(255, 183, 197, 0.35);
}

.route-arrow {
  color: var(--accent-crimson);
}

.route-target {
  color: var(--text-washi);
}

/*
|--------------------------------------------------------------------------
| COUNTDOWN CENTRAL
|--------------------------------------------------------------------------
*/
.countdown {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  transform: translateY(-4%);
}

.days-container {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.days {
  font-family: 'Outfit', sans-serif;
  font-size: clamp(114px, 19vw, 224px);
  font-weight: 700;
  line-height: 0.86;
  letter-spacing: -0.055em;
  padding-inline: 0.1em;
  font-variant-numeric: tabular-nums;
  background: linear-gradient(180deg, #ffffff 18%, #f5ece8 68%, #ffc6d1 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  filter: drop-shadow(0 12px 36px rgba(230, 57, 70, 0.22));
}

.days-label {
  margin-top: 20px;
  font-size: 13px;
  font-weight: 500;
  letter-spacing: 0.42em;
  padding-left: 0.42em;
  color: var(--accent-sakura);
  text-transform: uppercase;
}

/*
|--------------------------------------------------------------------------
| RELÓGIO GLASSMORPHIC
|--------------------------------------------------------------------------
*/
.time-card {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin-top: 38px;
  padding: 16px 28px;
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.035);
  border: 1px solid rgba(255, 255, 255, 0.08);
  box-shadow:
    0 20px 45px rgba(0, 0, 0, 0.45),
    inset 0 1px 0 rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(18px);
}

.time-unit {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: clamp(48px, 6vw, 68px);
}

.time-digits {
  font-family: 'JetBrains Mono', monospace;
  font-size: clamp(26px, 3.8vw, 42px);
  font-weight: 500;
  line-height: 1;
  font-variant-numeric: tabular-nums;
  color: var(--text-washi);
}

.time-caption {
  margin-top: 6px;
  font-family: 'JetBrains Mono', 'Zen Kaku Gothic New', monospace;
  font-size: 12px;
  letter-spacing: 0.24em;
  color: var(--text-mist);
}

.separator {
  font-family: 'JetBrains Mono', monospace;
  font-size: clamp(24px, 3.5vw, 38px);
  font-weight: 400;
  line-height: 1;
  color: var(--accent-crimson);
  text-shadow: 0 0 14px rgba(255, 77, 90, 0.65);
}

/*
|--------------------------------------------------------------------------
| DATA E PROGRESSO PERCENTUAL
|--------------------------------------------------------------------------
*/
.date-block {
  margin-top: 34px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.date-text {
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.26em;
  padding-left: 0.26em;
  color: var(--text-washi);
}

.date-dot {
  margin: 0 4px;
  color: var(--accent-crimson);
}

.date-year {
  color: var(--accent-gold);
}

.arrived-banner {
  font-family: 'Shippori Mincho', serif;
  font-size: 14px;
  font-weight: 600;
  letter-spacing: 0.2em;
  color: var(--accent-gold);
}

.journey-percent {
  font-family: 'JetBrains Mono', 'Zen Kaku Gothic New', monospace;
  font-size: 12px;
  letter-spacing: 0.2em;
  color: var(--text-mist);
}

/*
|--------------------------------------------------------------------------
| BARRA DE PROGRESSO DO VOO
|--------------------------------------------------------------------------
*/
.flight-progress {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 28px;
  padding: 0 42px;
}

.flight-endpoints {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 6px;
  font-family: 'JetBrains Mono', 'Zen Kaku Gothic New', monospace;
  font-size: 15px;
  letter-spacing: 0.2em;
  color: var(--text-mist);
}

.endpoint-jp {
  font-family: 'Shippori Mincho', 'Zen Kaku Gothic New', serif;
  letter-spacing: 0.26em;
  color: rgba(245, 242, 235, 0.55);
}

.endpoint-dest {
  color: var(--accent-sakura);
}

.progress-container {
  position: relative;
  width: 100%;
  height: 28px;
}

.progress-rail {
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 2px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.12);
  transform: translateY(-50%);
}

.progress-fill {
  position: absolute;
  top: 50%;
  left: 0;
  height: 2px;
  border-radius: 999px;
  background: linear-gradient(90deg, #e63946 0%, #ff6b78 55%, #ffb7c5 100%);
  box-shadow:
    0 0 12px rgba(230, 57, 70, 0.75),
    0 0 26px rgba(255, 183, 197, 0.45);
  transform: translateY(-50%);
  transition: width 1s linear;
}

.plane {
  position: absolute;
  top: 50%;
  transform: translate(-50%, -50%) rotate(90deg);
  width: 24px;
  height: 24px;
  display: grid;
  place-items: center;
  color: #ffffff;
  filter:
    drop-shadow(0 0 8px rgba(255, 183, 197, 0.9))
    drop-shadow(0 0 18px rgba(230, 57, 70, 0.85));
  transition: left 1s linear;
}

.plane-svg {
  width: 22px;
  height: 22px;
}

/*
|--------------------------------------------------------------------------
| ANIMAÇÕES
|--------------------------------------------------------------------------
*/
.number-enter-active,
.number-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.number-enter-from {
  opacity: 0;
  transform: translateY(8px);
}

.number-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}

@keyframes sunBreathe {
  0%,
  100% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 0.88;
  }
  50% {
    transform: translate(-50%, -50%) scale(1.06);
    opacity: 1;
  }
}

@keyframes sakuraFall {
  0% {
    transform: translate3d(0, -10vh, 0) rotate(0deg);
  }
  100% {
    transform: translate3d(var(--drift, 32px), 110vh, 0) rotate(320deg);
  }
}

/*
|--------------------------------------------------------------------------
| RESPONSIVO (MOBILE)
|--------------------------------------------------------------------------
*/
@media (max-width: 640px) {
  .trip-header {
    top: 20px;
    left: 20px;
    right: 20px;
    gap: 10px;
  }

  .hanko-seal {
    width: 32px;
    height: 32px;
    font-size: 12px;
  }

  .header-meta {
    min-width: 0;
  }

  .edition-tag {
    font-size: 8px;
    letter-spacing: 0.1em;
  }

  .destination-title {
    font-size: 13px;
    letter-spacing: 0.18em;
  }

  .route-pill {
    padding: 5px 9px;
    font-size: 9px;
    letter-spacing: 0.06em;
    gap: 5px;
    flex-shrink: 0;
  }

  .kanji-rail {
    display: none;
  }

  .countdown {
    transform: translateY(-2%);
  }

  .days-label {
    margin-top: 14px;
    font-size: 11px;
  }

  .time-card {
    margin-top: 28px;
    padding: 12px 18px;
    gap: 6px;
    border-radius: 14px;
  }

  .date-block {
    margin-top: 26px;
  }

  .date-text {
    font-size: 10px;
    letter-spacing: 0.2em;
  }

  .flight-progress {
    bottom: 20px;
    padding: 0 20px;
  }

  .endpoint-jp {
    display: none;
  }

  .plane {
    width: 20px;
    height: 20px;
  }

  .plane-svg {
    width: 18px;
    height: 18px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .hinomaru-glow,
  .sakura-petal {
    animation: none;
  }

  .sakura-petal {
    display: none;
  }
}
</style>
