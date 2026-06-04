<template>
  <footer class="footer" id="footer">
    <div class="footer-top">
      <div class="container">
        <div class="footer-grid">
          <!-- About -->
          <div class="footer-col reveal" style="transition-delay: 0s">
            <div class="footer-logo">
              <span class="footer-logo-icon">
                <i class="fa-solid fa-heart-pulse"></i>
              </span>
              <span class="footer-logo-text">Charity<span class="footer-logo-dot">.</span></span>
            </div>
            <p class="footer-about-text">
              We are a dedicated charity organization committed to making the world a better place
              through compassion, community, and direct action. Every contribution matters.
            </p>
            <div class="footer-social">
              <a v-for="(social, i) in socials" :key="i" :href="social.href" class="social-link" :aria-label="social.label">
                <i :class="social.icon"></i>
              </a>
            </div>
          </div>

          <!-- Quick Links -->
          <div class="footer-col reveal" style="transition-delay: 0.1s">
            <h4 class="footer-heading">Quick Links</h4>
            <ul class="footer-links">
              <li v-for="(link, i) in quickLinks" :key="i">
                <a :href="link.href" class="footer-link">
                  <i class="fa-solid fa-chevron-right"></i>
                  {{ link.label }}
                </a>
              </li>
            </ul>
          </div>

          <!-- Recent News -->
          <div class="footer-col reveal" style="transition-delay: 0.2s">
            <h4 class="footer-heading">Recent News</h4>
            <div class="footer-news-list">
              <a v-for="(item, i) in recentNews" :key="i" href="#" class="footer-news-item">
                <div class="footer-news-icon">
                  <i class="fa-regular fa-newspaper"></i>
                </div>
                <div>
                  <p class="footer-news-title">{{ item.title }}</p>
                  <span class="footer-news-date">{{ item.date }}</span>
                </div>
              </a>
            </div>
          </div>

          <!-- Contact -->
          <div class="footer-col reveal" style="transition-delay: 0.3s">
            <h4 class="footer-heading">Contact Us</h4>
            <div class="footer-contact-list">
              <div v-for="(contact, i) in contactInfo" :key="i" class="footer-contact-item">
                <div class="contact-icon">
                  <i :class="contact.icon"></i>
                </div>
                <div>
                  <p class="contact-label">{{ contact.label }}</p>
                  <p class="contact-value">{{ contact.value }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Bottom Bar -->
    <div class="footer-bottom">
      <div class="container">
        <div class="footer-bottom-content">
          <p class="copyright">
            © {{ currentYear }} <span class="copyright-brand">Charity</span>. All Rights Reserved.
          </p>
          <div class="footer-bottom-links">
            <a href="#">Privacy Policy</a>
            <span class="footer-divider">|</span>
            <a href="#">Terms of Service</a>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
const currentYear = new Date().getFullYear()

const socials = [
  { icon: 'fa-brands fa-facebook-f', href: '#', label: 'Facebook' },
  { icon: 'fa-brands fa-twitter', href: '#', label: 'Twitter' },
  { icon: 'fa-brands fa-instagram', href: '#', label: 'Instagram' },
  { icon: 'fa-brands fa-linkedin-in', href: '#', label: 'LinkedIn' },
]

const quickLinks = [
  { label: 'Home', href: '#hero' },
  { label: 'Our Causes', href: '#causes' },
  { label: 'Gallery', href: '#gallery' },
  { label: 'Events', href: '#events' },
  { label: 'News', href: '#news' },
  { label: 'Donate', href: '#footer' },
]

const recentNews = [
  { title: 'Community Support Transforms Rural Education', date: '15 Mar, 2025' },
  { title: 'Record-Breaking Year for Charitable Giving', date: '10 Jan, 2025' },
]

const contactInfo = [
  { icon: 'fa-solid fa-location-dot', label: 'Address', value: '123 Charity Lane, New Delhi, India' },
  { icon: 'fa-solid fa-phone', label: 'Phone', value: '+91 98765 43210' },
  { icon: 'fa-solid fa-envelope', label: 'Email', value: 'hello@charity.org' },
]
</script>

<style scoped>
.footer {
  background: var(--bg-secondary);
  border-top: 3px solid transparent;
  border-image: var(--accent-gradient) 1;
}

.footer-top {
  padding: 80px 0 40px;
}

.footer-grid {
  display: grid;
  grid-template-columns: 1.3fr 0.8fr 1fr 1fr;
  gap: 40px;
}

/* Logo */
.footer-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
}

