<template>
  <section class="hero" id="hero">
    <!-- Background Image + Overlay -->
    <div class="hero-bg">
      <img src="/images/charity.jpg" alt="Charity background" class="hero-bg-img" />
      <div class="hero-overlay"></div>
    </div>

    <!-- Floating decorative elements -->
    <div class="hero-particles">
      <div v-for="i in 6" :key="i" class="particle" :class="`particle-${i}`"></div>
    </div>

    <!-- Content -->
    <div class="hero-content">
      <div class="hero-badge">
        <i class="fa-solid fa-hand-holding-heart"></i>
        <span>Making a Difference</span>
      </div>

      <h1 class="hero-title">
        <span class="hero-title-line" style="animation-delay: 0.2s">Creative Clean</span>
        <span class="hero-title-line hero-title-accent" style="animation-delay: 0.4s">Charity Design</span>
      </h1>

      <p class="hero-description" style="animation-delay: 0.6s">
        Together we can build a brighter future. Every donation, every volunteer hour, and 
        every act of kindness creates a ripple of change that transforms communities and 
        inspires hope across the world.
      </p>

      <div class="hero-actions" style="animation-delay: 0.8s">
        <a href="#causes" class="btn-primary" @click.prevent="scrollTo('#causes')">
          <i class="fa-solid fa-arrow-right"></i>
          Explore Causes
        </a>
        <a href="#gallery" class="btn-outline-hero" @click.prevent="scrollTo('#gallery')">
          <i class="fa-regular fa-circle-play"></i>
          View Gallery
        </a>
      </div>

      <!-- Quick stats -->
      <div class="hero-mini-stats" style="animation-delay: 1s">
        <div class="mini-stat">
          <span class="mini-stat-number">5K+</span>
          <span class="mini-stat-label">Lives Changed</span>
        </div>
        <div class="mini-stat-divider"></div>
        <div class="mini-stat">
          <span class="mini-stat-number">120+</span>
          <span class="mini-stat-label">Volunteers</span>
        </div>
        <div class="mini-stat-divider"></div>
        <div class="mini-stat">
          <span class="mini-stat-number">50+</span>
          <span class="mini-stat-label">Projects</span>
        </div>
      </div>
    </div>

    <!-- Scroll Indicator -->
    <div class="scroll-indicator" @click="scrollTo('#causes')" role="button" tabindex="0">
      <div class="scroll-mouse">
        <div class="scroll-wheel"></div>
      </div>
      <span class="scroll-text">Scroll Down</span>
    </div>
  </section>
</template>

<script setup lang="ts">
function scrollTo(href: string) {
  const id = href.replace('#', '')
  const el = document.getElementById(id)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}
</script>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  overflow: hidden;
}

/* Background */
.hero-bg {
  position: absolute;
  inset: 0;
  z-index: 0;
}

.hero-bg-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  transform: scale(1.05);
  animation: heroZoom 20s ease-in-out infinite alternate;
}

@keyframes heroZoom {
  from { transform: scale(1.05); }
  to { transform: scale(1.15); }
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    135deg,
    rgba(10, 10, 15, 0.92) 0%,
    rgba(10, 10, 15, 0.75) 40%,
    rgba(10, 10, 15, 0.6) 100%
  );
}

/* Floating particles */
.hero-particles {
  position: absolute;
  inset: 0;
  z-index: 1;
  pointer-events: none;
}

.particle {
  position: absolute;
  border-radius: 50%;
  opacity: 0.15;
  animation: float 6s ease-in-out infinite;
}

.particle-1 {
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, var(--accent-primary), transparent 70%);
  top: 10%;
  right: -5%;
  animation-delay: 0s;
}

.particle-2 {
  width: 200px;
  height: 200px;
  background: radial-gradient(circle, var(--accent-secondary), transparent 70%);
  bottom: 20%;
  left: -3%;
  animation-delay: 2s;
}

.particle-3 {
  width: 150px;
  height: 150px;
  background: radial-gradient(circle, var(--accent-primary), transparent 70%);
  top: 60%;
  right: 20%;
  animation-delay: 4s;
}

