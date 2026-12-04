<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "Event Mania by Ayesha",
  category: "Event planner",
  categories: ["Event planner"],
  address: "Street Number 35, G-6/1 G 6/2 G-6, Islamabad, 04404, Pakistan",
  complete_address: {
    borough: "G-6/1 G 6/2 G-6",
    street: "Street Number 35",
    city: "Islamabad",
    postal_code: "04404",
    state: "",
    country: "PK"
  },
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  phone: "+92 312 5804013",
  review_count: 2,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 2
  },
  latitude: 33.7143881,
  longitude: 73.082841,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe5yccSAJg40ZLXnxpJngXLdawUXNt8CybOBDOsZ_crJOu_fg7ODGkqU3WLq5BL8FZlbbQpBcWxiwNaIyF2eUf3pvSbBwUc84ZGUNEmhM8PGQdXjEnpKRvHNJPyXtSWA4l_jdRJ=w408-h305-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJ-zCF2La_3zgRK77phZ77fdw",
  link: "https://www.google.com/maps/place/Event+Mania+by+Ayesha/data=!4m7!3m6!1s0x38dfbfb6d88530fb:0xdc7dfb9e85e9be2b!8m2!3d33.7143881!4d73.082841!16s%2Fg%2F11vdgj239j!19sChIJ-zCF2La_3zgRK77phZ77fdw?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  user_reviews: [
    {
      Name: "Zafi Shah",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW9tcTCM2qtLX22P4uTupKBUt7YS5aMm3tzcVClzia6u7E5k0c=s120-c-rp-mo-br100",
      Rating: 5,
      published_at: "2025-12-22T13:38:16.069775Z"
    },
    {
      Name: "Imran ali ali",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLvMi9rj7JWsvtbJyv7R2dP4g2LGyTgrfLsPrLBV3zAGrbwww=s120-c-rp-mo-br100",
      Rating: 5,
      published_at: "2025-10-30T03:02:14.430852Z"
    }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category} in ${business.complete_address.city}`,
  description: `${business.title} provides professional event planning services in ${business.complete_address.city}, Pakistan (${business.complete_address.borough}). Rated 5.0 stars on Google. Open 24/7.`,
  ogTitle: `${business.title} | ${business.category} in ${business.complete_address.city}`,
  ogDescription: `${business.title} provides professional event planning services in ${business.complete_address.city}, Pakistan (${business.complete_address.borough}). Rated 5.0 stars on Google. Open 24/7.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | ${business.category} in ${business.complete_address.city}`,
  twitterDescription: `${business.title} provides professional event planning services in ${business.complete_address.city}, Pakistan (${business.complete_address.borough}). Rated 5.0 stars on Google. Open 24/7.`,
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth',
  },
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    category: business.category,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    },
  })
])

const isMobileMenuOpen = ref(false)
const currentDayName = ref<string | null>(null)
const imageError = ref(false)

const cleanedPhone = computed(() => {
  return business.phone.replace(/[^\d+]/g, '')
})

const formattedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
    'Pakistan'
  ].filter(Boolean)
  return parts.join(', ')
})

const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
    if (business.place_id) {
      url += `&destination_place_id=${business.place_id}`
    }
    return url
  }
  return business.link || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(formattedAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return ''
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const hoursList = computed(() => {
  return daysOrder.map(day => {
    const dayHours = business.open_hours[day as keyof typeof business.open_hours]
    const hoursText = dayHours && dayHours.length > 0 ? dayHours.join(', ') : 'Closed'
    return {
      day,
      hours: hoursText,
      isClosed: hoursText.toLowerCase().includes('closed')
    }
  })
})

const ratingDistribution = computed(() => {
  const total = business.review_count || 1
  return [5, 4, 3, 2, 1].map(stars => {
    const count = business.reviews_per_rating[stars.toString() as keyof typeof business.reviews_per_rating] || 0
    const percentage = Math.round((count / total) * 100)
    return { stars, count, percentage }
  })
})

const formatDate = (isoString: string) => {
  if (!isoString) return ''
  try {
    const date = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(date)
  } catch {
    return ''
  }
}

const handleKeyDown = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    isMobileMenuOpen.value = false
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
  try {
    currentDayName.value = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone || 'Asia/Karachi'
    }).format(new Date())
  } catch {
    currentDayName.value = null
  }
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})
</script>

<template>
  <div
    class="min-h-dvh bg-white text-gray-900 font-sans antialiased selection:bg-rose-100 selection:text-rose-900"
    :style="{
      '--brand': '#e11d48',
      '--brand-dark': '#be123c',
      '--brand-soft': '#fff1f2',
      '--brand-ink': '#9f1239'
    }"
  >
    <!-- Accessibility Skip Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-3 focus:bg-white focus:text-rose-900 focus:ring-2 focus:ring-(--brand) focus:outline-hidden shadow-lg rounded-lg font-medium text-sm"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          <a
            href="#"
            class="group flex items-center gap-3 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-lg p-1"
          >
            <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-serif font-bold text-xl group-hover:scale-105 transition-transform motion-reduce:transition-none">
              E
            </div>
            <div class="flex flex-col">
              <span class="font-serif font-bold text-lg text-gray-900 leading-tight">
                {{ business.title }}
              </span>
              <span class="text-xs text-gray-500 font-medium tracking-wide uppercase">
                {{ business.category }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
            <a
              href="#about"
              class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md px-2 py-1"
            >
              About
            </a>
            <a
              href="#services"
              class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md px-2 py-1"
            >
              Services
            </a>
            <a
              href="#reviews"
              class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md px-2 py-1"
            >
              Reviews
            </a>
            <a
              href="#hours"
              class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md px-2 py-1"
            >
              Hours
            </a>
            <a
              href="#location"
              class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md px-2 py-1"
            >
              Location
            </a>
            <a
              href="#contact"
              class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md px-2 py-1"
            >
              Contact
            </a>
          </nav>

          <!-- Header CTA -->
          <div class="hidden md:flex items-center gap-3">
            <a
              :href="`tel:${cleanedPhone}`"
              class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-xs transition-all motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) min-h-[44px]"
            >
              <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
              <span>Call {{ business.phone }}</span>
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <div class="flex md:hidden items-center gap-2">
            <a
              :href="`tel:${cleanedPhone}`"
              class="p-2.5 rounded-lg bg-(--brand-soft) text-(--brand-ink) hover:bg-rose-100 transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) min-h-[44px] min-w-[44px] flex items-center justify-center"
              aria-label="Call business"
            >
              <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
            </a>
            <button
              type="button"
              class="p-2.5 rounded-lg text-gray-700 hover:bg-gray-100 transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) min-h-[44px] min-w-[44px] flex items-center justify-center"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle navigation menu"
              @click="isMobileMenuOpen = !isMobileMenuOpen"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6 shrink-0" aria-hidden="true" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <nav class="flex flex-col space-y-1" aria-label="Mobile Navigation">
          <a
            href="#about"
            class="px-3 py-2.5 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-(--brand-ink) transition-colors"
            @click="isMobileMenuOpen = false"
          >
            About
          </a>
          <a
            href="#services"
            class="px-3 py-2.5 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-(--brand-ink) transition-colors"
            @click="isMobileMenuOpen = false"
          >
            Services
          </a>
          <a
            href="#reviews"
            class="px-3 py-2.5 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-(--brand-ink) transition-colors"
            @click="isMobileMenuOpen = false"
          >
            Reviews
          </a>
          <a
            href="#hours"
            class="px-3 py-2.5 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-(--brand-ink) transition-colors"
            @click="isMobileMenuOpen = false"
          >
            Hours
          </a>
          <a
            href="#location"
            class="px-3 py-2.5 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-(--brand-ink) transition-colors"
            @click="isMobileMenuOpen = false"
          >
            Location
          </a>
          <a
            href="#contact"
            class="px-3 py-2.5 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-(--brand-ink) transition-colors"
            @click="isMobileMenuOpen = false"
          >
            Contact
          </a>
        </nav>
        <div class="pt-2">
          <a
            :href="`tel:${cleanedPhone}`"
            class="w-full flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-base shadow-xs min-h-[44px]"
            @click="isMobileMenuOpen = false"
          >
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-16 lg:pt-20 lg:pb-28 bg-linear-to-b from-rose-50/40 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white border border-rose-100 shadow-xs text-xs font-semibold text-gray-700">
                <div class="flex items-center text-amber-400">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400 shrink-0" aria-hidden="true" />
                </div>
                <span class="text-gray-900 font-bold">{{ business.review_rating }}.0</span>
                <span class="text-gray-400">•</span>
                <span class="text-gray-600">{{ business.review_count }} verified Google reviews</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-gray-900 tracking-tight leading-[1.15]">
                {{ business.title }}
              </h1>

              <!-- Subtitle -->
              <p class="text-lg sm:text-xl text-gray-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Professional event planner in {{ business.complete_address.city }}, Pakistan ({{ business.complete_address.borough }}). Operating 24/7 to design, coordinate, and execute your events seamlessly.
              </p>

              <!-- Hero Actions -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  :href="`tel:${cleanedPhone}`"
                  class="inline-flex items-center justify-center gap-3 px-7 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-sm transition-all motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) min-h-[44px]"
                >
                  <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call {{ business.phone }}</span>
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white hover:bg-gray-50 border border-gray-200 text-gray-800 font-semibold text-base shadow-xs transition-all motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-gray-400 min-h-[44px]"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Quick Meta Info -->
              <div class="pt-4 flex flex-wrap items-center gap-y-2 gap-x-6 text-xs text-gray-500 border-t border-gray-100">
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-clock" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                  <span>Open 24 Hours Daily</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                  <span>{{ business.complete_address.borough }}, {{ business.complete_address.city }}</span>
                </div>
              </div>
            </div>

            <!-- Hero Visual / Framed Image -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md">
                <div class="absolute -inset-1.5 rounded-3xl bg-linear-to-r from-rose-200 to-amber-100 blur-lg opacity-70"></div>
                <div class="relative bg-white p-3 rounded-2xl shadow-xl border border-gray-100">
                  <img
                    v-if="!imageError && business.thumbnail"
                    :src="business.thumbnail"
                    :alt="`${business.title} - ${business.category}`"
                    width="408"
                    height="305"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    class="w-full h-auto rounded-xl object-cover aspect-4/3"
                    @error="imageError = true"
                  />
                  <!-- Fallback Card if image fails or unavailable -->
                  <div v-else class="w-full aspect-4/3 rounded-xl bg-gradient-to-br from-rose-50 to-rose-100 p-8 flex flex-col items-center justify-center text-center">
                    <div class="size-16 rounded-full bg-white shadow-xs flex items-center justify-center mb-4 text-(--brand-ink)">
                      <UIcon name="i-lucide-calendar" class="size-8 shrink-0" aria-hidden="true" />
                    </div>
                    <h3 class="font-serif font-bold text-xl text-gray-900 mb-1">
                      {{ business.title }}
                    </h3>
                    <p class="text-xs text-gray-600 font-medium">
                      Event Planning Services in Islamabad
                    </p>
                  </div>

                  <div class="mt-3 p-3 bg-rose-50/60 rounded-xl flex items-center justify-between text-xs font-medium text-gray-700">
                    <span class="flex items-center gap-1.5">
                      <span class="size-2 rounded-full bg-emerald-500 animate-pulse"></span>
                      Available 24/7 for Enquiries
                    </span>
                    <span class="text-(--brand-ink) font-semibold">{{ business.complete_address.city }}</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="py-6 bg-white border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-gray-50/80 border border-gray-100">
              <div class="text-2xl font-serif font-bold text-gray-900">5.0 / 5.0</div>
              <div class="text-xs text-gray-500 font-medium mt-0.5">Google Rating</div>
            </div>
            <div class="p-4 rounded-xl bg-gray-50/80 border border-gray-100">
              <div class="text-2xl font-serif font-bold text-gray-900">24 / 7</div>
              <div class="text-xs text-gray-500 font-medium mt-0.5">Operating Hours</div>
            </div>
            <div class="p-4 rounded-xl bg-gray-50/80 border border-gray-100">
              <div class="text-2xl font-serif font-bold text-gray-900">Islamabad</div>
              <div class="text-xs text-gray-500 font-medium mt-0.5">Primary Location</div>
            </div>
            <div class="p-4 rounded-xl bg-gray-50/80 border border-gray-100">
              <div class="text-2xl font-serif font-bold text-gray-900">Full Service</div>
              <div class="text-xs text-gray-500 font-medium mt-0.5">Event Planner</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 lg:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">
              About the Business
            </h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight">
              Dedicated Event Planning in Islamabad
            </h3>
            <p class="text-lg text-gray-600 leading-relaxed pt-2">
              Based in {{ business.complete_address.borough }}, {{ business.complete_address.city }}, {{ business.title }} offers professional event planning services around the clock. Operating 24 hours a day, 7 days a week, we assist clients in coordinating and managing special events with continuous support and attention to detail.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-rose-50/40 border border-rose-100/60 space-y-3">
              <div class="size-10 rounded-xl bg-white text-(--brand-ink) flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-clock" class="size-5 shrink-0" aria-hidden="true" />
              </div>
              <h4 class="font-serif font-bold text-lg text-gray-900">24/7 Availability</h4>
              <p class="text-sm text-gray-600 leading-relaxed">
                Open 24 hours daily, offering flexible availability for event inquiries, planning sessions, and coordination.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-rose-50/40 border border-rose-100/60 space-y-3">
              <div class="size-10 rounded-xl bg-white text-(--brand-ink) flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0" aria-hidden="true" />
              </div>
              <h4 class="font-serif font-bold text-lg text-gray-900">Local Expertise</h4>
              <p class="text-sm text-gray-600 leading-relaxed">
                Conveniently located in Street Number 35, G-6/1 G 6/2 G-6, Islamabad, Pakistan.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-rose-50/40 border border-rose-100/60 space-y-3">
              <div class="size-10 rounded-xl bg-white text-(--brand-ink) flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-star" class="size-5 shrink-0" aria-hidden="true" />
              </div>
              <h4 class="font-serif font-bold text-lg text-gray-900">Top Customer Score</h4>
              <p class="text-sm text-gray-600 leading-relaxed">
                Holds a perfect 5.0-star score from verified customer reviews on Google Maps.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 lg:py-24 bg-gray-50/60 scroll-mt-24 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">
              What We Do
            </h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight">
              Event Planning & Coordination
            </h3>
            <p class="text-base text-gray-600">
              Comprehensive event planning solutions tailored to your schedule in Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-gray-200/80 shadow-xs space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-calendar" class="size-6 shrink-0" aria-hidden="true" />
              </div>
              <h4 class="text-xl font-serif font-bold text-gray-900">Event Management</h4>
              <p class="text-sm text-gray-600 leading-relaxed">
                Full consultation and organization for your upcoming celebrations and gatherings.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-gray-200/80 shadow-xs space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-clock" class="size-6 shrink-0" aria-hidden="true" />
              </div>
              <h4 class="text-xl font-serif font-bold text-gray-900">Round-the-Clock Support</h4>
              <p class="text-sm text-gray-600 leading-relaxed">
                Operating 24/7 to accommodate urgent planning needs and continuous event monitoring.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-gray-200/80 shadow-xs space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-map-pin" class="size-6 shrink-0" aria-hidden="true" />
              </div>
              <h4 class="text-xl font-serif font-bold text-gray-900">Islamabad On-Site Coordination</h4>
              <p class="text-sm text-gray-600 leading-relaxed">
                Direct coordination across Islamabad locations from our central base in G-6/1.
              </p>
            </div>
          </div>

          <div class="mt-12 text-center">
            <a
              :href="`tel:${cleanedPhone}`"
              class="inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-xs transition-colors min-h-[44px]"
            >
              <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
              <span>Discuss Your Event Strategy</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-16 lg:py-24 bg-white scroll-mt-24 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">
              Customer Feedback
            </h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight">
              Selected Google Reviews
            </h3>
            <p class="text-base text-gray-600">
              Verified feedback from guests on Google Maps.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Overall Rating Summary -->
            <div class="lg:col-span-4 p-8 rounded-2xl bg-rose-50/50 border border-rose-100 space-y-6">
              <div class="text-center space-y-2">
                <div class="text-5xl font-serif font-bold text-gray-900">
                  {{ business.review_rating }}.0
                </div>
                <div class="flex items-center justify-center gap-1 text-amber-400">
                  <UIcon
                    v-for="i in 5"
                    :key="i"
                    name="i-lucide-star"
                    class="size-5 fill-amber-400 text-amber-400 shrink-0"
                    aria-hidden="true"
                  />
                </div>
                <p class="text-xs text-gray-600 font-medium">
                  Based on {{ business.review_count }} ratings on Google Maps
                </p>
              </div>

              <!-- Breakdown Chart -->
              <div class="space-y-2.5 pt-4 border-t border-rose-200/60">
                <div
                  v-for="item in ratingDistribution"
                  :key="item.stars"
                  class="flex items-center gap-3 text-xs"
                >
                  <span class="w-12 font-medium text-gray-700 flex items-center gap-1">
                    <span>{{ item.stars }}</span>
                    <UIcon name="i-lucide-star" class="size-3 text-amber-400 fill-amber-400 shrink-0" aria-hidden="true" />
                  </span>
                  <div class="grow h-2.5 rounded-full bg-rose-100 overflow-hidden">
                    <div
                      class="h-full bg-amber-400 rounded-full transition-all duration-500"
                      :style="{ width: `${item.percentage}%` }"
                    ></div>
                  </div>
                  <span class="w-8 text-right font-medium text-gray-500">{{ item.count }}</span>
                </div>
              </div>

              <div class="pt-2 text-center">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 text-xs font-semibold text-(--brand-ink) hover:underline"
                >
                  <span>Read all reviews on Google</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5 shrink-0" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Review Cards -->
            <div class="lg:col-span-8 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div
                v-for="review in business.user_reviews"
                :key="review.Name"
                class="bg-white p-6 rounded-2xl border border-gray-200 shadow-xs flex flex-col justify-between space-y-4"
              >
                <div class="space-y-3">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <UAvatar
                        :src="review.ProfilePicture"
                        :alt="review.Name"
                        size="md"
                        class="bg-rose-100 text-rose-800"
                      />
                      <div>
                        <h4 class="text-base font-bold text-gray-900 leading-snug">
                          {{ review.Name }}
                        </h4>
                        <span class="text-xs text-gray-500">
                          {{ formatDate(review.published_at) }}
                        </span>
                      </div>
                    </div>
                  </div>

                  <div class="flex items-center gap-0.5 text-amber-400">
                    <UIcon
                      v-for="i in review.Rating"
                      :key="i"
                      name="i-lucide-star"
                      class="size-4 fill-amber-400 text-amber-400 shrink-0"
                      aria-hidden="true"
                    />
                  </div>

                  <p class="text-sm text-gray-600 italic">
                    5-star rating on Google Maps.
                  </p>
                </div>

                <div class="pt-2 border-t border-gray-100 flex items-center justify-between text-xs text-gray-400">
                  <span>Verified Google Review</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-16 lg:py-24 bg-gray-50/60 scroll-mt-24 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto">
            <div class="text-center space-y-3 mb-12">
              <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">
                Schedule
              </h2>
              <h3 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight">
                Opening Hours
              </h3>
              <p class="text-base text-gray-600">
                Operating 24 hours a day, 7 days a week.
              </p>
            </div>

            <div class="bg-white rounded-2xl border border-gray-200 shadow-xs overflow-hidden">
              <div class="p-6 bg-rose-50/50 border-b border-rose-100 flex items-center justify-between">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink) shrink-0" aria-hidden="true" />
                  <span class="font-bold text-gray-900 text-base">Weekly Hours</span>
                </div>
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 font-semibold text-xs">
                  <span class="size-2 rounded-full bg-emerald-500"></span>
                  Open 24 Hours
                </span>
              </div>

              <ul class="divide-y divide-gray-100">
                <li
                  v-for="row in hoursList"
                  :key="row.day"
                  class="p-4 sm:px-6 flex items-center justify-between transition-colors"
                  :class="{ 'bg-rose-50/30 font-medium': currentDayName === row.day }"
                >
                  <div class="flex items-center gap-3">
                    <span class="text-sm font-semibold text-gray-900 w-28 sm:w-36">
                      {{ row.day }}
                    </span>
                    <span v-if="currentDayName === row.day" class="px-2 py-0.5 rounded text-[10px] font-bold bg-(--brand-soft) text-(--brand-ink) uppercase tracking-wide">
                      Today
                    </span>
                  </div>
                  <span class="text-sm font-medium text-emerald-700">
                    {{ row.hours }}
                  </span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Location / Visit Us Section -->
      <section id="location" class="py-16 lg:py-24 bg-white scroll-mt-24 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">
              Find Us
            </h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight">
              Location & Directions
            </h3>
            <p class="text-base text-gray-600">
              Situated in G-6/1, Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Contact Card -->
            <div class="lg:col-span-5 bg-gray-50/80 p-8 rounded-2xl border border-gray-200 space-y-6">
              <div>
                <h4 class="font-serif font-bold text-xl text-gray-900 mb-2">
                  Address Details
                </h4>
                <p class="text-base text-gray-700 leading-relaxed">
                  {{ formattedAddress }}
                </p>
              </div>

              <div class="space-y-4 pt-4 border-t border-gray-200">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <div class="text-xs font-medium text-gray-500 uppercase tracking-wider">Phone</div>
                    <a :href="`tel:${cleanedPhone}`" class="text-base font-bold text-gray-900 hover:text-(--brand-ink)">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <div class="text-xs font-medium text-gray-500 uppercase tracking-wider">Availability</div>
                    <div class="text-base font-bold text-gray-900">24/7 (Open 24 Hours)</div>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-col gap-3">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-xs transition-colors min-h-[44px]"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7 rounded-2xl overflow-hidden border border-gray-200 shadow-xs h-[420px] relative bg-gray-100">
              <iframe
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :title="`Map showing ${business.title}`"
                class="w-full h-full"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center space-y-3">
                <UIcon name="i-lucide-map-pin" class="size-10 text-gray-400 shrink-0" aria-hidden="true" />
                <p class="text-sm font-medium text-gray-600">Map preview unavailable</p>
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-xs font-semibold text-(--brand-ink) hover:underline"
                >
                  View on Google Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact CTA Section -->
      <section id="contact" class="py-16 lg:py-24 bg-linear-to-b from-rose-50/60 to-rose-100/40 scroll-mt-24 border-t border-rose-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-8">
          <div class="space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">
              Get In Touch
            </h2>
            <h3 class="text-3xl sm:text-5xl font-serif font-bold text-gray-900 tracking-tight">
              Ready to Plan Your Next Event?
            </h3>
            <p class="text-lg text-gray-600 max-w-xl mx-auto">
              Call us anytime for inquiries and event planning support in Islamabad.
            </p>
          </div>

          <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
            <a
              :href="`tel:${cleanedPhone}`"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-3 px-8 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-lg shadow-md transition-all motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) min-h-[44px]"
            >
              <UIcon name="i-lucide-phone" class="size-6 shrink-0" aria-hidden="true" />
              <span>Call {{ business.phone }}</span>
            </a>
            <a
              :href="directionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-white hover:bg-gray-50 border border-gray-200 text-gray-800 font-bold text-lg shadow-xs transition-all motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-gray-400 min-h-[44px]"
            >
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) shrink-0" aria-hidden="true" />
              <span>Visit Location</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 lg:py-16">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-12 gap-10">
          
          <div class="lg:col-span-4 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-white/10 text-white flex items-center justify-center font-serif font-bold text-xl">
                E
              </div>
              <span class="font-serif font-bold text-xl text-white">
                {{ business.title }}
              </span>
            </div>
            <p class="text-sm text-gray-400 leading-relaxed max-w-sm">
              Event planning service in {{ business.complete_address.city }}, Pakistan ({{ business.complete_address.borough }}). Open 24 hours daily.
            </p>
          </div>

          <div class="lg:col-span-3 space-y-3">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-gray-300">
              Navigation
            </h4>
            <ul class="space-y-2 text-sm text-gray-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="lg:col-span-5 space-y-3">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-gray-300">
              Contact & Address
            </h4>
            <div class="space-y-2 text-sm text-gray-400">
              <p class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-rose-400 shrink-0 mt-0.5" aria-hidden="true" />
                <span>{{ formattedAddress }}</span>
              </p>
              <p class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-rose-400 shrink-0" aria-hidden="true" />
                <a :href="`tel:${cleanedPhone}`" class="hover:text-white transition-colors">
                  {{ business.phone }}
                </a>
              </p>
              <p class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4 text-rose-400 shrink-0" aria-hidden="true" />
                <span>Open 24 Hours Daily</span>
              </p>
              <p class="pt-2">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-xs font-semibold text-rose-400 hover:text-rose-300 underline inline-flex items-center gap-1"
                >
                  <span>View on Google Maps</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3 shrink-0" aria-hidden="true" />
                </a>
              </p>
            </div>
          </div>

        </div>

        <div class="mt-12 pt-8 border-t border-gray-800 text-center text-xs text-gray-500">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
