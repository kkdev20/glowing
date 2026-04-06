<template>
  <section id="testimoni" class="testi-section">
    <div class="section-wrap">
      <div class="section-header reveal" style="margin-bottom:52px">
        <div>
          <div class="section-label">
            <span class="section-label-line"></span>
            <span class="section-label-text">Testimoni</span>
          </div>
          <h2 class="section-heading small-heading">Cerita Nyata dari Pelanggan Kami</h2>
        </div>
      </div>
      <div class="testi-grid">
        <TestimonialCard
          avatar="D"
          name="Dewi Lestari"
          role="Pelanggan, Jakarta"
          quote="Setelah dua minggu pakai Day Glow Cream, kulit saya terasa jauh lebih cerah dan lembap. Hasilnya melebihi ekspektasi."
        />
        <TestimonialCard
          avatar="R"
          name="Rina Maharani"
          role="Silver Reseller, Surabaya"
          quote="Bergabung sebagai reseller sudah 8 bulan. Komisi konsisten, sistem sangat transparan. Ini bisnis yang bisa dipercaya."
        />
        <TestimonialCard
          avatar="S"
          name="Sari Andini"
          role="Pelanggan, Bandung"
          quote="Night Serum-nya luar biasa. Bangun tidur kulit terasa kenyal dan cerah. Sudah rekomendasikan ke seluruh keluarga saya."
        />
      </div>
    </div>
  </section>
</template>

<script setup>
import TestimonialCard from './TestimonialCard.vue'
</script>

<style scoped>
/* Testimonial specific tweaks if needed */
</style>
