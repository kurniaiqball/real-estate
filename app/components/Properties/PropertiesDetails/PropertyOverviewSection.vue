
<script setup>
const propertyFeatures = [
  'Expansive oceanfront terrace for outdoor entertaining',
  'Gourmet kitchen with top-of-the-line appliances',
  'Private beach access for morning strolls and sunset views',
  'Master suite with a spa-inspired bathroom and ocean views',
  'Private garage and ample storage space'
]

const propertyDetails = [
  {
    icon: 'fa-solid fa-bed',
    label: 'Bedrooms',
    value: '04'
  },
  {
    icon: 'fa-solid fa-bath',
    label: 'Bathrooms',
    value: '03'
  },
  {
    icon: 'fa-solid fa-ruler-combined',
    label: 'Area',
    value: '2,500 Square Feet'
  }
]
</script>

<template>
  <section class="w-full bg-[#141414] text-white">
    <div class="mx-auto grid w-full max-w-[1440px] grid-cols-1 gap-4 px-5 py-8 sm:px-8 sm:py-10 lg:grid-cols-[0.95fr_1.05fr] lg:gap-5 lg:px-[5.5%] lg:py-[45px]">

      <div class="rounded-xl border border-[#252525] bg-[#121212] p-5 sm:p-6 lg:p-7">
        <h2 class="text-[17px] font-semibold tracking-[-0.3px] sm:text-[19px]">
          Description
        </h2>

        <p class="mt-4 text-[11px] leading-[1.8] text-[#999999] sm:text-[12px]">
          Discover your own piece of paradise with the Seaside Serenity Villa. With an open floor plan, breathtaking ocean views from every room, and direct access to a pristine sandy beach, this property is the epitome of coastal living.
        </p>

        <div class="mt-6 grid grid-cols-3 gap-3 border-t border-[#252525] pt-5 sm:mt-8 sm:gap-5">
          <div
            v-for="detail in propertyDetails"
            :key="detail.label"
            class="min-w-0"
          >
            <div class="flex items-center gap-2 text-[#999999]">
              <i :class="[detail.icon, 'text-[11px] sm:text-[12px]']"></i>
              <span class="text-[9px] sm:text-[10px]">
                {{ detail.label }}
              </span>
            </div>

            <p class="mt-2 text-[13px] font-semibold sm:text-[15px]">
              {{ detail.value }}
            </p>
          </div>
        </div>
      </div>

      <div class="rounded-xl border border-[#252525] bg-[#121212] p-5 sm:p-6 lg:p-7">
        <h2 class="text-[17px] font-semibold tracking-[-0.3px] sm:text-[19px]">
          Key Features and Amenities
        </h2>

        <div class="mt-5 space-y-3 sm:mt-6 sm:space-y-4">
          <div
            v-for="feature in propertyFeatures"
            :key="feature"
            class="flex items-start gap-3 border-l-2 border-[#703BFF] bg-[#1A1A1A] px-3 py-3 sm:px-4"
          >
            <i class="fa-solid fa-bolt mt-0.5 shrink-0 text-[11px] text-[#9B6BFF]"></i>

            <p class="text-[10px] leading-[1.7] text-[#CCCCCC] sm:text-[11px]">
              {{ feature }}
            </p>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>
