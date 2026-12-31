
<script setup>
import { ref } from 'vue'

const form = ref({
  firstName: '',
  lastName: '',
  email: '',
  phone: '',
  inquiryType: '',
  referral: '',
  message: '',
  agree: false
})

const inquiryTypes = [
  'Buying a Property',
  'Selling a Property',
  'Renting a Property',
  'Property Management',
  'Investment Advisory',
  'Other'
]

const referralOptions = [
  'Google Search',
  'Social Media',
  'Friend or Family',
  'Advertisement',
  'Other'
]

const handleSubmit = () => {
  if (!form.value.agree) return

  console.log('Contact Form:', form.value)
}
</script>

<template>
  <section class="w-full border-b border-[#252525] bg-[#141414] text-white">
    <div class="mx-auto w-full max-w-[1440px] px-5 py-14 sm:px-8 sm:py-16 lg:px-[5.5%] lg:py-[75px]">

      <div class="max-w-[850px]">
        <div class="mb-2 flex items-center gap-1">
          <span class="text-[17px] text-[#777777]">✦</span>
          <span class="text-[11px] text-[#555555]">✦</span>
        </div>

        <h2 class="text-[25px] font-semibold leading-tight tracking-[-0.7px] sm:text-[30px] lg:text-[36px]">
          Let's Connect
        </h2>

        <p class="mt-3 text-[12px] leading-[1.7] text-[#999999] sm:text-[13px]">
          We're excited to connect with you and learn more about your real estate goals. Use the form below to get in touch with Estatein. Whether you're a prospective client, partner, or simply curious about our services, we're here to answer your questions and provide the assistance you need.
        </p>
      </div>

      <form
        @submit.prevent="handleSubmit"
        class="mt-8 rounded-lg border border-[#252525] bg-[#141414] p-5 sm:mt-10 sm:p-8 lg:p-[50px]"
      >
        <div class="grid grid-cols-1 gap-x-5 gap-y-6 sm:grid-cols-2 lg:grid-cols-3 lg:gap-x-6 lg:gap-y-7">

          <div class="flex flex-col gap-2">
            <label for="firstName" class="text-[12px] font-medium">
              First Name
            </label>
            <input
              id="firstName"
              v-model="form.firstName"
              type="text"
              placeholder="Enter First Name"
              required
              class="h-[45px] w-full rounded-md border border-[#252525] bg-[#1A1A1A] px-4 text-[11px] text-white outline-none placeholder:text-[#666666] focus:border-[#703BFF]"
            />
          </div>

          <div class="flex flex-col gap-2">
            <label for="lastName" class="text-[12px] font-medium">
              Last Name
            </label>
            <input
              id="lastName"
              v-model="form.lastName"
              type="text"
              placeholder="Enter Last Name"
              required
              class="h-[45px] w-full rounded-md border border-[#252525] bg-[#1A1A1A] px-4 text-[11px] text-white outline-none placeholder:text-[#666666] focus:border-[#703BFF]"
            />
          </div>

          <div class="flex flex-col gap-2">
            <label for="email" class="text-[12px] font-medium">
              Email
            </label>
            <input
              id="email"
              v-model="form.email"
              type="email"
              placeholder="Enter your Email"
              required
              class="h-[45px] w-full rounded-md border border-[#252525] bg-[#1A1A1A] px-4 text-[11px] text-white outline-none placeholder:text-[#666666] focus:border-[#703BFF]"
            />
          </div>

          <div class="flex flex-col gap-2">
            <label for="phone" class="text-[12px] font-medium">
              Phone
            </label>
            <input
              id="phone"
              v-model="form.phone"
              type="tel"
              placeholder="Enter Phone Number"
              required
              class="h-[45px] w-full rounded-md border border-[#252525] bg-[#1A1A1A] px-4 text-[11px] text-white outline-none placeholder:text-[#666666] focus:border-[#703BFF]"
            />
          </div>

          <div class="flex flex-col gap-2">
            <label for="inquiryType" class="text-[12px] font-medium">
              Inquiry Type
            </label>
            <div class="relative">
              <select
                id="inquiryType"
                v-model="form.inquiryType"
                required
                class="h-[45px] w-full appearance-none rounded-md border border-[#252525] bg-[#1A1A1A] px-4 pr-10 text-[11px] text-white outline-none focus:border-[#703BFF]"
              >
                <option value="" disabled>Select Inquiry Type</option>
                <option v-for="type in inquiryTypes" :key="type" :value="type">
                  {{ type }}
                </option>
              </select>
              <i class="fa-solid fa-chevron-down pointer-events-none absolute right-4 top-1/2 -translate-y-1/2 text-[10px] text-[#999999]"></i>
            </div>
          </div>

          <div class="flex flex-col gap-2">
            <label for="referral" class="text-[12px] font-medium">
              How Did You Hear About Us?
            </label>
            <div class="relative">
              <select
                id="referral"
                v-model="form.referral"
                required
                class="h-[45px] w-full appearance-none rounded-md border border-[#252525] bg-[#1A1A1A] px-4 pr-10 text-[11px] text-white outline-none focus:border-[#703BFF]"
              >
                <option value="" disabled>Select</option>
                <option v-for="option in referralOptions" :key="option" :value="option">
                  {{ option }}
                </option>
              </select>
              <i class="fa-solid fa-chevron-down pointer-events-none absolute right-4 top-1/2 -translate-y-1/2 text-[10px] text-[#999999]"></i>
            </div>
          </div>

          <div class="flex flex-col gap-2 sm:col-span-2 lg:col-span-3">
            <label for="message" class="text-[12px] font-medium">
              Message
            </label>
            <textarea
              id="message"
              v-model="form.message"
              rows="5"
              placeholder="Enter your Message here..."
              required
              class="min-h-[110px] w-full resize-y rounded-md border border-[#252525] bg-[#1A1A1A] px-4 py-4 text-[11px] text-white outline-none placeholder:text-[#666666] focus:border-[#703BFF]"
            ></textarea>
          </div>

        </div>

        <div class="mt-6 flex flex-col gap-5 sm:flex-row sm:items-center sm:justify-between">

          <label class="flex cursor-pointer items-start gap-3 text-[11px] leading-relaxed text-[#999999]">
            <input
              v-model="form.agree"
              type="checkbox"
              required
              class="mt-0.5 h-4 w-4 shrink-0 accent-[#703BFF]"
            />
            <span>
              I agree with
              <NuxtLink to="" class="text-white underline underline-offset-2 hover:text-[#703BFF]">
                Terms of Use
              </NuxtLink>
              and
              <NuxtLink to="" class="text-white underline underline-offset-2 hover:text-[#703BFF]">
                Privacy Policy
              </NuxtLink>.
            </span>
          </label>

          <button
            type="submit"
            class="flex h-[43px] w-full shrink-0 items-center justify-center rounded-md bg-[#703BFF] px-6 text-[11px] font-medium text-white transition-colors hover:bg-[#5D2DDF] sm:w-fit"
          >
            Send Your Message
          </button>

        </div>
      </form>

    </div>
  </section>
</template>
