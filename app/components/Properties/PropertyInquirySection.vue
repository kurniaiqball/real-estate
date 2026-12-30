
<script setup>
import { ref } from 'vue'

const form = ref({
  firstName: '',
  lastName: '',
  email: '',
  phone: '',
  location: '',
  propertyType: '',
  bathrooms: '',
  bedrooms: '',
  budget: '',
  contactMethod: 'phone',
  message: '',
  agree: false
})

const handleSubmit = () => {
  if (!form.value.agree) return

  console.log('Property inquiry:', form.value)
}
</script>

<template>
  <section class="w-full border-b border-[#262626] bg-[#141414] text-white">
    <div class="mx-auto w-full max-w-[1440px] px-5 py-12 sm:px-8 sm:py-14 lg:px-[5.5%] lg:py-[75px]">
      <div class="max-w-[850px]">
        <img
          src="/assets/icon/sparkle.svg"
          alt=""
          class="mb-3 h-5 w-5 object-contain"
        />

        <h2 class="text-[25px] font-semibold tracking-[-0.8px] sm:text-[32px] lg:text-[36px]">
          Let's Make it Happen
        </h2>

        <p class="mt-3 text-[11px] leading-[1.7] text-[#999999] sm:mt-4 sm:text-[12px] sm:leading-[1.8]">
          Ready to take the first step toward your dream property? Fill out the form below, and our real estate wizards will work their magic to find your perfect match. Don't wait! let's embark on this exciting journey together.
        </p>
      </div>

      <form
        @submit.prevent="handleSubmit"
        class="mt-8 rounded-xl border border-[#262626] bg-[#141414] p-5 sm:mt-10 sm:p-7 lg:mt-10 lg:p-9"
      >
        <div class="grid grid-cols-1 gap-x-5 gap-y-5 sm:grid-cols-2 lg:grid-cols-4 lg:gap-x-6 lg:gap-y-7">
          <div>
            <label for="firstName" class="mb-2 block text-[10px] font-medium sm:text-[11px] lg:mb-2.5 lg:text-[12px]">
              First Name
            </label>
            <input
              id="firstName"
              v-model="form.firstName"
              type="text"
              placeholder="Enter First Name"
              required
              class="h-[42px] w-full rounded-md border border-[#262626] bg-[#1A1A1A] px-3 text-[10px] text-white outline-none transition-colors placeholder:text-[#666666] focus:border-[#703BFF] lg:h-[48px] lg:px-4 lg:text-[12px]"
            />
          </div>

          <div>
            <label for="lastName" class="mb-2 block text-[10px] font-medium sm:text-[11px] lg:mb-2.5 lg:text-[12px]">
              Last Name
            </label>
            <input
              id="lastName"
              v-model="form.lastName"
              type="text"
              placeholder="Enter Last Name"
              required
              class="h-[42px] w-full rounded-md border border-[#262626] bg-[#1A1A1A] px-3 text-[10px] text-white outline-none transition-colors placeholder:text-[#666666] focus:border-[#703BFF] lg:h-[48px] lg:px-4 lg:text-[12px]"
            />
          </div>

          <div>
            <label for="email" class="mb-2 block text-[10px] font-medium sm:text-[11px] lg:mb-2.5 lg:text-[12px]">
              Email
            </label>
            <input
              id="email"
              v-model="form.email"
              type="email"
              placeholder="Enter your Email"
              required
              class="h-[42px] w-full rounded-md border border-[#262626] bg-[#1A1A1A] px-3 text-[10px] text-white outline-none transition-colors placeholder:text-[#666666] focus:border-[#703BFF] lg:h-[48px] lg:px-4 lg:text-[12px]"
            />
          </div>

          <div>
            <label for="phone" class="mb-2 block text-[10px] font-medium sm:text-[11px] lg:mb-2.5 lg:text-[12px]">
              Phone
            </label>
            <input
              id="phone"
              v-model="form.phone"
              type="tel"
              placeholder="Enter Phone Number"
              required
              class="h-[42px] w-full rounded-md border border-[#262626] bg-[#1A1A1A] px-3 text-[10px] text-white outline-none transition-colors placeholder:text-[#666666] focus:border-[#703BFF] lg:h-[48px] lg:px-4 lg:text-[12px]"
            />
          </div>

          <div>
            <label for="location" class="mb-2 block text-[10px] font-medium sm:text-[11px] lg:mb-2.5 lg:text-[12px]">
              Preferred Location
            </label>
            <div class="relative">
              <select
                id="location"
                v-model="form.location"
                required
                class="h-[42px] w-full appearance-none rounded-md border border-[#262626] bg-[#1A1A1A] px-3 pr-8 text-[10px] text-[#999999] outline-none focus:border-[#703BFF] lg:h-[48px] lg:px-4 lg:pr-9 lg:text-[12px]"
              >
                <option value="" disabled>Select Location</option>
                <option value="New York">New York</option>
                <option value="Los Angeles">Los Angeles</option>
                <option value="Chicago">Chicago</option>
                <option value="Miami">Miami</option>
                <option value="San Francisco">San Francisco</option>
              </select>
              <i class="fa-solid fa-chevron-down pointer-events-none absolute right-3 top-1/2 -translate-y-1/2 text-[9px] text-[#999999] lg:text-[11px]"></i>
            </div>
          </div>

          <div>
            <label for="propertyType" class="mb-2 block text-[10px] font-medium sm:text-[11px] lg:mb-2.5 lg:text-[12px]">
              Property Type
            </label>
            <div class="relative">
              <select
                id="propertyType"
                v-model="form.propertyType"
                required
                class="h-[42px] w-full appearance-none rounded-md border border-[#262626] bg-[#1A1A1A] px-3 pr-8 text-[10px] text-[#999999] outline-none focus:border-[#703BFF] lg:h-[48px] lg:px-4 lg:pr-9 lg:text-[12px]"
              >
                <option value="" disabled>Select Property Type</option>
                <option value="Apartment">Apartment</option>
                <option value="Villa">Villa</option>
                <option value="Townhouse">Townhouse</option>
                <option value="Penthouse">Penthouse</option>
                <option value="Commercial">Commercial</option>
              </select>
              <i class="fa-solid fa-chevron-down pointer-events-none absolute right-3 top-1/2 -translate-y-1/2 text-[9px] text-[#999999] lg:text-[11px]"></i>
            </div>
          </div>

          <div>
            <label for="bathrooms" class="mb-2 block text-[10px] font-medium sm:text-[11px] lg:mb-2.5 lg:text-[12px]">
              No. of Bathrooms
            </label>
            <div class="relative">
              <select
                id="bathrooms"
                v-model="form.bathrooms"
                required
                class="h-[42px] w-full appearance-none rounded-md border border-[#262626] bg-[#1A1A1A] px-3 pr-8 text-[10px] text-[#999999] outline-none focus:border-[#703BFF] lg:h-[48px] lg:px-4 lg:pr-9 lg:text-[12px]"
              >
                <option value="" disabled>Select no. of Bathrooms</option>
                <option value="1">1 Bathroom</option>
                <option value="2">2 Bathrooms</option>
                <option value="3">3 Bathrooms</option>
                <option value="4">4 Bathrooms</option>
                <option value="5+">5+ Bathrooms</option>
              </select>
              <i class="fa-solid fa-chevron-down pointer-events-none absolute right-3 top-1/2 -translate-y-1/2 text-[9px] text-[#999999] lg:text-[11px]"></i>
            </div>
          </div>

          <div>
            <label for="bedrooms" class="mb-2 block text-[10px] font-medium sm:text-[11px] lg:mb-2.5 lg:text-[12px]">
              No. of Bedrooms
            </label>
            <div class="relative">
              <select
                id="bedrooms"
                v-model="form.bedrooms"
                required
                class="h-[42px] w-full appearance-none rounded-md border border-[#262626] bg-[#1A1A1A] px-3 pr-8 text-[10px] text-[#999999] outline-none focus:border-[#703BFF] lg:h-[48px] lg:px-4 lg:pr-9 lg:text-[12px]"
              >
                <option value="" disabled>Select no. of Bedrooms</option>
                <option value="1">1 Bedroom</option>
                <option value="2">2 Bedrooms</option>
                <option value="3">3 Bedrooms</option>
                <option value="4">4 Bedrooms</option>
                <option value="5+">5+ Bedrooms</option>
              </select>
              <i class="fa-solid fa-chevron-down pointer-events-none absolute right-3 top-1/2 -translate-y-1/2 text-[9px] text-[#999999] lg:text-[11px]"></i>
            </div>
          </div>

          <div class="sm:col-span-2">
            <label for="budget" class="mb-2 block text-[10px] font-medium sm:text-[11px] lg:mb-2.5 lg:text-[12px]">
              Budget
            </label>
            <div class="relative">
              <select
                id="budget"
                v-model="form.budget"
                required
                class="h-[42px] w-full appearance-none rounded-md border border-[#262626] bg-[#1A1A1A] px-3 pr-8 text-[10px] text-[#999999] outline-none focus:border-[#703BFF] lg:h-[48px] lg:px-4 lg:pr-9 lg:text-[12px]"
              >
                <option value="" disabled>Select Budget</option>
                <option value="Below $300,000">Below $300,000</option>
                <option value="$300,000 - $500,000">$300,000 - $500,000</option>
                <option value="$500,000 - $750,000">$500,000 - $750,000</option>
                <option value="$750,000 - $1,000,000">$750,000 - $1,000,000</option>
                <option value="Above $1,000,000">Above $1,000,000</option>
              </select>
              <i class="fa-solid fa-chevron-down pointer-events-none absolute right-3 top-1/2 -translate-y-1/2 text-[9px] text-[#999999] lg:text-[11px]"></i>
            </div>
          </div>

          <div class="sm:col-span-2">
            <label class="mb-2 block text-[10px] font-medium sm:text-[11px] lg:mb-2.5 lg:text-[12px]">
              Preferred Contact Method
            </label>

            <div class="grid grid-cols-2 gap-2 lg:gap-3">
              <label class="flex h-[42px] min-w-0 cursor-pointer items-center gap-2 rounded-md border border-[#262626] bg-[#1A1A1A] px-3 transition-colors hover:border-[#703BFF] lg:h-[48px] lg:gap-3 lg:px-4">
                <i class="fa-solid fa-phone shrink-0 text-[11px] text-white lg:text-[13px]"></i>
                <span class="truncate text-[9px] text-[#999999] lg:text-[11px]">
                  Enter Your Number
                </span>
                <input
                  v-model="form.contactMethod"
                  type="radio"
                  value="phone"
                  class="ml-auto h-[9px] w-[9px] shrink-0 appearance-none rounded-full border border-[#703BFF] checked:border-[#703BFF] checked:bg-[#703BFF] lg:h-[11px] lg:w-[11px]"
                />
              </label>

              <label class="flex h-[42px] min-w-0 cursor-pointer items-center gap-2 rounded-md border border-[#262626] bg-[#1A1A1A] px-3 transition-colors hover:border-[#703BFF] lg:h-[48px] lg:gap-3 lg:px-4">
                <i class="fa-solid fa-envelope shrink-0 text-[11px] text-white lg:text-[13px]"></i>
                <span class="truncate text-[9px] text-[#999999] lg:text-[11px]">
                  Enter Your Email
                </span>
                <input
                  v-model="form.contactMethod"
                  type="radio"
                  value="email"
                  class="ml-auto h-[9px] w-[9px] shrink-0 appearance-none rounded-full border border-[#703BFF] checked:border-[#703BFF] checked:bg-[#703BFF] lg:h-[11px] lg:w-[11px]"
                />
              </label>
            </div>
          </div>

          <div class="sm:col-span-2 lg:col-span-4">
            <label for="message" class="mb-2 block text-[10px] font-medium sm:text-[11px] lg:mb-2.5 lg:text-[12px]">
              Message
            </label>
            <textarea
              id="message"
              v-model="form.message"
              rows="4"
              placeholder="Enter your Message here..."
              required
              class="min-h-[110px] w-full resize-y rounded-md border border-[#262626] bg-[#1A1A1A] px-3 py-3 text-[10px] leading-[1.7] text-white outline-none placeholder:text-[#666666] focus:border-[#703BFF] lg:min-h-[135px] lg:px-4 lg:py-4 lg:text-[12px]"
            ></textarea>
          </div>
        </div>

        <div class="mt-5 flex flex-col gap-5 sm:flex-row sm:items-center sm:justify-between lg:mt-7">
          <label class="flex cursor-pointer items-start gap-2 text-[9px] text-[#999999] sm:items-center sm:text-[10px] lg:text-[11px]">
            <input
              v-model="form.agree"
              type="checkbox"
              required
              class="mt-0.5 h-3 w-3 shrink-0 accent-[#703BFF] sm:mt-0 lg:h-4 lg:w-4"
            />
            <span>
              I agree with
              <NuxtLink to="/terms" class="text-white underline underline-offset-2">
                Terms of Use
              </NuxtLink>
              and
              <NuxtLink to="/privacy" class="text-white underline underline-offset-2">
                Privacy Policy
              </NuxtLink>
            </span>
          </label>

          <button
            type="submit"
            class="flex min-h-[42px] w-full items-center justify-center rounded-md bg-[#703BFF] px-6 text-[10px] font-medium text-white transition-colors hover:bg-[#5E2BE0] sm:w-auto sm:min-w-[140px] lg:min-h-[48px] lg:min-w-[165px] lg:text-[12px]"
          >
            Send Your Message
          </button>
        </div>
      </form>
    </div>
  </section>
</template>
