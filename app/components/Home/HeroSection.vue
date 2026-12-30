
<template>
  <section class="relative w-full border-b border-[#262626] bg-[#141414] text-white">

    <div class="mx-auto grid w-full max-w-[1440px] grid-cols-1 lg:min-h-[480px] lg:grid-cols-2">

      <div class="relative order-2 flex flex-col justify-center px-5 pb-10 pt-8 sm:px-8 lg:order-1 lg:px-[6%] lg:py-12">

        <h1 class="max-w-[570px] text-[28px] font-semibold leading-[1.2] tracking-[-1px] sm:text-[36px] lg:text-[44px] lg:leading-[1.15] lg:tracking-[-1.8px]">
          Discover Your Dream Property with Estatein
        </h1>

        <p class="mt-4 max-w-[520px] text-[13px] leading-[1.7] text-[#999999] sm:text-[14px] lg:mt-5">
          Your journey to finding the perfect property begins here. Explore our listings to find the home that matches your dreams.
        </p>

        <div class="mt-7 flex flex-col gap-3 sm:flex-row lg:mt-8">

          <NuxtLink
            to="/about"
            class="flex min-h-[48px] items-center justify-center rounded-lg border border-[#262626] px-5 text-[13px] text-white transition-colors hover:bg-[#222222]"
          >
            Learn More
          </NuxtLink>

          <NuxtLink
            to="/properties"
            class="flex min-h-[48px] items-center justify-center rounded-lg bg-[#703BFF] px-5 text-[13px] text-white transition-colors hover:bg-[#5E2BE0]"
          >
            Browse Properties
          </NuxtLink>

        </div>

        <div class="mt-7 grid grid-cols-2 gap-2 sm:gap-3 lg:mt-8 lg:max-w-[610px] lg:grid-cols-3">

          <div class="flex flex-col justify-center rounded-lg border border-[#262626] bg-[#1A1A1A] px-3 py-4 text-center lg:px-4 lg:text-left">
            <h3 class="text-[22px] font-semibold sm:text-[25px]">
              200+
            </h3>
            <p class="mt-1 text-[10px] text-[#999999] sm:text-[11px]">
              Happy Customers
            </p>
          </div>

          <div class="flex flex-col justify-center rounded-lg border border-[#262626] bg-[#1A1A1A] px-3 py-4 text-center lg:px-4 lg:text-left">
            <h3 class="text-[22px] font-semibold sm:text-[25px]">
              10k+
            </h3>
            <p class="mt-1 text-[10px] text-[#999999] sm:text-[11px]">
              Properties For Clients
            </p>
          </div>

          <div class="col-span-2 flex flex-col justify-center rounded-lg border border-[#262626] bg-[#1A1A1A] px-3 py-4 text-center lg:col-span-1 lg:px-4 lg:text-left">
            <h3 class="text-[22px] font-semibold sm:text-[25px]">
              16+
            </h3>
            <p class="mt-1 text-[10px] text-[#999999] sm:text-[11px]">
              Years of Experience
            </p>
          </div>

        </div>

      </div>

      <div class="relative order-1 mx-5 mt-6 h-[210px] sm:mx-8 sm:h-[280px] lg:order-2 lg:mx-0 lg:mt-0 lg:h-full lg:min-h-[480px]">

        <div class="absolute inset-0 overflow-hidden rounded-xl bg-[#19151F] lg:rounded-none">

          <img
            src="/images/hero/gedung.webp"
            alt="Modern Estatein building"
            class="h-full w-full object-cover object-top lg:object-cover lg:object-top"
          />

        </div>

        <div class="absolute -bottom-[48px] left-2 z-30 flex h-[100px] w-[100px] items-center justify-center rounded-full border border-[#333333] bg-[#141414] sm:left-4 lg:bottom-auto lg:left-0 lg:top-1/2 lg:h-[110px] lg:w-[110px] lg:-translate-x-1/2 lg:-translate-y-1/2">

          <svg
            viewBox="0 0 120 120"
            class="h-full w-full"
            xmlns="http://www.w3.org/2000/svg"
          >

            <defs>
              <path
                id="circleTextPath"
                d="M 60,60 m -43,0 a 43,43 0 1,1 86,0 a 43,43 0 1,1 -86,0"
              />
            </defs>

            <circle
              cx="60"
              cy="60"
              r="52"
              fill="none"
              stroke="#292929"
              stroke-width="1"
            />

            <text
              fill="#E5E5E5"
              font-size="8"
              letter-spacing="2"
              font-weight="500"
            >
              <textPath
                href="#circleTextPath"
                startOffset="0%"
              >
                Discover Your Dream Property • Discover Your Dream Property •
              </textPath>
            </text>

            <circle
              cx="60"
              cy="60"
              r="34"
              fill="#141414"
              stroke="#383838"
              stroke-width="1"
              stroke-dasharray="2 3"
            />

            <path
              d="M51 69 L69 51 M54 51 H69 V66"
              fill="none"
              stroke="#FFFFFF"
              stroke-width="1.7"
              stroke-linecap="round"
              stroke-linejoin="round"
            />

          </svg>

        </div>

      </div>

    </div>

  </section>
</template>
