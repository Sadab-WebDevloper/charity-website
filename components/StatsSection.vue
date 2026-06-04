<template>
  <section class="stats" id="stats">
    <div class="stats-bg"></div>
    <div class="container">
      <div class="stats-grid">
        <div
          v-for="(stat, index) in stats"
          :key="index"
          class="stat-item reveal"
          :style="{ transitionDelay: `${index * 0.1}s` }"
          ref="statRefs"
        >
          <div class="stat-icon-wrapper">
            <i :class="stat.icon"></i>
          </div>
          <div class="stat-number">
            <span class="stat-count">{{ animatedValues[index] }}</span>
            <span class="stat-suffix">{{ stat.suffix }}</span>
          </div>
          <p class="stat-label">{{ stat.label }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, reactive } from 'vue'

const stats = [
  { icon: 'fa-solid fa-hand-holding-heart', value: 5000, suffix: '+', label: 'Lives Changed' },
  { icon: 'fa-solid fa-users', value: 120, suffix: '+', label: 'Active Volunteers' },
  { icon: 'fa-solid fa-globe', value: 50, suffix: '+', label: 'Projects Worldwide' },
  { icon: 'fa-solid fa-indian-rupee-sign', value: 2, suffix: 'M+', label: 'Funds Raised' },
]

const animatedValues = reactive(stats.map(() => 0))
let hasAnimated = false

function animateCounters() {
  if (hasAnimated) return
  hasAnimated = true

  stats.forEach((stat, index) => {
    const target = stat.value
    const duration = 2000
    const steps = 60
    const increment = target / steps
    let current = 0
    let step = 0

    const timer = setInterval(() => {
      step++
      current = Math.min(Math.round(increment * step), target)
      animatedValues[index] = current

      if (step >= steps) {
        animatedValues[index] = target
        clearInterval(timer)
      }
    }, duration / steps)
  })
}

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          animateCounters()
          observer.disconnect()
        }
      })
    },
    { threshold: 0.3 }
  )

  const section = document.getElementById('stats')
  if (section) observer.observe(section)
})
</script>

<style scoped>
.stats {
  position: relative;
  padding: 80px 0;
  overflow: hidden;
}

.stats-bg {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    135deg,
    rgba(232, 93, 117, 0.08) 0%,
    rgba(255, 138, 101, 0.05) 50%,
    rgba(232, 93, 117, 0.08) 100%
  );
  z-index: 0;
}

.stats-bg::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    repeating-linear-gradient(
      90deg,
      transparent,
      transparent 100px,
      rgba(255, 255, 255, 0.02) 100px,
      rgba(255, 255, 255, 0.02) 101px
    ),
    repeating-linear-gradient(
      0deg,
      transparent,
      transparent 100px,
      rgba(255, 255, 255, 0.02) 100px,
      rgba(255, 255, 255, 0.02) 101px
    );
}

.stats-grid {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 32px;
}

.stat-item {
  text-align: center;
  padding: 32px 16px;
}

.stat-icon-wrapper {
  width: 64px;
  height: 64px;
  margin: 0 auto 20px;
  border-radius: var(--radius-md);
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.4rem;
  color: var(--accent-primary);
  transition: all var(--transition-base);
}

.stat-item:hover .stat-icon-wrapper {
  background: var(--accent-gradient);
  color: #fff;
  border-color: transparent;
  transform: scale(1.1) rotate(5deg);
  box-shadow: 0 8px 25px var(--accent-glow);
}

.stat-number {
  font-family: var(--font-display);
  font-size: 2.8rem;
  font-weight: 800;
  color: var(--text-primary);
  line-height: 1;
  margin-bottom: 8px;
}

.stat-suffix {
  font-size: 1.5rem;
  color: var(--accent-primary);
}

.stat-label {
  font-size: 0.9rem;
  color: var(--text-muted);
  font-weight: 500;
  letter-spacing: 0.5px;
}

@media (max-width: 900px) {
  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
  }

  .stat-number {
    font-size: 2rem;
  }
}
</style>
