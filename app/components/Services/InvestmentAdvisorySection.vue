
<script setup>
const features = [
  {
    icon: '/assets/icon/services/market.svg',
    title: 'Market Insight',
    description: 'Stay ahead of market trends with our expert Market Analysis. We provide in-depth insights into real estate market conditions.'
  },
  {
    icon: '/assets/icon/services/roi.svg',
    title: 'ROI Assessment',
    description: 'Make investment decisions with confidence. Our ROI Assessment services evaluate the potential returns of your investments.'
  },
  {
    icon: '/assets/icon/services/customized.svg',
    title: 'Customized Strategies',
    description: 'Every investor is unique, and so are their goals. We develop customized strategies tailored to your specific investment objectives.'
  },
  {
    icon: '/assets/icon/services/mastery.svg',
    title: 'Diversification Mastery',
    description: 'Diversify your real estate portfolio effectively. Our experts guide you in spreading your investments across various property types and locations.'
  }
]
</script>

<template>
  <section
    id="investment-advisory"
    class="w-full border-b border-[#252525] bg-[#141414] text-white"
  >
    <div class="mx-auto w-full max-w-[1440px] px-5 py-14 sm:px-8 sm:py-16 lg:px-[5.5%] lg:py-[75px]">

      <div class="grid grid-cols-1 gap-5 lg:grid-cols-2 lg:gap-4">

        <div class="flex flex-col justify-between gap-5">

          <div>
            <div class="mb-2 flex items-center gap-1">
              <span class="text-[17px] text-[#777777]">✦</span>
              <span class="text-[11px] text-[#555555]">✦</span>
            </div>

            <h2 class="text-[25px] font-semibold leading-tight tracking-[-0.7px] sm:text-[30px] lg:text-[36px]">
              Smart Investments, Informed Decisions
            </h2>

            <p class="mt-3 text-[12px] leading-[1.7] text-[#999999] sm:text-[13px]">
              Building a real estate portfolio requires a strategic approach. Estatein's Investment Advisory Service empowers you to make sound investment decisions with confidence. Explore our categories and let us guide you toward success.
            </p>
          </div>

          <div class="relative flex min-h-[165px] flex-col justify-center overflow-hidden rounded-lg border border-[#252525] bg-[#171717] p-5 sm:p-6">

            <div class="pointer-events-none absolute inset-0 opacity-30">
              <div class="absolute -right-10 -top-24 h-[250px] w-[250px] rounded-full border border-[#343039]"></div>
              <div class="absolute -right-5 -top-20 h-[220px] w-[220px] rounded-full border border-[#343039]"></div>
              <div class="absolute -right-0 -top-16 h-[190px] w-[190px] rounded-full border border-[#343039]"></div>
            </div>

            <div class="relative z-10">
              <h3 class="text-[15px] font-semibold sm:text-[17px]">
                Unlock Your Investment Potential
              </h3>

              <p class="mt-3 text-[11px] leading-[1.7] text-[#999999] sm:text-[12px]">
                Explore our Investment Advisory Service categories and let us help you make informed decisions for a successful real estate portfolio.
              </p>

              <NuxtLink
                to="/contact"
                class="mt-4 flex w-fit items-center justify-center rounded-md border border-[#252525] bg-[#1A1A1A] px-5 py-2.5 text-[11px] transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
              >
                Learn More
              </NuxtLink>
            </div>

          </div>
        </div>

        <div class="grid grid-cols-1 gap-3 sm:grid-cols-2 lg:gap-4">

          <div
            v-for="feature in features"
            :key="feature.title"
            class="min-h-[155px] rounded-lg border border-[#252525] bg-[#141414] p-5 transition-colors hover:border-[#703BFF] sm:p-6 lg:min-h-[190px]"
          >
            <div class="flex items-center gap-3">
              <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full border border-[#37304C] bg-[#1A1722]">
                <img
                  :src="feature.icon"
                  :alt="feature.title"
                  class="h-5 w-5 object-contain"
                />
              </div>

              <h3 class="text-[13px] font-medium sm:text-[14px]">
                {{ feature.title }}
              </h3>
            </div>

            <p class="mt-4 text-[11px] leading-[1.7] text-[#999999] sm:text-[12px]">
              {{ feature.description }}
            </p>
          </div>

        </div>

      </div>
    </div>
  </section>
</template>
