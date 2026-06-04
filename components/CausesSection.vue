<template>
  <section class="causes" id="causes">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-subtitle">What We Do</span>
        <h2 class="section-title">Our Main Causes</h2>
        <div class="section-divider"></div>
      </div>

      <div class="causes-grid">
        <div
          v-for="(cause, index) in causes"
          :key="index"
          class="cause-card glass-card reveal"
          :style="{ transitionDelay: `${index * 0.15}s` }"
        >
          <div class="cause-image-wrapper">
            <img :src="cause.image" :alt="cause.title" class="cause-image" />
            <div class="cause-image-ring"></div>
            <div class="cause-icon-badge">
              <i :class="cause.icon"></i>
            </div>
          </div>
          <h3 class="cause-title">{{ cause.title }}</h3>
          <p class="cause-description">{{ cause.description }}</p>
          <a href="#" class="cause-link">
            Learn More
            <i class="fa-solid fa-arrow-right"></i>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const causes = [
  {
    image: '/images/cause1.jpg',
    title: 'Education For All',
    description:
      'Providing quality education to underprivileged children, building schools, training teachers, and creating learning opportunities that transform lives and communities.',
    icon: 'fa-solid fa-graduation-cap',
  },
  {
    image: '/images/cause2.jpg',
    title: 'Clean Water Access',
    description:
      'Ensuring safe and clean drinking water for communities in need. We build wells, install filtration systems, and educate communities on water hygiene practices.',
    icon: 'fa-solid fa-droplet',
  },
  {
    image: '/images/cause3.jpg',
    title: 'Healthcare Support',
    description:
      'Delivering essential healthcare services to remote and underserved areas. From medical camps to permanent clinics, we bring care where it is needed most.',
    icon: 'fa-solid fa-heart-pulse',
  },
]
</script>

<style scoped>
.causes {
  padding: var(--section-padding);
  background: var(--bg-secondary);
  position: relative;
  overflow: hidden;
}

.causes::before {
  content: '';
  position: absolute;
  top: -200px;
  right: -200px;
  width: 500px;
  height: 500px;
  background: radial-gradient(circle, rgba(232, 93, 117, 0.05), transparent 70%);
  pointer-events: none;
}

.causes-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32px;
}

.cause-card {
  padding: 40px 28px 32px;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.cause-image-wrapper {
  position: relative;
  width: 180px;
  height: 180px;
  margin-bottom: 28px;
}

.cause-image {
  width: 180px;
  height: 180px;
  border-radius: 50%;
  object-fit: cover;
  border: 3px solid var(--border-color);
  transition: all var(--transition-base);
}

.cause-card:hover .cause-image {
  border-color: var(--accent-primary);
  box-shadow: 0 0 30px var(--accent-glow);
}

.cause-image-ring {
  position: absolute;
  inset: -8px;
  border-radius: 50%;
  border: 2px dashed rgba(232, 93, 117, 0.2);
  animation: spin 20s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.cause-icon-badge {
  position: absolute;
  bottom: 5px;
  right: 5px;
  width: 44px;
  height: 44px;
  background: var(--accent-gradient);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fff;
  font-size: 1rem;
  box-shadow: 0 4px 15px var(--accent-glow);
  transition: transform var(--transition-spring);
}

.cause-card:hover .cause-icon-badge {
  transform: scale(1.15) rotate(10deg);
}

.cause-title {
  font-family: var(--font-display);
  font-size: 1.35rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 14px;
}

.cause-description {
  font-size: 0.9rem;
  line-height: 1.7;
  color: var(--text-secondary);
  margin-bottom: 20px;
  flex: 1;
}

.cause-link {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--accent-primary);
  transition: all var(--transition-base);
}

.cause-link i {
  transition: transform var(--transition-base);
}

.cause-link:hover {
  color: var(--accent-secondary);
}

.cause-link:hover i {
  transform: translateX(4px);
}

@media (max-width: 900px) {
  .causes-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .causes-grid {
    grid-template-columns: 1fr;
    max-width: 400px;
    margin: 0 auto;
  }
}
</style>
