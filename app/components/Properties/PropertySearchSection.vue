
<script setup>
import { ref } from 'vue'

const searchQuery = ref('')

const filters = ref({
  location: '',
  propertyType: '',
  pricingRange: '',
  propertySize: '',
  buildYear: ''
})

const filterOptions = [
  {
    name: 'location',
    label: 'Location',
    icon: 'fa-solid fa-location-dot',
    options: ['New York', 'Los Angeles', 'Chicago', 'Miami', 'San Francisco']
  },
  {
    name: 'propertyType',
    label: 'Property Type',
    icon: 'fa-solid fa-building',
    options: ['Apartment', 'Villa', 'Townhouse', 'Penthouse', 'Commercial']
  },
  {
    name: 'pricingRange',
    label: 'Pricing Range',
    icon: 'fa-solid fa-money-bill',
    options: ['$100,000 - $300,000', '$300,000 - $500,000', '$500,000 - $750,000', '$750,000 - $1,000,000', 'Above $1,000,000']
  },
  {
    name: 'propertySize',
    label: 'Property Size',
    icon: 'fa-solid fa-cube',
    options: ['Below 1,000 sq ft', '1,000 - 2,000 sq ft', '2,000 - 3,000 sq ft', '3,000 - 5,000 sq ft', 'Above 5,000 sq ft']
  },
  {
    name: 'buildYear',
    label: 'Build Year',
    icon: 'fa-regular fa-calendar',
    options: ['2020 - 2025', '2015 - 2019', '2010 - 2014', '2000 - 2009', 'Before 2000']
  }
]

const handleSearch = () => {
  const query = new URLSearchParams()

  if (searchQuery.value.trim()) {
    query.set('search', searchQuery.value.trim())
  }

  Object.entries(filters.value).forEach(([key, value]) => {
    if (value) query.set(key, value)
  })

  navigateTo(`/properties?${query.toString()}`)
}
</script>

<template>
  <section class="relative w-full overflow-hidden bg-[#141414] text-white">
    <div class="pointer-events-none absolute inset-0 bg-[radial-gradient(ellipse_at_top_left,rgba(255,255,255,0.035),transparent_45%)]"></div>

    <div class="relative mx-auto w-full max-w-[1440px] px-5 pb-12 pt-14 sm:px-8 sm:pb-14 sm:pt-16 lg:px-[5.5%] lg:pb-[75px] lg:pt-[75px]">

      <div class="max-w-[1000px]">
        <h1 class="text-[26px] font-semibold tracking-[-0.9px] sm:text-[32px] lg:text-[40px] lg:tracking-[-1.4px]">
          Find Your Dream Property
        </h1>

        <p class="mt-3 text-[11px] leading-[1.8] text-[#999999] sm:text-[12px] lg:text-[13px]">
          Welcome to Estatein, where your dream property awaits in every corner of our beautiful world. Explore our curated selection of properties, each offering a unique story and a chance to redefine your life. With categories to suit every dreamer, your journey
        </p>
      </div>

      <div class="mt-9 w-full lg:mt-[60px]">

        <form
          @submit.prevent="handleSearch"
          class="mx-auto flex h-[52px] w-full max-w-[720px] items-center gap-2 rounded-lg border border-[#262626] bg-[#141414] p-2 shadow-[0_8px_30px_rgba(0,0,0,0.18)] sm:h-[58px] sm:p-2.5 lg:h-[64px] lg:max-w-[850px] lg:gap-3 lg:p-3"
        >
          <input
            v-model="searchQuery"
            type="search"
            placeholder="Search For A Property"
            class="h-full min-w-0 flex-1 bg-transparent px-2 text-[11px] text-white outline-none placeholder:text-[#666666] sm:px-3 sm:text-[13px] lg:px-4 lg:text-[14px]"
          />

          <button
            type="submit"
            class="flex h-[36px] shrink-0 items-center justify-center gap-2 rounded-md bg-[#703BFF] px-3 text-[9px] font-medium text-white transition-colors hover:bg-[#5E2BE0] sm:h-[40px] sm:px-4 sm:text-[10px] lg:h-[46px] lg:px-5 lg:text-[11px]"
          >
            <i class="fa-solid fa-magnifying-glass text-[10px] lg:text-[12px]"></i>
            <span>Find Property</span>
          </button>
        </form>

        <div class="mx-auto mt-[10px] grid w-full max-w-[835px] grid-cols-1 gap-2 sm:grid-cols-2 lg:max-w-[980px] lg:grid-cols-5 lg:gap-3">
          <div
            v-for="filter in filterOptions"
            :key="filter.name"
            class="relative flex h-[42px] min-w-0 items-center rounded-md border border-[#262626] bg-[#1A1A1A] px-3 transition-colors focus-within:border-[#703BFF] sm:h-[44px] lg:h-[46px] lg:px-4"
          >
            <i :class="[filter.icon, 'mr-2.5 shrink-0 text-[11px] text-[#999999] lg:mr-3 lg:text-[12px]']"></i>

            <select
              v-model="filters[filter.name]"
              :aria-label="filter.label"
              class="h-full min-w-0 flex-1 appearance-none bg-transparent pr-5 text-[9px] text-[#999999] outline-none lg:text-[10px]"
            >
              <option value="" disabled class="bg-[#1A1A1A] text-[#999999]">
                {{ filter.label }}
              </option>

              <option
                v-for="option in filter.options"
                :key="option"
                :value="option"
                class="bg-[#1A1A1A] text-white"
              >
                {{ option }}
              </option>
            </select>

            <i class="fa-solid fa-chevron-down pointer-events-none absolute right-3 text-[8px] text-[#999999] lg:right-4 lg:text-[9px]"></i>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>
