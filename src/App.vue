<script setup lang="ts">
import SiteHeader from './components/SiteHeader.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import CurriculumSection from './components/CurriculumSection.vue'
import PracticeSection from './components/PracticeSection.vue'
import StatementBand from './components/StatementBand.vue'
import CareerSection from './components/CareerSection.vue'
import FaqSection from './components/FaqSection.vue'
import ContactSection from './components/ContactSection.vue'
import SiteFooter from './components/SiteFooter.vue'
</script>

<template>
  <SiteHeader />
  <main>
    <HeroSection />
    <AboutSection />
    <CurriculumSection />
    <PracticeSection />
    <StatementBand />
    <CareerSection />
    <FaqSection />
    <ContactSection />
  </main>
  <SiteFooter />
</template>
