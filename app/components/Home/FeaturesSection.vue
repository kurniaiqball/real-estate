
<script setup>
const features = [
  {
    title: 'Find Your Dream Home',
    icon: '/assets/icon/home.svg'
  },
  {
    title: 'Unlock Property Value',
    icon: '/assets/icon/unlock.svg'
  },
  {
    title: 'Effortless Property Management',
    icon: '/assets/icon/management.svg'
  },
  {
    title: 'Smart Investments, Informed Decisions',
    icon: '/assets/icon/investment.svg'
  }
]
</script>

<template>
  <section class="w-full border-b border-[#262626] bg-[#141414] px-3 py-3 text-white sm:px-5">
    <div class="mx-auto grid w-full max-w-[1440px] grid-cols-2 gap-2 lg:grid-cols-4 lg:gap-1">

      <NuxtLink
        v-for="(feature, index) in features"
        :key="index"
        to="/services"
        class="group relative flex min-h-[125px] flex-col items-center justify-center border border-[#262626] bg-[#191919] px-3 py-5 transition-colors duration-300 hover:border-[#703BFF] hover:bg-[#1C1C1C] lg:min-h-[110px]"
      >
        <span class="absolute right-3 top-3 text-[19px] font-light text-[#555555] transition-all duration-300 group-hover:-translate-y-1 group-hover:translate-x-1 group-hover:text-[#703BFF]">
          ↗
        </span>

        <div class="flex h-[48px] w-[48px] items-center justify-center rounded-full border border-[#383044] bg-[#17141D]">
          <img
            :src="feature.icon"
            :alt="feature.title"
            class="h-[38px] w-[38px] object-contain"
          />
        </div>

        <h3 class="mt-4 text-center text-[11px] font-medium leading-relaxed text-white sm:text-[12px]">
          {{ feature.title }}
        </h3>
      </NuxtLink>

    </div>
  </section>
</template>
