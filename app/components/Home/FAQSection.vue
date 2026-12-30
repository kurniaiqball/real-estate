
<script setup>
import { ref } from 'vue'

const currentIndex = ref(0)

const faqs = [
  {
    question: 'How do I search for properties on Estatein?',
    answer: 'Learn how to use our user-friendly search tools to find properties that match your criteria.'
  },
  {
    question: 'What documents do I need to sell my property through Estatein?',
    answer: 'Find out about the necessary documentation for listing your property with us.'
  },
  {
    question: 'How can I contact an Estatein agent?',
    answer: 'Discover the different ways you can get in touch with our experienced agents.'
  }
]

const nextPage = () => {
  currentIndex.value = (currentIndex.value + 1) % faqs.length
}

const prevPage = () => {
  currentIndex.value = (currentIndex.value - 1 + faqs.length) % faqs.length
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
            Frequently Asked Questions
          </h2>

          <p class="mt-3 max-w-[750px] text-[12px] leading-[1.7] text-[#999999] sm:text-[13px]">
            Find answers to common questions about Estatein's services, property listings, and the real estate process. We're here to provide clarity and assist you every step of the way.
          </p>
        </div>

        <NuxtLink
          to="/faqs"
          class="flex min-h-[44px] w-fit shrink-0 items-center justify-center rounded-lg border border-[#262626] bg-[#1A1A1A] px-5 text-[12px] text-white transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
        >
          View All FAQs
        </NuxtLink>
      </div>

      <div class="grid grid-cols-1 gap-5 lg:grid-cols-3 lg:gap-6">
        <article
          v-for="(faq, index) in faqs"
          :key="faq.question"
          :class="[
            'min-h-[210px] flex-col rounded-xl border border-[#262626] bg-[#141414] p-6 transition-colors duration-300 hover:border-[#444444] sm:p-7',
            index === currentIndex ? 'flex' : 'hidden lg:flex'
          ]"
        >
          <h3 class="text-[14px] font-semibold leading-[1.6] text-white">
            {{ faq.question }}
          </h3>

          <p class="mt-4 flex-1 text-[11px] leading-[1.8] text-[#999999]">
            {{ faq.answer }}
          </p>

          <div class="mt-5">
            <NuxtLink
              to="/faqs"
              class="inline-flex items-center justify-center rounded-lg border border-[#262626] bg-[#1A1A1A] px-4 py-2.5 text-[10px] text-white transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
            >
              Read More
            </NuxtLink>
          </div>
        </article>
      </div>

      <div class="mt-8 flex items-center justify-between border-t border-[#262626] pt-5">
        <p class="text-[12px] text-[#999999]">
          {{ String(currentIndex + 1).padStart(2, '0') }} of {{ String(faqs.length).padStart(2, '0') }}
        </p>

        <div class="flex items-center gap-2">
          <button
            type="button"
            @click="prevPage"
            class="flex h-9 w-9 items-center justify-center rounded-full border border-[#262626] text-white transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
            aria-label="Previous FAQ"
          >
            <i class="fa-solid fa-arrow-left text-[12px]"></i>
          </button>

          <button
            type="button"
            @click="nextPage"
            class="flex h-9 w-9 items-center justify-center rounded-full border border-[#262626] text-white transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
            aria-label="Next FAQ"
          >
            <i class="fa-solid fa-arrow-right text-[12px]"></i>
          </button>
        </div>
      </div>

    </div>
  </section>
</template>
