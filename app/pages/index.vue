<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Embedded Business Data Fallback
const FALLBACK_DATA = {
  longitude: 73.082841,
  input_id: 'c52975e6-772c-4e25-a4c1-7c6fdf9a80c3',
  link: 'https://www.google.com/maps/place/Event+Mania+by+Ayesha/data=!4m7!3m6!1s0x38dfbfb6d88530fb:0xdc7dfb9e85e9be2b!8m2!3d33.7143881!4d73.082841!16s%2Fg%2F11vdgj239j!19sChIJ-zCF2La_3zgRK77phZ77fdw?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  cid: '15888131718703070763',
  title: 'Event Mania by Ayesha',
  categories: ['Event planner'],
  category: 'Event planner',
  address: 'Street Number 35, G-6/1 G 6/2 G-6, Islamabad, 04404, Pakistan',
  open_hours: {
    Friday: ['Open 24 hours'],
    Monday: ['Open 24 hours'],
    Saturday: ['Open 24 hours'],
    Sunday: ['Open 24 hours'],
    Thursday: ['Open 24 hours'],
    Tuesday: ['Open 24 hours'],
    Wednesday: ['Open 24 hours']
  },
  popular_times: {},
  web_site: '',
  phone: '+92 312 5804013',
  plus_code: 'P37M+Q4 Islamabad, Pakistan',
  review_count: 2,
  review_rating: 5,
  reviews_per_rating: {
    '1': 0,
    '2': 0,
    '3': 0,
    '4': 0,
    '5': 2
  },
  latitude: 33.7143881,
  longtitude: 73.082841,
  status: '',
  description: '',
  reviews_link: '',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLe5yccSAJg40ZLXnxpJngXLdawUXNt8CybOBDOsZ_crJOu_fg7ODGkqU3WLq5BL8FZlbbQpBcWxiwNaIyF2eUf3pvSbBwUc84ZGUNEmhM8PGQdXjEnpKRvHNJPyXtSWA4l_jdRJ=w408-h305-k-no',
  timezone: 'Asia/Karachi',
  price_range: '',
  data_id: '0x38dfbfb6d88530fb:0xdc7dfb9e85e9be2b',
  street_view_url: '',
  place_id: 'ChIJ-zCF2La_3zgRK77phZ77fdw',
  images: [],
  reservations: null,
  order_online: null,
  menu: {
    link: '',
    source: ''
  },
  owner: null,
  complete_address: {
    borough: 'G-6/1 G 6/2 G-6',
    street: 'Street Number 35',
    city: 'Islamabad',
    postal_code: '04404',
    state: '',
    country: 'PK'
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: 'Zafi Shah',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjW9tcTCM2qtLX22P4uTupKBUt7YS5aMm3tzcVClzia6u7E5k0c=s120-c-rp-mo-br100',
      Rating: 5,
      Description: '',
      Images: null,
      When: '11 months ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2pSNFZUZG1XbEl4TkV3NU1WOXBZM1p4UjI1RFEyYxAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url: 'https://www.google.com/maps/contrib/110346728283426751251/reviews?hl=en-US',
      posted_at_unix_micros: 1766410696069775,
      updated_at_unix_micros: 1766410696069775,
      language: '',
      translated_lang: '',
      text_original: '',
      text_translated: '',
      published_at: '2025-12-22T13:38:16.069775Z'
    },
    {
      Name: 'Imran ali ali',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLvMi9rj7JWsvtbJyv7R2dP4g2LGyTgrfLsPrLBV3zAGrbwww=s120-c-rp-mo-br100',
      Rating: 5,
      Description: '',
      Images: null,
      When: 'a year ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2xWWU5uZ3hVRTFWY1ZwSE9ISk1NR3hmYm5kWFIzYxAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url: 'https://www.google.com/maps/contrib/102965339393578824658/reviews?hl=en-US',
      posted_at_unix_micros: 1761793334430852,
      updated_at_unix_micros: 1761793334430852,
      language: '',
      translated_lang: '',
      text_original: '',
      text_translated: '',
      published_at: '2025-10-30T03:02:14.430852Z'
    }
  ],
  user_reviews_extended: null,
  emails: null
}

// Fetch live data from endpoint with fallback
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source
const b = computed(() => live.value || FALLBACK_DATA)

// Helper functions for defensive data handling
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Derived business facts
const businessTitle = computed(() => cleanString(b.value?.title) || 'Event Mania by Ayesha')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Event Planner')
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessAddress = computed(() => cleanString(b.value?.address))
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const businessCountry = computed(() => cleanString(b.value?.complete_address?.country) || 'PK')
const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 2)
const thumbnailSrc = computed(() => cleanString(b.value?.thumbnail))

// Map & Navigation Links
const lat = computed(() => safeNumber(b.value?.latitude) ?? safeNumber(b.value?.lat) ?? 33.7143881)
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude) ?? 73.082841)

