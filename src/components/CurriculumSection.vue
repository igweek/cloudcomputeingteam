<script setup lang="ts">
import SectionHeading from './SectionHeading.vue'
import { modules } from '../data/site'
</script>

<template>
  <section id="curriculum" class="section section--dark">
    <div class="container">
      <SectionHeading
        v-reveal
        index="02"
        label="课程体系"
        title="从基础设施到应用交付，六层递进"
        desc="课程覆盖虚拟化、私有云、云网络、容器编排、云安全、云运维与监控，帮助学生建立从底层基础设施到上层应用交付的完整技术视野。"
      />

      <ol class="modules">
        <li v-for="(m, i) in modules" :key="m.name" v-reveal class="module">
          <div class="module__head">
            <span class="module__no">{{ String(i + 1).padStart(2, '0') }}</span>
            <div>
              <h3 class="module__name">{{ m.name }}</h3>
              <p class="module__layer">{{ m.layer }}</p>
            </div>
          </div>
          <p class="module__desc">{{ m.desc }}</p>
          <ul class="module__tools">
            <li v-for="t in m.tools" :key="t">{{ t }}</li>
          </ul>
        </li>
      </ol>
    </div>
  </section>
</template>

<style scoped>
.modules {
  margin-top: 56px;
  border-top: 1px solid rgba(255, 255, 255, 0.12);
}

.module {
  display: grid;
  grid-template-columns: 280px 1fr 280px;
  gap: 32px;
  align-items: center;
  padding: 28px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.12);
  transition: background-color 0.2s;
}

.module:hover {
  background: rgba(255, 255, 255, 0.03);
}

.module__head {
  display: flex;
  align-items: baseline;
  gap: 20px;
}

.module__no {
  color: #8fb0ff;
  font-size: 14px;
  font-variant-numeric: tabular-nums;
}

.module__name {
  color: #fff;
  font-size: 20px;
  font-weight: 600;
}

.module__layer {
  color: #64748b;
  font-size: 13px;
}

.module__desc {
  color: #cbd5e1;
  font-size: 15px;
}

.module__tools {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 6px;
}

.module__tools li {
  padding: 2px 10px;
  border-radius: 4px;
  border: 1px solid rgba(255, 255, 255, 0.14);
  color: #94a3b8;
  font-size: 13px;
}

@media (max-width: 960px) {
  .module {
    grid-template-columns: 1fr;
    gap: 12px;
  }

  .module__desc,
  .module__tools {
    padding-left: 40px;
  }

  .module__tools {
    justify-content: flex-start;
  }
}
</style>
