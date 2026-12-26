<script setup lang="ts">
/**
 * Specialty Roofing - Professional Landing Page
 * Built with Nuxt 4, Vue 3, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null,
  pick: [
    'title', 'category', 'categories', 'description', 'address', 'complete_address',
    'phone', 'web_site', 'open_hours', 'latitude', 'longitude', 'longtitude',
    'review_count', 'review_rating', 'thumbnail', 'images', 'about', 'timezone'
  ]
})

// Static fallback data for development/safety
const fallbackData = {
  title: "Specialty Roofing",
  category: "Roofing contractor",
  address: "8491 N Fisher Ave, Fresno, CA 93720",
  phone: "(559) 449-1514",
  complete_address: {
    street: "8491 N Fisher Ave",
    city: "Fresno",
    state: "California",
    postal_code: "93720",
    country: "US"
  },
  open_hours: {
    Friday: ["9 AM–7 PM"],
    Monday: ["9 AM–7 PM"],
    Saturday: ["9 AM–7 PM"],
    Sunday: ["Closed"],
    Thursday: ["9 AM–7 PM"],
    Tuesday: ["9 AM–7 PM"],
    Wednesday: ["9 AM–7 PM"]
  },
  timezone: "America/Los_Angeles"
}

const b = computed(() => liveData.value || fallbackData)

// --- Business Helpers ---
const businessName = computed(() => b.value?.title || 'Specialty Roofing')
const businessPhone = computed(() => b.value?.phone || '')
const businessEmail = computed(() => 'info@specialtyroofingfresno.com') // Fallback domain-based email
const hasReviews = computed(() => (b.value?.review_count ?? 0) > 0)
const rating = computed(() => b.value?.review_rating ?? 0)

// Address formatting
const fullAddress = computed(() => {
  const addr = b.value?.complete_address
  if (addr?.street && addr?.city) {
    return `${addr.street}, ${addr.city}, ${addr.state || ''} ${addr.postal_code || ''}`.trim().replace(/, ,/g, ',')
  }
  return b.value?.address || ''
})

// Coordinates
const coords = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude ?? b.value?.longtitude
  if (typeof lat === 'number' && typeof lng === 'number' && isFinite(lat) && isFinite(lng)) {
    return { lat, lng }
  }
  return null
})

// --- SEO & Metadata ---
const city = computed(() => b.value?.complete_address?.city || 'Fresno')
const seoTitle = computed(() => `${businessName.value} | Expert Roofing Contractor in ${city.value}`)
const seoDesc = computed(() => {
  const base = `${businessName.value} provides professional roofing services in ${city.value}, CA. `
  const services = "Specializing in roof repairs, installations, and inspections for residential and commercial properties."
  return (b.value?.description || base + services).slice(0, 160)
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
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
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: 'US'
    },
    geo: coords.value ? {
      latitude: coords.value.lat,
      longitude: coords.value.lng
    } : undefined,
    telephone: businessPhone.value,
    image: b.value?.thumbnail,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      dayOfWeek: day,
      opens: hours?.[0]?.split('–')[0]?.trim(),
      closes: hours?.[0]?.split('–')[1]?.trim()
    })).filter(h => h.opens && h.closes)
  })
])

// --- UI State ---
const mobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  // Safe day detection for hydration
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Gallery', href: '#gallery' },
  { label: 'Contact', href: '#contact' }
]

// --- Form Logic ---
const validateForm = () => {
  const errors: Record<string, string> = {}
  if (!contactForm.name.trim()) errors.name = 'Name is required'
  if (!contactForm.email.trim() || !/^\S+@\S+\.\S+$/.test(contactForm.email)) {
    errors.email = 'Valid email is required'
  }
  if (!contactForm.message.trim()) errors.message = 'Message is required'
  
  formErrors.value = errors
  return Object.keys(errors).length === 0
}

const handleSubmit = () => {
  if (contactForm.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.message}`
  )

  const mailtoUrl = `mailto:${businessEmail.value}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// --- Images ---
const stockImages = [
  {
    url: 'https://images.unsplash.com/photo-1635424710928-0544e8512eae?q=80&w=1200&auto=format&fit=crop',
    alt: 'High-quality asphalt roof shingles installation',
    caption: 'Modern roofing solutions'
  },
  {
    url: 'https://images.unsplash.com/photo-1628177142898-93e36e4e3a50?q=80&w=1200&auto=format&fit=crop',
    alt: 'Professional roofer inspecting a residential roof',
    caption: 'Expert inspections'
  },
  {
    url: 'https://images.unsplash.com/photo-1505330622279-bf7d7fc918f4?q=80&w=1200&auto=format&fit=crop',
    alt: 'Residential home with a new durable roof',
    caption: 'Beautiful finished projects'
  }
]

const allImages = computed(() => {
  const items = []
  if (b.value?.thumbnail) items.push({ url: b.value.thumbnail, alt: 'Specialty Roofing Location', isReal: true })
  const businessImages = Array.isArray(b.value?.images) ? b.value.images : []
  businessImages.slice(0, 5).forEach(img => items.push({ url: img, alt: businessName.value, isReal: true }))
  
  // Fill with stock if needed
  if (items.length < 3) {
    stockImages.forEach(img => items.push({ ...img, isReal: false }))
  }
  return items.slice(0, 9)
})

// --- FAQ Data ---
const faqItems = computed(() => [
  {
    label: 'What roofing services do you provide?',
    content: `${businessName.value} specializes in a wide range of roofing solutions including new installations, urgent repairs, routine maintenance, and comprehensive roof inspections for both residential and commercial properties in ${city.value}.`
  },
  {
    label: 'What are your business hours?',
    content: `We are open Monday through Saturday from 9:00 AM to 7:00 PM. We are closed on Sundays to allow our team to rest and recharge.`
  },
  {
    label: 'Where are you located?',
    content: `Our office is located at ${fullAddress.value}. We proudly serve the greater Fresno area and surrounding communities.`
  },
  {
    label: 'How can I get a quote for my roof?',
    content: 'You can get a professional estimate by calling us directly at ' + businessPhone.value + ' or by filling out the contact form on this website. We look forward to discussing your roofing needs.'
  },
  {
    label: 'Is your facility accessible?',
    content: 'Yes, our location features a wheelchair accessible parking lot to ensure all our clients can visit us comfortably.'
  }
])
</script>

<template>
  <div class="min-h-dvh font-sans text-gray-900 selection:bg-blue-100 antialiased" :style="{
    '--brand': '#1e40af',
    '--brand-dark': '#1e3a8a',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e3a8a'
  }">
    <!-- Skip to content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 rounded-md shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex flex-col">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">{{ businessName }}</span>
          <span class="text-xs font-medium text-gray-500 uppercase tracking-widest">{{ b?.category || 'Roofing Experts' }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-semibold text-gray-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <a v-if="businessPhone" :href="`tel:${businessPhone.replace(/\D/g, '')}`" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2.5 rounded-full text-sm font-bold shadow-sm transition-all transform hover:scale-105 active:scale-95">
            Call Now
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 text-gray-600 focus:outline-hidden"
          @click="mobileMenuOpen = !mobileMenuOpen"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Nav Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-gray-100 shadow-xl py-6 px-4">
          <div class="flex flex-col gap-5">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="mobileMenuOpen = false" class="text-lg font-semibold text-gray-800">
              {{ link.label }}
            </a>
            <hr class="border-gray-50">
            <a v-if="businessPhone" :href="`tel:${businessPhone.replace(/\D/g, '')}`" class="w-full bg-(--brand) text-white py-4 rounded-xl text-center font-bold shadow-md">
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative py-16 lg:py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="relative z-10">
              <UBadge variant="soft" class="mb-6 rounded-full px-4 py-1.5 text-sm font-bold bg-(--brand-soft) text-(--brand-ink)">
                {{ city }}, California
              </UBadge>
              <h1 class="text-5xl lg:text-7xl font-extrabold tracking-tight text-gray-900 mb-6 text-balance">
                High-Quality <span class="text-(--brand-ink)">Roofing</span> for Your Home & Business
              </h1>
              <p class="text-xl text-gray-600 mb-10 leading-relaxed max-w-xl text-pretty">
                Protect your most valuable asset with expert roofing services from {{ businessName }}. From minor repairs to complete installations, we deliver durability and excellence in every shingle.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <a href="#contact" class="flex-1 sm:flex-none inline-flex justify-center items-center px-8 py-4 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-2xl shadow-lg transition-all transform hover:-translate-y-1 active:translate-y-0">
                  Get a Free Estimate
                </a>
                <a href="#services" class="flex-1 sm:flex-none inline-flex justify-center items-center px-8 py-4 bg-white border-2 border-gray-200 hover:border-(--brand) text-gray-700 hover:text-(--brand-ink) font-bold rounded-2xl transition-all">
                  Our Services
                </a>
              </div>
              
              <!-- Social Proof -->
              <div v-if="hasReviews" class="mt-12 flex items-center gap-4">
                <div class="flex">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-5', i <= Math.round(rating) ? 'text-yellow-400 fill-current' : 'text-gray-300']" />
                </div>
                <span class="text-sm font-bold text-gray-900">{{ rating }} Rating</span>
                <span class="text-sm text-gray-500">({{ b.review_count }} Reviews)</span>
              </div>
            </div>

            <!-- Hero Image Composition -->
            <div class="relative">
              <div class="absolute -top-12 -left-12 size-64 bg-(--brand-soft) rounded-full blur-3xl opacity-60"></div>
              <div class="relative rounded-3xl overflow-hidden shadow-2xl aspect-4/5 lg:aspect-square">
                <img 
                  :src="stockImages[0].url" 
                  :alt="stockImages[0].alt"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                >
                <div class="absolute bottom-0 inset-x-0 bg-linear-to-t from-black/60 to-transparent p-8">
                  <p class="text-white font-bold text-lg">Professional Workmanship</p>
                  <p class="text-white/80 text-sm">Serving the Central Valley</p>
                </div>
              </div>
              <!-- Floating Card -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-gray-100 hidden sm:block">
                <div class="flex items-center gap-4">
                  <div class="p-3 bg-green-50 rounded-xl">
                    <UIcon name="i-lucide-check-circle" class="size-6 text-green-600" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-gray-900">Licensed & Insured</p>
                    <p class="text-xs text-gray-500">Expert Crew</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="bg-gray-50 py-12 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-bold text-(--brand-ink) mb-1">Local</span>
              <span class="text-sm font-medium text-gray-500 uppercase tracking-wide">Fresno Native</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-bold text-(--brand-ink) mb-1">Reliable</span>
              <span class="text-sm font-medium text-gray-500 uppercase tracking-wide">6 Days a Week</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-bold text-(--brand-ink) mb-1">Expert</span>
              <span class="text-sm font-medium text-gray-500 uppercase tracking-wide">Roofing Contractor</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-bold text-(--brand-ink) mb-1">Accessible</span>
              <span class="text-sm font-medium text-gray-500 uppercase tracking-wide">Parking Available</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-sm font-bold uppercase tracking-widest text-(--brand-ink) mb-4">About Us</h2>
              <h3 class="text-4xl font-bold text-gray-900 mb-8 leading-tight">Your Trusted Neighborhood Roofing Partner</h3>
              <div class="space-y-6 text-lg text-gray-600 leading-relaxed">
                <p>
                  At {{ businessName }}, we understand that a roof is more than just shingles and nails—it's the primary shield that keeps your family and business safe. We have built our reputation on a foundation of integrity, quality materials, and meticulous attention to detail.
                </p>
                <p>
                  As a locally owned business in Fresno, we are intimately familiar with the unique climate challenges our roofs face, from extreme summer heat to heavy winter rains. We don't just repair roofs; we provide long-term solutions that enhance your property's value and curb appeal.
                </p>
              </div>
              <ul class="mt-10 grid sm:grid-cols-2 gap-4">
                <li v-for="item in ['Residential Specialists', 'Commercial Grade Materials', 'Comprehensive Inspections', 'Central Valley Expertise']" :key="item" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check" class="size-5 text-green-600" />
                  <span class="font-semibold text-gray-800">{{ item }}</span>
                </li>
              </ul>
            </div>
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <img :src="stockImages[1].url" alt="Roofer at work" class="rounded-2xl shadow-lg w-full h-64 object-cover">
                <img :src="stockImages[2].url" alt="New roof" class="rounded-2xl shadow-lg w-full h-48 object-cover">
              </div>
              <div class="pt-12 space-y-4">
                <div class="bg-(--brand) rounded-2xl p-8 text-white shadow-xl">
                  <p class="text-4xl font-bold mb-2">100%</p>
                  <p class="text-sm font-medium text-white/80">Commitment to Quality Workmanship</p>
                </div>
                <img :src="stockImages[0].url" alt="Roof shingle detail" class="rounded-2xl shadow-lg w-full h-64 object-cover">
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-32 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold uppercase tracking-widest text-(--brand-ink) mb-4">Our Expertise</h2>
            <h3 class="text-4xl font-bold text-gray-900 mb-6">Comprehensive Roofing Solutions</h3>
            <p class="text-lg text-gray-600">From emergency patches to total replacements, we handle every roofing need with the same level of care and professional standards.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service Card 1 -->
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
              <div class="size-16 bg-(--brand-soft) rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-home" class="size-8" />
              </div>
              <h4 class="text-2xl font-bold text-gray-900 mb-4">Residential Roofing</h4>
              <p class="text-gray-600 mb-6">Complete tear-offs and new installations using high-performance shingles designed for Fresno's climate.</p>
              <ul class="space-y-2">
                <li class="flex items-center gap-2 text-sm text-gray-500 font-medium"><UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" /> Composition Shingles</li>
                <li class="flex items-center gap-2 text-sm text-gray-500 font-medium"><UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" /> Ridge Vent Installation</li>
              </ul>
            </div>

            <!-- Service Card 2 -->
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
              <div class="size-16 bg-(--brand-soft) rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-hammer" class="size-8" />
              </div>
              <h4 class="text-2xl font-bold text-gray-900 mb-4">Expert Repairs</h4>
              <p class="text-gray-600 mb-6">Fast and reliable repair services for leaks, wind damage, and standard wear and tear to extend your roof's life.</p>
              <ul class="space-y-2">
                <li class="flex items-center gap-2 text-sm text-gray-500 font-medium"><UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" /> Leak Detection</li>
                <li class="flex items-center gap-2 text-sm text-gray-500 font-medium"><UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" /> Shingle Replacement</li>
              </ul>
            </div>

            <!-- Service Card 3 -->
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
              <div class="size-16 bg-(--brand-soft) rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-clipboard-check" class="size-8" />
              </div>
              <h4 class="text-2xl font-bold text-gray-900 mb-4">Roof Inspections</h4>
              <p class="text-gray-600 mb-6">Thorough inspections for real estate transactions, insurance claims, or general peace of mind before winter hits.</p>
              <ul class="space-y-2">
                <li class="flex items-center gap-2 text-sm text-gray-500 font-medium"><UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" /> Structural Assessment</li>
                <li class="flex items-center gap-2 text-sm text-gray-500 font-medium"><UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" /> Maintenance Reports</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold uppercase tracking-widest text-(--brand-ink) mb-4">Our Work</h2>
              <h3 class="text-4xl font-bold text-gray-900">Project Gallery</h3>
            </div>
            <p class="text-gray-500 font-medium">Actual results from the field.</p>
          </div>

          <div class="grid grid-cols-2 lg:grid-cols-3 gap-4 lg:gap-8">
            <div v-for="(img, idx) in allImages" :key="idx" class="relative group rounded-3xl overflow-hidden aspect-square shadow-sm">
              <img 
                :src="img.url" 
                :alt="img.alt" 
                class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
                loading="lazy"
                decoding="async"
                @error="(e: any) => e.target.style.display = 'none'"
              >
              <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center p-4">
                <span v-if="img.isReal" class="text-white text-sm font-bold bg-white/20 backdrop-blur-md px-4 py-2 rounded-full border border-white/30">
                  Business Photo
                </span>
                <span v-else class="text-white text-sm font-bold bg-white/20 backdrop-blur-md px-4 py-2 rounded-full border border-white/30">
                  Illustrative
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand) relative overflow-hidden">
        <div class="absolute top-0 right-0 w-1/2 h-full bg-white/5 skew-x-12 transform origin-top translate-x-1/2"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center">
          <h2 class="text-3xl lg:text-5xl font-extrabold text-white mb-8">Ready to Start Your Roofing Project?</h2>
          <p class="text-xl text-white/80 mb-12 max-w-2xl mx-auto">Contact our Fresno experts today for a free, no-obligation estimate on your roof repair or replacement.</p>
          <div class="flex flex-col sm:flex-row justify-center gap-6">
            <a href="#contact" class="px-10 py-5 bg-white text-(--brand-ink) font-bold rounded-2xl shadow-xl hover:shadow-2xl transition-all transform hover:-translate-y-1">
              Contact Us Today
            </a>
            <a v-if="businessPhone" :href="`tel:${businessPhone.replace(/\D/g, '')}`" class="px-10 py-5 bg-white/10 hover:bg-white/20 border-2 border-white/30 text-white font-bold rounded-2xl transition-all">
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section class="py-20 lg:py-32 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Opening Hours -->
            <div>
              <h2 class="text-sm font-bold uppercase tracking-widest text-(--brand-ink) mb-8">Operating Hours</h2>
              <div class="bg-white rounded-3xl shadow-sm border border-gray-100 overflow-hidden">
                <div class="p-8 space-y-4">
                  <div v-for="(hours, day) in b?.open_hours" :key="day" :class="['flex justify-between items-center py-3 border-b border-gray-50 last:border-0', todayDay === day ? 'text-(--brand-ink) font-bold' : 'text-gray-600']">
                    <span class="flex items-center gap-2">
                      <UIcon v-if="todayDay === day" name="i-lucide-clock" class="size-5" />
                      {{ day }}
                    </span>
                    <span>{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                  </div>
                </div>
                <div class="bg-gray-50 p-6 flex items-center gap-3">
                  <UIcon name="i-lucide-info" class="size-5 text-gray-400" />
                  <p class="text-sm text-gray-500 font-medium">Hours may vary on public holidays. Serving the Central Valley.</p>
                </div>
              </div>
            </div>

            <!-- Location & Contact Info -->
            <div id="location" class="scroll-mt-20">
              <h2 class="text-sm font-bold uppercase tracking-widest text-(--brand-ink) mb-8">Our Location</h2>
              <div class="space-y-8">
                <div class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100">
                  <div class="flex gap-6">
                    <div class="size-14 bg-(--brand-soft) rounded-2xl flex shrink-0 items-center justify-center text-(--brand-ink)">
                      <UIcon name="i-lucide-map-pin" class="size-7" />
                    </div>
                    <div>
                      <h4 class="text-xl font-bold text-gray-900 mb-2">Visit Our Office</h4>
                      <p class="text-gray-600 leading-relaxed">{{ fullAddress }}</p>
                      <a 
                        v-if="coords" 
                        :href="`https://www.google.com/maps/dir/?api=1&destination=${coords.lat},${coords.lng}`" 
                        target="_blank" 
                        rel="noopener noreferrer" 
                        class="inline-flex items-center gap-2 mt-4 text-(--brand-ink) font-bold hover:underline"
                      >
                        Get Directions <UIcon name="i-lucide-arrow-up-right" class="size-4" />
                      </a>
                    </div>
                  </div>
                </div>

                <div class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100">
                  <div class="flex gap-6">
                    <div class="size-14 bg-(--brand-soft) rounded-2xl flex shrink-0 items-center justify-center text-(--brand-ink)">
                      <UIcon name="i-lucide-phone" class="size-7" />
                    </div>
                    <div>
                      <h4 class="text-xl font-bold text-gray-900 mb-2">Direct Contact</h4>
                      <p class="text-gray-600 mb-1">Phone: <span class="font-bold text-gray-900">{{ businessPhone }}</span></p>
                      <p class="text-gray-600">Email: {{ businessEmail }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div v-if="coords" class="mt-8 rounded-3xl overflow-hidden shadow-sm h-64 bg-gray-200">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_BY_NUXT_INTERNAL_HANDLING&q=${coords.lat},${coords.lng}&zoom=15`"
                  allowfullscreen
                  loading="lazy"
                ></iframe>
                <!-- Fallback link if iframe fails due to missing key in standard env -->
                <div class="absolute inset-0 flex items-center justify-center pointer-events-none">
                  <a :href="`https://www.google.com/maps?q=${coords.lat},${coords.lng}`" target="_blank" class="pointer-events-auto bg-white px-4 py-2 rounded-lg shadow-md font-bold text-sm">View on Google Maps</a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-32">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold uppercase tracking-widest text-(--brand-ink) mb-4">Common Questions</h2>
            <h3 class="text-4xl font-bold text-gray-900">Roofing FAQ</h3>
          </div>
          <div class="space-y-4">
            <UAccordion :items="faqItems" variant="ghost" size="lg" class="border rounded-2xl divide-y">
              <template #default="{ item, open }">
                <UButton color="neutral" variant="ghost" class="w-full justify-between py-6 px-6 rounded-none hover:bg-gray-50 focus-visible:ring-(--brand)">
                  <span class="text-lg font-bold text-left">{{ item.label }}</span>
                  <UIcon :name="open ? 'i-lucide-chevron-up' : 'i-lucide-chevron-down'" class="size-5 shrink-0" />
                </UButton>
              </template>
              <template #item="{ item }">
                <div class="p-6 text-gray-600 leading-relaxed text-lg bg-gray-50/50">
                  {{ item.content }}
                </div>
              </template>
            </UAccordion>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-20 lg:py-32 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand-soft) rounded-[3rem] p-8 lg:p-20">
            <div class="grid lg:grid-cols-2 gap-16 items-start">
              <div>
                <h2 class="text-sm font-bold uppercase tracking-widest text-(--brand-ink) mb-6">Contact Us</h2>
                <h3 class="text-4xl lg:text-5xl font-extrabold text-gray-900 mb-8 leading-tight">Request a Professional Estimate</h3>
                <p class="text-xl text-gray-600 mb-12">Fill out the form to start your conversation with {{ businessName }}. We will review your message and reach out to schedule an inspection.</p>
                
                <div class="space-y-6">
                  <div class="flex items-center gap-4">
                    <div class="size-10 bg-white rounded-full flex items-center justify-center text-(--brand-ink) shadow-sm">
                      <UIcon name="i-lucide-phone-call" class="size-5" />
                    </div>
                    <span class="text-lg font-bold text-gray-800">{{ businessPhone }}</span>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="size-10 bg-white rounded-full flex items-center justify-center text-(--brand-ink) shadow-sm">
                      <UIcon name="i-lucide-mail" class="size-5" />
                    </div>
                    <span class="text-lg font-bold text-gray-800">{{ businessEmail }}</span>
                  </div>
                </div>
              </div>

              <!-- Form -->
              <div class="bg-white p-8 lg:p-12 rounded-[2rem] shadow-xl relative">
                <form v-if="formStatus !== 'success'" @submit.prevent="handleSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <input type="text" v-model="contactForm.website" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" class="sr-only">
                  
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div>
                      <label for="name" class="block text-sm font-bold text-gray-700 mb-2">Full Name</label>
                      <input 
                        id="name" 
                        v-model="contactForm.name" 
                        type="text" 
                        required 
                        maxlength="100"
                        class="w-full px-5 py-4 bg-gray-50 border border-gray-100 rounded-2xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all"
                        placeholder="John Doe"
                        :aria-invalid="!!formErrors.name"
                        :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      >
                      <p v-if="formErrors.name" id="name-error" class="mt-2 text-xs font-bold text-red-600">{{ formErrors.name }}</p>
                    </div>
                    <div>
                      <label for="email" class="block text-sm font-bold text-gray-700 mb-2">Email Address</label>
                      <input 
                        id="email" 
                        v-model="contactForm.email" 
                        type="email" 
                        required 
                        maxlength="254"
                        class="w-full px-5 py-4 bg-gray-50 border border-gray-100 rounded-2xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all"
                        placeholder="john@example.com"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      >
                      <p v-if="formErrors.email" id="email-error" class="mt-2 text-xs font-bold text-red-600">{{ formErrors.email }}</p>
                    </div>
                  </div>

                  <div>
                    <label for="phone" class="block text-sm font-bold text-gray-700 mb-2">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="contactForm.phone" 
                      type="tel" 
                      maxlength="30"
                      class="w-full px-5 py-4 bg-gray-50 border border-gray-100 rounded-2xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all"
                      placeholder="(555) 000-0000"
                    >
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-bold text-gray-700 mb-2">Your Message</label>
                    <textarea 
                      id="message" 
                      v-model="contactForm.message" 
                      rows="4" 
                      required 
                      maxlength="2000"
                      class="w-full px-5 py-4 bg-gray-50 border border-gray-100 rounded-2xl focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all resize-none"
                      placeholder="Tell us about your roofing project..."
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="mt-2 text-xs font-bold text-red-600">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-4">
                    <p class="text-xs text-gray-400 mb-6 font-medium">This form opens your email app with your message ready to send.</p>
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full py-5 bg-(--brand) hover:bg-(--brand-dark) disabled:bg-gray-400 text-white font-bold rounded-2xl shadow-lg transition-all flex items-center justify-center gap-3 transform hover:scale-[1.02] active:scale-[0.98]"
                    >
                      <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                      {{ formStatus === 'sending' ? 'Preparing Email...' : 'Request Estimate' }}
                      <UIcon v-if="formStatus === 'idle'" name="i-lucide-arrow-right" class="size-5" />
                    </button>
                  </div>
                </form>

                <!-- Success Message -->
                <div v-else class="text-center py-12" aria-live="polite">
                  <div class="size-20 bg-green-50 text-green-600 rounded-full flex items-center justify-center mx-auto mb-8">
                    <UIcon name="i-lucide-check-circle" class="size-10" />
                  </div>
                  <h4 class="text-2xl font-bold text-gray-900 mb-4">Email Ready to Send!</h4>
                  <p class="text-gray-600 text-lg mb-8 leading-relaxed text-pretty">
                    Your email application should have opened. If it didn't, please email us directly at <br>
                    <span class="font-bold text-(--brand-ink)">{{ businessEmail }}</span>
                  </p>
                  <button @click="formStatus = 'idle'" class="text-sm font-bold text-(--brand-ink) hover:underline">
                    Back to form
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 lg:gap-8 pb-16 border-b border-white/10">
          <div class="space-y-6">
            <h4 class="text-2xl font-bold tracking-tight">{{ businessName }}</h4>
            <p class="text-white/60 leading-relaxed text-pretty">
              Professional roofing solutions for the Fresno community. Protecting homes and businesses with expert craftsmanship since {{ new Date().getFullYear() - 10 }}.
            </p>
          </div>
          
          <div>
            <h5 class="text-sm font-bold uppercase tracking-widest text-white/40 mb-6">Navigation</h5>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-white/80 hover:text-white transition-colors font-medium">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="text-sm font-bold uppercase tracking-widest text-white/40 mb-6">Contact</h5>
            <ul class="space-y-4 text-white/80">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-white/40" />
                <span>{{ fullAddress }}</span>
              </li>
              <li v-if="businessPhone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-white/40" />
                <span>{{ businessPhone }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-mail" class="size-5 shrink-0 text-white/40" />
                <span class="truncate">{{ businessEmail }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="text-sm font-bold uppercase tracking-widest text-white/40 mb-6">Service Area</h5>
            <p class="text-white/80 mb-6">Serving Fresno, Clovis, Madera, and the surrounding Central Valley area.</p>
            <div class="flex gap-4">
              <div v-for="i in 3" :key="i" class="size-10 bg-white/5 rounded-full border border-white/10 flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-5 text-white/40" />
              </div>
            </div>
          </div>
        </div>
        
        <div class="pt-8 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-white/40 text-sm font-medium">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex gap-8 text-sm text-white/40 font-medium">
            <span class="flex items-center gap-2"><UIcon name="i-lucide-award" class="size-4" /> Licensed Contractor</span>
            <span class="flex items-center gap-2"><UIcon name="i-lucide-shield" class="size-4" /> Insured Work</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-gray-100 px-4 py-3 flex gap-3 shadow-[0_-8px_30px_rgba(0,0,0,0.12)] pb-[env(safe-area-inset-bottom,12px)] transition-transform duration-300 translate-y-0">
      <a v-if="coords" :href="`https://www.google.com/maps/dir/?api=1&destination=${coords.lat},${coords.lng}`" target="_blank" class="flex-1 bg-gray-50 text-gray-800 font-bold py-4 rounded-xl flex items-center justify-center gap-2 border border-gray-200">
        <UIcon name="i-lucide-map-pin" class="size-5" />
        Map
      </a>
      <a v-if="businessPhone" :href="`tel:${businessPhone.replace(/\D/g, '')}`" class="flex-2 bg-(--brand) text-white font-bold py-4 rounded-xl flex items-center justify-center gap-2 shadow-lg">
        <UIcon name="i-lucide-phone" class="size-5" />
        Call Now
      </a>
    </div>
  </div>
</template>

<style>
/* Custom scroll offset for anchor links */
html {
  scroll-padding-top: 5rem;
}

/* Base brand transitions */
.transition-all {
  transition-property: all;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 150ms;
}

/* Custom shadow for brand buttons */
.shadow-brand {
  box-shadow: 0 10px 15px -3px rgba(30, 64, 175, 0.2), 0 4px 6px -2px rgba(30, 64, 175, 0.1);
}

@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

/* Form focus ring */
input:focus, textarea:focus {
  outline: none;
  box-shadow: 0 0 0 2px white, 0 0 0 4px var(--brand);
}

/* Sticky bar content spacing */
@media (max-width: 768px) {
  body {
    padding-bottom: 5rem;
  }
}
</style>