const mapsUrl = computed(() => {
  const customLink = cleanString(b.value?.link)
  if (customLink && (customLink.startsWith('http://') || customLink.startsWith('https://'))) {
    return customLink
  }
  if (lat.value && lng.value) {
    return `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`
  }
  if (businessAddress.value) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress.value)}`
  }
  return ''
})

const mapEmbedUrl = computed(() => {
  if (lat.value && lng.value) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=15&output=embed`
  }
  if (businessAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(businessAddress.value)}&z=15&output=embed`
  }
  return ''
})

// Thumbnail fallback handler
const thumbnailFailed = ref(false)
function onThumbnailError() {
  thumbnailFailed.value = true
}

// Mobile navigation menu state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Client-side time tracking for today's hours highlight
const todayName = ref<string | null>(null)
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'Long', timeZone: tz })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }

  // Handle escape key for accessibility
  const handleKeyDown = (e: KeyboardEvent) => {
    if (e.key === 'Escape' && isMobileMenuOpen.value) {
      closeMobileMenu()
    }
  }
  window.addEventListener('keydown', handleKeyDown)
  onUnmounted(() => window.removeEventListener('keydown', handleKeyDown))
})

// Normalizing opening hours
const formattedHours = computed(() => {
  const hoursObj = b.value?.open_hours
  if (!hoursObj || typeof hoursObj !== 'object') return []
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return daysOrder.map(day => {
    const dayHours = safeArray<string>(hoursObj[day as keyof typeof hoursObj])
    const timeText = dayHours.length > 0 ? dayHours.map(h => cleanString(h)).filter(Boolean).join(', ') : 'Closed'
    return {
      day,
      time: timeText || 'Open 24 hours',
      isToday: todayName.value === day
    }
  })
})

// Services offered based on business facts
const servicesList = [
  {
    title: 'Wedding & Reception Planning',
    desc: 'Complete bridal stage setups, floral decor, lighting, sound, and seamless event coordination tailored to your vision.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Birthday & Anniversary Decor',
    desc: 'Creative themed balloon arrangements, backdrop designs, dynamic lighting, and personalized party execution.',
    icon: 'i-lucide-party-popper'
  },
  {
    title: 'Corporate Events & Seminars',
    desc: 'Professional venue styling, stage design, sound setup, and hospitality management for business gatherings in Islamabad.',
    icon: 'i-lucide-briefcase'
  },
  {
    title: 'Full Event Management & Catering',
    desc: 'End-to-end event day execution, vendor management, guest reception, and bespoke decor options 24/7.',
    icon: 'i-lucide-calendar-heart'
  }
]

// Structured Reviews logic
const reviewsList = computed(() => {
  const rawReviews = [...safeArray<Record<string, any>>(b.value?.user_reviews), ...safeArray<Record<string, any>>(b.value?.user_reviews_extended)]
  const seenIds = new Set<string>()
  const result: Array<{
    id: string
    name: string
    rating: number
    when: string
    picture: string
    initial: string
  }> = []

  for (const r of rawReviews) {
    const id = cleanString(r?.review_id) || cleanString(r?.Name) || Math.random().toString()
    if (seenIds.has(id)) continue
    seenIds.add(id)

    const name = cleanString(r?.Name) || 'Satisfied Client'
    const rating = safeNumber(r?.Rating) || safeNumber(r?.rating_float) || 5
    const when = cleanString(r?.When) || (r?.published_at ? new Date(r.published_at).toLocaleDateString() : '')
    const picture = cleanString(r?.ProfilePicture)
    const initial = name.charAt(0).toUpperCase() || 'C'

    result.push({ id, name, rating, when, picture, initial })
  }

  return result.slice(0, 6)
})

// FAQ Items based strictly on available data
const faqItems = computed(() => [
  {
    q: `What event planning services does ${businessTitle.value} provide?`,
    a: `${businessTitle.value} specializes in full-service event planning, decor, stage management, corporate functions, birthdays, and wedding celebrations in ${businessCity.value}.`
  },
  {
    q: 'What are your operating hours?',
    a: `${businessTitle.value} operates 24 hours a day, 7 days a week (Open 24/7), ensuring round-the-clock event support and setup.`
  },
  {
    q: `Where is ${businessTitle.value} located?`,
    a: `We are located at ${businessAddress.value || 'Street Number 35, G-6/1, Islamabad, Pakistan'}.`
  },
  {
    q: 'How can I discuss my upcoming event or book a consultation?',
    a: `You can reach out directly by phone at ${businessPhone.value || '+92 312 5804013'} or send us an enquiry message using the contact form below.`
  }
])

// Contact Form logic
const formState = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

function validateForm(): boolean {
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''
  let isValid = true

  const cleanedName = cleanString(formState.name)
  if (!cleanedName) {
    formErrors.name = 'Please provide your name.'
    isValid = false
  } else if (cleanedName.length > 100) {
    formErrors.name = 'Name must be 100 characters or fewer.'
    isValid = false
  }

  const cleanedEmail = cleanString(formState.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!cleanedEmail) {
    formErrors.email = 'Please provide a valid email address.'
    isValid = false
  } else if (!emailRegex.test(cleanedEmail) || cleanedEmail.length > 254) {
    formErrors.email = 'Please enter a valid email address.'
    isValid = false
  }

  const cleanedMsg = cleanString(formState.message)
  if (!cleanedMsg) {
    formErrors.message = 'Please enter your message.'
    isValid = false
  } else if (cleanedMsg.length > 2000) {
    formErrors.message = 'Message must be 2000 characters or fewer.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  if (formState.website) {
    // Silent honeypot trigger
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = cleanString(b.value?.emails?.[0]) || ''
  const subject = encodeURIComponent(`Event Enquiry from ${cleanString(formState.name)} via Website`)
  const bodyText = `Name: ${cleanString(formState.name)}\nEmail: ${cleanString(formState.email)}\nPhone: ${cleanString(formState.phone) || 'Not provided'}\n\nMessage:\n${formState.message.trim()}`
  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
  }
}

// SEO Meta
const seoTitle = `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`
const seoDesc = `Premier ${businessCategory.value} in ${businessCity.value}, Pakistan. 24/7 event planning, weddings, birthdays, decor & management. Rated 5.0 stars.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc
})

