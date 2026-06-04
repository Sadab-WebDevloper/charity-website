<template>
  <section class="events" id="events">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-subtitle">Stay Updated</span>
        <h2 class="section-title">Latest Events</h2>
        <div class="section-divider"></div>
      </div>

      <div class="events-grid">
        <div
          v-for="(event, index) in events"
          :key="index"
          class="event-card glass-card reveal"
          :style="{ transitionDelay: `${index * 0.15}s` }"
        >
          <div class="event-image-wrapper">
            <img :src="event.image" :alt="event.title" class="event-image" />
            <div class="event-date-badge">
              <span class="event-month">{{ event.month }}</span>
              <span class="event-day">{{ event.day }}</span>
            </div>
          </div>
          <div class="event-content">
            <div class="event-meta">
              <span class="event-meta-item">
                <i class="fa-regular fa-clock"></i>
                {{ event.time }}
              </span>
              <span class="event-meta-item">
                <i class="fa-solid fa-location-dot"></i>
                {{ event.location }}
              </span>
            </div>
            <h3 class="event-title">{{ event.title }}</h3>
            <p class="event-description">{{ event.description }}</p>
            <a href="#" class="event-link">
              View Details
              <i class="fa-solid fa-arrow-right"></i>
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const events = [
  {
    image: '/images/event1.jpg',
    month: 'Jun',
    day: '14',
    time: '10:00 AM',
    location: 'Goa, India',
    title: "Akshaya Patra's New Kitchen Marks its Milestone",
    description:
      "Dr. Pramod Sawant, the Hon'ble Chief Minister of Goa, inaugurated The Akshaya Patra Foundation's newest centralized kitchen facility.",
  },
  {
    image: '/images/event2.jpg',
    month: 'Jun',
    day: '14',
    time: '11:30 AM',
    location: 'Bengaluru, India',
    title: "Akshaya Patra's 76th Kitchen Inaugurated",
    description:
      "The Akshaya Patra Foundation's 76th kitchen was inaugurated in Avalahalli, Bengaluru. It is funded by the Canara Bank.",
  },
  {
    image: '/images/event3.jpg',
    month: 'Jun',
    day: '14',
    time: '02:00 PM',
    location: 'Bengaluru, India',
    title: "Akshaya Patra's 75th Kitchen Inaugurated",
    description:
      "The Akshaya Patra Foundation's 75th kitchen was inaugurated in Chikkajala, Bengaluru, serving thousands of school children daily.",
  },
]
</script>

<style scoped>
.events {
  padding: var(--section-padding);
  background: var(--bg-secondary);
  position: relative;
}

.events::after {
  content: '';
  position: absolute;
  bottom: -200px;
  left: -200px;
  width: 500px;
  height: 500px;
  background: radial-gradient(circle, rgba(255, 138, 101, 0.04), transparent 70%);
  pointer-events: none;
}

.events-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 28px;
}

.event-card {
  overflow: hidden;
  padding: 0;
  display: flex;
  flex-direction: column;
}

.event-image-wrapper {
  position: relative;
  height: 220px;
  overflow: hidden;
}

.event-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}

.event-card:hover .event-image {
  transform: scale(1.08);
}

.event-date-badge {
  position: absolute;
  top: 16px;
  left: 16px;
  background: var(--accent-gradient);
  border-radius: var(--radius-sm);
  padding: 10px 14px;
  display: flex;
  flex-direction: column;
  align-items: center;
  box-shadow: 0 4px 15px var(--accent-glow);
}

.event-month {
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: rgba(255, 255, 255, 0.85);
}

.event-day {
  font-family: var(--font-display);
  font-size: 1.5rem;
  font-weight: 800;
  color: #fff;
  line-height: 1;
}

.event-content {
  padding: 24px;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.event-meta {
  display: flex;
  gap: 16px;
  margin-bottom: 14px;
  flex-wrap: wrap;
}

.event-meta-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.78rem;
  color: var(--text-muted);
}

.event-meta-item i {
  color: var(--accent-primary);
  font-size: 0.72rem;
}

.event-title {
  font-family: var(--font-display);
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 10px;
  line-height: 1.35;
}

.event-description {
  font-size: 0.88rem;
  line-height: 1.6;
  color: var(--text-secondary);
  margin-bottom: 16px;
  flex: 1;
}

.event-link {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--accent-primary);
  transition: all var(--transition-base);
}

.event-link i {
  font-size: 0.75rem;
  transition: transform var(--transition-base);
}

.event-link:hover {
  color: var(--accent-secondary);
}

.event-link:hover i {
  transform: translateX(4px);
}

@media (max-width: 900px) {
  .events-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .events-grid {
    grid-template-columns: 1fr;
    max-width: 440px;
    margin: 0 auto;
  }
}
</style>
