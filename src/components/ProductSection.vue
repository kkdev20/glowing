<template>
  <section id="produk" class="products-section">
    <div class="section-wrap">
      <div class="section-header reveal">
        <div>
          <div class="section-label">
            <span class="section-label-line"></span>
            <span class="section-label-text">Produk Unggulan</span>
          </div>
          <h2 class="section-heading small-heading">Formulasi Terbaik untuk Kulit Anda</h2>
        </div>
        <a href="index.php" class="section-link">
          Katalog Lengkap
          <svg viewBox="0 0 24 24"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
        </a>
      </div>
      <div class="products-grid">
        <ProductCard
          img="https://images.unsplash.com/photo-1594465919760-441fe5908ab0?auto=format&fit=crop&q=80&w=600"
          alt="Day Glow Cream"
          category="Day Care"
          name="Day Glow Cream"
          desc="Perlindungan SPF 30 dengan ekstrak mutiara aktif. Menjaga kelembapan seharian."
          price="150.000"
          link="index.php"
        />
        <ProductCard
          img="https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&q=80&w=600"
          alt="Night Renewal Serum"
          category="Night Care"
          name="Night Renewal Serum"
          desc="Regenerasi sel kulit saat tidur. Retinol + Niacinamide dengan konsentrasi optimal."
          price="250.000"
          link="index.php"
        />
        <ProductCard
          img="https://images.unsplash.com/photo-1556229010-6c3f2c9ca5f8?auto=format&fit=crop&q=80&w=600"
          alt="Gentle Face Wash"
          category="Cleanser"
          name="Gentle Face Wash"
          desc="Formula pH-balanced dengan Centella Asiatica. Bersih tanpa merusak skin barrier."
          price="85.000"
          link="index.php"
        />
      </div>
    </div>
  </section>
</template>

<script setup>
import ProductCard from './ProductCard.vue'
</script>

<style scoped>
/* Section specific tweaks can go here if needed */
</style>
