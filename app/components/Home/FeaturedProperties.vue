
<script setup>
import { ref } from 'vue'

const currentIndex = ref(0)

const properties = [
  {
    name: 'Seaside Serenity Villa',
    image: '/images/properties/seaside-villa.webp',
    description: 'A stunning 4-bedroom, 3-bathroom villa in a peaceful suburban neighborhood.',
    bedrooms: '4-Bedroom',
    bathrooms: '3-Bathroom',
    type: 'Villa',
    price: '$550,000'
  },
  {
    name: 'Metropolitan Haven',
    image: '/images/properties/metropolitan-haven.webp',
    description: 'A chic and fully-furnished 2-bedroom apartment with panoramic city views.',
    bedrooms: '2-Bedroom',
    bathrooms: '2-Bathroom',
    type: 'Villa',
    price: '$550,000'
  },
  {
    name: 'Rustic Retreat Cottage',
    image: '/images/properties/rustic-cottage.webp',
    description: 'An elegant 3-bedroom, 2.5-bathroom townhouse in a gated community.',
    bedrooms: '3-Bedroom',
    bathrooms: '3-Bathroom',
    type: 'Villa',
    price: '$550,000'
  }
]

const nextPage = () => {
  currentIndex.value = (currentIndex.value + 1) % properties.length
}

const prevPage = () => {
  currentIndex.value = (currentIndex.value - 1 + properties.length) % properties.length
}
</script>

<template>
  <section class="w-full border-b border-[#262626] bg-[#141414] px-5 py-16 text-white sm:px-8 lg:px-[5.5%] lg:py-[90px]">
    <div class="mx-auto w-full max-w-[1440px]">
      <div class="flex flex-col justify-between gap-5 sm:flex-row sm:items-end">
        <div class="max-w-[780px]">
          <img
            src="/assets/icon/sparkle.svg"
            alt=""
            class="mb-3 h-6 w-6 object-contain"
          />

          <h2 class="text-[26px] font-semibold tracking-[-0.8px] sm:text-[30px]">
            Featured Properties
          </h2>

          <p class="mt-3 max-w-[750px] text-[12px] leading-[1.7] text-[#999999]">
            Explore our handpicked selection of featured properties. Each listing offers a glimpse into exceptional homes and investments available through Estatein. Click "View Details" for more information.
          </p>
        </div>

        <NuxtLink
          to="/properties"
          class="flex w-fit shrink-0 items-center justify-center rounded-lg border border-[#262626] bg-[#1A1A1A] px-5 py-3 text-[12px] text-white transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
        >
          View All Properties
        </NuxtLink>
      </div>

      <div class="mt-10 grid grid-cols-1 gap-5 lg:grid-cols-3">
        <article
          v-for="(property, index) in properties"
          :key="property.name"
          :class="[
            'min-w-0 flex-col rounded-xl border border-[#262626] bg-[#141414] p-4 transition-colors duration-300 hover:border-[#444444]',
            index === currentIndex ? 'flex' : 'hidden lg:flex'
          ]"
        >
          <div class="overflow-hidden rounded-lg">
            <img
              :src="property.image"
              :alt="property.name"
              class="aspect-[1.5/1] w-full object-cover transition-transform duration-500 hover:scale-105"
            />
          </div>

          <div class="mt-4">
            <h3 class="text-[14px] font-semibold text-white">
              {{ property.name }}
            </h3>

            <p class="mt-2 text-[11px] leading-[1.7] text-[#999999]">
              {{ property.description }}

              <NuxtLink
                to="/properties"
                class="ml-1 text-white underline underline-offset-2 transition-colors hover:text-[#9B6BFF]"
              >
                Read More
              </NuxtLink>
            </p>
          </div>

          <div class="mt-4 flex flex-wrap items-center gap-2">
            <span class="flex items-center gap-1.5 rounded-full border border-[#262626] bg-[#1A1A1A] px-2.5 py-1.5 text-[10px] text-white">
              <img
                src="/assets/icon/bedroom.svg"
                alt=""
                class="h-3.5 w-3.5 object-contain"
              />
              {{ property.bedrooms }}
            </span>

            <span class="flex items-center gap-1.5 rounded-full border border-[#262626] bg-[#1A1A1A] px-2.5 py-1.5 text-[10px] text-white">
              <img
                src="/assets/icon/bathroom.svg"
                alt=""
                class="h-3.5 w-3.5 object-contain"
              />
              {{ property.bathrooms }}
            </span>

            <span class="flex items-center gap-1.5 rounded-full border border-[#262626] bg-[#1A1A1A] px-2.5 py-1.5 text-[10px] text-white">
              <img
                src="/assets/icon/property-type.svg"
                alt=""
                class="h-3.5 w-3.5 object-contain"
              />
              {{ property.type }}
            </span>
          </div>

          <div class="mt-auto flex flex-wrap items-end justify-between gap-3 pt-5">
            <div>
              <p class="text-[10px] text-[#999999]">
                Price
              </p>

              <p class="mt-1 text-[16px] font-semibold text-white">
                {{ property.price }}
              </p>
            </div>

            <NuxtLink
              to="/properties"
              class="flex-1 rounded-lg bg-[#703BFF] px-3 py-3 text-center text-[11px] font-medium text-white transition-colors hover:bg-[#5E2BE0] sm:min-w-[145px] sm:flex-none"
            >
              View Property Details
            </NuxtLink>
          </div>
        </article>
      </div>

      <div class="mt-7 flex items-center justify-between border-t border-[#262626] pt-5">
        <p class="text-[11px] text-[#999999]">
          {{ String(currentIndex + 1).padStart(2, '0') }} of {{ String(properties.length).padStart(2, '0') }}
        </p>

        <div class="flex items-center gap-2">
          <button
            type="button"
            aria-label="Previous properties"
            class="flex h-9 w-9 items-center justify-center rounded-full border border-[#262626] text-white transition-all duration-200 hover:border-[#703BFF] hover:bg-[#703BFF]"
            @click="prevPage"
          >
            <i class="fa-solid fa-arrow-left text-sm"></i>
          </button>

          <button
            type="button"
            aria-label="Next properties"
            class="flex h-9 w-9 items-center justify-center rounded-full border border-[#262626] text-white transition-all duration-200 hover:border-[#703BFF] hover:bg-[#703BFF]"
            @click="nextPage"
          >
            <i class="fa-solid fa-arrow-right text-sm"></i>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>
