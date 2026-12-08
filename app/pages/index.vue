<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

/**
 * Foree Care Medical Center & Dental Clinic - Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 * Single-file component architecture.
 */

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => liveData.value)

// Helper: String Normalization
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (s.toLowerCase() === 'n/a' || !s) ? '' : s
}

// Helper: Array Safety
function toArr<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// Helper: Coordinate Safety
function toNum(val: unknown): number | null {
  if (val === undefined || val === null || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// Brand Variables & SEO
const brandColor = '#0d9488' // Teal 600 - Trustworthy Medical Teal
const brandDark = '#0f766e' // Teal 700
const brandSoft = '#f0fdfa' // Teal 50
const brandInk = '#134e4a'  // Teal 900

const name = computed(() => clean(b.value?.title) || 'Foree Care Medical Center')
const category = computed(() => clean(b.value?.category) || 'Medical Center')
const city = computed(() => clean(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => clean(b.value?.complete_address?.borough) || 'Clifton')

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${name.value} | ${category.value} in ${borough.value}, ${city.value}`,
  description: `Professional ${category.value} located in ${borough.value}, ${city.value}. Providing exceptional healthcare, dental, and dermatology services with a 4.8-star rating.`,
  ogTitle: `${name.value} - Professional Healthcare in Karachi`,
  ogDescription: `Visit Foree Care Medical Center & Dental Clinic for expert dental, dermatology, and physiotherapy care in Clifton, Karachi.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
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

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'MedicalBusiness',
    name: name.value,
    address: {
      streetAddress: clean(b.value?.complete_address?.street),
      addressLocality: city.value,
      postalCode: clean(b.value?.complete_address?.postal_code),
      addressCountry: clean(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      latitude: toNum(b.value?.latitude),
      longitude: toNum(b.value?.longitude ?? b.value?.longtitude)
    },
    telephone: clean(b.value?.phone),
    image: b.value?.thumbnail,
    priceRange: '$$',
    aggregateRating: {
      ratingValue: b.value?.review_rating || 4.8,
      reviewCount: b.value?.review_count || 21
    }
  })
])

// Navigation State
const isMenuOpen = ref(false)
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' }
]

// Highlights derived from data
const highlights = computed(() => {
  const items = []
  if (b.value?.review_rating) items.push({ icon: 'i-lucide-star', label: `${b.value.review_rating} Rating` })
  if (toArr(b.value?.categories).length > 0) items.push({ icon: 'i-lucide-stethoscope', label: `${toArr(b.value?.categories).length} Specialties` })
  if (b.value?.open_hours) items.push({ icon: 'i-lucide-calendar-check', label: 'Open 7 Days' })
  return items
})

// Services / Specialties
const services = computed(() => toArr<string>(b.value?.categories).filter(c => c !== b.value?.category))

// Imagery handling
const allImages = computed(() => {
  const imgs = toArr<{ image: string }>(b.value?.images).map(i => i.image)
  if (b.value?.thumbnail) imgs.unshift(b.value.thumbnail)
  // Extract images from reviews safely
  toArr<any>(b.value?.user_reviews).forEach(r => {
    toArr<string>(r.Images).forEach(i => imgs.push(i))
  })
  return [...new Set(imgs.filter(Boolean))].slice(0, 9)
})

// Reviews handling
const reviews = computed(() => {
  const list = toArr<any>(b.value?.user_reviews)
  return list
    .filter(r => clean(r.Description || r.text_original))
    .slice(0, 6)
})

// Hours handling
const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const todayDay = ref<string | null>(null)
onMounted(() => {
  todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
})

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const errors = reactive({ name: '', email: '', message: '' })

function validateForm() {
  let valid = true
  errors.name = !clean(form.name) ? 'Name is required' : ''
  errors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email required' : ''
  errors.message = !clean(form.message) ? 'Message cannot be empty' : ''
  if (errors.name || errors.email || errors.message) valid = false
  return valid
}

