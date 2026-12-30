
<script setup>
import { ref } from 'vue'

const expandedSections = ref([])

const toggleSection = (section) => {
  if (expandedSections.value.includes(section)) {
    expandedSections.value = expandedSections.value.filter(
      item => item !== section
    )
  } else {
    expandedSections.value.push(section)
  }
}

const additionalFees = [
  {
    label: 'Property Transfer Tax',
    value: '$25,000',
    description: 'Based on the sale price and local regulations.'
  },
  {
    label: 'Legal Fees',
    value: '$3,000',
    description: 'Approximate cost for legal services, including title transfer.'
  },
  {
    label: 'Home Inspection',
    value: '$500',
    description: 'Recommended for due diligence.'
  },
  {
    label: 'Property Insurance',
    value: '$1,200',
    description: 'Annual cost for comprehensive property insurance.'
  },
  {
    label: 'Mortgage Fees',
    value: 'Varies',
    description: 'Depending on the lender and your specific details.'
  }
]

const pricingSections = [
  {
    id: 'monthly',
    title: 'Monthly Costs',
    columns: false,
    items: [
      {
        label: 'Property Taxes',
        value: '$1,250',
        description: 'Approximate monthly property tax based on the sale price and local rates.'
      },
      {
        label: 'Homeowners Association Fee',
        value: '$300',
        description: 'Monthly fee for community maintenance and security.'
      }
    ],
    more: 'Monthly costs may vary depending on local regulations, property assessments, and community policies.'
  },
  {
    id: 'initial',
    title: 'Total Initial Costs',
    columns: true,
    items: [
      {
        label: 'Listing Price',
        value: '$1,250,000'
      },
      {
        label: 'Additional Fees',
        value: '$29,700',
        description: 'Property transfer tax, legal fees, inspection, and insurance.'
      },
      {
        label: 'Down Payment',
        value: '$250,000',
        description: '20%'
      },
      {
        label: 'Mortgage Amount',
        value: '$1,000,000',
        description: 'If applicable'
      }
    ],
    more: 'Initial costs represent the estimated amount required to complete the property purchase. Actual figures may vary.'
  },
  {
    id: 'expenses',
    title: 'Monthly Expenses',
    columns: true,
    items: [
      {
        label: 'Property Taxes',
        value: '$1,250'
      },
      {
        label: 'Homeowners Association Fee',
        value: '$300'
      },
      {
        label: 'Mortgage Payment',
        value: 'Varies based on terms and interest rate',
        description: 'If applicable'
      },
      {
        label: 'Property Insurance',
        value: '$100',
        description: 'Approximate monthly cost'
      }
    ],
    more: 'Monthly expenses are estimates and may change based on insurance coverage, financing terms, and other property-related costs.'
  }
]
</script>

