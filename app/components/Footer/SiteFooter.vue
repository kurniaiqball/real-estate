
<script setup>
const footerGroups = [
  {
    title: 'Home',
    links: [
      { name: 'Hero Section', href: '/#hero' },
      { name: 'Features', href: '/#features' },
      { name: 'Properties', href: '/#properties' },
      { name: 'Testimonials', href: '/#testimonials' },
      { name: "FAQ's", href: '/#faqs' }
    ]
  },
  {
    title: 'About Us',
    links: [
      { name: 'Our Story', href: '/about#story' },
      { name: 'Our Works', href: '/about#works' },
      { name: 'How It Works', href: '/about#how-it-works' },
      { name: 'Our Team', href: '/about#team' },
      { name: 'Our Clients', href: '/about#clients' }
    ]
  },
  {
    title: 'Properties',
    links: [
      { name: 'Portfolio', href: '/properties' },
      { name: 'Categories', href: '/properties#categories' }
    ]
  },
  {
    title: 'Services',
    links: [
      { name: 'Valuation Mastery', href: '/services#valuation' },
      { name: 'Strategic Marketing', href: '/services#marketing' },
      { name: 'Negotiation Wizardry', href: '/services#negotiation' },
      { name: 'Closing Success', href: '/services#closing' },
      { name: 'Property Management', href: '/services#management' }
    ]
  },
  {
    title: 'Contact Us',
    links: [
      { name: 'Contact Form', href: '/contact' },
      { name: 'Our Offices', href: '/contact#offices' }
    ]
  }
]

const socialLinks = [
  { name: 'Facebook', icon: 'fa-facebook-f', href: 'https://facebook.com' },
  { name: 'LinkedIn', icon: 'fa-linkedin', href: 'https://linkedin.com' },
  { name: 'Twitter', icon: 'fa-twitter', href: 'https://twitter.com' },
  { name: 'YouTube', icon: 'fa-youtube', href: 'https://youtube.com' }
]
</script>

<template>
  <footer class="w-full bg-[#141414] text-white">
    <div class="mx-auto w-full max-w-[1440px] px-5 py-10 sm:px-8 lg:px-[5.5%] lg:py-[55px]">

      <div class="grid grid-cols-2 gap-x-4 gap-y-0 lg:grid-cols-[1.5fr_repeat(5,minmax(0,1fr))] lg:gap-x-8">

        <div class="col-span-2 mb-10 min-w-0 lg:col-span-1 lg:mb-0">
          <NuxtLink to="/" class="inline-flex items-center">
            <img
              src="/assets/logo/Logo.svg"
              alt="Estatein"
              class="h-auto w-[105px] object-contain object-left"
            />
          </NuxtLink>

          <form
            class="mt-5 flex h-[42px] w-full max-w-none items-center rounded-lg border border-[#262626] bg-[#141414] px-4 lg:max-w-[260px]"
            @submit.prevent
          >
            <i class="fa-regular fa-envelope text-[13px] text-[#999999]"></i>

            <input
              type="email"
              placeholder="Enter Your Email"
              aria-label="Enter your email"
              class="ml-2 min-w-0 flex-1 bg-transparent text-[11px] text-white outline-none placeholder:text-[#999999]"
            />

            <button
              type="submit"
              aria-label="Subscribe"
              class="ml-2 flex items-center justify-center text-white"
            >
              <i class="fa-solid fa-paper-plane text-[15px]"></i>
            </button>
          </form>
        </div>

        <nav
          v-for="(group, index) in footerGroups"
          :key="group.title"
          :class="[
            'min-w-0',
            index % 2 === 0 ? 'border-r border-[#262626] pr-3 sm:pr-5 lg:border-0 lg:pr-0' : 'pl-0',
            index < 2 ? 'pb-5' : '',
            index === 2 || index === 3 ? 'border-t border-[#262626] py-5 lg:border-0 lg:py-0' : '',
            index === 4 ? 'relative -top-20 border-t border-[#262626] pt-5 lg:top-0 lg:border-0 lg:pt-0' : ''
          ]"
        >
          <h3 class="mb-4 text-[12px] font-medium text-[#999999] lg:text-[13px]">
            {{ group.title }}
          </h3>

          <ul class="space-y-3">
            <li
              v-for="link in group.links"
              :key="link.name"
            >
              <NuxtLink
                :to="link.href"
                class="text-[10px] text-white transition-colors hover:text-[#9B6BFF] sm:text-[11px]"
              >
                {{ link.name }}
              </NuxtLink>
            </li>
          </ul>
        </nav>

      </div>
    </div>

    <div class="border-t border-[#262626] bg-[#1A1A1A]">
      <div class="mx-auto flex w-full max-w-[1440px] flex-col items-center gap-5 px-5 py-7 sm:px-8 lg:flex-row lg:justify-between lg:px-[5.5%] lg:py-5">

        <div class="order-2 flex flex-col items-center gap-3 text-[10px] text-white sm:flex-row sm:gap-5 lg:order-1">
          <p>
            ©2023 Estatein. All Rights Reserved.
          </p>

          <NuxtLink
            to="/terms"
            class="transition-colors hover:text-[#9B6BFF]"
          >
            Terms & Conditions
          </NuxtLink>
        </div>

        <div class="order-1 flex items-center justify-center gap-4 lg:order-2">
          <a
            v-for="social in socialLinks"
            :key="social.name"
            :href="social.href"
            :aria-label="social.name"
            target="_blank"
            rel="noopener noreferrer"
            class="flex h-10 w-10 items-center justify-center rounded-full bg-[#141414] text-white transition-colors hover:bg-[#703BFF]"
          >
            <i :class="['fa-brands', social.icon, 'text-[14px]']"></i>
          </a>
        </div>

      </div>
    </div>
  </footer>
</template>
