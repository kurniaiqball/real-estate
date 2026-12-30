
<script setup>
import { ref } from 'vue'

const props = defineProps({
  property: {
    type: Object,
    default: () => ({
      name: 'Seaside Serenity Villa',
      location: 'Malibu, California',
      price: '$1,250,000'
    })
  }
})

const activeIndicator = ref(0)

const thumbnailImages = [
  '/images/properties/detail-properties/image-1.webp',
  '/images/properties/detail-properties/image-2.webp',
  '/images/properties/detail-properties/image-3.webp',
  '/images/properties/detail-properties/image-4.webp',
  '/images/properties/detail-properties/image-5.webp',
  '/images/properties/detail-properties/image-6.webp',
  '/images/properties/detail-properties/image-7.webp',
  '/images/properties/detail-properties/image-8.webp',
  '/images/properties/detail-properties/image-9.webp'
]

const mainImages = [
  '/images/properties/detail-properties/image-10.webp',
  '/images/properties/detail-properties/image-11.webp'
]

const nextIndicator = () => {
  activeIndicator.value = (activeIndicator.value + 1) % 9
}

const prevIndicator = () => {
  activeIndicator.value = (activeIndicator.value - 1 + 9) % 9
}
</script>

<template>
  <section class="w-full border-b border-[#252525] bg-[#141414] text-white">
    <div class="mx-auto w-full max-w-[1440px] px-3 pb-8 pt-8 sm:px-8 sm:pb-14 sm:pt-12 lg:px-[5.5%] lg:pb-[70px] lg:pt-[55px]">

      <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">

        <h1 class="text-[17px] font-semibold tracking-[-0.5px] sm:text-[25px] lg:text-[28px]">
          {{ property.name }}
        </h1>

        <div class="flex flex-wrap items-center gap-3 sm:gap-4">

          <span class="flex items-center gap-1.5 rounded-md border border-[#262626] bg-[#1A1A1A] px-2 py-1.5 text-[10px] text-[#CCCCCC] sm:px-2.5 sm:text-[11px]">
            <i class="fa-solid fa-location-dot text-[11px]"></i>
            {{ property.location }}
          </span>

          <div class="flex items-center gap-1.5 sm:gap-2">
            <span class="text-[10px] text-[#999999] sm:text-[11px]">
              Price
            </span>

            <p class="text-[13px] font-semibold sm:text-[23px]">
              {{ property.price }}
            </p>
          </div>

        </div>
      </div>

      <div class="mt-5 rounded-xl border border-[#252525] bg-[#121212] p-2.5 sm:mt-9 sm:p-4 lg:p-5">

        <div class="hidden grid-cols-3 gap-2 sm:grid sm:grid-cols-5 lg:grid lg:grid-cols-9 lg:gap-3">
          <div
            v-for="(image, index) in thumbnailImages"
            :key="image"
            class="h-[58px] overflow-hidden rounded-md lg:h-[68px]"
          >
            <img
              :src="image"
              :alt="`Property thumbnail ${index + 1}`"
              class="h-full w-full object-cover"
            />
          </div>
        </div>

        <div class="mt-0 grid grid-cols-1 gap-3 sm:mt-3 sm:grid-cols-2 sm:gap-4 lg:mt-4 lg:gap-5">

          <div class="h-[190px] overflow-hidden rounded-lg bg-[#1A1A1A] sm:h-[230px] lg:h-[350px]">
            <img
              :src="mainImages[0]"
              :alt="`${property.name} main image 1`"
              class="h-full w-full object-cover"
            />
          </div>

          <div class="hidden h-[230px] overflow-hidden rounded-lg bg-[#1A1A1A] sm:block lg:h-[350px]">
            <img
              :src="mainImages[1]"
              :alt="`${property.name} main image 2`"
              class="h-full w-full object-cover"
            />
          </div>

        </div>

        <div class="mt-3 flex gap-2 overflow-x-auto pb-1 sm:hidden [scrollbar-width:none] [&::-webkit-scrollbar]:hidden">
          <div
            v-for="(image, index) in thumbnailImages"
            :key="image"
            class="h-[38px] w-[48px] shrink-0 overflow-hidden rounded-md"
          >
            <img
              :src="image"
              :alt="`Property thumbnail ${index + 1}`"
              class="h-full w-full object-cover"
            />
          </div>
        </div>

        <div class="mt-5 flex items-center justify-center gap-3 sm:mt-5">

          <button
            type="button"
            aria-label="Previous gallery indicator"
            @click="prevIndicator"
            class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full border border-[#252525] bg-[#1A1A1A] text-white transition hover:border-[#703BFF] hover:bg-[#703BFF] sm:h-9 sm:w-9"
          >
            <i class="fa-solid fa-arrow-left text-[10px]"></i>
          </button>

          <div class="flex items-center gap-1">
            <button
              v-for="index in 9"
              :key="index"
              type="button"
              :aria-label="`Gallery indicator ${index}`"
              @click="activeIndicator = index - 1"
              :class="[
                'h-[4px] rounded-full transition-all duration-300',
                activeIndicator === index - 1
                  ? 'w-5 bg-[#703BFF]'
                  : 'w-[5px] bg-[#333333] hover:bg-[#777777]'
              ]"
            ></button>
          </div>

          <button
            type="button"
            aria-label="Next gallery indicator"
            @click="nextIndicator"
            class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full border border-[#252525] bg-[#1A1A1A] text-white transition hover:border-[#703BFF] hover:bg-[#703BFF] sm:h-9 sm:w-9"
          >
            <i class="fa-solid fa-arrow-right text-[10px]"></i>
          </button>

        </div>

      </div>
    </div>
  </section>
</template>
