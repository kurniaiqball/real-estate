<script setup>
import SiteHeader from '~/components/Header/SiteHeader.vue'
import PropertySearchSection from '~/components/Properties/PropertySearchSection.vue'
import PropertyCategoriesSection from '~/components/Properties/PropertyCategoriesSection.vue'
import PropertyInquirySection from '~/components/Properties/PropertyInquirySection.vue'
import JourneyCTA from '~/components/Home/JourneyCTA.vue'
import SiteFooter from '~/components/Footer/SiteFooter.vue'
</script>

<template>
  <main>
    <SiteHeader />
    <PropertySearchSection />
    <PropertyCategoriesSection/>
    <PropertyInquirySection />
    <JourneyCTA />
    <SiteFooter />
  </main>
</template>