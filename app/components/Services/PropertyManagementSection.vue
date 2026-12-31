
<script setup>
const features = [
  {
    icon: '/assets/icon/services/tenant.svg',
    title: 'Tenant Harmony',
    description: 'Our Tenant Management services ensure that your tenants have a smooth and reducing vacancies.'
  },
  {
    icon: '/assets/icon/services/maintenance.svg',
    title: 'Maintenance Ease',
    description: 'Say goodbye to property maintenance headaches. We handle all aspects of property upkeep.'
  },
  {
    icon: '/assets/icon/services/financial.svg',
    title: 'Financial Peace of Mind',
    description: 'Managing property finances can be complex. Our financial experts take care of rent collection.'
  },
  {
    icon: '/assets/icon/services/guardian.svg',
    title: 'Legal Guardian',
    description: 'Stay compliant with property laws and regulations effortlessly.'
  }
]
</script>

<template>
  <section
    id="property-management"
    class="w-full border-b border-[#252525] bg-[#141414] text-white"
  >
    <div class="mx-auto w-full max-w-[1440px] px-5 py-14 sm:px-8 sm:py-16 lg:px-[5.5%] lg:py-[75px]">

      <div class="max-w-[850px]">
        <div class="mb-2 flex items-center gap-1">
          <span class="text-[17px] text-[#777777]">✦</span>
          <span class="text-[11px] text-[#555555]">✦</span>
        </div>

        <h2 class="text-[25px] font-semibold leading-tight tracking-[-0.7px] sm:text-[30px] lg:text-[36px]">
          Effortless Property Management
        </h2>

        <p class="mt-3 text-[12px] leading-[1.7] text-[#999999] sm:text-[13px]">
          Owning a property should be a pleasure, not a hassle. Estatein's Property Management Service takes the stress out of property ownership, offering comprehensive solutions tailored to your needs. Explore the categories below to see how we can make property management effortless for you.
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
                Experience Effortless Property Management
              </h3>

              <p class="mt-3 text-[11px] leading-[1.7] text-[#999999] sm:text-[12px]">
                Ready to experience hassle-free property management? Explore our Property Management Service categories and let us handle the complexities while you enjoy the benefits of property ownership.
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
