<script setup lang="ts">
defineProps<{
  index: string
  label: string
  title: string
  desc?: string
}>()
</script>

<template>
  <div class="heading">
    <p class="heading__eyebrow">
      <span class="heading__index">{{ index }}</span>
      {{ label }}
    </p>
    <h2 class="heading__title">{{ title }}</h2>
    <p v-if="desc" class="heading__desc">{{ desc }}</p>
  </div>
</template>

<style scoped>
.heading {
  max-width: 720px;
}

.heading__eyebrow {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
  color: var(--heading-accent, var(--accent));
  font-size: 14px;
  font-weight: 500;
  letter-spacing: 0.08em;
}

.heading__index {
  font-variant-numeric: tabular-nums;
}

.heading__index::after {
  content: '';
  display: inline-block;
  width: 24px;
  height: 1px;
  margin-left: 12px;
  vertical-align: middle;
  background: currentColor;
  opacity: 0.5;
}

.heading__title {
  color: var(--heading-color, var(--ink));
  font-size: clamp(28px, 4vw, 40px);
  font-weight: 600;
  line-height: 1.3;
  letter-spacing: 0.01em;
}

.heading__desc {
  margin-top: 20px;
  color: var(--heading-desc, var(--muted));
  font-size: 17px;
}
</style>
