<template>
  <section class="gallery" id="gallery">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-subtitle">Our Impact</span>
        <h2 class="section-title">Gallery</h2>
        <div class="section-divider"></div>
      </div>

      <div class="gallery-grid">
        <div
          v-for="(img, index) in galleryImages"
          :key="index"
          class="gallery-item reveal-scale"
          :class="`gallery-item-${index + 1}`"
          :style="{ transitionDelay: `${index * 0.1}s` }"
        >
          <img :src="img.src" :alt="img.alt" class="gallery-img" />
          <div class="gallery-overlay">
            <div class="gallery-overlay-content">
              <h4 class="gallery-item-title">{{ img.title }}</h4>
              <p class="gallery-item-tag">{{ img.tag }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const galleryImages = [
  { src: '/images/img1.jpg', alt: 'Community work', title: 'Community Outreach', tag: 'Volunteering' },
  { src: '/images/img2.jpg', alt: 'Education program', title: 'Education Drive', tag: 'Education' },
  { src: '/images/img3.jpg', alt: 'Food distribution', title: 'Food Distribution', tag: 'Nutrition' },
  { src: '/images/img4.jpg', alt: 'Healthcare camp', title: 'Healthcare Camp', tag: 'Health' },
  { src: '/images/img5.png', alt: 'Clean water initiative', title: 'Clean Water', tag: 'Infrastructure' },
  { src: '/images/img6.jpg', alt: 'Youth empowerment', title: 'Youth Empowerment', tag: 'Empowerment' },
]
</script>

<style scoped>
.gallery {
  padding: var(--section-padding);
  background: var(--bg-primary);
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(2, 260px);
  gap: 20px;
}

.gallery-item {
  position: relative;
  border-radius: var(--radius-md);
  overflow: hidden;
  cursor: pointer;
}

.gallery-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}

.gallery-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    180deg,
    transparent 30%,
    rgba(10, 10, 15, 0.85) 100%
  );
  display: flex;
  align-items: flex-end;
  justify-content: center;
  padding: 24px;
  opacity: 0;
  transition: opacity var(--transition-base);
}

.gallery-overlay-content {
  text-align: center;
  transform: translateY(20px);
  transition: transform var(--transition-base);
}

.gallery-item:hover .gallery-img {
  transform: scale(1.12);
}

.gallery-item:hover .gallery-overlay {
  opacity: 1;
}

.gallery-item:hover .gallery-overlay-content {
  transform: translateY(0);
}

.gallery-item-title {
  font-family: var(--font-display);
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 4px;
}

.gallery-item-tag {
  font-size: 0.78rem;
  color: var(--accent-primary);
  font-weight: 500;
  letter-spacing: 1px;
  text-transform: uppercase;
}

@media (max-width: 768px) {
  .gallery-grid {
    grid-template-columns: repeat(2, 1fr);
    grid-template-rows: repeat(3, 220px);
  }
}

@media (max-width: 480px) {
  .gallery-grid {
    grid-template-columns: 1fr;
    grid-template-rows: repeat(6, 220px);
  }
}
</style>