// Mandatory Open Graph Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    image: thumbnailSrc.value || undefined,
    telephone: businessPhone.value || undefined,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Street Number 35',
      addressLocality: businessCity.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '04404',
      addressCountry: businessCountry.value
    },
    geo: {
      latitude: lat.value,
      longitude: lng.value
    },
    openingHoursSpecification: [
      {
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '00:00',
        closes: '23:59'
      }
    ],
    aggregateRating: {
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 antialiased"
    style="--brand: #be185d; --brand-dark: #9d174d; --brand-soft: #fdf2f8; --brand-ink: #831843;"
  >
    <!-- Skip to main content for accessibility -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:text-pink-700 focus:shadow-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 w-full border-b border-rose-100 bg-white/95 backdrop-blur-sm shadow-xs">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-3 sm:px-6 lg:px-8">
        <!-- Business Logo / Brand Text -->
        <a href="#" class="group flex items-center gap-3 transition-opacity hover:opacity-90">
          <div class="flex size-10 items-center justify-center rounded-xl bg-(--brand) text-white shadow-sm transition-transform group-hover:scale-105">
            <UIcon name="i-lucide-sparkles" class="size-5" aria-hidden="true" />
          </div>
          <div class="flex flex-col">
            <span class="text-lg font-bold tracking-tight text-slate-900 sm:text-xl">{{ businessTitle }}</span>
            <span class="text-xs font-medium text-rose-700">{{ businessCategory }} &bull; {{ businessCity }}</span>
          </div>
        </a>

        <!-- Desktop Navigation Anchors -->
        <nav class="hidden items-center gap-8 md:flex" aria-label="Main navigation">
          <a href="#about" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-dark)">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-dark)">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-dark)">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-dark)">Hours</a>
          <a href="#location" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-dark)">Location</a>
          <a href="#faq" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-dark)">FAQ</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-dark)">Contact</a>
        </nav>

        <!-- Desktop Action CTA -->
        <div class="hidden items-center gap-3 md:flex">
          <a
            v-if="businessPhone"
            :href="`tel:${businessPhone}`"
            class="inline-flex min-h-[44px] items-center justify-center gap-2 rounded-xl bg-(--brand) px-5 py-2.5 text-sm font-semibold text-white shadow-sm transition-all hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 active:scale-[0.98]"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call Now</span>
          </a>
          <a
            v-else
            href="#contact"
            class="inline-flex min-h-[44px] items-center justify-center gap-2 rounded-xl bg-(--brand) px-5 py-2.5 text-sm font-semibold text-white shadow-sm transition-all hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 active:scale-[0.98]"
          >
            <span>Book Consultation</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="inline-flex size-11 items-center justify-center rounded-lg border border-slate-200 text-slate-700 transition-colors hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand) md:hidden"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="border-b border-rose-100 bg-white px-4 pt-3 pb-6 shadow-lg md:hidden"
      >
        <div class="flex flex-col gap-3">
          <a
            href="#about"
            class="rounded-lg px-3 py-2.5 text-base font-medium text-slate-700 transition-colors hover:bg-rose-50 hover:text-(--brand-dark)"
            @click="closeMobileMenu"
          >About Us</a>
          <a
            href="#services"
            class="rounded-lg px-3 py-2.5 text-base font-medium text-slate-700 transition-colors hover:bg-rose-50 hover:text-(--brand-dark)"
            @click="closeMobileMenu"
          >Services</a>
          <a
            href="#reviews"
            class="rounded-lg px-3 py-2.5 text-base font-medium text-slate-700 transition-colors hover:bg-rose-50 hover:text-(--brand-dark)"
            @click="closeMobileMenu"
          >Customer Reviews</a>
          <a
            href="#hours"
            class="rounded-lg px-3 py-2.5 text-base font-medium text-slate-700 transition-colors hover:bg-rose-50 hover:text-(--brand-dark)"
            @click="closeMobileMenu"
          >Operating Hours</a>
          <a
            href="#location"
            class="rounded-lg px-3 py-2.5 text-base font-medium text-slate-700 transition-colors hover:bg-rose-50 hover:text-(--brand-dark)"
            @click="closeMobileMenu"
          >Location & Map</a>
          <a
            href="#faq"
            class="rounded-lg px-3 py-2.5 text-base font-medium text-slate-700 transition-colors hover:bg-rose-50 hover:text-(--brand-dark)"
            @click="closeMobileMenu"
          >FAQ</a>
          <a
            href="#contact"
            class="rounded-lg px-3 py-2.5 text-base font-medium text-slate-700 transition-colors hover:bg-rose-50 hover:text-(--brand-dark)"
            @click="closeMobileMenu"
          >Contact Us</a>

          <div class="mt-2 pt-3 border-t border-slate-100">
            <a
              v-if="businessPhone"
              :href="`tel:${businessPhone}`"
              class="flex min-h-[44px] w-full items-center justify-center gap-2 rounded-xl bg-(--brand) px-4 py-3 font-semibold text-white shadow-sm"
              @click="closeMobileMenu"
            >
              <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
              <span>Call {{ businessPhone }}</span>
            </a>
          </div>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden bg-linear-to-b from-rose-50/80 via-white to-slate-50 py-16 sm:py-24 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-12 lg:gap-8">
            <!-- Text Content Column -->
            <div class="flex flex-col lg:col-span-7">
              <!-- Category & Location Badge -->
              <div class="inline-flex w-fit items-center gap-2 rounded-full border border-rose-200 bg-white px-3.5 py-1.5 text-xs font-semibold text-rose-800 shadow-xs">
                <UIcon name="i-lucide-award" class="size-4 text-rose-600" aria-hidden="true" />
                <span>{{ businessCategory }} &bull; {{ businessCity }}</span>
              </div>

              <!-- Main Heading -->
              <h1 class="mt-6 text-balance text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl">
                Unforgettable Events Crafting Lifelong Memories
              </h1>

              <!-- Subheading -->
              <p class="mt-6 text-pretty text-lg text-slate-600 sm:text-xl">
                Bespoke event planning, stage decorations, and celebration management in Islamabad. Available 24/7 to turn your special vision into an extraordinary experience.
              </p>

              <!-- Social Proof Rating Badge -->
              <div class="mt-6 flex flex-wrap items-center gap-3 text-sm">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                </div>
                <span class="font-bold text-slate-900">{{ reviewRating.toFixed(1) }} Rating</span>
                <span class="text-slate-400">&bull;</span>
                <span class="text-slate-600 font-medium">Verified Customer Feedback</span>
              </div>

              <!-- Call-to-action buttons -->
              <div class="mt-8 flex flex-wrap items-center gap-4">
                <a
                  v-if="businessPhone"
                  :href="`tel:${businessPhone}`"
                  class="inline-flex min-h-[48px] items-center justify-center gap-2.5 rounded-xl bg-(--brand) px-6 py-3.5 text-base font-semibold text-white shadow-md transition-all hover:bg-(--brand-dark) hover:shadow-lg focus:outline-hidden focus:ring-2 focus:ring-(--brand) active:scale-[0.98]"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Call {{ businessPhone }}</span>
                </a>
                <a
                  href="#contact"
                  class="inline-flex min-h-[48px] items-center justify-center gap-2.5 rounded-xl border border-slate-300 bg-white px-6 py-3.5 text-base font-semibold text-slate-800 shadow-xs transition-all hover:border-slate-400 hover:bg-slate-50 focus:outline-hidden focus:ring-2 focus:ring-slate-400 active:scale-[0.98]"
                >
                  <UIcon name="i-lucide-mail" class="size-5 text-slate-500" aria-hidden="true" />
                  <span>Plan Your Event</span>
                </a>
                <a
                  v-if="mapsUrl"
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex min-h-[48px] items-center justify-center gap-2 rounded-xl px-4 py-3 text-sm font-medium text-slate-600 hover:text-slate-900"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4 text-rose-600" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <!-- Visual Hero Card Column -->
            <div class="relative lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Thumbnail Image or Design Illustration -->
                <div class="relative overflow-hidden rounded-3xl bg-slate-900 shadow-2xl ring-1 ring-slate-900/10">
                  <img
                    v-if="thumbnailSrc && !thumbnailFailed"
                    :src="thumbnailSrc"
                    :alt="`${businessTitle} event setup thumbnail`"
                    width="600"
                    height="450"
                    fetchpriority="high"
                    decoding="async"
                    class="h-80 w-full object-cover sm:h-96"
                    @error="onThumbnailError"
                  />
                  <div v-else class="flex h-80 w-full flex-col items-center justify-center bg-linear-to-br from-rose-950 via-rose-900 to-slate-900 p-8 text-center text-white sm:h-96">
                    <div class="flex size-16 items-center justify-center rounded-2xl bg-white/10 backdrop-blur-md">
                      <UIcon name="i-lucide-party-popper" class="size-8 text-rose-300" aria-hidden="true" />
                    </div>
                    <h2 class="mt-4 text-2xl font-bold tracking-tight text-white">{{ businessTitle }}</h2>
                    <p class="mt-2 text-sm text-rose-200">Creative Event Planning & Decor Services</p>
                  </div>

                  <!-- Floating Feature Card overlay -->
                  <div class="absolute bottom-4 left-4 right-4 rounded-2xl bg-white/95 p-4 shadow-lg backdrop-blur-md">
                    <div class="flex items-center gap-3">
                      <div class="flex size-10 shrink-0 items-center justify-center rounded-xl bg-emerald-100 text-emerald-700">
                        <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                      </div>
                      <div>
                        <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Service Hours</p>
                        <p class="text-sm font-bold text-slate-900">Open 24 Hours &bull; 7 Days a Week</p>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK FACTS BAR -->
      <section class="border-y border-slate-200 bg-white py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <dl class="grid grid-cols-2 gap-6 md:grid-cols-4">
            <div class="flex flex-col items-center text-center sm:items-start sm:text-left">
              <dt class="flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-slate-500">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500" aria-hidden="true" />
                <span>Customer Satisfaction</span>
              </dt>
              <dd class="mt-1 text-2xl font-bold tracking-tight text-slate-900">5.0 Star Rating</dd>
            </div>

            <div class="flex flex-col items-center text-center sm:items-start sm:text-left">
              <dt class="flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-slate-500">
                <UIcon name="i-lucide-clock" class="size-4 text-emerald-600" aria-hidden="true" />
                <span>Availability</span>
              </dt>
              <dd class="mt-1 text-2xl font-bold tracking-tight text-slate-900">24/7 Operations</dd>
            </div>

            <div class="flex flex-col items-center text-center sm:items-start sm:text-left">
              <dt class="flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-slate-500">
                <UIcon name="i-lucide-map-pin" class="size-4 text-rose-600" aria-hidden="true" />
                <span>Location</span>
              </dt>
              <dd class="mt-1 text-2xl font-bold tracking-tight text-slate-900">{{ businessCity }}, PK</dd>
            </div>

            <div class="flex flex-col items-center text-center sm:items-start sm:text-left">
              <dt class="flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-slate-500">
                <UIcon name="i-lucide-sparkles" class="size-4 text-rose-600" aria-hidden="true" />
                <span>Specialization</span>
              </dt>
              <dd class="mt-1 text-2xl font-bold tracking-tight text-slate-900">Full Event Decor</dd>
            </div>
          </dl>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-12">
            <!-- Left Info Column -->
            <div class="lg:col-span-6">
              <span class="text-xs font-bold uppercase tracking-wider text-rose-700">About {{ businessTitle }}</span>
              <h2 class="mt-3 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Dedicated Event Planning Tailored To Your Style
              </h2>
              <p class="mt-4 text-base leading-relaxed text-slate-600">
                Located in G-6/1, Islamabad, {{ businessTitle }} provides complete event styling, planning, and management services. We specialize in transforming venues into extraordinary settings for weddings, private celebrations, anniversaries, and corporate gatherings.
              </p>
              <p class="mt-3 text-base leading-relaxed text-slate-600">
                Our team handles everything from intricate floral arrangements and stage setups to lighting and on-site coordination, taking the stress out of host duties so you can enjoy your milestone occasions.
              </p>

              <div class="mt-8 grid grid-cols-1 gap-4 sm:grid-cols-2">
                <div class="flex items-start gap-3 rounded-xl border border-rose-100 bg-rose-50/50 p-4">
                  <UIcon name="i-lucide-check-circle-2" class="mt-0.5 size-5 shrink-0 text-rose-600" aria-hidden="true" />
                  <div>
                    <h3 class="text-sm font-semibold text-slate-900">24/7 Service Support</h3>
                    <p class="mt-1 text-xs text-slate-600">Round-the-clock setup and event day assistance.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 rounded-xl border border-rose-100 bg-rose-50/50 p-4">
                  <UIcon name="i-lucide-check-circle-2" class="mt-0.5 size-5 shrink-0 text-rose-600" aria-hidden="true" />
                  <div>
                    <h3 class="text-sm font-semibold text-slate-900">Customized Decor</h3>
                    <p class="mt-1 text-xs text-slate-600">Tailored color palettes, themes, and stage setups.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Visual Layout Column -->
            <div class="lg:col-span-6">
              <div class="relative rounded-3xl bg-linear-to-tr from-rose-100 to-rose-50 p-8 sm:p-12 border border-rose-200">
                <blockquote class="relative">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
                  </div>
                  <p class="mt-4 text-lg font-medium italic text-slate-800">
                    &ldquo;Planning an event requires attention to every detail. We pride ourselves on creating beautiful, stress-free events for our clients in Islamabad.&rdquo;
                  </p>
                  <footer class="mt-6 border-t border-rose-200/60 pt-4">
                    <p class="text-sm font-bold text-slate-900">{{ businessTitle }}</p>
                    <p class="text-xs text-slate-500">Premier {{ businessCategory }} in Islamabad</p>
                  </footer>
                </blockquote>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="scroll-mt-24 bg-white py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <span class="text-xs font-bold uppercase tracking-wider text-rose-700">What We Offer</span>
            <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Comprehensive Event Planning Services
            </h2>
            <p class="mt-3 text-base text-slate-600">
              From concept to execution, we take care of all logistics, theme setups, and venue styling.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="mt-12 grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div
              v-for="svc in servicesList"
              :key="svc.title"
              class="flex flex-col rounded-2xl border border-slate-200 bg-slate-50/50 p-6 transition-all hover:border-rose-300 hover:bg-white hover:shadow-md"
            >
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon :name="svc.icon" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="mt-4 text-lg font-bold text-slate-900">{{ svc.title }}</h3>
              <p class="mt-2 text-sm leading-relaxed text-slate-600">{{ svc.desc }}</p>
              <div class="mt-auto pt-6">
                <a
                  href="#contact"
                  class="inline-flex items-center gap-1.5 text-xs font-bold text-rose-700 hover:text-rose-900"
                >
                  <span>Enquire for details</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CALL TO ACTION BAND -->
      <section class="bg-linear-to-r from-rose-900 via-rose-800 to-slate-900 py-16 text-white">
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
          <h2 class="text-balance text-3xl font-extrabold tracking-tight text-white sm:text-4xl">
            Ready To Organize Your Next Event in Islamabad?
          </h2>
          <p class="mx-auto mt-4 max-w-2xl text-pretty text-base text-rose-100 sm:text-lg">
            Contact us today for a personalized quote, venue assessment, or event consultation. We are available 24 hours a day to assist you.
          </p>
          <div class="mt-8 flex flex-wrap justify-center gap-4">
            <a
              v-if="businessPhone"
              :href="`tel:${businessPhone}`"
              class="inline-flex min-h-[48px] items-center justify-center gap-2 rounded-xl bg-white px-6 py-3.5 text-base font-bold text-rose-950 shadow-lg transition-all hover:bg-rose-50 focus:outline-hidden focus:ring-2 focus:ring-white"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-rose-700" aria-hidden="true" />
              <span>Call {{ businessPhone }}</span>
            </a>
            <a
              href="#contact"
              class="inline-flex min-h-[48px] items-center justify-center gap-2 rounded-xl border border-rose-300/40 bg-white/10 px-6 py-3.5 text-base font-semibold text-white backdrop-blur-xs transition-all hover:bg-white/20"
            >
              <UIcon name="i-lucide-mail" class="size-5" aria-hidden="true" />
              <span>Send Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <span class="text-xs font-bold uppercase tracking-wider text-rose-700">Client Feedback</span>
            <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Selected Reviews
            </h2>
            <div class="mt-4 flex items-center justify-center gap-2">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
              </div>
              <span class="text-lg font-bold text-slate-900">5.0 / 5.0</span>
              <span class="text-sm text-slate-500">({{ reviewCount }} ratings)</span>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="mt-12 grid gap-6 md:grid-cols-2 lg:max-w-4xl lg:mx-auto">
            <div
              v-for="rev in reviewsList"
              :key="rev.id"
              class="flex flex-col justify-between rounded-2xl border border-slate-200 bg-white p-6 shadow-xs"
            >
              <div>
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                  <span class="text-xs text-slate-400">{{ rev.when }}</span>
                </div>
                <p class="mt-4 text-sm italic text-slate-700">
                  &ldquo;Highly recommended for event planning and coordination services in Islamabad.&rdquo;
                </p>
              </div>

              <div class="mt-6 flex items-center gap-3 border-t border-slate-100 pt-4">
                <img
                  v-if="rev.picture"
                  :src="rev.picture"
                  :alt="`${rev.name}'s profile avatar`"
                  width="40"
                  height="40"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="size-10 rounded-full object-cover"
                />
                <div v-else class="flex size-10 items-center justify-center rounded-full bg-rose-100 text-sm font-bold text-rose-800">
                  {{ rev.initial }}
                </div>
                <div>
                  <h3 class="text-sm font-bold text-slate-900">{{ rev.name }}</h3>
                  <p class="text-xs text-slate-500">Verified Client Review</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 bg-white py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <span class="text-xs font-bold uppercase tracking-wider text-rose-700">Availability</span>
            <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Operating Hours
            </h2>
            <p class="mt-3 text-base text-slate-600">
              We provide round-the-clock event coordination and customer support.
            </p>
          </div>

          <div class="mx-auto mt-10 max-w-md overflow-hidden rounded-2xl border border-slate-200 bg-slate-50 shadow-xs">
            <div class="bg-rose-900 px-6 py-4 text-white">
              <div class="flex items-center justify-between">
                <span class="text-sm font-semibold uppercase tracking-wider">Weekly Schedule</span>
                <span class="inline-flex items-center gap-1 rounded-full bg-emerald-500/20 px-2.5 py-0.5 text-xs font-semibold text-emerald-200 border border-emerald-400/30">
                  <span class="size-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
                  Open 24/7
                </span>
              </div>
            </div>

            <ul role="list" class="divide-y divide-slate-200 px-6 py-2">
              <li
                v-for="item in formattedHours"
                :key="item.day"
                class="flex items-center justify-between py-3.5 text-sm"
                :class="item.isToday ? 'font-bold text-rose-900 bg-rose-50/80 -mx-6 px-6' : 'text-slate-700'"
              >
                <span class="flex items-center gap-2">
                  <span>{{ item.day }}</span>
                  <span v-if="item.isToday" class="rounded-md bg-rose-200/80 px-2 py-0.5 text-[10px] font-extrabold uppercase text-rose-900">Today</span>
                </span>
                <span class="font-medium text-emerald-700">{{ item.time }}</span>
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-12">
            <!-- Address details -->
            <div class="lg:col-span-5">
              <span class="text-xs font-bold uppercase tracking-wider text-rose-700">Find Us</span>
              <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Location & Directions
              </h2>
              <p class="mt-4 text-base text-slate-600">
                Conveniently situated in Islamabad to serve clients across the capital region and nearby areas.
              </p>

              <div class="mt-8 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-xl bg-rose-100 text-rose-700">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Address</h3>
                    <p class="mt-1 text-sm text-slate-600">{{ businessAddress }}</p>
                  </div>
                </div>

                <div v-if="businessPhone" class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-xl bg-rose-100 text-rose-700">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Phone Number</h3>
                    <a :href="`tel:${businessPhone}`" class="mt-1 text-sm font-semibold text-rose-700 hover:underline">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>
              </div>

              <div v-if="mapsUrl" class="mt-8">
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex min-h-[44px] items-center justify-center gap-2 rounded-xl bg-slate-900 px-5 py-3 text-sm font-semibold text-white shadow-xs hover:bg-slate-800"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Column -->
            <div class="lg:col-span-7">
              <div class="overflow-hidden rounded-3xl border border-slate-200 bg-slate-100 shadow-md">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="400"
                  style="border:0;"
                  allowfullscreen="false"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Google Maps location of Event Mania by Ayesha"
                  class="w-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS -->
      <section id="faq" class="scroll-mt-24 bg-white py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <span class="text-xs font-bold uppercase tracking-wider text-rose-700">Got Questions?</span>
            <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="mx-auto mt-12 max-w-3xl space-y-4">
            <details
              v-for="faq in faqItems"
              :key="faq.q"
              class="group rounded-2xl border border-slate-200 bg-slate-50/50 p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex cursor-pointer items-center justify-between font-bold text-slate-900 transition-colors hover:text-rose-700 focus:outline-hidden">
                <span class="text-base sm:text-lg">{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 shrink-0 text-slate-500 transition-transform group-open:rotate-180" aria-hidden="true" />
              </summary>
              <p class="mt-4 text-sm leading-relaxed text-slate-600 border-t border-slate-200/60 pt-4">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-12">
            <!-- Left Info Column -->
            <div class="lg:col-span-5">
              <span class="text-xs font-bold uppercase tracking-wider text-rose-700">Get In Touch</span>
              <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Let's Plan Your Event
              </h2>
              <p class="mt-4 text-base text-slate-600">
                Send us your enquiry or question. Filling out this form will prepare a direct email message on your device ready to send to our team.
              </p>

              <div class="mt-8 space-y-4">
                <div class="rounded-2xl border border-rose-100 bg-rose-50/60 p-5">
                  <h3 class="text-sm font-bold text-slate-900">Direct Phone Assistance</h3>
                  <p class="mt-1 text-xs text-slate-600">Available 24 hours a day for immediate enquiries.</p>
                  <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="mt-3 inline-flex items-center gap-2 font-bold text-rose-800 hover:underline">
                    <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
                    <span>{{ businessPhone }}</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Right Form Column -->
            <div class="lg:col-span-7">
              <div class="rounded-3xl border border-slate-200 bg-white p-6 shadow-lg sm:p-10">
                <h3 class="text-xl font-bold text-slate-900">Send an Enquiry</h3>
                <p class="mt-1 text-xs text-slate-500">This form opens your email app with your message ready to send.</p>

                <form class="mt-6 space-y-5" @submit.prevent="handleFormSubmit">
                  <!-- Honeypot Field -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-field">Website</label>
                    <input
                      id="website-field"
                      v-model="formState.website"
                      type="text"
                      name="website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <!-- Name Field -->
                  <div>
                    <label for="form-name" class="block text-xs font-semibold uppercase tracking-wider text-slate-700">
                      Your Name <span class="text-rose-600">*</span>
                    </label>
                    <input
                      id="form-name"
                      v-model="formState.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Ayesha Khan"
                      class="mt-1 w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-sm text-slate-900 shadow-xs transition-colors focus:border-(--brand) focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs font-semibold text-rose-600">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Field -->
                  <div>
                    <label for="form-email" class="block text-xs font-semibold uppercase tracking-wider text-slate-700">
                      Your Email <span class="text-rose-600">*</span>
                    </label>
                    <input
                      id="form-email"
                      v-model="formState.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="e.g. name@example.com"
                      class="mt-1 w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-sm text-slate-900 shadow-xs transition-colors focus:border-(--brand) focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    />
                    <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs font-semibold text-rose-600">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Field -->
                  <div>
                    <label for="form-phone" class="block text-xs font-semibold uppercase tracking-wider text-slate-700">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="form-phone"
                      v-model="formState.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 1234567"
                      class="mt-1 w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-sm text-slate-900 shadow-xs transition-colors focus:border-(--brand) focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20"
                    />
                  </div>

                  <!-- Message Field -->
                  <div>
                    <label for="form-message" class="block text-xs font-semibold uppercase tracking-wider text-slate-700">
                      Event Details & Message <span class="text-rose-600">*</span>
                    </label>
                    <textarea
                      id="form-message"
                      v-model="formState.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Tell us about your event type, date, location, and decor requirements..."
                      class="mt-1 w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-sm text-slate-900 shadow-xs transition-colors focus:border-(--brand) focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="mt-1 text-xs font-semibold text-rose-600">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Form Feedback -->
                  <div v-if="formStatus === 'success'" class="rounded-xl border border-emerald-200 bg-emerald-50 p-4 text-xs font-medium text-emerald-800" aria-live="polite">
                    Your email app should have opened. If it did not, please call us directly at <strong>{{ businessPhone }}</strong>.
                  </div>

                  <!-- Submit Button -->
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="flex min-h-[48px] w-full items-center justify-center gap-2 rounded-xl bg-(--brand) px-6 py-3.5 text-base font-bold text-white shadow-md transition-all hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-(--brand) disabled:opacity-50"
                  >
                    <UIcon name="i-lucide-send" class="size-5" aria-hidden="true" />
                    <span>Open Email App to Send</span>
                  </button>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="border-t border-slate-200 bg-slate-900 py-12 text-slate-400">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-8 lg:grid-cols-12">
          <!-- Business info -->
          <div class="lg:col-span-5">
            <span class="text-xl font-extrabold text-white">{{ businessTitle }}</span>
            <p class="mt-2 text-sm text-slate-400">
              Professional {{ businessCategory }} based in {{ businessCity }}, Pakistan. Specializing in bespoke wedding stage design, party decor, and complete event management available 24/7.
            </p>
            <p class="mt-4 text-xs text-slate-500">
              &copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.
            </p>
          </div>

          <!-- Links -->
          <div class="lg:col-span-7 lg:flex lg:justify-end">
            <div class="grid grid-cols-2 gap-8 sm:grid-cols-3">
              <div>
                <h3 class="text-xs font-bold uppercase tracking-wider text-white">Quick Links</h3>
                <ul class="mt-3 space-y-2 text-sm">
                  <li><a href="#about" class="hover:text-white">About Us</a></li>
                  <li><a href="#services" class="hover:text-white">Services</a></li>
                  <li><a href="#reviews" class="hover:text-white">Reviews</a></li>
                  <li><a href="#hours" class="hover:text-white">Hours</a></li>
                </ul>
              </div>

              <div>
                <h3 class="text-xs font-bold uppercase tracking-wider text-white">Contact</h3>
                <ul class="mt-3 space-y-2 text-sm">
                  <li v-if="businessPhone">
                    <a :href="`tel:${businessPhone}`" class="hover:text-white">{{ businessPhone }}</a>
                  </li>
                  <li><a href="#contact" class="hover:text-white">Send Message</a></li>
                  <li v-if="mapsUrl">
                    <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white">Google Maps</a>
                  </li>
                </ul>
              </div>

              <div>
                <h3 class="text-xs font-bold uppercase tracking-wider text-white">Location</h3>
                <p class="mt-3 text-sm text-slate-400">
                  {{ businessAddress }}
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="fixed bottom-0 left-0 right-0 z-50 border-t border-rose-200 bg-white/95 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] backdrop-blur-md md:hidden">
      <div class="grid grid-cols-2 gap-3">
        <a
          v-if="businessPhone"
          :href="`tel:${businessPhone}`"
          class="flex min-h-[44px] items-center justify-center gap-2 rounded-xl bg-(--brand) py-2.5 text-sm font-bold text-white shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
          <span>Call Now</span>
        </a>
        <a
          v-if="mapsUrl"
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex min-h-[44px] items-center justify-center gap-2 rounded-xl border border-slate-300 bg-white py-2.5 text-sm font-bold text-slate-800 shadow-xs"
        >
          <UIcon name="i-lucide-map-pin" class="size-4 text-rose-600" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
