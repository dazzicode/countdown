<script setup lang="ts">
import { ref, watch, onMounted, onUnmounted } from 'vue'

interface Props {
  from: string
  to: string
  delay?: number
  duration?: number
  cycle?: number
}

const props = withDefaults(defineProps<Props>(), {
  delay: 1600,
  duration: 1200,
  cycle: 0
})

interface FlapCell {
  char: string
  flapping: boolean
}

const FLAP_WHEEL = 'アカサタナハマヤラワガザダバパアイウエオカキクケコABCDEFGHIJKLMNPRSTUVWXYZ0123456789'

const cells = ref<FlapCell[]>([])
const isSettled = ref(false)

let delayTimer: ReturnType<typeof setTimeout> | null = null
let tickInterval: ReturnType<typeof setInterval> | null = null

function clearTimers(): void {
  if (delayTimer !== null) {
    clearTimeout(delayTimer)
    delayTimer = null
  }
  if (tickInterval !== null) {
    clearInterval(tickInterval)
    tickInterval = null
  }
}

function toCells(text: string): FlapCell[] {
  return Array.from(text).map((char) => ({
    char,
    flapping: false
  }))
}

function startSequence(): void {
  clearTimers()
  isSettled.value = false
  cells.value = toCells(props.from)

  const prefersReducedMotion =
    typeof window !== 'undefined' &&
    window.matchMedia('(prefers-reduced-motion: reduce)').matches

  if (prefersReducedMotion) {
    delayTimer = setTimeout(() => {
      isSettled.value = true
      cells.value = toCells(props.to)
    }, props.delay)
    return
  }

  delayTimer = setTimeout(() => {
    const fromChars = Array.from(props.from)
    const toChars = Array.from(props.to)
    const maxLen = Math.max(fromChars.length, toChars.length, 1)
    const sweepSpan = props.duration * 0.62
    const charFlapSpan = props.duration * 0.38
    const startTime = performance.now()
    let step = 0

    tickInterval = setInterval(() => {
      step += 1
      const elapsed = performance.now() - startTime
      const nextCells: FlapCell[] = []
      let allDone = true

      for (let i = 0; i < maxLen; i += 1) {
        const fromChar = fromChars[i] ?? ''
        const toChar = toChars[i] ?? ''
        const slotStart = (i / maxLen) * sweepSpan
        const slotEnd = slotStart + charFlapSpan

        if (elapsed < slotStart) {
          allDone = false
          if (fromChar) {
            nextCells.push({ char: fromChar, flapping: false })
          }
        } else if (elapsed < slotEnd) {
          allDone = false
          if (toChar === ' ' || (fromChar === ' ' && !toChar)) {
            nextCells.push({ char: ' ', flapping: false })
          } else if (toChar === '·' || fromChar === '·') {
            nextCells.push({ char: '·', flapping: false })
          } else {
            const wheelIndex = (i * 7 + step * 5) % FLAP_WHEEL.length
            nextCells.push({
              char: FLAP_WHEEL.charAt(wheelIndex),
              flapping: true
            })
          }
        } else if (toChar) {
          nextCells.push({ char: toChar, flapping: false })
        }
      }

      cells.value = nextCells

      if (allDone || elapsed >= props.duration + 60) {
        clearTimers()
        isSettled.value = true
        cells.value = toCells(props.to)
      }
    }, 52)
  }, props.delay)
}

watch(
  () => props.to,
  (newTarget) => {
    if (isSettled.value) {
      cells.value = toCells(newTarget)
    }
  }
)

watch(
  () => props.cycle,
  () => {
    startSequence()
  }
)

onMounted(() => {
  startSequence()
})

onUnmounted(() => {
  clearTimers()
})
</script>

<template>
  <span class="split-flap" :aria-label="props.to">
    <span
      v-for="(cell, index) in cells"
      :key="index"
      class="flap-char"
      :class="{
        'is-flapping': cell.flapping,
        'is-space': cell.char === ' '
      }"
      aria-hidden="true"
    >{{ cell.char }}</span>
  </span>
</template>

<style scoped>
.split-flap {
  display: inline;
}

.flap-char {
  position: relative;
  display: inline-block;
  transition:
    color 0.16s ease,
    transform 0.14s ease,
    text-shadow 0.16s ease;
}

.flap-char.is-space {
  width: 0.38em;
  min-width: 0.38em;
  white-space: pre;
}

.flap-char.is-flapping {
  color: #fff6e0;
  text-shadow:
    0 0 10px rgba(233, 196, 106, 0.7),
    0 0 18px rgba(230, 57, 70, 0.45);
  background: rgba(255, 255, 255, 0.08);
  border-radius: 3px;
  padding: 0 1px;
  transform: perspective(180px) rotateX(-24deg) scaleY(0.92);
}

.flap-char.is-flapping::after {
  content: '';
  position: absolute;
  left: 0;
  right: 0;
  top: 50%;
  height: 1px;
  background: rgba(7, 8, 13, 0.75);
}
</style>
