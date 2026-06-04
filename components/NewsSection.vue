<template>
  <section class="news" id="news">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-subtitle">What's Happening</span>
        <h2 class="section-title">Latest News</h2>
        <div class="section-divider"></div>
      </div>

      <div class="news-grid">
        <div
          v-for="(item, index) in newsItems"
          :key="index"
          class="news-card glass-card reveal"
          :style="{ transitionDelay: `${index * 0.15}s` }"
        >
          <div class="news-image-wrapper">
            <img :src="item.image" :alt="item.title" class="news-image" />
            <div class="news-category-badge">{{ item.category }}</div>
          </div>
          <div class="news-content">
            <div class="news-meta">
              <span class="news-meta-item">
                <i class="fa-regular fa-calendar"></i>
                {{ item.date }}
              </span>
              <span class="news-meta-item">
                <i class="fa-regular fa-comment"></i>
                {{ item.comments }} Comments
              </span>
            </div>
            <h3 class="news-title">{{ item.title }}</h3>
            <p class="news-excerpt">{{ item.excerpt }}</p>
            <a href="#" class="news-read-more">
              Read More
              <span class="read-more-arrow">
                <i class="fa-solid fa-arrow-right"></i>
              </span>
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const newsItems = [
  {
    image: '/images/img4.jpg',
    category: 'Impact',
    date: '15 Mar, 2025',
    comments: 3,
    title: 'How Community Support Transforms Rural Education Across India',
    excerpt:
      'Aliquam erat volutpat. Aenean sagittis vestibulum quam accumsan viverra. Through our programs, we have reached over 5000 students.',
  },
  {
    image: '/images/img2.jpg',
    category: 'Stories',
    date: '22 Feb, 2025',
    comments: 5,
    title: 'Volunteer Spotlight: Stories of Compassion and Dedication',
    excerpt:
      'Meet the incredible volunteers who dedicate their time and energy to making a positive difference in the lives of others every single day.',
  },
  {
    image: '/images/img3.jpg',
    category: 'Updates',
    date: '10 Jan, 2025',
    comments: 2,
    title: 'Annual Report: Record-Breaking Year for Charitable Giving',
    excerpt:
      'This year we have surpassed all previous records in donations collected and lives impacted, setting new benchmarks for our charity.',
  },
]
</script>

<style scoped>
.news {
  padding: var(--section-padding);
  background: var(--bg-primary);
}

.news-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 28px;
}

.news-card {
  overflow: hidden;
  padding: 0;
  display: flex;
  flex-direction: column;
}

.news-image-wrapper {
  position: relative;
  height: 200px;
  overflow: hidden;
}

.news-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}

.news-card:hover .news-image {
  transform: scale(1.08);
}

.news-category-badge {
  position: absolute;
  top: 16px;
  right: 16px;
  padding: 5px 14px;
  background: var(--accent-gradient);
  color: #fff;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 1px;
  text-transform: uppercase;
  border-radius: var(--radius-full);
  box-shadow: 0 4px 12px var(--accent-glow);
}

.news-content {
  padding: 24px;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.news-meta {
  display: flex;
  gap: 16px;
  margin-bottom: 14px;
  flex-wrap: wrap;
}

.news-meta-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.78rem;
  color: var(--text-muted);
}

.news-meta-item i {
  color: var(--accent-primary);
  font-size: 0.72rem;
}

.news-title {
  font-family: var(--font-display);
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 10px;
  line-height: 1.4;
  transition: color var(--transition-base);
}

.news-card:hover .news-title {
  color: var(--accent-primary);
}

.news-excerpt {
  font-size: 0.88rem;
  line-height: 1.6;
  color: var(--text-secondary);
  margin-bottom: 18px;
  flex: 1;
}

.news-read-more {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--accent-primary);
  transition: all var(--transition-base);
}

.read-more-arrow {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: rgba(232, 93, 117, 0.1);
  transition: all var(--transition-base);
}

.read-more-arrow i {
  font-size: 0.7rem;
  transition: transform var(--transition-base);
}

.news-read-more:hover {
  color: var(--accent-secondary);
}

.news-read-more:hover .read-more-arrow {
  background: var(--accent-gradient);
  color: #fff;
}

.news-read-more:hover .read-more-arrow i {
  transform: translateX(2px);
  color: #fff;
}

@media (max-width: 900px) {
  .news-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .news-grid {
    grid-template-columns: 1fr;
    max-width: 440px;
    margin: 0 auto;
  }
}
</style>
