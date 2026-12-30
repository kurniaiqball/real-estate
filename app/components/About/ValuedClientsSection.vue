
<script setup>
import { ref } from 'vue'

const currentPage = ref(0)

const clients = [
  {
    name: 'ABC Corporation',
    domain: 'Commercial Real Estate',
    year: 'Since 2019',
    category: 'Luxury Home Development',
    description: 'Estatein has played a pivotal role in helping ABC Corporation find the perfect commercial space for our expanding operations. Their team provided exceptional guidance throughout the entire process.',
    website: 'https://example.com'
  },
  {
    name: 'GreenTech Enterprises',
    domain: 'Commercial Real Estate',
    year: 'Since 2021',
    category: 'Sustainable Property Development',
    description: 'Estatein helped us identify an ideal location for our sustainable business. Their professionalism and understanding of our needs made the entire experience seamless.',
    website: 'https://example.com'
  }
]

const nextPage = () => {
  currentPage.value = (currentPage.value + 1) % clients.length
}

const prevPage = () => {
  currentPage.value = (currentPage.value - 1 + clients.length) % clients.length
}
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
          Our Valued Clients
        </h2>

        <p class="mt-3 text-[11px] leading-[1.7] text-[#999999] sm:mt-4 sm:text-[13px] sm:leading-[1.8]">
          At Estatein, we have had the privilege of working with a diverse range of clients across various industries. Here are some of the valued partnerships we've built along the way.
        </p>
      </div>

      <div class="mt-8 grid grid-cols-1 gap-4 lg:grid-cols-2 lg:gap-5">
        <article
          v-for="(client, index) in clients"
          :key="client.name"
          :class="[
            'min-h-[300px] flex-col rounded-xl border border-[#252525] bg-[#121212] p-5 sm:p-7',
            index === currentPage ? 'flex' : 'hidden',
            'lg:flex'
          ]"
        >
          <div class="flex flex-wrap items-start justify-between gap-3">
            <div>
              <p class="text-[13px] font-semibold sm:text-[15px]">
                {{ client.name }}
              </p>

              <p class="mt-1 text-[10px] text-[#999999] sm:text-[11px]">
                {{ client.domain }}
              </p>
            </div>

            <a
              :href="client.website"
              target="_blank"
              rel="noopener noreferrer"
              class="rounded-lg border border-[#252525] bg-[#1A1A1A] px-3 py-2 text-[10px] text-white transition-colors hover:border-[#703BFF]"
            >
              Visit Website
            </a>
          </div>

          <div class="mt-6 grid grid-cols-2 gap-3 border-y border-[#252525] py-4">
            <div>
              <p class="text-[9px] text-[#999999]">
                Since
              </p>

              <p class="mt-1 text-[11px] font-medium">
                {{ client.year }}
              </p>
            </div>

            <div>
              <p class="text-[9px] text-[#999999]">
                Category
              </p>

              <p class="mt-1 text-[11px] font-medium">
                {{ client.category }}
              </p>
            </div>
          </div>

          <div class="mt-5">
            <h3 class="text-[13px] font-semibold">
              What They Say
            </h3>

            <p class="mt-3 text-[10px] leading-[1.8] text-[#999999] sm:text-[11px]">
              {{ client.description }}
            </p>
          </div>
        </article>
      </div>

      <div class="mt-7 flex items-center justify-between border-t border-[#252525] pt-5 lg:hidden">
        <p class="text-[11px] text-[#999999]">
          {{ String(currentPage + 1).padStart(2, '0') }} of {{ String(clients.length).padStart(2, '0') }}
        </p>

        <div class="flex items-center gap-2">
          <button
            type="button"
            aria-label="Previous client"
            @click="prevPage"
            class="flex h-9 w-9 items-center justify-center rounded-full border border-[#252525] text-white transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
          >
            <i class="fa-solid fa-arrow-left text-[12px]"></i>
          </button>

          <button
            type="button"
            aria-label="Next client"
            @click="nextPage"
            class="flex h-9 w-9 items-center justify-center rounded-full border border-[#252525] text-white transition-colors hover:border-[#703BFF] hover:bg-[#703BFF]"
          >
            <i class="fa-solid fa-arrow-right text-[12px]"></i>
          </button>
        </div>
      </div>

    </div>
  </section>
</template>
