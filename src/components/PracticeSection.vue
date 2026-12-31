<script setup lang="ts">
import SectionHeading from './SectionHeading.vue'
import { partners, practices } from '../data/site'
</script>

<template>
  <section id="practice" class="section section--soft">
    <div class="container">
      <SectionHeading
        v-reveal
        index="03"
        label="实践教学"
        title="在真实云平台与基础设施场景中训练"
        desc="通过企业项目实践、联合技术交流与工程环境引入，让学生在真实场景中提升系统架构与运维能力。"
      />

      <div class="cards">
        <article v-for="p in practices" :key="p.title" v-reveal class="card">
          <p class="card__label">{{ p.label }}</p>
          <h3 class="card__title">{{ p.title }}</h3>
          <p class="card__text">{{ p.text }}</p>
        </article>
      </div>

      <div v-reveal class="partners">
        <div class="partners__intro">
          <h3>校企合作单位</h3>
          <p>依托行业单位的合作基础，把产业标准与工程环境带进课堂。</p>
        </div>
        <ul class="partners__list">
          <li v-for="p in partners" :key="p.name">
            <span class="partners__name">{{ p.name }}</span>
            <span class="partners__type">{{ p.type }}</span>
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>

<style scoped>
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  margin-top: 56px;
}

.card {
  padding: 32px;
  border: 1px solid transparent;
  border-radius: var(--radius);
  background: #fff;
}

.card__label {
  color: var(--accent);
  font-size: 13px;
  font-weight: 500;
  letter-spacing: 0.06em;
}

.card__title {
  margin-top: 12px;
  color: var(--ink);
  font-size: 19px;
  font-weight: 600;
}

.card__text {
  margin-top: 10px;
  color: var(--muted);
  font-size: 15px;
}

.partners {
  display: grid;
  grid-template-columns: 1fr 1.6fr;
  gap: 48px;
  margin-top: 80px;
  padding-top: 48px;
  border-top: 1px solid #dbe2ec;
}

.partners__intro h3 {
  color: var(--ink);
  font-size: 22px;
  font-weight: 600;
}

.partners__intro p {
  margin-top: 10px;
  color: var(--muted);
  font-size: 15px;
}

.partners__list {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}

.partners__list li {
  display: flex;
  flex-direction: column;
  justify-content: center;
  min-height: 92px;
  padding: 20px 24px;
  border-radius: var(--radius);
  background: #fff;
}

.partners__name {
  color: var(--ink);
  font-weight: 500;
  line-height: 1.5;
}

.partners__type {
  margin-top: 4px;
  color: var(--muted);
  font-size: 13px;
}

@media (max-width: 900px) {
  .cards {
    grid-template-columns: 1fr;
    gap: 16px;
  }

  .partners {
    grid-template-columns: 1fr;
    gap: 24px;
    margin-top: 56px;
  }
}

@media (max-width: 560px) {
  .partners__list {
    grid-template-columns: 1fr;
  }
}
</style>
