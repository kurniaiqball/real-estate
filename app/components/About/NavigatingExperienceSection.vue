
<script setup>
const steps = [
  {
    number: 'Step 01',
    title: 'Discover a World of Possibilities',
    description: 'Your journey begins with exploring our carefully curated property listings. Use our intuitive search tools to filter properties based on your preferences, including location.'
  },
  {
    number: 'Step 02',
    title: 'Narrowing Down Your Choices',
    description: 'Once you have found properties that catch your eye, save them to your account or make a shortlist. This allows you to compare and revisit your favorites as you make your decision.'
  },
  {
    number: 'Step 03',
    title: 'Personalized Guidance',
    description: 'Have questions about a property or need more information? Our dedicated team of real estate experts is just a call or message away.'
  },
  {
    number: 'Step 04',
    title: 'See It for Yourself',
    description: 'Arrange viewings of the properties you are interested in. We will coordinate with the property owners and ensure you get the opportunity to experience your potential new home.'
  },
  {
    number: 'Step 05',
    title: 'Making Informed Decisions',
    description: 'Before making an offer, our team will assist you with due diligence, including property inspections, legal checks, and financial analyses. We want you to be fully informed.'
  },
  {
    number: 'Step 06',
    title: 'Getting the Best Deal',
    description: 'We will help you negotiate the best terms and prepare your offer. Our goal is to secure the property at the right price and on favorable terms.'
  }
]
</script>

<template>
  <section class="w-full border-b border-[#252525] bg-[#0D0D0D] text-white">
    <div class="mx-auto w-full max-w-[1440px] px-5 py-12 sm:px-8 sm:py-14 lg:px-[5.5%] lg:py-[90px]">

      <div class="max-w-[850px]">
        <img
          src="/assets/icon/sparkle.svg"
          alt=""
          class="mb-3 h-5 w-5 object-contain"
        />

        <h2 class="text-[25px] font-semibold tracking-[-0.8px] sm:text-[32px] lg:text-[36px]">
          Navigating the Estatein Experience
        </h2>

        <p class="mt-3 text-[11px] leading-[1.7] text-[#999999] sm:mt-4 sm:text-[13px] sm:leading-[1.8]">
          At Estatein, we've designed a straightforward process to help you find and purchase your dream property with ease. Here's a step-by-step guide to how it all works.
        </p>
      </div>

      <div class="mt-8 grid grid-cols-1 gap-5 sm:grid-cols-2 lg:mt-10 lg:grid-cols-3 lg:gap-x-5 lg:gap-y-7">
        <div
          v-for="step in steps"
          :key="step.number"
          class="relative min-h-[190px] overflow-hidden rounded-xl border border-[#252525] bg-[#121212] p-5 sm:min-h-[210px] sm:p-6"
        >
          <div class="pointer-events-none absolute -left-8 -top-10 h-28 w-36 rounded-full bg-[#703BFF]/10 blur-3xl"></div>

          <div class="relative">
            <p class="border-b border-[#252525] pb-3 text-[11px] font-medium text-white sm:text-[12px]">
              {{ step.number }}
            </p>

            <h3 class="mt-5 text-[14px] font-medium tracking-[-0.2px] sm:text-[15px]">
              {{ step.title }}
            </h3>

            <p class="mt-3 text-[10px] leading-[1.8] text-[#999999] sm:text-[11px]">
              {{ step.description }}
            </p>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>
