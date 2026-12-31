
<script setup>
import { computed, ref } from 'vue'

const activeTab = ref('All')

const tabs = ['All', 'Regional', 'International']

const offices = [
  {
    id: 1,
    category: 'Headquarters',
    label: 'Main Headquarters',
    address: '123 Estatein Plaza, City Center, Metropolis',
    description: 'Our main headquarters serves as the central hub for all our operations. Located in the bustling city center, this is where our core team of experts operates, driving the excellence and innovation that define us.',
    email: 'info@estatein.com',
    phone: '+1 (123) 456-7890',
    location: 'Metropolis'
  },
  {
    id: 2,
    category: 'Regional',
    label: 'Regional Offices',
    address: '456 Urban Avenue, Downtown District, Metropolis',
    description: 'Estateins regional offices cater to multiple regions, each with its own dynamic real estate landscape. Discover our regional offices, staffed by local experts who understand the nuances of their respective markets.',
    email: 'info@estatein.com',
    phone: '+1 (123) 628-7890',
    location: 'Metropolis'
  }
]

const filteredOffices = computed(() => {
  if (activeTab.value === 'All') return offices

  return offices.filter(office => office.category === activeTab.value)
})
</script>

<template>
  <section class="w-full border-b border-[#252525] bg-[#141414] text-white">
    <div class="mx-auto w-full max-w-[1440px] px-5 py-14 sm:px-8 sm:py-16 lg:px-[5.5%] lg:py-[75px]">

      <div class="max-w-[850px]">
        <div class="mb-2 flex items-center gap-1">
          <span class="text-[17px] text-[#777777]">✦</span>
          <span class="text-[11px] text-[#555555]">✦</span>
        </div>

        <h2 class="text-[25px] font-semibold leading-tight tracking-[-0.7px] sm:text-[30px] lg:text-[36px]">
          Discover Our Office Locations
        </h2>

        <p class="mt-3 text-[12px] leading-[1.7] text-[#999999] sm:text-[13px]">
          Estatein is here to serve you across multiple locations. Whether you're looking to meet our team, discuss real estate opportunities, or simply drop by for a chat, we have offices conveniently located to serve your needs. Explore the categories below to find the Estatein office nearest to you.
        </p>
      </div>

      <div class="mt-8 inline-flex flex-wrap gap-1 rounded-lg border border-[#252525] bg-[#171717] p-1.5 sm:mt-10">
        <button
          v-for="tab in tabs"
          :key="tab"
          type="button"
          @click="activeTab = tab"
          :class="[
            'min-w-[75px] rounded-md px-5 py-2.5 text-[11px] transition-colors sm:min-w-[100px]',
            activeTab === tab
              ? 'border border-[#252525] bg-[#1F1F1F] text-white'
              : 'text-[#999999] hover:text-white'
          ]"
        >
          {{ tab }}
        </button>
      </div>

      <div class="mt-6 grid grid-cols-1 gap-4 lg:grid-cols-2 lg:gap-5">

        <article
          v-for="office in filteredOffices"
          :key="office.id"
          class="flex flex-col rounded-lg border border-[#252525] bg-[#141414] p-5 sm:p-6 lg:p-7"
        >
          <span class="text-[11px] text-[#999999]">
            {{ office.label }}
          </span>

          <h3 class="mt-2 text-[17px] font-semibold leading-[1.4] sm:text-[19px]">
            {{ office.address }}
          </h3>

          <p class="mt-3 text-[11px] leading-[1.8] text-[#999999] sm:text-[12px]">
            {{ office.description }}
          </p>

          <div class="mt-5 flex flex-wrap gap-2">
            <a
              :href="`mailto:${office.email}`"
              class="flex items-center gap-2 rounded-full border border-[#252525] bg-[#171717] px-3 py-2 text-[10px] text-[#CCCCCC] transition-colors hover:border-[#703BFF]"
            >
              <i class="fa-solid fa-envelope text-[11px]"></i>
              {{ office.email }}
            </a>

            <a
              :href="`tel:${office.phone.replace(/[^+\d]/g, '')}`"
              class="flex items-center gap-2 rounded-full border border-[#252525] bg-[#171717] px-3 py-2 text-[10px] text-[#CCCCCC] transition-colors hover:border-[#703BFF]"
            >
              <i class="fa-solid fa-phone text-[11px]"></i>
              {{ office.phone }}
            </a>

            <span class="flex items-center gap-2 rounded-full border border-[#252525] bg-[#171717] px-3 py-2 text-[10px] text-[#CCCCCC]">
              <i class="fa-solid fa-location-dot text-[11px]"></i>
              {{ office.location }}
            </span>
          </div>

          <a
            href="https://www.google.com/maps/search/?api=1&query=Metropolis"
            target="_blank"
            rel="noopener noreferrer"
            class="mt-5 flex h-[42px] w-full items-center justify-center rounded-md bg-[#703BFF] text-[11px] font-medium text-white transition-colors hover:bg-[#5D2DDF]"
          >
            Get Direction
          </a>
        </article>

      </div>

      <p
        v-if="filteredOffices.length === 0"
        class="mt-6 rounded-lg border border-[#252525] p-8 text-center text-[12px] text-[#999999]"
      >
        No international office locations available yet.
      </p>

    </div>
  </section>
</template>