.footer-logo-icon {
  width: 38px;
  height: 38px;
  border-radius: 10px;
  background: var(--accent-gradient);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  color: #fff;
}

.footer-logo-text {
  font-family: var(--font-display);
  font-size: 1.4rem;
  font-weight: 800;
  color: var(--text-primary);
}

.footer-logo-dot {
  color: var(--accent-primary);
}

.footer-about-text {
  font-size: 0.88rem;
  line-height: 1.7;
  color: var(--text-secondary);
  margin-bottom: 20px;
}

/* Social */
.footer-social {
  display: flex;
  gap: 10px;
}

.social-link {
  width: 38px;
  height: 38px;
  border-radius: 50%;
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.85rem;
  color: var(--text-muted);
  transition: all var(--transition-base);
}

.social-link:hover {
  background: var(--accent-gradient);
  color: #fff;
  border-color: transparent;
  transform: translateY(-3px);
  box-shadow: 0 4px 15px var(--accent-glow);
}

/* Heading */
.footer-heading {
  font-family: var(--font-display);
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 24px;
  position: relative;
  padding-bottom: 12px;
}

.footer-heading::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 40px;
  height: 3px;
  background: var(--accent-gradient);
  border-radius: var(--radius-full);
}

/* Links */
.footer-links {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.footer-link {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.88rem;
  color: var(--text-secondary);
  transition: all var(--transition-base);
}

.footer-link i {
  font-size: 0.6rem;
  color: var(--accent-primary);
  transition: transform var(--transition-base);
}

.footer-link:hover {
  color: var(--accent-primary);
  padding-left: 4px;
}

.footer-link:hover i {
  transform: translateX(3px);
}

/* News */
.footer-news-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.footer-news-item {
  display: flex;
  gap: 12px;
  align-items: flex-start;
  transition: all var(--transition-base);
}

.footer-news-item:hover {
  transform: translateX(4px);
}

.footer-news-icon {
  width: 36px;
  height: 36px;
  border-radius: var(--radius-sm);
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-primary);
  font-size: 0.8rem;
  flex-shrink: 0;
}

.footer-news-title {
  font-size: 0.85rem;
  color: var(--text-secondary);
  line-height: 1.4;
  transition: color var(--transition-base);
}

.footer-news-item:hover .footer-news-title {
  color: var(--accent-primary);
}

.footer-news-date {
  font-size: 0.72rem;
  color: var(--text-muted);
}

/* Contact */
.footer-contact-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.footer-contact-item {
  display: flex;
  gap: 12px;
  align-items: flex-start;
}

.contact-icon {
  width: 36px;
  height: 36px;
  border-radius: var(--radius-sm);
  background: rgba(232, 93, 117, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-primary);
  font-size: 0.85rem;
  flex-shrink: 0;
}

.contact-label {
  font-size: 0.72rem;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 2px;
}

.contact-value {
  font-size: 0.88rem;
  color: var(--text-secondary);
}

/* Bottom */
.footer-bottom {
  border-top: 1px solid var(--border-color);
  padding: 20px 0;
}

.footer-bottom-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
}

.copyright {
  font-size: 0.85rem;
  color: var(--text-muted);
}

.copyright-brand {
  color: var(--accent-primary);
  font-weight: 600;
}

.footer-bottom-links {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.82rem;
}

.footer-bottom-links a {
  color: var(--text-muted);
  transition: color var(--transition-base);
}

.footer-bottom-links a:hover {
  color: var(--accent-primary);
}

.footer-divider {
  color: var(--text-muted);
}

@media (max-width: 900px) {
  .footer-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .footer-grid {
    grid-template-columns: 1fr;
  }

  .footer-bottom-content {
    flex-direction: column;
    text-align: center;
  }
}
</style>
