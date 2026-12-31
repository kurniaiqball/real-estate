<script setup>
import SiteHeader from '~/components/Header/SiteHeader.vue'
import ContactHeroSection from '~/components/Contact/ContactHeroSection.vue'
import ContactInfoSection from '~/components/Contact/ContactInfoSection.vue'
import ContactFormSection from '~/components/Contact/ContactFormSection.vue'
import OfficeLocationsSection from '~/components/Contact/OfficeLocationsSection.vue'
import ContactGallerySection from '~/components/Contact/ContactGallerySection.vue'
import JourneyCTA from '~/components/Home/JourneyCTA.vue'
import SiteFooter from '~/components/Footer/SiteFooter.vue'
</script>

<template>
  <main class="min-h-screen bg-[#141414]">
    <SiteHeader />
    <ContactHeroSection />
    <ContactInfoSection />
    <ContactFormSection />
    <OfficeLocationsSection />
    <ContactGallerySection />
    <JourneyCTA />
    <SiteFooter />
  </main>
</template>