<template>
  <section class="sponsors" id="sponsors">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-subtitle">Our Partners</span>
        <h2 class="section-title">Sponsors</h2>
        <div class="section-divider"></div>
      </div>

      <p class="sponsors-description reveal">
        We are grateful to our generous sponsors and partners who help make our mission possible.
        Together, we create lasting change.
      </p>

      <div class="sponsors-marquee reveal">
        <div class="marquee-track">
          <div v-for="(sponsor, i) in [...sponsors, ...sponsors]" :key="i" class="sponsor-item">
            <div class="sponsor-icon-box">
              <i :class="sponsor.icon"></i>
            </div>
            <span class="sponsor-name">{{ sponsor.name }}</span>
          </div>
        </div>
      </div>

      <!-- CTA -->
      <div class="sponsors-cta reveal">
        <p class="cta-text">Want to become a sponsor?</p>
        <a href="#" class="btn-outline">
          <i class="fa-solid fa-handshake"></i>
          Partner With Us
        </a>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const sponsors = [
  { name: 'GlobalTech', icon: 'fa-solid fa-microchip' },
  { name: 'EcoVentures', icon: 'fa-solid fa-leaf' },
  { name: 'HealthFirst', icon: 'fa-solid fa-hospital' },
  { name: 'EduCare', icon: 'fa-solid fa-book-open' },
  { name: 'SafeWater Inc', icon: 'fa-solid fa-water' },
  { name: 'BuildHope', icon: 'fa-solid fa-building' },
  { name: 'NourishAll', icon: 'fa-solid fa-bowl-food' },
  { name: 'BrightFuture', icon: 'fa-solid fa-sun' },
]
</script>

<style scoped>
.sponsors {
  padding: var(--section-padding);
  background: var(--bg-secondary);
}

.sponsors-description {
  text-align: center;
  max-width: 600px;
  margin: -30px auto 50px;
  font-size: 1rem;
  color: var(--text-secondary);
  line-height: 1.7;
}

.sponsors-marquee {
  overflow: hidden;
  margin-bottom: 50px;
  padding: 20px 0;
  mask-image: linear-gradient(
    90deg,
    transparent 0%,
    black 15%,
    black 85%,
    transparent 100%
  );
  -webkit-mask-image: linear-gradient(
    90deg,
    transparent 0%,
    black 15%,
    black 85%,
    transparent 100%
  );
}

.marquee-track {
  display: flex;
  gap: 48px;
  animation: marquee 30s linear infinite;
  width: max-content;
}

.marquee-track:hover {
  animation-play-state: paused;
}

.sponsor-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  min-width: 120px;
  cursor: default;
}

.sponsor-icon-box {
  width: 72px;
  height: 72px;
  border-radius: var(--radius-md);
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.6rem;
  color: var(--text-muted);
  filter: grayscale(1);
  transition: all var(--transition-base);
}

.sponsor-item:hover .sponsor-icon-box {
  filter: grayscale(0);
  color: var(--accent-primary);
  border-color: var(--border-accent);
  background: var(--bg-card-hover);
  transform: translateY(-4px);
  box-shadow: var(--shadow-glow);
}

.sponsor-name {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--text-muted);
  letter-spacing: 0.5px;
  transition: color var(--transition-base);
}

.sponsor-item:hover .sponsor-name {
  color: var(--text-primary);
}

.sponsors-cta {
  text-align: center;
}

.cta-text {
  font-size: 1rem;
  color: var(--text-secondary);
  margin-bottom: 16px;
}

@media (max-width: 600px) {
  .marquee-track {
    gap: 32px;
  }

  .sponsor-icon-box {
    width: 56px;
    height: 56px;
    font-size: 1.2rem;
  }

  .sponsor-item {
    min-width: 80px;
  }
}
</style>
