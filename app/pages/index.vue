<script setup>
import SiteHeader from '~/components/Header/SiteHeader.vue'
import HeroSection from '~/components/Home/HeroSection.vue'
import FeaturesSection from '~/components/Home/FeaturesSection.vue'
import FeaturedProperties from '~/components/Home/FeaturedProperties.vue'
import TestimonialsSection from '~/components/Home/TestimonialsSection.vue'
import FAQSection from '~/components/Home/FAQSection.vue'
import JourneyCTA from '~/components/Home/JourneyCTA.vue'
import SiteFooter from '~/components/Footer/SiteFooter.vue'
</script>

<template>
  <main>
    <SiteHeader />
    <HeroSection />
    <FeaturesSection />
    <FeaturedProperties />
    <TestimonialsSection />
    <FAQSection />
    <JourneyCTA />
  </main>

  <SiteFooter />
</template>