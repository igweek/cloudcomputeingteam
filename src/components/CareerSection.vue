<script setup lang="ts">
import SectionHeading from './SectionHeading.vue'
import { careers, employers } from '../data/site'
</script>

<template>
  <section id="career" class="section section--soft">
    <div class="container">
      <SectionHeading
        v-reveal
        index="04"
        label="就业方向"
        title="面向产业需求的多元就业方向"
        desc="以云平台运维、系统部署、网络安全与技术支持等岗位能力为培养重点，毕业生可从事云平台运维、服务器管理、应用部署、网络配置和技术服务等工作。"
      />

      <div class="jobs">
        <article v-for="(c, i) in careers" :key="c.role" v-reveal class="job">
          <span class="job__no">{{ String(i + 1).padStart(2, '0') }}</span>
          <div>
            <h3 class="job__role">{{ c.role }}</h3>
            <p class="job__text">{{ c.text }}</p>
          </div>
        </article>
      </div>

      <div v-reveal class="employers">
        <p class="employers__label">可面向的单位类型</p>
        <ul class="employers__list">
          <li v-for="e in employers" :key="e">{{ e }}</li>
        </ul>
      </div>
    </div>
  </section>
</template>

<style scoped>
.jobs {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1px;
  margin-top: 56px;
  border: 1px solid var(--line);
  border-radius: var(--radius);
  background: var(--line);
  overflow: hidden;
}

.job {
  display: flex;
  gap: 20px;
  padding: 36px 32px;
  background: #fff;
}

.job__no {
  color: var(--accent);
  font-size: 14px;
  line-height: 1.9;
  font-variant-numeric: tabular-nums;
}

.job__role {
  color: var(--ink);
  font-size: 20px;
  font-weight: 600;
}

.job__text {
  margin-top: 8px;
  color: var(--muted);
  font-size: 15px;
}

.employers {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 16px 24px;
  margin-top: 40px;
}

.employers__label {
  color: var(--ink);
  font-size: 15px;
  font-weight: 500;
}

.employers__list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.employers__list li {
  padding: 4px 14px;
  border: 1px solid var(--line);
  border-radius: 999px;
  background: #fff;
  color: var(--text);
  font-size: 14px;
}

@media (max-width: 760px) {
  .jobs {
    grid-template-columns: 1fr;
  }

  .job {
    padding: 28px 24px;
  }
}
</style>