<template>
  <section class="w-full border-b border-[#252525] bg-[#141414] text-white">
    <div class="mx-auto w-full max-w-[1440px] px-5 py-10 sm:px-8 sm:py-12 lg:px-[5.5%] lg:py-[65px]">

      <div class="max-w-[760px]">
        <div class="mb-3 flex items-center gap-1">
          <span class="text-[13px] text-[#999999]">✦</span>
          <span class="text-[9px] text-[#666666]">✦</span>
        </div>

        <h2 class="text-[23px] font-semibold tracking-[-0.7px] sm:text-[28px] lg:text-[32px]">
          Comprehensive Pricing Details
        </h2>

        <p class="mt-3 text-[10px] leading-[1.8] text-[#999999] sm:text-[11px] lg:text-[12px]">
          At Estatein, transparency is key. We want you to have a clear understanding of all costs associated with your property investment. Below, we break down the pricing for Seaside Serenity Villa to help you make an informed decision.
        </p>
      </div>

      <div class="mt-7 flex flex-col gap-3 rounded-lg border border-[#252525] bg-[#1A1A1A] px-4 py-4 sm:mt-9 sm:flex-row sm:items-center sm:gap-7 sm:px-6">
        <h3 class="shrink-0 text-[11px] font-semibold">
          Note
        </h3>

        <p class="text-[9px] leading-[1.7] text-[#999999] sm:text-[10px]">
          The figures provided above are estimates and may vary depending on the property location and individual circumstances.
        </p>
      </div>

      <div class="mt-7 overflow-hidden rounded-lg border border-[#252525] sm:mt-9">

        <div class="grid grid-cols-1 lg:grid-cols-[0.32fr_1fr]">

          <div class="border-b border-[#252525] p-5 sm:p-6 lg:border-b-0 lg:border-r lg:p-7">
            <span class="text-[10px] text-[#999999] sm:text-[11px]">
              Listing Price
            </span>

            <p class="mt-2 text-[23px] font-semibold tracking-[-0.6px] sm:text-[26px] lg:text-[28px]">
              $1,250,000
            </p>
          </div>

          <div class="min-w-0 p-5 sm:p-6 lg:p-7">

            <div>
              <div class="flex items-center justify-between gap-3 border-b border-[#252525] pb-5">
                <h3 class="text-[13px] font-semibold sm:text-[14px]">
                  Additional Fees
                </h3>

                <button
                  type="button"
                  @click="toggleSection('fees')"
                  class="shrink-0 rounded-md border border-[#252525] bg-[#1A1A1A] px-3 py-2 text-[9px] text-white transition-colors hover:border-[#703BFF]"
                >
                  {{ expandedSections.includes('fees') ? 'Show Less' : 'Learn More' }}
                </button>
              </div>

              <div class="mt-2 grid grid-cols-1 gap-x-5 sm:grid-cols-2">
                <div
                  v-for="(fee, index) in additionalFees"
                  :key="fee.label"
                  :class="[
                    'min-w-0 py-4',
                    index < 4 ? 'border-b border-[#252525]' : 'sm:col-span-2'
                  ]"
                >
                  <p class="text-[9px] text-[#999999]">
                    {{ fee.label }}
                  </p>

                  <div class="mt-2 flex flex-wrap items-baseline gap-x-3 gap-y-1">
                    <span class="text-[14px] font-semibold">
                      {{ fee.value }}
                    </span>

                    <span class="text-[8px] leading-[1.6] text-[#777777]">
                      {{ fee.description }}
                    </span>
                  </div>
                </div>
              </div>

              <div
                v-if="expandedSections.includes('fees')"
                class="mt-4 border-t border-[#252525] pt-4"
              >
                <p class="text-[9px] leading-[1.8] text-[#999999]">
                  Additional fees are estimates and should be confirmed with the relevant legal, inspection, insurance, and lending providers before completing the purchase.
                </p>
              </div>
            </div>

            <div
              v-for="section in pricingSections"
              :key="section.id"
              class="mt-6 border-t border-[#252525] pt-6"
            >
              <div class="flex items-center justify-between gap-3 border-b border-[#252525] pb-4">
                <h3 class="text-[13px] font-semibold sm:text-[14px]">
                  {{ section.title }}
                </h3>

                <button
                  type="button"
                  @click="toggleSection(section.id)"
                  class="shrink-0 rounded-md border border-[#252525] bg-[#1A1A1A] px-3 py-2 text-[9px] text-white transition-colors hover:border-[#703BFF]"
                >
                  {{ expandedSections.includes(section.id) ? 'Show Less' : 'Learn More' }}
                </button>
              </div>

              <div
                :class="[
                  'mt-2 grid grid-cols-1',
                  section.columns ? 'sm:grid-cols-2' : 'grid-cols-1'
                ]"
              >
                <div
                  v-for="(item, index) in section.items"
                  :key="item.label"
                  :class="[
                    'min-w-0 py-4',
                    section.columns && index % 2 === 0
                      ? 'sm:border-r sm:border-[#252525] sm:pr-5'
                      : '',
                    section.columns && index % 2 === 1
                      ? 'sm:pl-5'
                      : '',
                    index < section.items.length - (section.columns ? 2 : 1)
                      ? 'border-b border-[#252525]'
                      : ''
                  ]"
                >
                  <p class="text-[9px] text-[#999999]">
                    {{ item.label }}
                  </p>

                  <div class="mt-2 flex flex-wrap items-baseline gap-x-3 gap-y-1">
                    <span class="text-[13px] font-semibold leading-[1.5]">
                      {{ item.value }}
                    </span>

                    <span
                      v-if="item.description"
                      class="text-[8px] leading-[1.6] text-[#777777]"
                    >
                      {{ item.description }}
                    </span>
                  </div>
                </div>
              </div>

              <div
                v-if="expandedSections.includes(section.id)"
                class="mt-3 border-t border-[#252525] pt-4"
              >
                <p class="text-[9px] leading-[1.8] text-[#999999]">
                  {{ section.more }}
                </p>
              </div>
            </div>

          </div>
        </div>
      </div>

    </div>
  </section>
</template>
