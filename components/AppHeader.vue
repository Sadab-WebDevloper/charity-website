<template>
  <header :class="['site-header', { scrolled: isScrolled }]" id="site-header">
    <div class="header-container">
      <!-- Logo -->
      <NuxtLink to="/" class="logo" id="header-logo">
        <span class="logo-icon">
          <i class="fa-solid fa-heart-pulse"></i>
        </span>
        <span class="logo-text">Charity<span class="logo-dot">.</span></span>
      </NuxtLink>

      <!-- Desktop Navigation -->
      <nav class="desktop-nav" id="desktop-nav">
        <ul class="nav-list">
          <li v-for="(item, i) in navItems" :key="i">
            <a
              :href="item.href"
              :class="['nav-link', { active: activeSection === item.id }]"
              @click.prevent="scrollTo(item.href)"
            >
              {{ item.label }}
            </a>
          </li>
        </ul>
      </nav>

      <!-- Donate Button -->
      <a href="#donate" class="donate-btn" id="donate-btn" @click.prevent="scrollTo('#footer')">
        <span class="donate-heart">
          <i class="fa-solid fa-heart"></i>
        </span>
        <span>Donate Now</span>
      </a>

      <!-- Mobile Menu Toggle -->
      <button
        class="mobile-toggle"
        id="mobile-menu-toggle"
        :class="{ open: mobileOpen }"
        @click="mobileOpen = !mobileOpen"
        aria-label="Toggle menu"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>
    </div>

    <!-- Mobile Navigation -->
    <Transition name="slide-down">
      <nav v-if="mobileOpen" class="mobile-nav" id="mobile-nav">
        <ul class="mobile-nav-list">
          <li v-for="(item, i) in navItems" :key="i" :style="{ transitionDelay: `${i * 0.05}s` }">
            <a
              :href="item.href"
              class="mobile-nav-link"
              @click.prevent="scrollTo(item.href); mobileOpen = false"
            >
              {{ item.label }}
            </a>
          </li>
          <li :style="{ transitionDelay: `${navItems.length * 0.05}s` }">
            <a
              href="#footer"
              class="mobile-donate-btn"
              @click.prevent="scrollTo('#footer'); mobileOpen = false"
            >
              <i class="fa-solid fa-heart"></i> Donate Now
            </a>
          </li>
        </ul>
      </nav>
    </Transition>
  </header>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const mobileOpen = ref(false)
const activeSection = ref('home')

const navItems = [
  { label: 'Home', href: '#hero', id: 'home' },
  { label: 'Our Causes', href: '#causes', id: 'causes' },
  { label: 'Gallery', href: '#gallery', id: 'gallery' },
  { label: 'Events', href: '#events', id: 'events' },
  { label: 'News', href: '#news', id: 'news' },
  { label: 'Sponsors', href: '#sponsors', id: 'sponsors' },
]

function handleScroll() {
  isScrolled.value = window.scrollY > 50

  // Update active section
  const sections = navItems.map(item => item.id)
  for (let i = sections.length - 1; i >= 0; i--) {
    const el = document.getElementById(sections[i])
    if (el) {
      const rect = el.getBoundingClientRect()
      if (rect.top <= 150) {
        activeSection.value = sections[i]
        break
      }
    }
  }
}

function scrollTo(href: string) {
  const id = href.replace('#', '')
  const el = document.getElementById(id)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll, { passive: true })
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
.site-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 16px 0;
  transition: all var(--transition-base);
}

.site-header.scrolled {
  background: rgba(10, 10, 15, 0.85);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  padding: 10px 0;
  border-bottom: 1px solid var(--border-color);
  box-shadow: var(--shadow-md);
}

.header-container {
  max-width: var(--container-width);
  margin: 0 auto;
  padding: 0 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

/* Logo */
.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  text-decoration: none;
  z-index: 10;
}

.logo-icon {
  width: 42px;
  height: 42px;
  border-radius: 12px;
  background: var(--accent-gradient);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.1rem;
  color: #fff;
  box-shadow: 0 4px 15px var(--accent-glow);
}

.logo-text {
  font-family: var(--font-display);
  font-size: 1.6rem;
  font-weight: 800;
  color: var(--text-primary);
}

.logo-dot {
  color: var(--accent-primary);
}

/* Desktop Nav */
.desktop-nav {
  display: flex;
}

.nav-list {
  display: flex;
  align-items: center;
  gap: 4px;
}

.nav-link {
  padding: 8px 16px;
  font-size: 0.88rem;
  font-weight: 500;
  color: var(--text-secondary);
  border-radius: var(--radius-sm);
  transition: all var(--transition-base);
  letter-spacing: 0.3px;
  position: relative;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: 2px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 2px;
  background: var(--accent-gradient);
  border-radius: var(--radius-full);
  transition: width var(--transition-base);
}

.nav-link:hover {
  color: var(--text-primary);
}

.nav-link:hover::after,
.nav-link.active::after {
  width: 20px;
}

.nav-link.active {
  color: var(--accent-primary);
}

/* Donate Button */
.donate-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 24px;
  background: var(--accent-gradient);
  color: #fff;
  font-weight: 600;
  font-size: 0.88rem;
  border-radius: var(--radius-full);
  transition: all var(--transition-base);
  box-shadow: 0 4px 15px var(--accent-glow);
}

.donate-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px var(--accent-glow);
}

.donate-heart {
  animation: heartbeat 1.5s ease infinite;
}

/* Mobile Toggle */
.mobile-toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 8px;
  z-index: 10;
}

.mobile-toggle span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--text-primary);
  border-radius: var(--radius-full);
  transition: all var(--transition-base);
}

.mobile-toggle.open span:nth-child(1) {
  transform: translateY(7px) rotate(45deg);
}

.mobile-toggle.open span:nth-child(2) {
  opacity: 0;
}

.mobile-toggle.open span:nth-child(3) {
  transform: translateY(-7px) rotate(-45deg);
}

/* Mobile Nav */
.mobile-nav {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: rgba(10, 10, 15, 0.98);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border-color);
  padding: 20px 24px;
}

.mobile-nav-list {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.mobile-nav-link {
  display: block;
  padding: 12px 16px;
  font-size: 1rem;
  font-weight: 500;
  color: var(--text-secondary);
  border-radius: var(--radius-sm);
  transition: all var(--transition-base);
}

.mobile-nav-link:hover {
  color: var(--text-primary);
  background: var(--bg-card);
}

.mobile-donate-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 12px 24px;
  background: var(--accent-gradient);
  color: #fff;
  font-weight: 600;
  border-radius: var(--radius-full);
  margin-top: 8px;
  text-align: center;
  justify-content: center;
}

/* Transitions */
.slide-down-enter-active {
  transition: all 0.3s ease;
}
.slide-down-leave-active {
  transition: all 0.2s ease;
}
.slide-down-enter-from,
.slide-down-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

@media (max-width: 900px) {
  .desktop-nav,
  .donate-btn {
    display: none;
  }

  .mobile-toggle {
    display: flex;
  }
}
</style>
