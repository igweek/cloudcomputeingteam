<script setup lang="ts">
import { careers, keywords, modules, partners, school } from '../data/site'

const stats = [
  { value: modules.length, unit: '大', label: '核心课程模块' },
  { value: partners.length, unit: '家', label: '行业合作单位' },
  { value: careers.length, unit: '个', label: '主要就业方向' },
]

// 课程结构图自上而下展示：最上面是运维层，最下面是虚拟化
const stack = modules.map((m, i) => ({ ...m, no: i + 1 })).reverse()
</script>

<template>
  <section id="top" class="hero">
    <div class="container hero__grid">
      <div class="hero__main">
        <p class="hero__school">{{ school.name }}</p>
        <h1 class="hero__title">云计算<br />技术应用专业</h1>
        <p class="hero__slogan">智能时代的云端底座</p>
        <p class="hero__lead">
          聚焦虚拟化、容器与云原生技术，培养能够搭建、部署和运维企业级云平台的技术技能人才。
        </p>
        <div class="hero__actions">
          <a href="#about" class="btn btn--primary">了解专业</a>
          <a href="#contact" class="btn btn--outline">报考咨询</a>
        </div>
      </div>

      <a href="#curriculum" class="stack" aria-label="查看课程体系">
        <p class="stack__title">
          课程结构
          <span>自下而上 · 逐层递进</span>
        </p>
        <ol class="stack__list">
          <li v-for="item in stack" :key="item.name" class="stack__item">
            <span class="stack__no">{{ String(item.no).padStart(2, '0') }}</span>
            <span class="stack__name">{{ item.name }}</span>
            <span class="stack__layer">{{ item.layer }}</span>
          </li>
        </ol>
      </a>
    </div>

    <div class="container">
      <div class="hero__foot">
        <dl class="stats">
          <div v-for="s in stats" :key="s.label" class="stats__item">
            <dt>
              {{ s.value }}<small>{{ s.unit }}</small>
            </dt>
            <dd>{{ s.label }}</dd>
          </div>
        </dl>
        <ul class="keywords" aria-label="核心技术">
          <li v-for="k in keywords" :key="k">{{ k }}</li>
        </ul>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  overflow: hidden;
  padding: calc(var(--header-h) + 96px) 0 0;
  background: var(--bg-tint);
}

/* 右上角一块柔和的光晕，增加层次 */
.hero::before {
  content: '';
  position: absolute;
  top: -240px;
  right: -160px;
  width: 720px;
  height: 720px;
  border-radius: 50%;
  background: radial-gradient(closest-side, rgba(59, 110, 246, 0.16), transparent);
  pointer-events: none;
}

.hero > .container {
  position: relative;
}

.hero__grid {
  display: grid;
  grid-template-columns: 1.15fr 1fr;
  gap: 64px;
  align-items: center;
}

.hero__school {
  margin-bottom: 24px;
  color: var(--accent);
  font-size: 15px;
  font-weight: 500;
  letter-spacing: 0.1em;
}

.hero__title {
  color: var(--ink);
  font-size: clamp(40px, 6vw, 64px);
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: 0.02em;
}

.hero__slogan {
  margin-top: 20px;
  color: var(--ink);
  font-size: clamp(18px, 2vw, 22px);
  font-weight: 500;
}

.hero__lead {
  max-width: 480px;
  margin-top: 16px;
  color: var(--muted);
  font-size: 17px;
}

.hero__actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 40px;
}

/* 课程结构图 */
.stack {
  display: block;
  padding: 28px;
  border: 1px solid var(--line);
  border-radius: 14px;
  background: #fff;
  box-shadow: 0 24px 48px -32px rgba(15, 23, 42, 0.25);
  transition: border-color 0.2s;
}

.stack:hover {
  border-color: #c7d2fe;
}

.stack__title {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 16px;
  color: var(--ink);
  font-weight: 600;
}

.stack__title span {
  color: var(--muted);
  font-size: 13px;
  font-weight: 400;
}

.stack__list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.stack__item {
  display: grid;
  grid-template-columns: 36px 1fr auto;
  align-items: center;
  padding: 12px 16px;
  border-radius: 8px;
  background: var(--bg-soft);
  font-size: 15px;
}

.stack__item:last-child {
  background: var(--accent);
  color: #fff;
}

.stack__no {
  color: var(--accent);
  font-size: 13px;
  font-variant-numeric: tabular-nums;
}

.stack__item:last-child .stack__no,
.stack__item:last-child .stack__layer {
  color: rgba(255, 255, 255, 0.75);
}

.stack__name {
  color: inherit;
  font-weight: 500;
}

.stack__item:not(:last-child) .stack__name {
  color: var(--ink);
}

.stack__layer {
  color: var(--muted);
  font-size: 13px;
}

/* 底部数据 */
.hero__foot {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 24px 48px;
  margin-top: 88px;
  padding: 32px 0 40px;
  border-top: 1px solid #d3ddef;
}

.stats {
  display: flex;
  gap: 56px;
}

.stats dt {
  color: var(--ink);
  font-size: 32px;
  font-weight: 600;
  line-height: 1.2;
  font-variant-numeric: tabular-nums;
}

.stats dt small {
  margin-left: 4px;
  color: var(--muted);
  font-size: 14px;
  font-weight: 400;
}

.stats dd {
  margin-top: 4px;
  color: var(--muted);
  font-size: 14px;
}

.keywords {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.keywords li {
  padding: 4px 12px;
  border: 1px solid #d3ddef;
  background: rgba(255, 255, 255, 0.6);
  border-radius: 999px;
  color: var(--text);
  font-size: 13px;
}

@media (max-width: 900px) {
  .hero {
    padding-top: calc(var(--header-h) + 56px);
  }

  .hero__grid {
    grid-template-columns: 1fr;
    gap: 48px;
  }

  .hero__foot {
    margin-top: 56px;
  }

  .stats {
    gap: 32px;
  }
}
</style>
