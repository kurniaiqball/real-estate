
<script setup>
import { ref } from 'vue'

const form = ref({
  firstName: '',
  lastName: '',
  email: '',
  phone: '',
  property: 'Seaside Serenity Villa, Malibu, California',
  message: '',
  agreement: false
})

const handleSubmit = () => {
  console.log('Property inquiry:', form.value)
}
</script>

<template>
  <section class="w-full border-b border-[#252525] bg-[#141414] text-white">
    <div class="mx-auto grid w-full max-w-[1440px] grid-cols-1 gap-8 px-5 py-10 sm:px-8 sm:py-12 lg:grid-cols-[0.7fr_1fr] lg:items-start lg:gap-[55px] lg:px-[5.5%] lg:py-[65px]">

      <div class="pt-1">
        <div class="mb-3 flex items-center gap-1">
          <span class="text-[13px] text-[#999999]">✦</span>
          <span class="text-[9px] text-[#666666]">✦</span>
        </div>

        <h2 class="max-w-[350px] text-[23px] font-semibold leading-[1.4] tracking-[-0.7px] sm:text-[27px] lg:text-[24px]">
          Inquire About Seaside Serenity Villa
        </h2>

        <p class="mt-3 max-w-[360px] text-[10px] leading-[1.8] text-[#999999] sm:text-[11px]">
          Interested in this property? Fill out the form below, and our real estate experts will get back to you with more details, including scheduling a viewing and answering any questions you may have.
        </p>
      </div>

      <form
        @submit.prevent="handleSubmit"
        class="w-full rounded-xl border border-[#252525] bg-[#121212] p-5 sm:p-6 lg:p-6"
      >
        <div class="grid grid-cols-1 gap-x-5 gap-y-4 sm:grid-cols-2 lg:gap-x-5 lg:gap-y-4">

          <div>
            <label for="inquiryFirstName" class="mb-2 block text-[10px] font-medium text-white">
              First Name
            </label>
            <input
              id="inquiryFirstName"
              v-model="form.firstName"
              type="text"
              placeholder="Enter First Name"
              required
              class="h-[38px] w-full rounded-md border border-[#262626] bg-[#1A1A1A] px-3 text-[10px] text-white outline-none placeholder:text-[#666666] focus:border-[#703BFF] sm:h-[42px]"
            />
          </div>

          <div>
            <label for="inquiryLastName" class="mb-2 block text-[10px] font-medium text-white">
              Last Name
            </label>
            <input
              id="inquiryLastName"
              v-model="form.lastName"
              type="text"
              placeholder="Enter Last Name"
              required
              class="h-[38px] w-full rounded-md border border-[#262626] bg-[#1A1A1A] px-3 text-[10px] text-white outline-none placeholder:text-[#666666] focus:border-[#703BFF] sm:h-[42px]"
            />
          </div>

          <div>
            <label for="inquiryEmail" class="mb-2 block text-[10px] font-medium text-white">
              Email
            </label>
            <input
              id="inquiryEmail"
              v-model="form.email"
              type="email"
              placeholder="Enter your Email"
              required
              class="h-[38px] w-full rounded-md border border-[#262626] bg-[#1A1A1A] px-3 text-[10px] text-white outline-none placeholder:text-[#666666] focus:border-[#703BFF] sm:h-[42px]"
            />
          </div>

          <div>
            <label for="inquiryPhone" class="mb-2 block text-[10px] font-medium text-white">
              Phone
            </label>
            <input
              id="inquiryPhone"
              v-model="form.phone"
              type="tel"
              placeholder="Enter Phone Number"
              required
              class="h-[38px] w-full rounded-md border border-[#262626] bg-[#1A1A1A] px-3 text-[10px] text-white outline-none placeholder:text-[#666666] focus:border-[#703BFF] sm:h-[42px]"
            />
          </div>

          <div class="sm:col-span-2">
            <label for="selectedProperty" class="mb-2 block text-[10px] font-medium text-white">
              Selected Property
            </label>
            <div class="relative">
              <input
                id="selectedProperty"
                v-model="form.property"
                type="text"
                readonly
                class="h-[40px] w-full rounded-md border border-[#262626] bg-[#1A1A1A] px-3 pr-10 text-[10px] text-white outline-none sm:h-[42px]"
              />
              <i class="fa-solid fa-location-dot absolute right-3 top-1/2 -translate-y-1/2 text-[12px] text-white"></i>
            </div>
          </div>

          <div class="sm:col-span-2">
            <label for="inquiryMessage" class="mb-2 block text-[10px] font-medium text-white">
              Message
            </label>
            <textarea
              id="inquiryMessage"
              v-model="form.message"
              rows="4"
              placeholder="Enter your Message here..."
              required
              class="min-h-[105px] w-full resize-none rounded-md border border-[#262626] bg-[#1A1A1A] px-3 py-3 text-[10px] leading-[1.7] text-white outline-none placeholder:text-[#666666] focus:border-[#703BFF] sm:min-h-[110px]"
            ></textarea>
          </div>

        </div>

        <div class="mt-5 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
          <label class="flex cursor-pointer items-center gap-2 text-[9px] text-[#999999]">
            <input
              v-model="form.agreement"
              type="checkbox"
              required
              class="h-[14px] w-[14px] shrink-0 cursor-pointer accent-[#703BFF]"
            />
            <span>
              I agree with
              <a href="#" class="underline underline-offset-2 hover:text-white">Terms of Use</a>
              and
              <a href="#" class="underline underline-offset-2 hover:text-white">Privacy Policy</a>
            </span>
          </label>

          <button
            type="submit"
            class="flex min-h-[40px] w-full items-center justify-center rounded-md bg-[#703BFF] px-6 text-[10px] font-medium text-white transition-colors hover:bg-[#5E2BE0] sm:w-auto sm:min-w-[118px]"
          >
            Send Your Message
          </button>
        </div>
      </form>

    </div>
  </section>
</template>
