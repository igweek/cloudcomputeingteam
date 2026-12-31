<script setup lang="ts">
import { keywords } from '../data/site'
</script>

<template>
  <section class="band" aria-label="专业价值">
    <div class="container band__inner">
      <p v-reveal class="band__quote">
        云计算，是人工智能时代的<br />
        <strong>数字基础设施</strong>
      </p>
      <p v-reveal class="band__text">
        大模型训练、在线支付、视频直播、政务服务……几乎所有互联网应用都运行在云平台之上。学会搭建和运维云平台，就是掌握了数字世界的“底座”。
      </p>
    </div>
    <div class="band__marquee" aria-hidden="true">
      <span v-for="n in 2" :key="n">
        <template v-for="(k, i) in [...keywords, ...keywords, ...keywords]" :key="i">{{ k }}<i>·</i></template>
      </span>
    </div>
  </section>
</template>

<style scoped>
.band {
  overflow: hidden;
  padding: 104px 0 0;
  background: var(--accent);
  color: #fff;
}

.band__inner {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 64px;
  align-items: end;
}

.band__quote {
  font-size: clamp(28px, 4vw, 44px);
  font-weight: 300;
  line-height: 1.35;
}

.band__quote strong {
  font-weight: 700;
}

.band__text {
  color: rgba(255, 255, 255, 0.78);
  font-size: 16px;
}

/* 底部缓慢滚动的技术关键词，作为装饰 */
.band__marquee {
  display: flex;
  width: max-content;
  margin-top: 88px;
  padding: 22px 0;
  border-top: 1px solid rgba(255, 255, 255, 0.18);
  color: rgba(255, 255, 255, 0.32);
  font-size: 15px;
  letter-spacing: 0.12em;
  white-space: nowrap;
  animation: marquee 40s linear infinite;
}

.band__marquee span {
  padding-right: 0;
}

.band__marquee i {
  margin: 0 28px;
  font-style: normal;
}

@keyframes marquee {
  to {
    transform: translateX(-50%);
  }
}

@media (prefers-reduced-motion: reduce) {
  .band__marquee {
    animation: none;
  }
}

@media (max-width: 900px) {
  .band {
    padding-top: 72px;
  }

  .band__inner {
    grid-template-columns: 1fr;
    gap: 24px;
  }

  .band__marquee {
    margin-top: 56px;
  }
}
</style>