function handleContactSubmit() {
  if (form.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Foree Care Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${clean(b.value?.phone ? 'info@foreecare.example' : 'foreecare@example.com')}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// Map Handling
const mapUrl = computed(() => {
  const lat = toNum(b.value?.latitude)
  const lng = toNum(b.value?.longitude ?? b.value?.longtitude)
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACEME_NOT_NEEDED_FOR_SIMPLE_EMBED&q=${lat},${lng}`
  }
  const addr = clean(b.value?.address)
  if (addr) {
    return `https://www.google.com/maps?q=${encodeURIComponent(addr)}&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  const lat = toNum(b.value?.latitude)
  const lng = toNum(b.value?.longitude ?? b.value?.longtitude)
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(clean(b.value?.address))}`
})

const phoneLink = computed(() => b.value?.phone ? `tel:${b.value.phone.replace(/\s+/g, '')}` : '')
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-neutral-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    :style="{
      '--brand': brandColor,
      '--brand-dark': brandDark,
      '--brand-soft': brandSoft,
      '--brand-ink': brandInk
    }"
  >
    <!-- Accessibility: Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 sm:h-20">
          <div class="flex items-center">
            <span class="text-xl font-bold tracking-tight text-(--brand-ink)">
              Foree<span class="text-(--brand)">Care</span>
            </span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <template v-for="link in navLinks" :key="link.href">
              <a 
                :href="link.href" 
                class="text-sm font-medium text-neutral-600 hover:text-(--brand) transition-colors"
              >
                {{ link.label }}
              </a>
            </template>
            <a 
              v-if="phoneLink"
              :href="phoneLink" 
              class="inline-flex items-center justify-center px-5 py-2.5 rounded-full bg-(--brand) text-white text-sm font-semibold shadow-sm hover:bg-(--brand-dark) transition-all active:scale-95"
            >
              Call Now
            </a>
          </nav>

          <!-- Mobile Toggle -->
          <button 
            type="button"
            class="md:hidden p-2 text-neutral-600"
            @click="isMenuOpen = !isMenuOpen"
            :aria-expanded="isMenuOpen"
            aria-controls="mobile-menu"
          >
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="md:hidden bg-white border-b border-neutral-100 px-4 py-6 flex flex-col gap-4 shadow-xl"
        >
          <template v-for="link in navLinks" :key="link.href">
            <a 
              :href="link.href" 
              class="text-lg font-medium text-neutral-700 py-2"
              @click="isMenuOpen = false"
            >
              {{ link.label }}
            </a>
          </template>
          <a 
            v-if="phoneLink"
            :href="phoneLink" 
            class="w-full text-center bg-(--brand) text-white py-4 rounded-xl font-bold mt-2"
          >
            Call Us Today
          </a>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left">
              <UBadge 
                v-if="category"
                variant="subtle" 
                class="mb-6 bg-(--brand-soft) text-(--brand-ink) border-none px-3 py-1 text-sm rounded-full"
              >
                {{ category }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl md:text-6xl font-extrabold text-neutral-900 tracking-tight text-balance leading-[1.1] mb-6">
                {{ name }}
              </h1>
              <p class="text-lg md:text-xl text-neutral-600 mb-10 text-pretty max-w-2xl mx-auto lg:mx-0">
                Experience exceptional care with a patient-first approach. We offer multi-specialty medical, dental, and aesthetic treatments in a clean, professional, and comfortable environment.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <a 
                  v-if="phoneLink"
                  :href="phoneLink" 
                  class="inline-flex items-center justify-center px-8 py-4 bg-(--brand) text-white font-bold rounded-2xl shadow-lg shadow-teal-500/20 hover:bg-(--brand-dark) hover:-translate-y-0.5 transition-all active:scale-95"
                >
                  <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                  Call for Appointment
                </a>
                <a 
                  href="#services" 
                  class="inline-flex items-center justify-center px-8 py-4 bg-white text-neutral-900 border border-neutral-200 font-bold rounded-2xl hover:bg-neutral-50 transition-all active:scale-95"
                >
                  Explore Services
                </a>
              </div>

              <!-- Trust Signal -->
              <div v-if="b?.review_count" class="mt-10 flex items-center justify-center lg:justify-start gap-4">
                <div class="flex -space-x-2">
                  <div v-for="i in 4" :key="i" class="size-10 rounded-full border-2 border-white bg-neutral-100 flex items-center justify-center overflow-hidden">
                    <img :src="`https://i.pravatar.cc/100?img=${i+10}`" alt="" class="size-full object-cover" />
                  </div>
                </div>
                <div class="text-sm text-neutral-600">
                  <span class="font-bold text-neutral-900">{{ b.review_rating }} / 5</span> 
                  from {{ b.review_count }} happy patients
                </div>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="relative">
              <div class="aspect-square md:aspect-[4/3] rounded-3xl overflow-hidden shadow-2xl shadow-neutral-200 bg-neutral-100">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  :alt="name"
                  class="size-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).style.display = 'none'"
                />
                <div v-else class="size-full flex items-center justify-center bg-(--brand-soft)">
                   <UIcon name="i-lucide-stethoscope" class="size-32 text-(--brand)/20" />
                </div>
              </div>
              <!-- Floating Highlight Card -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-neutral-100 hidden sm:block">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-500 uppercase tracking-widest font-bold">Today's Hours</div>
                    <div v-if="todayDay && b?.open_hours?.[todayDay]" class="text-sm font-bold text-neutral-900">
                      {{ b.open_hours[todayDay][0] }}
                    </div>
                    <div v-else class="text-sm font-bold text-neutral-900">9:00 AM – 10:00 PM</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-neutral-50/50 border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="item in highlights" :key="item.label" class="flex flex-col items-center text-center">
              <div class="size-12 rounded-full bg-white shadow-sm flex items-center justify-center mb-4">
                <UIcon :name="item.icon" class="size-6 text-(--brand)" />
              </div>
              <span class="text-sm font-bold text-neutral-900 uppercase tracking-tight">{{ item.label }}</span>
            </div>
            <!-- Static Highlight if data sparse -->
            <div v-if="highlights.length < 4" class="flex flex-col items-center text-center">
              <div class="size-12 rounded-full bg-white shadow-sm flex items-center justify-center mb-4">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
              </div>
              <span class="text-sm font-bold text-neutral-900 uppercase tracking-tight">Clifton, Karachi</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 mb-6">Our Medical Specialties</h2>
            <p class="text-lg text-neutral-600">From essential healthcare to specialized treatments, our team of qualified doctors and specialists are here to provide professional care tailored to your needs.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="srv in (services.length > 0 ? services : ['General Medicine', 'Dental Care', 'Dermatology', 'Physiotherapy', 'Gynecology', 'Nursing Care'])" 
              :key="srv"
              class="group p-8 bg-white border border-neutral-100 rounded-3xl shadow-sm hover:shadow-xl hover:border-(--brand)/20 transition-all"
            >
              <div class="size-14 rounded-2xl bg-neutral-50 flex items-center justify-center mb-6 group-hover:bg-(--brand-soft) transition-colors">
                <UIcon 
                  :name="srv.toLowerCase().includes('dental') ? 'i-lucide-tooth' : 
                         srv.toLowerCase().includes('skin') || srv.toLowerCase().includes('derma') ? 'i-lucide-sparkles' :
                         srv.toLowerCase().includes('physio') ? 'i-lucide-activity' : 'i-lucide-heart-pulse'" 
                  class="size-7 text-neutral-400 group-hover:text-(--brand) transition-colors" 
                />
              </div>
              <h3 class="text-xl font-bold text-neutral-900 mb-3">{{ srv }}</h3>
              <p class="text-neutral-500 text-sm leading-relaxed">Dedicated professional care in our modern {{ srv }} department, equipped with the latest medical technology.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-(--brand-soft)/30 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="aspect-[4/5] rounded-2xl bg-neutral-200 overflow-hidden shadow-lg">
                    <img v-if="allImages[1]" :src="allImages[1]" alt="Clinic Interior" class="size-full object-cover" loading="lazy" />
                  </div>
                  <div class="aspect-square rounded-2xl bg-(--brand) p-8 flex flex-col justify-end text-white">
                    <div class="text-4xl font-bold mb-1">4.8</div>
                    <div class="text-xs uppercase tracking-widest font-medium opacity-80">Average Patient Rating</div>
                  </div>
                </div>
                <div class="pt-12 space-y-4">
                   <div class="aspect-square rounded-2xl bg-neutral-100 overflow-hidden shadow-lg">
                    <img v-if="allImages[2]" :src="allImages[2]" alt="Medical Staff" class="size-full object-cover" loading="lazy" />
                  </div>
                  <div class="aspect-[4/5] rounded-2xl bg-neutral-200 overflow-hidden shadow-lg">
                    <img v-if="allImages[3]" :src="allImages[3]" alt="Treatment Room" class="size-full object-cover" loading="lazy" />
                  </div>
                </div>
              </div>
            </div>

            <div>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 mb-8">Committed to Your Health and Comfort</h2>
              <div class="space-y-6 text-neutral-600 text-lg leading-relaxed">
                <p>Foree Care Medical Center & Dental Clinic is a premier healthcare facility located in Clifton, Karachi. We pride ourselves on maintaining a neat, clean, and welcoming environment where patients feel at home.</p>
                <p>Our professional staff and experienced doctors are dedicated to providing personalized care across various disciplines, including Dentistry, Dermatology, Physiotherapy, and General Medicine.</p>
                
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-6">
                  <div v-for="opt in toArr<any>(b?.about).flatMap(g => toArr<any>(g.options)).filter(o => o.enabled).slice(0, 6)" :key="opt.name" class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand)" />
                    <span class="text-sm font-semibold text-neutral-800">{{ opt.name }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="allImages.length >= 3" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl font-bold text-neutral-900 mb-4">Our Clinic & Results</h2>
            <p class="text-neutral-500">A glimpse into our professional medical facility and the patient experience.</p>
          </div>
          
          <div class="columns-2 md:columns-3 gap-6 space-y-6">
            <div v-for="(img, idx) in allImages" :key="idx" class="relative group break-inside-avoid rounded-3xl overflow-hidden shadow-sm">
              <img 
                :src="img" 
                alt="Clinic Photo"
                class="w-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-black/10 group-hover:bg-black/0 transition-colors pointer-events-none"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-neutral-900 text-white scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
          <div class="flex flex-col lg:flex-row justify-between items-end mb-16 gap-8">
            <div class="max-w-xl">
              <h2 class="text-3xl sm:text-4xl font-bold mb-6">What Our Patients Say</h2>
              <div class="flex items-center gap-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
                </div>
                <span class="text-xl font-bold">{{ b?.review_rating || '4.8' }} / 5</span>
              </div>
            </div>
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-sm font-bold uppercase tracking-widest text-(--brand) hover:text-white transition-colors">
              Read all Google Reviews
              <UIcon name="i-lucide-arrow-up-right" class="ml-2 size-4" />
            </a>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="rev in reviews" :key="rev.review_id" class="p-8 bg-neutral-800 rounded-3xl border border-neutral-700 flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-4 mb-6">
                  <UAvatar 
                    :src="rev.ProfilePicture" 
                    :alt="rev.Name" 
                    :text="rev.Name?.[0]"
                    size="lg"
                    class="bg-neutral-700"
                  />
                  <div>
                    <div class="font-bold text-lg">{{ rev.Name || 'Verified Patient' }}</div>
                    <div class="text-xs text-neutral-400">{{ rev.When || 'Recently' }}</div>
                  </div>
                </div>
                <div class="flex text-amber-400 mb-4">
                  <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <blockquote class="text-neutral-300 italic leading-relaxed text-pretty">
                  "{{ rev.Description || rev.text_original }}"
                </blockquote>
              </div>
              <div class="mt-8 pt-8 border-t border-neutral-700 flex items-center text-neutral-500">
                <UIcon name="i-lucide-quote" class="size-8 opacity-20" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-5 gap-12">
            <div class="lg:col-span-2 space-y-12">
              <div>
                <h2 class="text-3xl font-bold text-neutral-900 mb-8">Opening Hours</h2>
                <div class="space-y-4">
                  <div 
                    v-for="day in daysOrder" 
                    :key="day" 
                    class="flex justify-between items-center py-3 border-b border-neutral-100"
                    :class="day === todayDay ? 'text-(--brand-ink) font-bold' : 'text-neutral-600'"
                  >
                    <span class="flex items-center">
                      {{ day }}
                      <span v-if="day === todayDay" class="ml-2 size-1.5 rounded-full bg-(--brand) animate-pulse"></span>
                    </span>
                    <span>{{ b?.open_hours?.[day]?.[0] || '9:00 AM – 10:00 PM' }}</span>
                  </div>
                </div>
              </div>

              <div class="p-8 bg-neutral-50 rounded-3xl">
                <h3 class="text-xl font-bold text-neutral-900 mb-6">Find Us</h3>
                <div class="space-y-6">
                  <div class="flex gap-4">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0" />
                    <p class="text-neutral-600 leading-relaxed">{{ clean(b?.address) || 'Clifton, Karachi' }}</p>
                  </div>
                  <div v-if="b?.phone" class="flex gap-4">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand) shrink-0" />
                    <a :href="phoneLink" class="text-neutral-900 font-bold hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                  <a 
                    :href="directionsUrl" 
                    target="_blank" 
                    rel="noopener noreferrer" 
                    class="inline-flex w-full items-center justify-center px-6 py-4 bg-white border border-neutral-200 rounded-2xl font-bold hover:bg-neutral-100 transition-colors"
                  >
                    Get Directions
                    <UIcon name="i-lucide-navigation" class="ml-2 size-5" />
                  </a>
                </div>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-3 rounded-3xl overflow-hidden bg-neutral-100 min-h-[400px] border border-neutral-100 shadow-inner relative">
              <iframe
                v-if="mapUrl"
                :src="mapUrl"
                class="size-full border-none grayscale hover:grayscale-0 transition-all duration-700"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="size-full flex flex-col items-center justify-center p-12 text-center text-neutral-400">
                <UIcon name="i-lucide-map" class="size-16 mb-4 opacity-20" />
                <p>Map view is unavailable, please use the address provided.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-24 bg-neutral-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20 items-start">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 mb-6">Get in Touch</h2>
              <p class="text-lg text-neutral-600 mb-10">Have questions about our treatments or want to book an appointment? Send us a message and our team will get back to you.</p>
              
              <div class="grid gap-8">
                <div class="flex items-start gap-5">
                  <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-message-square" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-neutral-900">Direct Chat</h4>
                    <p class="text-neutral-500 text-sm">For quick queries, contact us on our social channels or phone.</p>
                  </div>
                </div>
                <div class="flex items-start gap-5">
                  <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-credit-card" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-neutral-900">Accepted Payments</h4>
                    <p class="text-neutral-500 text-sm">We accept VISA, MasterCard, Debit Cards, and NFC Mobile Payments.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 md:p-12 rounded-[2rem] shadow-xl shadow-neutral-200/50 border border-neutral-100">
              <form v-if="formStatus !== 'success'" @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="sr-only">
                  <label for="form-website">Website</label>
                  <input id="form-website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="form-name" class="text-sm font-bold text-neutral-700">Full Name</label>
                    <input 
                      id="form-name" 
                      v-model="form.name" 
                      type="text" 
                      maxlength="100"
                      required
                      placeholder="John Doe"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:outline-none focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                      :aria-invalid="!!errors.name"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="form-email" class="text-sm font-bold text-neutral-700">Email Address</label>
                    <input 
                      id="form-email" 
                      v-model="form.email" 
                      type="email" 
                      maxlength="254"
                      required
                      placeholder="john@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:outline-none focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                      :aria-invalid="!!errors.email"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="form-phone" class="text-sm font-bold text-neutral-700">Phone Number (Optional)</label>
                  <input 
                    id="form-phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    placeholder="+92 XXX XXXXXXX"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:outline-none focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="form-message" class="text-sm font-bold text-neutral-700">How can we help?</label>
                  <textarea 
                    id="form-message" 
                    v-model="form.message" 
                    rows="4" 
                    maxlength="2000"
                    required
                    placeholder="Tell us about your needs..."
                    class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:outline-none focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all resize-none"
                    :aria-invalid="!!errors.message"
                  ></textarea>
                </div>

                <button 
                  type="submit" 
                  :disabled="formStatus === 'sending'"
                  class="w-full py-4 bg-(--brand) text-white font-bold rounded-xl hover:bg-(--brand-dark) transition-all disabled:opacity-50 disabled:cursor-not-allowed active:scale-[0.98]"
                >
                  <span v-if="formStatus === 'sending'">Opening Mail Client...</span>
                  <span v-else>Send Message</span>
                </button>
                <p class="text-xs text-center text-neutral-400">
                  This form opens your email app with your message ready to send.
                </p>
              </form>

              <!-- Success State -->
              <div v-else class="text-center py-12 px-6 bg-(--brand-soft) rounded-2xl border border-(--brand)/20 animate-in fade-in zoom-in duration-300">
                <div class="size-16 rounded-full bg-(--brand) text-white flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-8" />
                </div>
                <h3 class="text-2xl font-bold text-(--brand-ink) mb-4">Email Ready to Send</h3>
                <p class="text-neutral-600 mb-8 leading-relaxed">
                  Your email application should have opened. If it did not, please contact us directly at 
                  <span class="font-bold text-neutral-900 block mt-2">{{ b?.phone || 'our clinic phone' }}</span>
                </p>
                <button @click="formStatus = 'idle'" class="text-sm font-bold text-(--brand) hover:underline">
                  Go back to form
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-neutral-100 pt-20 pb-12 overflow-hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-1">
            <span class="text-2xl font-bold text-(--brand-ink) mb-6 block">
              Foree<span class="text-(--brand)">Care</span>
            </span>
            <p class="text-neutral-500 text-sm leading-relaxed mb-8">Providing compassionate and professional healthcare in Clifton, Karachi. Committed to your wellness through technology and care.</p>
            <div class="flex gap-4">
              <div v-for="i in ['i-lucide-facebook', 'i-lucide-instagram', 'i-lucide-linkedin']" :key="i" class="size-10 rounded-full bg-neutral-50 flex items-center justify-center text-neutral-400 hover:text-(--brand) hover:bg-(--brand-soft) cursor-pointer transition-all">
                <UIcon :name="i" class="size-5" />
              </div>
            </div>
          </div>

          <div>
            <h4 class="font-bold text-neutral-900 mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-neutral-500 text-sm hover:text-(--brand) transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-neutral-900 mb-6">Contact Info</h4>
            <ul class="space-y-4">
              <li v-if="b?.address" class="flex gap-3 text-neutral-500 text-sm">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-(--brand)" />
                {{ clean(b.address) }}
              </li>
              <li v-if="b?.phone" class="flex gap-3 text-neutral-500 text-sm">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-(--brand)" />
                <a :href="phoneLink" class="hover:text-(--brand)">{{ b.phone }}</a>
              </li>
              <li class="flex gap-3 text-neutral-500 text-sm">
                <UIcon name="i-lucide-clock" class="size-5 shrink-0 text-(--brand)" />
                Open 7 Days a Week
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-neutral-900 mb-6">Specialties</h4>
            <div class="flex flex-wrap gap-2">
              <span v-for="srv in services" :key="srv" class="px-3 py-1 bg-neutral-50 text-neutral-600 text-[10px] uppercase tracking-wider font-bold rounded-full">
                {{ srv }}
              </span>
            </div>
          </div>
        </div>

        <div class="pt-12 border-t border-neutral-100 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-neutral-400 text-xs">
            &copy; {{ new Date().getFullYear() }} {{ name }}. All rights reserved.
          </p>
          <div class="flex gap-8">
            <span class="text-neutral-400 text-xs hover:text-(--brand) cursor-pointer">Privacy Policy</span>
            <span class="text-neutral-400 text-xs hover:text-(--brand) cursor-pointer">Terms of Service</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-6 left-6 right-6 z-50 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a 
        v-if="phoneLink"
        :href="phoneLink" 
        class="flex-1 bg-(--brand) text-white h-14 rounded-2xl flex items-center justify-center font-bold shadow-2xl shadow-teal-900/40 active:scale-95 transition-all"
      >
        <UIcon name="i-lucide-phone" class="mr-2 size-5" />
        Call Us
      </a>
      <a 
        :href="directionsUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 bg-white text-neutral-900 h-14 rounded-2xl flex items-center justify-center font-bold shadow-2xl border border-neutral-100 active:scale-95 transition-all"
      >
        <UIcon name="i-lucide-navigation" class="mr-2 size-5" />
        Directions
      </a>
    </div>
  </div>
</template>

<style>
/* Custom refined layout transitions and subtle interactions */
.scroll-mt-20 {
  scroll-margin-top: 5rem;
}
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
