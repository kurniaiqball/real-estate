
<script setup>
import { ref, computed } from 'vue'

const currentPage = ref(0)

const properties = [
  {
    name: 'Seaside Serenity Villa',
    image: '/images/properties/seaside-villa.webp',
    label: 'Coastal Escapes - Where Waves Beckon',
    description: 'Wake up to the soothing melody of waves. This beachfront villa offers...',
    price: '$1,250,000',
    link: '/properties/seaside-serenity-villa'
  },
  {
    name: 'Metropolitan Haven',
    image: '/images/properties/metropolitan-haven.webp',
    label: 'Urban Oasis - Life in the Heart of the City',
    description: 'Immerse yourself in the energy of the city. This modern apartment in the heart...',
    price: '$650,000',
    link: '/properties/metropolitan-haven'
  },
  {
    name: 'Rustic Retreat Cottage',
    image: '/images/properties/rustic-cottage.webp',
    label: "Countryside Charm - Escape to Nature's Embrace",
    description: 'Find tranquility in the countryside. This charming cottage is nestled amidst rolling hills...',
    price: '$350,000',
    link: '/properties/rustic-retreat-cottage'
  }
]

const visibleProperties = computed(() => {
  return [properties[currentPage.value]]
})

const nextPage = () => {
  currentPage.value = (currentPage.value + 1) % properties.length
}

const prevPage = () => {
  currentPage.value = (currentPage.value - 1 + properties.length) % properties.length
}
</script>

<template>
  <section class="w-full border-b border-[#262626] bg-[#141414] text-white">
    <div class="mx-auto w-full max-w-[1440px] px-5 py-12 sm:px-8 sm:py-14 lg:px-[5.5%] lg:py-[75px]">

      <div class="max-w-[850px]">
        <img
          src="/assets/icon/sparkle.svg"
          alt=""
          class="mb-3 h-5 w-5 object-contain"
        />

        <h2 class="text-[25px] font-semibold tracking-[-0.8px] sm:text-[32px] lg:text-[36px]">
          Discover a World of Possibilities
        </h2>

        <p class="mt-3 text-[11px] leading-[1.7] text-[#999999] sm:mt-4 sm:text-[12px] sm:leading-[1.8]">
          Our portfolio of properties is as diverse as your dreams. Explore the following categories to find the perfect property that resonates with your vision of home.
        </p>
      </div>

      <div class="mt-8 grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3 lg:gap-5">

        <article
          v-for="property in properties"
          :key="property.name"
          class="hidden min-w-0 flex-col rounded-xl border border-[#262626] bg-[#141414] p-4 transition-colors hover:border-[#444444] sm:flex"
        >
          <div class="overflow-hidden rounded-lg">
            <img
              :src="property.image"
              :alt="property.name"
              class="aspect-[5/4] w-full object-cover transition-transform duration-500 hover:scale-105"
            />
          </div>

          <div class="mt-4">
            <span class="inline-block rounded-full border border-[#262626] bg-[#1A1A1A] px-2.5 py-1 text-[9px] text-[#CCCCCC]">
              {{ property.label }}
            </span>

            <h3 class="mt-3 text-[13px] font-semibold sm:text-[14px]">
              {{ property.name }}
            </h3>

            <p class="mt-2 text-[10px] leading-[1.7] text-[#999999] sm:text-[11px]">
              {{ property.description }}
              <NuxtLink
                :to="property.link"
                class="ml-1 text-white underline underline-offset-2 transition-colors hover:text-[#9B6BFF]"
              >
                Read More
              </NuxtLink>
            </p>
          </div>

          <div class="mt-auto flex items-end justify-between gap-3 pt-5">
            <div class="shrink-0">
              <p class="text-[9px] text-[#999999]">
                Price
              </p>
              <p class="mt-1 text-[12px] font-semibold">
                {{ property.price }}
              </p>
            </div>

            <NuxtLink
              :to="property.link"
              class="flex min-h-[36px] flex-1 items-center justify-center rounded-md bg-[#703BFF] px-2 text-center text-[9px] font-medium text-white transition-colors hover:bg-[#5E2BE0] sm:text-[10px]"
            >
              View Property Details
            </NuxtLink>
          </div>
        </article>

        <article
          v-for="property in visibleProperties"
          :key="`mobile-${property.name}`"
          class="flex min-w-0 flex-col rounded-xl border border-[#262626] bg-[#141414] p-4 sm:hidden"
        >
          <div class="overflow-hidden rounded-lg">
            <img
              :src="property.image"
              :alt="property.name"
              class="aspect-[5/4] w-full object-cover"
            />
          </div>

          <div class="mt-4">
            <span class="inline-block rounded-full border border-[#262626] bg-[#1A1A1A] px-2.5 py-1 text-[9px] text-[#CCCCCC]">
              {{ property.label }}
            </span>

            <h3 class="mt-3 text-[13px] font-semibold">
              {{ property.name }}
            </h3>

            <p class="mt-2 text-[10px] leading-[1.7] text-[#999999]">
              {{ property.description }}
              <NuxtLink
                :to="property.link"
                class="ml-1 text-white underline underline-offset-2"
              >
                Read More
              </NuxtLink>
            </p>
          </div>

          <div class="mt-auto flex items-end justify-between gap-3 pt-5">
            <div class="shrink-0">
              <p class="text-[9px] text-[#999999]">
                Price
              </p>
              <p class="mt-1 text-[12px] font-semibold">
                {{ property.price }}
              </p>
            </div>

            <NuxtLink
              :to="property.link"
              class="flex min-h-[36px] flex-1 items-center justify-center rounded-md bg-[#703BFF] px-2 text-center text-[9px] font-medium text-white transition-colors hover:bg-[#5E2BE0]"
            >
              View Property Details
            </NuxtLink>
          </div>
        </article>

      </div>

      <div class="mt-7 flex items-center justify-between border-t border-[#262626] pt-5">
        <p class="text-[11px] text-[#999999]">
          {{ String(currentPage + 1).padStart(2, '0') }} of {{ String(properties.length).padStart(2, '0') }}
        </p>

        <div class="flex items-center gap-2">
          <button
            type="button"
            aria-label="Previous property"
            @click="prevPage"
            class="flex h-9 w-9 items-center justify-center rounded-full border border-[#262626] text-white transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
          >
            <i class="fa-solid fa-arrow-left text-[12px]"></i>
          </button>

          <button
            type="button"
            aria-label="Next property"
            @click="nextPage"
            class="flex h-9 w-9 items-center justify-center rounded-full border border-[#262626] text-white transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
          >
            <i class="fa-solid fa-arrow-right text-[12px]"></i>
          </button>
        </div>
      </div>

    </div>
  </section>
</template>
