<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'
import { navItems, school } from '../data/site'

const scrolled = ref(false)
const menuOpen = ref(false)
const active = ref('')

let observer: IntersectionObserver | null = null

function onScroll() {
  scrolled.value = window.scrollY > 8
}

function closeMenu() {
  menuOpen.value = false
}

onMounted(() => {
  onScroll()
  window.addEventListener('scroll', onScroll, { passive: true })

  // 高亮当前所在的栏目
  observer = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        if (entry.isIntersecting) active.value = entry.target.id
      }
    },
    { rootMargin: '-45% 0px -50% 0px' },
  )
  for (const item of [{ id: 'top' }, ...navItems, { id: 'contact' }]) {
    const el = document.getElementById(item.id)
    if (el) observer.observe(el)
  }
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
  observer?.disconnect()
})
</script>

<template>
  <header class="header" :class="{ 'is-solid': scrolled || menuOpen }">
    <div class="container header__row">
      <a href="#top" class="brand" @click="closeMenu">
        <img src="/favicon.svg" alt="" width="30" height="30" />
        <span class="brand__text">
          <strong>云计算技术应用</strong>
          <small>{{ school.name }}</small>
        </span>
      </a>

      <nav class="nav" aria-label="主导航">
        <a
          v-for="item in navItems"
          :key="item.id"
          :href="`#${item.id}`"
          class="nav__link"
          :class="{ 'is-active': active === item.id }"
        >
          {{ item.label }}
        </a>
      </nav>

      <a href="#contact" class="btn btn--primary btn--sm header__cta">报考咨询</a>

      <button
        class="toggle"
        type="button"
        :aria-expanded="menuOpen"
        :aria-label="menuOpen ? '关闭菜单' : '打开菜单'"
        @click="menuOpen = !menuOpen"
      >
        <span class="toggle__bar" :class="{ 'is-open': menuOpen }" />
      </button>
    </div>

    <Transition name="drop">
      <nav v-if="menuOpen" class="mobile-nav" aria-label="移动端导航">
        <div class="container">
          <a
            v-for="item in [...navItems, { id: 'contact', label: '报考咨询' }]"
            :key="item.id"
            :href="`#${item.id}`"
            class="mobile-nav__link"
            @click="closeMenu"
          >
            {{ item.label }}
          </a>
        </div>
      </nav>
    </Transition>
  </header>
</template>

<style scoped>
.header {
  position: fixed;
  inset: 0 0 auto;
  z-index: 50;
  background: rgba(255, 255, 255, 0);
  border-bottom: 1px solid transparent;
  transition: background-color 0.25s, border-color 0.25s;
}

.header.is-solid {
  background: rgba(255, 255, 255, 0.92);
  border-bottom-color: var(--line);
  backdrop-filter: saturate(180%) blur(12px);
  -webkit-backdrop-filter: saturate(180%) blur(12px);
}

.header__row {
  display: flex;
  align-items: center;
  gap: 32px;
  height: var(--header-h);
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-shrink: 0;
}

.brand__text {
  display: flex;
  flex-direction: column;
  line-height: 1.25;
}

.brand__text strong {
  color: var(--ink);
  font-size: 15px;
  font-weight: 600;
}

.brand__text small {
  color: var(--muted);
  font-size: 12px;
}

.nav {
  display: flex;
  gap: 4px;
  margin-left: auto;
}

.nav__link {
  padding: 6px 12px;
  border-radius: 6px;
  color: var(--text);
  font-size: 15px;
  transition: color 0.2s;
}

.nav__link:hover,
.nav__link.is-active {
  color: var(--accent);
}

.toggle {
  display: none;
  position: relative;
  width: 40px;
  height: 40px;
  margin-left: auto;
  border: 0;
  background: none;
  cursor: pointer;
}

.toggle__bar,
.toggle__bar::before,
.toggle__bar::after {
  position: absolute;
  left: 10px;
  width: 20px;
  height: 1.5px;
  background: var(--ink);
  transition: transform 0.25s, background-color 0.25s;
}

.toggle__bar {
  top: 50%;
}

.toggle__bar::before,
.toggle__bar::after {
  content: '';
  left: 0;
}

.toggle__bar::before {
  transform: translateY(-6px);
}

.toggle__bar::after {
  transform: translateY(6px);
}

.toggle__bar.is-open {
  background: transparent;
}

.toggle__bar.is-open::before {
  transform: rotate(45deg);
}

.toggle__bar.is-open::after {
  transform: rotate(-45deg);
}

.mobile-nav {
  border-top: 1px solid var(--line);
  background: #fff;
}

.mobile-nav .container {
  display: flex;
  flex-direction: column;
  padding-top: 8px;
  padding-bottom: 16px;
}

.mobile-nav__link {
  padding: 14px 0;
  border-bottom: 1px solid var(--line);
  color: var(--ink);
  font-size: 16px;
}

.mobile-nav__link:last-child {
  border-bottom: 0;
  color: var(--accent);
}

.drop-enter-active,
.drop-leave-active {
  transition: opacity 0.2s, transform 0.2s;
}

.drop-enter-from,
.drop-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}

@media (max-width: 900px) {
  .nav,
  .header__cta {
    display: none;
  }

  .toggle {
    display: block;
  }
}
</style>
