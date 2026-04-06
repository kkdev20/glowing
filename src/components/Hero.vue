<template>
  <section class="hero">
    <div class="hero-left reveal">
      <div class="hero-eyebrow">
        <span class="eyebrow-line"></span>
        <span class="eyebrow-text">Premium Skincare Series 2026</span>
      </div>
      <h1 class="hero-heading small-heading">
        Kulit<br><em>Glowing</em><br>adalah Pilihan.
      </h1>
      <p class="hero-subtext">
        Formulasi bioaktif premium dirancang untuk setiap jenis kulit wanita Indonesia — dari sinar UV hingga nutrisi dalam.
      </p>
      <div class="hero-actions">
        <a href="index.php" class="btn-dark">
          Belanja Sekarang
          <svg viewBox="0 0 24 24" style="width:14px;height:14px;stroke:white;fill:none;stroke-width:1.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
        </a>
        <a href="#bisnis" class="btn-ghost">Jadi Reseller</a>
      </div>
      <div class="hero-trust">
        <div class="trust-item">
          <span class="trust-num">5K+</span>
          <span class="trust-label">Reseller Aktif</span>
        </div>
        <div class="trust-divider"></div>
        <div class="trust-item">
          <span class="trust-num">200K</span>
          <span class="trust-label">Produk Terjual</span>
        </div>
        <div class="trust-divider"></div>
        <div class="trust-item">
          <span class="trust-num">98%</span>
          <span class="trust-label">Kepuasan Pelanggan</span>
        </div>
      </div>
    </div>
    <div class="hero-right reveal">
      <img class="hero-img" src="https://images.unsplash.com/photo-1612817288484-6f916006741a?auto=format&fit=crop&q=85&w=1000" alt="Glowing Premium Skincare Editorial" />
      <div class="hero-right-overlay"></div>
      <div class="hero-badge">
        <div class="hero-badge-top">
          <span class="badge-dot"></span>
          <span class="badge-label">Tersertifikasi</span>
        </div>
        <div class="badge-title">BPOM &amp; Halal</div>
        <div class="badge-sub">Lisensi resmi Indonesia</div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted } from 'vue'

onMounted(() => {
  const reveals = document.querySelectorAll('.reveal')
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible')
        observer.unobserve(e.target)
      }
    })
  }, { threshold: 0.12 })
  reveals.forEach(el => observer.observe(el))
})
</script>

<style scoped>
/* Hero specific styles are already covered in global CSS */
</style>
