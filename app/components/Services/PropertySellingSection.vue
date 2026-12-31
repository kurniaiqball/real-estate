
<script setup>
const features = [
  {
    icon: '/assets/icon/services/valuation.svg',
    title: 'Valuation Mastery',
    description: 'Discover the true worth of your property with our expert valuation services.'
  },
  {
    icon: '/assets/icon/services/strategic.svg',
    title: 'Strategic Marketing',
    description: 'Selling a property requires more than just a listing; it demands a strategic marketing.'
  },
  {
    icon: '/assets/icon/services/negotiation.svg',
    title: 'Negotiation Wizardry',
    description: 'Negotiating the best deal is an art, and our negotiation experts are masters of it.'
  },
  {
    icon: '/assets/icon/services/closing.svg',
    title: 'Closing Success',
    description: 'A successful sale is not complete until the closing. We guide you through the intricate closing process.'
  }
]
</script>

<template>
  <section
    id="property-selling"
    class="w-full border-b border-[#252525] bg-[#141414] text-white"
  >
    <div class="mx-auto w-full max-w-[1440px] px-5 py-14 sm:px-8 sm:py-16 lg:px-[5.5%] lg:py-[75px]">

      <div class="max-w-[850px]">
        <div class="mb-2 flex items-center gap-1">
          <span class="text-[17px] text-[#777777]">✦</span>
          <span class="text-[11px] text-[#555555]">✦</span>
        </div>

        <h2 class="text-[25px] font-semibold leading-tight tracking-[-0.7px] sm:text-[30px] lg:text-[36px]">
          Unlock Property Value
        </h2>

        <p class="mt-3 text-[12px] leading-[1.7] text-[#999999] sm:text-[13px]">
          Selling your property should be a rewarding experience, and at Estatein, we make sure it is. Our Property Selling Service is designed to maximize the value of your property, ensuring you get the best deal possible. Explore the categories below to see how we can help you at every step of your selling journey.
        </p>
      </div>

      <div class="mt-8 grid grid-cols-1 gap-3 sm:mt-10 sm:grid-cols-2 lg:grid-cols-3 lg:gap-4">
        <div
          v-for="feature in features.slice(0, 3)"
          :key="feature.title"
          class="min-h-[155px] rounded-lg border border-[#252525] bg-[#141414] p-5 transition-colors hover:border-[#703BFF] sm:p-6 lg:min-h-[165px]"
        >
          <div class="flex items-center gap-3">
            <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full border border-[#37304C] bg-[#1A1722]">
              <img
                :src="feature.icon"
                :alt="feature.title"
                class="h-5 w-5 object-contain"
              />
            </div>

            <h3 class="text-[14px] font-medium sm:text-[15px]">
              {{ feature.title }}
            </h3>
          </div>

          <p class="mt-4 text-[11px] leading-[1.7] text-[#999999] sm:text-[12px]">
            {{ feature.description }}
          </p>
        </div>
      </div>

      <div class="mt-3 grid grid-cols-1 gap-3 lg:grid-cols-3 lg:gap-4">
        <div class="min-h-[155px] rounded-lg border border-[#252525] bg-[#141414] p-5 sm:p-6 lg:min-h-[165px]">
          <div class="flex items-center gap-3">
            <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full border border-[#37304C] bg-[#1A1722]">
              <img
                :src="features[3].icon"
                :alt="features[3].title"
                class="h-5 w-5 object-contain"
              />
            </div>

            <h3 class="text-[14px] font-medium sm:text-[15px]">
              {{ features[3].title }}
            </h3>
          </div>

          <p class="mt-4 text-[11px] leading-[1.7] text-[#999999] sm:text-[12px]">
            {{ features[3].description }}
          </p>
        </div>

        <div class="relative flex min-h-[165px] flex-col justify-center overflow-hidden rounded-lg border border-[#252525] bg-[#171717] p-5 sm:p-6 lg:col-span-2">
          <div class="pointer-events-none absolute inset-0 opacity-30">
            <div class="absolute -right-10 -top-24 h-[250px] w-[250px] rounded-full border border-[#343039]"></div>
            <div class="absolute -right-5 -top-20 h-[220px] w-[220px] rounded-full border border-[#343039]"></div>
            <div class="absolute -right-0 -top-16 h-[190px] w-[190px] rounded-full border border-[#343039]"></div>
          </div>

          <div class="relative z-10 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
            <div class="max-w-[480px]">
              <h3 class="text-[15px] font-semibold sm:text-[17px]">
                Unlock the Value of Your Property Today
              </h3>

              <p class="mt-3 text-[11px] leading-[1.7] text-[#999999] sm:text-[12px]">
                Ready to unlock the true value of your property? Explore our Property Selling Service categories and let us help you achieve the best deal possible for your valuable asset.
              </p>
            </div>

            <NuxtLink
              to="/contact"
              class="flex w-fit shrink-0 items-center justify-center rounded-md border border-[#252525] bg-[#1A1A1A] px-5 py-2.5 text-[11px] transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
            >
              Learn More
            </NuxtLink>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>
