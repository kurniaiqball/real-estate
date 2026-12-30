
<script setup>
import SiteHeader from '~/components/Header/SiteHeader.vue'
import OurJourneySection from '~/components/About/OurJourneySection.vue'
import AboutValuesSection from '~/components/About/AboutValuesSection.vue'
import OurAchievementsSection from '~/components/About/OurAchievementsSection.vue'
import NavigatingExperienceSection from '~/components/About/NavigatingExperienceSection.vue'
import MeetTeamSection from '~/components/About/MeetTeamSection.vue'
import ValuedClientsSection from '~/components/About/ValuedClientsSection.vue'

import JourneyCTA from '~/components/Home/JourneyCTA.vue'
import SiteFooter from '~/components/Footer/SiteFooter.vue'
</script>

<template>
  <main>
    <SiteHeader />
    <OurJourneySection />
    <AboutValuesSection/>
     <OurAchievementsSection />
     <NavigatingExperienceSection/>
     <MeetTeamSection/>
     <ValuedClientsSection/>
    
    <JourneyCTA />
    <SiteFooter />
  </main>
</template>
