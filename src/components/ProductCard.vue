<template>
  <div class="product-card reveal">
    <div class="product-img-wrap">
      <img class="product-img" :src="img" :alt="alt" />
      <span class="product-category">{{ category }}</span>
    </div>
    <div class="product-body">
      <div class="product-name">{{ name }}</div>
      <p class="product-desc">{{ desc }}</p>
      <div class="product-footer">
        <div class="product-price"><span class="currency">IDR</span>{{ price }}</div>
        <a :href="link" class="product-btn">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/><path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 1.99-1.72l1.38-8.28H5.77"/></svg>
        </a>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  img: String,
  alt: String,
  category: String,
  name: String,
  desc: String,
  price: String,
  link: String,
})
</script>

<style scoped>
/* Styles are covered globally */
</style>
