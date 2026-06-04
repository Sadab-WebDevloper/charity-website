<template>
  <div class="page-wrapper">
    <AppHeader />
    <main>
      <HeroSection />
      <CausesSection />
      <StatsSection />
      <GallerySection />
      <EventsSection />
      <NewsSection />
      <SponsorsSection />
    </main>
    <AppFooter />
  </div>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted } from 'vue'

// SEO & Meta Data
useSeoMeta({
  title: 'Charity | Making The World A Better Place',
  description: 'A modern charity organization dedicated to making the world a better place through compassion, community, and direct action. Join us in our causes.',
  ogTitle: 'Charity | Making The World A Better Place',
  ogDescription: 'A modern charity organization dedicated to making the world a better place through compassion, community, and direct action. Join us in our causes.',
  ogImage: '/images/charity.jpg',
  ogUrl: 'https://charity-example.com',
  ogType: 'website',
  twitterTitle: 'Charity | Making The World A Better Place',
  twitterDescription: 'Join our mission to create lasting change across the globe through education, clean water, and healthcare.',
  twitterImage: '/images/charity.jpg',
  twitterCard: 'summary_large_image',
  keywords: 'charity, donation, ngo, volunteer, non-profit, community outreach, clean water, education, healthcare',
})

// Scroll-triggered reveal animations
let observer: IntersectionObserver | null = null

function initScrollReveal() {
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible')
          observer?.unobserve(entry.target)
        }
      })
    },
    {
      threshold: 0.1,
      rootMargin: '0px 0px -50px 0px',
    }
  )

  const revealElements = document.querySelectorAll(
    '.reveal, .reveal-left, .reveal-right, .reveal-scale'
  )
  revealElements.forEach((el) => observer?.observe(el))
}

onMounted(() => {
  // Small delay to ensure all components are rendered
  setTimeout(initScrollReveal, 100)
})

onUnmounted(() => {
  observer?.disconnect()
})
</script>

<style scoped>
.page-wrapper {
  min-height: 100vh;
}
</style>
