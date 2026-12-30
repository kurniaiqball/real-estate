
<script setup>
import SiteHeader from '~/components/Header/SiteHeader.vue'
import PropertyGallerySection from '~/components/Properties/PropertiesDetails/PropertyGallerySection.vue'
import PropertyOverviewSection from '~/components/Properties/PropertiesDetails/PropertyOverviewSection.vue'
import PropertyInquirySection from '~/components/Properties/PropertiesDetails/PropertyInquirySection.vue'
import PropertyPricingSection from '~/components/Properties/PropertiesDetails/PropertyPricingSection.vue'
import FAQSection from '~/components/Home/FAQSection.vue'
import JourneyCTA from '~/components/Home/JourneyCTA.vue'
import SiteFooter from '~/components/Footer/SiteFooter.vue'

const route = useRoute()
</script>

<template>
  <main class="min-h-screen bg-[#141414]">
    <SiteHeader />

    <PropertyGallerySection />

    <PropertyOverviewSection />

    <PropertyInquirySection />

    <PropertyPricingSection />

    <FAQSection />

    <JourneyCTA />

    <SiteFooter />
  </main>
</template>
