<template>
  <div class="testi-card reveal">
    <div class="testi-stars">
      <span class="star" v-for="n in 5" :key="n"></span>
    </div>
    <p class="testi-quote">\"{{ quote }}\"</p>
    <div class="testi-author">
      <div class="testi-avatar">{{ avatar }}</div>
      <div>
        <div class="testi-name">{{ name }}</div>
        <div class="testi-role">{{ role }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  avatar: String,
  name: String,
  role: String,
  quote: String,
})
</script>

<style scoped>
/* Styles are covered globally */
</style>
