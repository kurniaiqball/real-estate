
<script setup>
const teamMembers = [
  {
    name: 'Max Mitchell',
    role: 'Founder',
    image: '/images/about/team/max-mitchell.webp',
    linkedin: 'https://linkedin.com'
  },
  {
    name: 'Sarah Johnson',
    role: 'Chief Real Estate Officer',
    image: '/images/about/team/sarah-johnson.webp',
    linkedin: 'https://linkedin.com'
  },
  {
    name: 'David Brown',
    role: 'Head of Property Management',
    image: '/images/about/team/david-brown.webp',
    linkedin: 'https://linkedin.com'
  },
  {
    name: 'Michael Turner',
    role: 'Legal Counsel',
    image: '/images/about/team/michael-turner.webp',
    linkedin: 'https://linkedin.com'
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
          Meet the Estatein Team
        </h2>

        <p class="mt-3 text-[11px] leading-[1.7] text-[#999999] sm:mt-4 sm:text-[13px] sm:leading-[1.8]">
          At Estatein, our success is driven by the dedication and expertise of our team. Get to know the people behind our mission to make your real estate dreams a reality.
        </p>
      </div>

      <div class="mt-8 grid grid-cols-2 gap-3 sm:mt-10 sm:gap-5 lg:grid-cols-4">

        <div
          v-for="member in teamMembers"
          :key="member.name"
          class="min-w-0 rounded-xl border border-[#252525] bg-[#121212] p-3 sm:p-4"
        >
          <div class="relative">
            <div class="h-[125px] overflow-hidden rounded-lg bg-[#1A1A1A] sm:h-[190px] lg:h-[210px]">
              <img
                :src="member.image"
                :alt="member.name"
                class="h-full w-full object-cover object-top"
              />
            </div>

            <a
              :href="member.linkedin"
              target="_blank"
              rel="noopener noreferrer"
              :aria-label="`${member.name} LinkedIn`"
              class="absolute -bottom-4 left-1/2 flex h-9 w-9 -translate-x-1/2 items-center justify-center rounded-full bg-[#703BFF] text-white transition-colors hover:bg-[#5E2BE0]"
            >
              <i class="fa-brands fa-linkedin-in text-[14px]"></i>
            </a>
          </div>

          <div class="mt-7 text-center">
            <h3 class="text-[12px] font-semibold sm:text-[14px]">
              {{ member.name }}
            </h3>

            <p class="mt-1 text-[9px] text-[#999999] sm:text-[11px]">
              {{ member.role }}
            </p>
          </div>

          <a
            href="mailto:hello@estatein.com"
            class="mt-4 flex min-h-[36px] items-center justify-between gap-2 rounded-full border border-[#252525] bg-[#141414] px-3 transition-colors hover:border-[#703BFF]"
          >
            <span class="truncate text-[9px] text-white sm:text-[10px]">
              Say Hello 👋
            </span>

            <span class="flex h-7 w-7 shrink-0 items-center justify-center rounded-full bg-[#703BFF]">
              <i class="fa-solid fa-paper-plane text-[10px] text-white"></i>
            </span>
          </a>
        </div>

      </div>
    </div>
  </section>
</template>
