
<template>
  <section class="w-full border-y border-[#262626] bg-[#141414] text-white">
    <div class="mx-auto flex w-full max-w-[1440px] flex-col gap-5 px-5 py-8 sm:px-8 sm:py-12 lg:flex-row lg:items-center lg:justify-between lg:gap-10 lg:px-[6%] lg:py-[55px]">
      <div class="max-w-[850px]">
        <h2 class="text-[17px] font-semibold leading-[1.5] tracking-[-0.4px] sm:text-[28px] sm:tracking-[-0.7px]">
          Start Your Real Estate Journey Today
        </h2>

        <p class="mt-2 text-[10px] leading-[1.65] text-[#999999] sm:mt-3 sm:text-[12px] sm:leading-[1.8]">
          Your dream property is just a click away. Whether you're looking for a new home, a strategic investment, or expert real estate advice, Estatein is here to assist you every step of the way. Take the first step towards your real estate goals and explore our available properties or get in touch with our team for personalized assistance.
        </p>
      </div>

      <NuxtLink
        to="/properties"
        class="flex min-h-[36px] w-full shrink-0 items-center justify-center rounded-lg bg-[#703BFF] px-5 text-[10px] font-medium text-white transition-colors hover:bg-[#5E2BE0] sm:min-h-[44px] sm:w-fit sm:text-[11px] lg:min-w-[140px]"
      >
        Explore Properties
      </NuxtLink>
    </div>
  </section>
</template>
