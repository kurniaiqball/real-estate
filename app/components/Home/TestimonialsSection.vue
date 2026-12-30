
<script setup>
import { ref } from 'vue'

const currentIndex = ref(0)

const testimonials = [
  {
    title: 'Exceptional Service!',
    description: 'Our experience with Estatein was outstanding. Their team’s dedication and professionalism made finding our dream home a breeze. Highly recommended!',
    name: 'Wade Warren',
    location: 'USA, California',
    image: '/images/testimonials/wade-warren.webp'
  },
  {
    title: 'Efficient and Reliable',
    description: 'Estatein provided us with top-notch service. They helped us sell our property quickly and at a great price. We couldn’t be happier with the results.',
    name: 'Emelie Thomson',
    location: 'USA, Florida',
    image: '/images/testimonials/emelie-thomson.webp'
  },
  {
    title: 'Trusted Advisors',
    description: 'The Estatein team guided us through the entire buying process. Their knowledge and commitment to our needs were impressive. Thank you for your support!',
    name: 'John Mans',
    location: 'USA, Nevada',
    image: '/images/testimonials/john-mans.webp'
  }
]

const nextPage = () => {
  currentIndex.value = (currentIndex.value + 1) % testimonials.length
}

const prevPage = () => {
  currentIndex.value = (currentIndex.value - 1 + testimonials.length) % testimonials.length
}
</script>

<template>
  <section class="w-full border-b border-[#262626] bg-[#141414] text-white">
    <div class="mx-auto w-full max-w-[1440px] px-5 py-14 sm:px-8 lg:px-[6%] lg:py-20">
      <div class="mb-10 flex flex-col gap-5 lg:mb-12 lg:flex-row lg:items-end lg:justify-between">
        <div>
          <img
            src="/assets/icon/sparkle.svg"
            alt=""
            class="mb-3 h-5 w-5 object-contain"
          />

          <h2 class="text-[25px] font-semibold tracking-[-0.8px] sm:text-[30px]">
            What Our Clients Say
          </h2>

          <p class="mt-3 max-w-[750px] text-[12px] leading-[1.7] text-[#999999] sm:text-[13px]">
            Read the success stories and heartfelt testimonials from our valued clients. Discover why they chose Estatein for their real estate needs.
          </p>
        </div>

        <NuxtLink
          to="/testimonials"
          class="flex min-h-[44px] shrink-0 items-center justify-center rounded-lg border border-[#262626] bg-[#1A1A1A] px-5 text-[12px] text-white transition-colors hover:bg-[#222222]"
        >
          View All Testimonials
        </NuxtLink>
      </div>

      <div class="grid grid-cols-1 gap-5 lg:grid-cols-3 lg:gap-6">
        <article
          v-for="(testimonial, index) in testimonials"
          :key="testimonial.name"
          :class="[
            'min-h-[290px] flex-col rounded-xl border border-[#262626] bg-[#141414] p-6 transition-colors hover:border-[#703BFF] sm:p-7',
            index === currentIndex ? 'flex' : 'hidden lg:flex'
          ]"
        >
          <div class="mb-5 flex items-center gap-2">
            <i
              v-for="star in 5"
              :key="star"
              class="fa-solid fa-star text-[13px] text-[#FFE500]"
            ></i>
          </div>

          <h3 class="text-[16px] font-semibold text-white">
            {{ testimonial.title }}
          </h3>

          <p class="mt-3 flex-1 text-[12px] leading-[1.8] text-[#CCCCCC]">
            {{ testimonial.description }}
          </p>

          <div class="mt-6 flex items-center gap-3">
            <img
              :src="testimonial.image"
              :alt="testimonial.name"
              class="h-10 w-10 rounded-full border border-[#333333] object-cover"
            />

            <div>
              <h4 class="text-[12px] font-medium text-white">
                {{ testimonial.name }}
              </h4>

              <p class="mt-1 text-[10px] text-[#999999]">
                {{ testimonial.location }}
              </p>
            </div>
          </div>
        </article>
      </div>

      <div class="mt-8 flex items-center justify-between border-t border-[#262626] pt-5">
        <p class="text-[12px] text-[#999999]">
          {{ String(currentIndex + 1).padStart(2, '0') }} of {{ String(testimonials.length).padStart(2, '0') }}
        </p>

        <div class="flex items-center gap-2">
          <button
            type="button"
            @click="prevPage"
            class="flex h-9 w-9 items-center justify-center rounded-full border border-[#262626] text-white transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
            aria-label="Previous testimonial"
          >
            <i class="fa-solid fa-arrow-left text-[12px]"></i>
          </button>

          <button
            type="button"
            @click="nextPage"
            class="flex h-9 w-9 items-center justify-center rounded-full border border-[#262626] text-white transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
            aria-label="Next testimonial"
          >
            <i class="fa-solid fa-arrow-right text-[12px]"></i>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>