.particle-4 {
  width: 100px;
  height: 100px;
  background: radial-gradient(circle, var(--accent-secondary), transparent 70%);
  top: 30%;
  left: 30%;
  animation-delay: 1s;
}

.particle-5 {
  width: 80px;
  height: 80px;
  background: radial-gradient(circle, var(--accent-primary), transparent 70%);
  bottom: 30%;
  right: 35%;
  animation-delay: 3s;
}

.particle-6 {
  width: 120px;
  height: 120px;
  background: radial-gradient(circle, var(--accent-secondary), transparent 70%);
  top: 15%;
  left: 60%;
  animation-delay: 5s;
}

/* Content */
.hero-content {
  position: relative;
  z-index: 2;
  max-width: var(--container-width);
  margin: 0 auto;
  padding: 120px 24px 80px;
  width: 100%;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 20px;
  background: rgba(232, 93, 117, 0.12);
  border: 1px solid rgba(232, 93, 117, 0.25);
  border-radius: var(--radius-full);
  color: var(--accent-primary);
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 0.5px;
  margin-bottom: 24px;
  animation: fadeInDown 0.8s ease forwards;
}

.hero-badge i {
  font-size: 0.9rem;
}

.hero-title {
  margin-bottom: 24px;
}

.hero-title-line {
  display: block;
  font-size: clamp(2.5rem, 6vw, 4.5rem);
  font-weight: 800;
  line-height: 1.1;
  color: var(--text-primary);
  opacity: 0;
  animation: fadeInUp 0.8s ease forwards;
}

.hero-title-accent {
  background: var(--accent-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-description {
  max-width: 580px;
  font-size: 1.05rem;
  line-height: 1.8;
  color: var(--text-secondary);
  margin-bottom: 36px;
  opacity: 0;
  animation: fadeInUp 0.8s ease forwards;
}

.hero-actions {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 48px;
  flex-wrap: wrap;
  opacity: 0;
  animation: fadeInUp 0.8s ease forwards;
}

.btn-outline-hero {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 14px 36px;
  background: transparent;
  color: var(--text-primary);
  font-weight: 600;
  font-size: 0.95rem;
  border: 2px solid rgba(255, 255, 255, 0.2);
  border-radius: var(--radius-full);
  transition: all var(--transition-base);
}

.btn-outline-hero:hover {
  border-color: var(--accent-primary);
  color: var(--accent-primary);
  transform: translateY(-3px);
}

/* Mini Stats */
.hero-mini-stats {
  display: flex;
  align-items: center;
  gap: 24px;
  opacity: 0;
  animation: fadeInUp 0.8s ease forwards;
}

.mini-stat {
  display: flex;
  flex-direction: column;
}

.mini-stat-number {
  font-family: var(--font-display);
  font-size: 1.5rem;
  font-weight: 800;
  color: var(--text-primary);
}

.mini-stat-label {
  font-size: 0.8rem;
  color: var(--text-muted);
  letter-spacing: 0.5px;
}

.mini-stat-divider {
  width: 1px;
  height: 36px;
  background: rgba(255, 255, 255, 0.15);
}

/* Scroll Indicator */
.scroll-indicator {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  z-index: 2;
  opacity: 0;
  animation: fadeInUp 1s ease 1.2s forwards;
  cursor: pointer;
}

.scroll-mouse {
  width: 26px;
  height: 40px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-radius: 13px;
  display: flex;
  justify-content: center;
  padding-top: 8px;
}

.scroll-wheel {
  width: 3px;
  height: 8px;
  background: var(--accent-primary);
  border-radius: var(--radius-full);
  animation: scrollDown 1.5s ease infinite;
}

.scroll-text {
  font-size: 0.7rem;
  color: var(--text-muted);
  letter-spacing: 2px;
  text-transform: uppercase;
}

/* Responsive */
@media (max-width: 768px) {
  .hero-content {
    padding: 100px 16px 60px;
  }

  .hero-mini-stats {
    gap: 16px;
  }

  .mini-stat-number {
    font-size: 1.2rem;
  }

  .hero-actions {
    flex-direction: column;
    align-items: flex-start;
  }

  .scroll-indicator {
    display: none;
  }
}
</style>
