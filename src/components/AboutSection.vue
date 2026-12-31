<script setup lang="ts">
import SectionHeading from './SectionHeading.vue'
import { focusAreas } from '../data/site'
</script>

<template>
  <section id="about" class="section">
    <div class="container">
      <SectionHeading
        v-reveal
        index="01"
        label="专业介绍"
        title="构建面向未来的云原生技术体系"
        desc="本专业聚焦虚拟化、分布式架构与云原生技术，培养具备企业级云平台构建、自动化运维与安全治理能力的技术技能人才。强调架构思维、系统稳定性与规模化部署能力，支撑现代数字化基础设施建设。"
      />

      <div class="focus">
        <article v-for="(item, i) in focusAreas" :key="item.title" v-reveal class="focus__item">
          <span class="focus__no">{{ String(i + 1).padStart(2, '0') }}</span>
          <h3 class="focus__title">{{ item.title }}</h3>
          <p class="focus__text">{{ item.text }}</p>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.focus {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 32px;
  margin-top: 64px;
}

.focus__item {
  padding-top: 24px;
  border-top: 1px solid var(--ink);
}

.focus__no {
  color: var(--accent);
  font-size: 13px;
  font-variant-numeric: tabular-nums;
}

.focus__title {
  margin-top: 12px;
  color: var(--ink);
  font-size: 19px;
  font-weight: 600;
}

.focus__text {
  margin-top: 8px;
  color: var(--muted);
  font-size: 15px;
}

@media (max-width: 900px) {
  .focus {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 560px) {
  .focus {
    grid-template-columns: 1fr;
    gap: 24px;
  }
}
</style>
