
<script setup>
const contactItems = [
  {
    icon: '/assets/logo/email.svg',
    type: 'email',
    items: ['info@estatein.com']
  },
  {
    icon: '/assets/logo/wa.svg',
    type: 'phone',
    items: ['+1 (123) 456-7890']
  },
  {
    icon: '/assets/logo/maps.svg',
    type: 'location',
    items: ['Main Headquarters']
  },
  {
    icon: '/assets/logo/sosmed.svg',
    type: 'social',
    items: ['Instagram', 'LinkedIn', 'Facebook']
  }
]
</script>

<template>
  <section class="w-full border-b border-[#252525] bg-[#141414] text-white">
    <div class="mx-auto grid w-full max-w-[1440px] grid-cols-2 gap-2 px-5 py-3 sm:gap-3 sm:px-8 lg:grid-cols-4 lg:gap-3 lg:px-[5.5%]">

      <div
        v-for="item in contactItems"
        :key="item.type"
        class="group relative flex min-h-[82px] flex-col items-center justify-center rounded-lg border border-[#252525] bg-[#171717] px-2 py-3 transition-colors hover:border-[#703BFF] sm:min-h-[110px] sm:px-4 sm:py-4 lg:min-h-[135px]"
      >
        <i class="fa-solid fa-arrow-up-right-from-square absolute right-3 top-3 text-[10px] text-[#555555] transition-colors group-hover:text-[#703BFF] sm:right-4 sm:top-4 sm:text-[12px]"></i>

        <div class="flex h-8 w-8 items-center justify-center rounded-full border border-[#37304C] bg-[#1A1722] sm:h-10 sm:w-10">
          <img
            :src="item.icon"
            alt=""
            class="h-[15px] w-[15px] object-contain sm:h-[18px] sm:w-[18px]"
          />
        </div>

        <div class="mt-2 flex flex-wrap items-center justify-center gap-x-2 gap-y-1 text-center sm:mt-3">
          <template v-for="value in item.items" :key="value">
            <a
              v-if="item.type === 'email'"
              href="mailto:info@estatein.com"
              class="text-[9px] font-medium hover:text-[#703BFF] sm:text-[11px] lg:text-[12px]"
            >
              {{ value }}
            </a>

            <a
              v-else-if="item.type === 'phone'"
              href="tel:+11234567890"
              class="text-[9px] font-medium hover:text-[#703BFF] sm:text-[11px] lg:text-[12px]"
            >
              {{ value }}
            </a>

            <span
              v-else
              class="text-[9px] font-medium sm:text-[11px] lg:text-[12px]"
            >
              {{ value }}
            </span>
          </template>
        </div>
      </div>

    </div>
  </section>
</template>
