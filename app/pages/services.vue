<script setup>
import SiteHeader from '~/components/Header/SiteHeader.vue'
import ServicesHeroSection from '~/components/Services/ServicesHeroSection.vue'
import FeaturesSection from '~/components/Home/FeaturesSection.vue'
import PropertySellingSection from '~/components/Services/PropertySellingSection.vue'
import PropertyManagementSection from '~/components/Services/PropertyManagementSection.vue'
import InvestmentAdvisorySection from '~/components/Services/InvestmentAdvisorySection.vue'
import JourneyCTA from '~/components/Home/JourneyCTA.vue'
import SiteFooter from '~/components/Footer/SiteFooter.vue'
</script>

<template>
  <main class="min-h-screen bg-[#141414]">
    <SiteHeader />
    <ServicesHeroSection />
    <FeaturesSection />
    <PropertySellingSection />
    <PropertyManagementSection />
    <InvestmentAdvisorySection/>
    <JourneyCTA />
    <SiteFooter />
  </main>
</template>