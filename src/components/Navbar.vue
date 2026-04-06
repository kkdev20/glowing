<template>
  <nav id="main-nav" :class="{ scrolled: isScrolled }">
    <a href="#" class="nav-logo">
      <div class="nav-logo-mark">G</div>
      <span class="nav-logo-text">Glowing<span>.co.id</span></span>
    </a>
    <div class="nav-links">
      <a href="#produk">Produk</a>
      <a href="#bisnis">Peluang Bisnis</a>
      <a href="#testimoni">Testimoni</a>
      <a href="index.php" class="nav-cta">Buka Katalog</a>
    </div>
    <button class="nav-hamburger" @click="toggleMenu">
      <svg viewBox="0 0 24 24"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
    </button>
  </nav>
  <div v-if="mobileMenuOpen" class="mobile-menu">
    <a href="#produk" @click="closeMenu">Produk</a>
    <a href="#bisnis" @click="closeMenu">Peluang Bisnis</a>
    <a href="#testimoni" @click="closeMenu">Testimoni</a>
    <a href="index.php" class="nav-cta" @click="closeMenu">Buka Katalog</a>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const mobileMenuOpen = ref(false)

const onScroll = () => {
  isScrolled.value = window.scrollY > 40
}

const toggleMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
const closeMenu = () => {
  mobileMenuOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', onScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', onScroll)
})
</script>

<style scoped>
.mobile-menu {
  position: fixed;
  top: 76px;
  left: 0;
  right: 0;
  background: var(--cream);
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 20px;
  z-index: 400;
}
.mobile-menu a {
  color: var(--ink);
  text-decoration: none;
  font-size: 14px;
}
</style>
