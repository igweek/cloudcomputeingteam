<script setup lang="ts">
import { ref } from 'vue'
import SectionHeading from './SectionHeading.vue'
import { faqs } from '../data/site'

const openIndex = ref<number | null>(0)

function toggle(i: number) {
  openIndex.value = openIndex.value === i ? null : i
}
</script>

<template>
  <section id="faq" class="section section--tint">
    <div class="container faq">
      <div class="faq__side">
        <SectionHeading
          v-reveal
          index="05"
          label="常见问题"
          title="答疑解惑"
          desc="关于专业学习、课程设置与就业方向，学生和家长最关心的问题。"
        />
        <p v-reveal class="faq__more">
          没有找到想问的？<a href="#contact">直接联系我们 →</a>
        </p>
      </div>

      <ul class="faq__list">
        <li v-for="(item, i) in faqs" :key="item.q" class="faq__item" :class="{ 'is-open': openIndex === i }">
          <button
            :id="`faq-q-${i}`"
            type="button"
            class="faq__q"
            :aria-expanded="openIndex === i"
            :aria-controls="`faq-a-${i}`"
            @click="toggle(i)"
          >
            <span>{{ item.q }}</span>
            <span class="faq__icon" aria-hidden="true" />
          </button>
          <div :id="`faq-a-${i}`" class="faq__a" role="region" :aria-labelledby="`faq-q-${i}`">
            <div class="faq__a-inner">
              <p>{{ item.a }}</p>
            </div>
          </div>
        </li>
      </ul>
    </div>
  </section>
</template>

<style scoped>
.faq {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 64px;
  align-items: start;
}

.faq__side {
  position: sticky;
  top: calc(var(--header-h) + 40px);
}

.faq__more {
  margin-top: 32px;
  color: var(--muted);
  font-size: 15px;
}

.faq__more a {
  color: var(--accent);
}

.faq__more a:hover {
  text-decoration: underline;
}

.faq__list {
  border-top: 1px solid #cfd9ea;
}

.faq__item {
  border-bottom: 1px solid #cfd9ea;
}

.faq__q {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 24px;
  width: 100%;
  padding: 24px 0;
  border: 0;
  background: none;
  color: var(--ink);
  font-size: 17px;
  font-weight: 500;
  text-align: left;
  cursor: pointer;
  transition: color 0.2s;
}

.faq__q:hover,
.is-open .faq__q {
  color: var(--accent);
}

.faq__icon {
  position: relative;
  flex-shrink: 0;
  width: 14px;
  height: 14px;
}

.faq__icon::before,
.faq__icon::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 0;
  width: 14px;
  height: 1.5px;
  background: currentColor;
  transition: transform 0.25s;
}

.faq__icon::after {
  transform: rotate(90deg);
}

.is-open .faq__icon::after {
  transform: rotate(0deg);
}

/* 用 grid-template-rows 做高度过渡 */
.faq__a {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 0.3s ease;
}

.is-open .faq__a {
  grid-template-rows: 1fr;
}

.faq__a-inner {
  overflow: hidden;
}

.faq__a p {
  padding: 0 40px 24px 0;
  color: var(--muted);
  font-size: 15px;
}

@media (max-width: 900px) {
  .faq {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .faq__side {
    position: static;
  }
}
</style>
