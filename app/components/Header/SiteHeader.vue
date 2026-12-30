
<script setup>
import { ref } from 'vue'

const showAnnouncement = ref(true)
const isMenuOpen = ref(false)

const navLinks = [
  { name: 'Home', href: '/' },
  { name: 'About Us', href: '/about' },
  { name: 'Properties', href: '/properties' },
  { name: 'Services', href: '/services' }
]

const closeMenu = () => {
  isMenuOpen.value = false
}
</script>

<template>
  <header class="relative z-50 w-full bg-[#141414] text-white">

    <div
      v-if="showAnnouncement"
      class="relative flex h-[34px] items-center justify-center border-b border-white/[0.06] bg-[#1A1A1A] px-10"
    >
      <p class="text-center text-[10px] text-[#E4E4E7] sm:text-[11px]">
        <span class="text-[#D4B900]">✦</span>
        Discover Your Dream Property with Estatein.
        <NuxtLink
          to="/properties"
          class="ml-1 underline underline-offset-2 hover:text-[#703BFF]"
        >
          Learn More
        </NuxtLink>
      </p>

      <button
        type="button"
        aria-label="Close announcement"
        class="absolute right-4 flex h-5 w-5 items-center justify-center rounded-full border border-white/20 text-[12px] text-white/60 transition-colors hover:bg-white/10 sm:right-[5%]"
        @click="showAnnouncement = false"
      >
        &times;
      </button>
    </div>

    <nav class="mx-auto flex h-[64px] w-full max-w-[1440px] items-center justify-between px-5 sm:px-8 lg:px-[5.5%]">

      <NuxtLink
        to="/"
        class="flex shrink-0 items-center"
        @click="closeMenu"
      >
        <img
          src="/assets/logo/Logo.svg"
          alt="Estatein"
          class="h-auto w-[90px] object-contain sm:w-[100px]"
        />
      </NuxtLink>

      <div class="hidden items-center gap-1 md:flex">
        <NuxtLink
          v-for="link in navLinks"
          :key="link.name"
          :to="link.href"
          class="rounded-lg border border-transparent px-3 py-[9px] text-[12px] text-[#E4E4E7] transition-all duration-200 hover:border-[#262626] hover:bg-[#1C1C1C] hover:text-white lg:px-4"
          active-class="border-[#262626] bg-[#1C1C1C] text-white"
        >
          {{ link.name }}
        </NuxtLink>
      </div>

      <NuxtLink
        to="/contact"
        class="hidden rounded-lg border border-[#262626] bg-[#1A1A1A] px-4 py-[11px] text-[12px] text-white transition-all duration-200 hover:border-[#703BFF] hover:bg-[#703BFF] md:block lg:px-5"
      >
        Contact Us
      </NuxtLink>

      <button
        type="button"
        class="flex h-10 w-10 items-center justify-center rounded-lg border border-[#262626] bg-[#1A1A1A] transition-colors hover:bg-[#262626] md:hidden"
        :aria-expanded="isMenuOpen"
        aria-label="Toggle navigation menu"
        @click="isMenuOpen = !isMenuOpen"
      >
        <svg
          v-if="!isMenuOpen"
          xmlns="http://www.w3.org/2000/svg"
          width="24"
          height="24"
          viewBox="0 0 24 24"
          fill="none"
          stroke="#FFFFFF"
          stroke-width="2"
          stroke-linecap="round"
        >
          <path d="M4 6h16" />
          <path d="M4 12h16" />
          <path d="M4 18h16" />
        </svg>

        <svg
          v-else
          xmlns="http://www.w3.org/2000/svg"
          width="24"
          height="24"
          viewBox="0 0 24 24"
          fill="none"
          stroke="#FFFFFF"
          stroke-width="2"
          stroke-linecap="round"
        >
          <path d="M18 6 6 18" />
          <path d="m6 6 12 12" />
        </svg>
      </button>

    </nav>

    <div
      v-if="isMenuOpen"
      class="absolute left-0 top-full w-full border-t border-[#262626] bg-[#141414] px-5 py-5 shadow-xl md:hidden"
    >
      <div class="flex flex-col gap-2">

        <NuxtLink
          v-for="link in navLinks"
          :key="link.name"
          :to="link.href"
          class="rounded-lg border border-transparent px-4 py-3 text-sm text-[#E4E4E7] transition-colors hover:border-[#262626] hover:bg-[#1C1C1C] hover:text-white"
          active-class="border-[#262626] bg-[#1C1C1C] text-white"
          @click="closeMenu"
        >
          {{ link.name }}
        </NuxtLink>

        <NuxtLink
          to="/contact"
          class="mt-2 rounded-lg border border-[#262626] bg-[#1A1A1A] px-4 py-3 text-center text-sm text-white transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
          @click="closeMenu"
        >
          Contact Us
        </NuxtLink>

      </div>
    </div>

  </header>
</template>
