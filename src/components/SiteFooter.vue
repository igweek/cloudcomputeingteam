<script setup lang="ts">
import { school } from '../data/site'

const year = new Date().getFullYear()
</script>

<template>
  <footer class="footer">
    <div class="container footer__row">
      <p>© {{ year }} {{ school.name }} · {{ school.major }}</p>
      <a href="#top" class="footer__top">返回顶部 ↑</a>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: var(--navy);
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  color: #64748b;
  font-size: 13px;
}

.footer__row {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 12px;
  padding-top: 28px;
  padding-bottom: 28px;
}

.footer__top:hover {
  color: #e2e8f0;
}
</style>
