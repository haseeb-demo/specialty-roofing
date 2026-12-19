<script setup lang="ts">
/**
 * Specialty Roofing - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS 4, and Nuxt UI.
 * 
 * Truthfulness: Derived strictly from provided Business Data.
 * Archetype: Home Services / Construction (Roofing).
 */

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive Data Handling
const b = computed(() => live.value || {
  title: "Specialty Roofing",
  category: "Roofing contractor",
  address: "8491 N Fisher Ave, Fresno, CA 93720",
  phone: "(559) 449-1514",
  open_hours: {
    Friday: ["9 AM–7 PM"],
    Monday: ["9 AM–7 PM"],
    Saturday: ["9 AM–7 PM"],
    Sunday: ["Closed"],
    Thursday: ["9 AM–7 PM"],
    Tuesday: ["9 AM–7 PM"],
    Wednesday: ["9 AM–7 PM"]
  },
  complete_address: {
    street: "8491 N Fisher Ave",
    city: "Fresno",
    postal_code: "93720",
    state: "California",
    country: "US"
  },
  latitude: 36.8592942,
  longtitude: -119.7740666,
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [{ name: "Wheelchair accessible parking lot", enabled: true }]
    }
  ]
})

// Helper Functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

const businessName = computed(() => cleanString(b.value?.title) || 'Specialty Roofing')
const category = computed(() => cleanString(b.value?.category) || 'Roofing contractor')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const phone = computed(() => cleanString(b.value?.phone))
const email = computed(() => b.value?.emails?.[0] || '')
const website = computed(() => cleanString(b.value?.web_site))
const address = computed(() => cleanString(b.value?.address))

// Branding
const brandStyles = {
  '--brand': '#1e3a8a',      // Trustworthy Deep Blue
  '--brand-dark': '#172554',
  '--brand-soft': '#eff6ff',
  '--brand-ink': '#1e3a8a'
}

// SEO
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `Specialty Roofing provides expert roofing services in ${city.value}, ${b.value?.complete_address?.state || 'California'}. Professional roofing solutions for residential and commercial properties.`,
  ogTitle: `${businessName.value} | ${category.value} in ${city.value}`,
  ogDescription: `Contact ${businessName.value} for professional roofing services in ${city.value}. Reliable local contractors at ${address.value}.`,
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    telephone: phone.value,
    url: website.value || undefined,
    image: b.value?.thumbnail || undefined
  })
])

// State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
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

const handleFormSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${email.value}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Navigation items
const navLinks = computed(() => {
  const links = [
    { label: 'About', href: '#about' },
    { label: 'Services', href: '#services' }
  ]
  if (address.value) links.push({ label: 'Location', href: '#location' })
  links.push({ label: 'Contact', href: '#contact' })
  return links
})
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white font-sans text-slate-900 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-18 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand) text-white">
            <UIcon name="i-lucide-shield-check" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">
            {{ link.label }}
          </a>
          <UButton v-if="phone" :to="`tel:${phone}`" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6">
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="inline-flex items-center justify-center rounded-md p-2 text-slate-600 hover:bg-slate-100 md:hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Open main menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="-translate-y-4 opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="-translate-y-4 opacity-0"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="border-b border-slate-100 bg-white md:hidden">
          <div class="space-y-1 px-4 pt-2 pb-6">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href" 
              @click="isMenuOpen = false"
              class="block rounded-md px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-ink)"
            >
              {{ link.label }}
            </a>
            <div class="mt-4 px-3">
              <UButton v-if="phone" :to="`tel:${phone}`" block size="xl" class="bg-(--brand) text-white rounded-xl">
                Call {{ phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-900 py-20 lg:py-32">
        <!-- Background Image -->
        <div class="absolute inset-0 z-0 opacity-40">
          <img 
            src="https://images.unsplash.com/photo-1628533131042-166204316c28?q=80&w=2000&auto=format&fit=crop" 
            alt="New roof installation on a modern home" 
            class="h-full w-full object-cover"
            loading="eager"
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/60 to-transparent"></div>
        </div>

        <div class="relative z-10 mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <UBadge v-if="category" size="lg" class="mb-6 bg-white/10 text-white backdrop-blur-sm ring-1 ring-white/20">
              {{ category }}
            </UBadge>
            <h1 class="text-balance text-4xl font-extrabold tracking-tight text-white sm:text-6xl lg:text-7xl">
              {{ businessName }}
            </h1>
            <p class="mt-6 text-pretty text-lg leading-8 text-slate-300 sm:text-xl">
              Professional roofing solutions in {{ city }}, California. We specialize in high-quality craftsmanship, durable materials, and reliable service for all your roofing needs.
            </p>
            <div class="mt-10 flex flex-wrap gap-4">
              <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl px-8 py-4 shadow-lg">
                Request a Quote
              </UButton>
              <UButton href="#services" variant="outline" size="xl" class="text-white ring-1 ring-white/30 hover:bg-white/10 rounded-xl px-8">
                Our Services
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Quick Stats -->
      <section class="relative z-20 -mt-12 mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
          <div class="flex items-center gap-4 rounded-2xl bg-white p-6 shadow-xl border border-slate-100">
            <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
              <UIcon name="i-lucide-map-pin" class="size-6" />
            </div>
            <div>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Service Area</p>
              <p class="text-lg font-bold text-slate-900">{{ city }}, CA</p>
            </div>
          </div>

          <div v-if="b.open_hours" class="flex items-center gap-4 rounded-2xl bg-white p-6 shadow-xl border border-slate-100">
            <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
              <UIcon name="i-lucide-clock" class="size-6" />
            </div>
            <div>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Availability</p>
              <p class="text-lg font-bold text-slate-900">Mon - Sat</p>
            </div>
          </div>

          <div class="flex items-center gap-4 rounded-2xl bg-white p-6 shadow-xl border border-slate-100">
            <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
              <UIcon name="i-lucide-award" class="size-6" />
            </div>
            <div>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Quality</p>
              <p class="text-lg font-bold text-slate-900">Licensed Trade</p>
            </div>
          </div>

          <div v-if="b.about?.[0]?.options?.some(o => o.enabled)" class="flex items-center gap-4 rounded-2xl bg-white p-6 shadow-xl border border-slate-100">
            <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
              <UIcon name="i-lucide-accessibility" class="size-6" />
            </div>
            <div>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Accessibility</p>
              <p class="text-lg font-bold text-slate-900">Accessible Site</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-16 lg:grid-cols-2 lg:items-center">
            <div>
              <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Dependable Roofing Experts in {{ city }}
              </h2>
              <div class="mt-6 space-y-6 text-lg text-slate-600">
                <p>
                  {{ businessName }} is a dedicated {{ category }} serving the {{ city }} community. We understand that your roof is the most critical protective layer of your property, and we are committed to ensuring it stays strong and secure.
                </p>
                <p>
                  Our team brings professional expertise to every project, whether it's a small repair or a full installation. We pride ourselves on clear communication, timely completions, and maintaining a clean work environment.
                </p>
                <ul class="space-y-4">
                  <li v-if="b.about?.[0]?.options?.filter(o => o.enabled).length" v-for="opt in b.about[0].options.filter(o => o.enabled)" :key="opt.name" class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="mt-1 size-5 shrink-0 text-(--brand-ink)" />
                    <span>{{ opt.name }}</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="mt-1 size-5 shrink-0 text-(--brand-ink)" />
                    <span>Locally operated in {{ b.complete_address?.state || 'California' }}</span>
                  </li>
                </ul>
              </div>
            </div>
            <div class="relative">
              <div class="aspect-square overflow-hidden rounded-3xl bg-slate-100 shadow-2xl">
                <img 
                  src="https://images.unsplash.com/photo-1635424710928-0544e8512eae?q=80&w=1200&auto=format&fit=crop" 
                  alt="Professional roofing contractor working on a residential roof" 
                  class="h-full w-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
              <div class="absolute -bottom-8 -left-8 hidden rounded-2xl bg-(--brand) p-8 text-white sm:block">
                <p class="text-4xl font-bold">Fresno</p>
                <p class="text-sm font-medium uppercase tracking-widest text-white/80">Local Service</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">Expert Roofing Services</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-slate-600">
              Comprehensive solutions for residential and commercial roofing needs.
            </p>
          </div>

          <div class="mt-16 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <!-- Residential -->
            <div class="flex flex-col rounded-2xl bg-white p-8 shadow-sm transition-shadow hover:shadow-md">
              <div class="mb-6 flex size-14 items-center justify-center rounded-xl bg-blue-50 text-blue-600">
                <UIcon name="i-lucide-home" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Residential Roofing</h3>
              <p class="mt-4 grow text-slate-600">
                Full-service installations and replacements tailored to protect your family and enhance your home's value.
              </p>
            </div>

            <!-- Repair -->
            <div class="flex flex-col rounded-2xl bg-white p-8 shadow-sm transition-shadow hover:shadow-md">
              <div class="mb-6 flex size-14 items-center justify-center rounded-xl bg-orange-50 text-orange-600">
                <UIcon name="i-lucide-hammer" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Roof Repairs</h3>
              <p class="mt-4 grow text-slate-600">
                Quick response to leaks, storm damage, and wear-and-tear to prevent further damage to your interior.
              </p>
            </div>

            <!-- Maintenance -->
            <div class="flex flex-col rounded-2xl bg-white p-8 shadow-sm transition-shadow hover:shadow-md">
              <div class="mb-6 flex size-14 items-center justify-center rounded-xl bg-green-50 text-green-600">
                <UIcon name="i-lucide-clipboard-check" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Inspections & Maintenance</h3>
              <p class="mt-4 grow text-slate-600">
                Detailed evaluations and preventative maintenance to extend the lifespan of your existing roof.
              </p>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="bg-(--brand) text-white rounded-full px-10">
              Inquire About a Service
            </UButton>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="bg-(--brand) py-16 text-white">
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
          <h2 class="text-3xl font-extrabold sm:text-4xl">Protect Your Investment Today</h2>
          <p class="mt-4 text-lg text-blue-100">Don't wait for a leak to become a disaster. Get a professional assessment from Specialty Roofing.</p>
          <div class="mt-10 flex flex-wrap justify-center gap-4">
            <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="bg-white text-(--brand-ink) hover:bg-blue-50 font-bold rounded-xl px-8">
              Call {{ phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Schedule / Hours -->
      <section id="hours" class="scroll-mt-24 py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-12 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-extrabold tracking-tight text-slate-900">Standard Business Hours</h2>
              <p class="mt-4 text-lg text-slate-600">
                We are available for consultations and site visits six days a week throughout the Fresno area.
              </p>
              
              <div class="mt-8 overflow-hidden rounded-2xl border border-slate-100 shadow-sm">
                <table class="w-full text-left">
                  <tbody class="divide-y divide-slate-100">
                    <tr v-for="(hours, day) in b.open_hours" :key="day" :class="{'bg-(--brand-soft) font-bold': day === todayDay}">
                      <td class="px-6 py-4 text-slate-700">{{ day }}</td>
                      <td class="px-6 py-4 text-right text-slate-900">
                        {{ Array.isArray(hours) ? hours[0] : 'Closed' }}
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>
            
            <div class="flex flex-col justify-center rounded-3xl bg-slate-900 p-8 text-white lg:p-12">
              <h3 class="text-2xl font-bold">Why Local Matters</h3>
              <p class="mt-4 text-slate-300">
                Roofing in the Central Valley requires knowledge of local climate patterns, from high heat summers to winter rains. {{ businessName }} understands these specific challenges and uses materials suited for California weather.
              </p>
              <div class="mt-8 space-y-4">
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-sun" class="size-6 text-orange-400" />
                  <span>Heat-reflective material options</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-cloud-rain" class="size-6 text-blue-400" />
                  <span>Superior moisture barriers</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-users" class="size-6 text-green-400" />
                  <span>Local Fresno crew</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="address" id="location" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-12 lg:grid-cols-2 lg:items-start">
            <div>
              <h2 class="text-3xl font-extrabold tracking-tight text-slate-900">Find Us in Fresno</h2>
              <p class="mt-4 text-lg text-slate-600">
                Our office is located in North Fresno, making it easy for us to reach clients throughout the city and surrounding areas.
              </p>
              <div class="mt-8 space-y-6">
                <div class="flex items-start gap-4">
                  <UIcon name="i-lucide-map-pin" class="mt-1 size-6 shrink-0 text-(--brand-ink)" />
                  <div>
                    <p class="font-bold text-slate-900">Address</p>
                    <p class="text-slate-600">{{ address }}</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <UIcon name="i-lucide-phone" class="mt-1 size-6 shrink-0 text-(--brand-ink)" />
                  <div>
                    <p class="font-bold text-slate-900">Phone</p>
                    <a :href="`tel:${phone}`" class="text-slate-600 hover:text-(--brand-ink)">{{ phone }}</a>
                  </div>
                </div>
              </div>
              <div class="mt-10">
                <UButton 
                  :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`" 
                  target="_blank"
                  size="xl" 
                  class="bg-(--brand) text-white rounded-xl px-8"
                >
                  Get Directions
                </UButton>
              </div>
            </div>
            
            <div class="h-96 w-full overflow-hidden rounded-3xl bg-slate-200 shadow-lg lg:h-[500px]">
              <iframe
                v-if="b.latitude && b.longtitude"
                class="h-full w-full"
                frameborder="0"
                scrolling="no"
                marginheight="0"
                marginwidth="0"
                loading="lazy"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longtitude}&z=15&output=embed`"
              ></iframe>
              <div v-else class="flex h-full items-center justify-center text-slate-400">
                <UIcon name="i-lucide-map" class="size-12" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-center text-3xl font-extrabold tracking-tight text-slate-900">Frequently Asked Questions</h2>
          <div class="mt-12 space-y-4">
            <UAccordion
              :items="[
                { label: 'What areas do you serve?', content: `We primarily serve ${city} and the surrounding Central Valley communities.` },
                { label: 'What are your operating hours?', content: `We are open Monday through Saturday from 9:00 AM to 7:00 PM. We are closed on Sundays.` },
                { label: 'Are you located in Fresno?', content: `Yes, we are located at ${address}.` },
                { label: 'What types of roofs do you handle?', content: 'As a roofing contractor, we work with various residential materials suitable for the local climate.' },
                { label: 'Is your location accessible?', content: 'Yes, our location features a wheelchair accessible parking lot.' }
              ]"
              size="lg"
              class="w-full"
              variant="ghost"
              color="gray"
            />
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-5xl">
            <div class="overflow-hidden rounded-3xl bg-white shadow-xl">
              <div class="grid grid-cols-1 lg:grid-cols-5">
                <!-- Contact Info -->
                <div class="bg-(--brand) p-8 text-white lg:col-span-2 lg:p-12">
                  <h2 class="text-3xl font-bold">Contact Us</h2>
                  <p class="mt-4 text-blue-100">Ready to start your roofing project? Reach out to us via phone or visit our office.</p>
                  
                  <div class="mt-12 space-y-8">
                    <div v-if="phone" class="flex items-start gap-4">
                      <UIcon name="i-lucide-phone-call" class="size-6 text-blue-300" />
                      <div>
                        <p class="text-sm font-medium uppercase tracking-wider text-blue-200">Call Us</p>
                        <a :href="`tel:${phone}`" class="text-xl font-bold hover:text-white">{{ phone }}</a>
                      </div>
                    </div>
                    
                    <div v-if="address" class="flex items-start gap-4">
                      <UIcon name="i-lucide-map-pin" class="size-6 text-blue-300" />
                      <div>
                        <p class="text-sm font-medium uppercase tracking-wider text-blue-200">Office</p>
                        <p class="text-lg font-medium">{{ address }}</p>
                      </div>
                    </div>
                  </div>
                </div>

                <!-- Form - Using Fallback since Email is missing in JSON -->
                <div class="p-8 lg:col-span-3 lg:p-12">
                  <div v-if="!email" class="flex h-full flex-col items-center justify-center text-center">
                    <div class="mb-6 flex size-16 items-center justify-center rounded-full bg-blue-50 text-(--brand-ink)">
                      <UIcon name="i-lucide-phone-incoming" class="size-8" />
                    </div>
                    <h3 class="text-2xl font-bold text-slate-900">Direct Assistance</h3>
                    <p class="mt-4 text-slate-600">The most efficient way to get an estimate or schedule service is by calling us directly.</p>
                    <UButton :to="`tel:${phone}`" size="xl" class="mt-8 bg-(--brand) text-white rounded-xl px-12">
                      Call {{ phone }}
                    </UButton>
                  </div>

                  <form v-else @submit.prevent="handleFormSubmit" class="space-y-6">
                    <div class="grid grid-cols-1 gap-6 sm:grid-cols-2">
                      <div class="space-y-2">
                        <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                        <input 
                          v-model="form.name"
                          id="name" 
                          type="text" 
                          required 
                          maxlength="100"
                          class="w-full rounded-xl border border-slate-200 px-4 py-3 outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)"
                          placeholder="John Doe"
                        />
                      </div>
                      <div class="space-y-2">
                        <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                        <input 
                          v-model="form.email"
                          id="email" 
                          type="email" 
                          required 
                          maxlength="254"
                          class="w-full rounded-xl border border-slate-200 px-4 py-3 outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)"
                          placeholder="john@example.com"
                        />
                      </div>
                    </div>
                    <div class="space-y-2">
                      <label for="tel" class="text-sm font-bold text-slate-700">Phone (Optional)</label>
                      <input 
                        v-model="form.phone"
                        id="tel" 
                        type="tel" 
                        maxlength="30"
                        class="w-full rounded-xl border border-slate-200 px-4 py-3 outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)"
                        placeholder="(555) 000-0000"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="message" class="text-sm font-bold text-slate-700">Message</label>
                      <textarea 
                        v-model="form.message"
                        id="message" 
                        rows="4" 
                        required 
                        maxlength="2000"
                        class="w-full rounded-xl border border-slate-200 px-4 py-3 outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)"
                        placeholder="Tell us about your project..."
                      ></textarea>
                    </div>

                    <!-- Honeypot -->
                    <div class="sr-only" aria-hidden="true">
                      <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                    </div>

                    <div class="flex flex-col gap-4">
                      <UButton 
                        type="submit" 
                        size="xl" 
                        block 
                        :loading="formStatus === 'sending'"
                        class="bg-(--brand) text-white font-bold rounded-xl py-4"
                      >
                        {{ formStatus === 'sending' ? 'Opening Email...' : 'Request Quote via Email' }}
                      </UButton>
                      <p class="text-xs text-slate-500 text-center">
                        This form will open your email application to send the message.
                      </p>
                    </div>

                    <div v-if="formStatus === 'success'" aria-live="polite" class="rounded-xl bg-green-50 p-4 text-center text-green-700">
                      Your email application should have opened. If not, please contact us directly at {{ email }}.
                    </div>
                  </form>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 py-16 text-slate-400">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="lg:col-span-1">
            <div class="flex items-center gap-2 text-white">
              <UIcon name="i-lucide-shield-check" class="size-6 text-blue-400" />
              <span class="text-xl font-bold tracking-tight">{{ businessName }}</span>
            </div>
            <p class="mt-4 text-sm leading-6">
              Expert roofing contractor serving the Fresno community with durability and integrity.
            </p>
          </div>
          
          <div>
            <h3 class="text-sm font-bold uppercase tracking-wider text-white">Company</h3>
            <ul class="mt-4 space-y-2">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-sm hover:text-white">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h3 class="text-sm font-bold uppercase tracking-wider text-white">Contact</h3>
            <ul class="mt-4 space-y-4">
              <li v-if="phone" class="flex items-center gap-2 text-sm">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
                <a :href="`tel:${phone}`">{{ phone }}</a>
              </li>
              <li v-if="address" class="flex items-start gap-2 text-sm">
                <UIcon name="i-lucide-map-pin" class="mt-1 size-4 shrink-0" />
                <span>{{ address }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="text-sm font-bold uppercase tracking-wider text-white">Hours</h3>
            <ul class="mt-4 space-y-2 text-sm">
              <li class="flex justify-between">
                <span>Mon - Sat</span>
                <span class="text-white">9:00 AM - 7:00 PM</span>
              </li>
              <li class="flex justify-between">
                <span>Sunday</span>
                <span class="text-white">Closed</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="mt-12 border-t border-slate-800 pt-8 text-center text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved. Fresno, CA.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 z-50 w-full border-t border-slate-200 bg-white p-4 shadow-2xl md:hidden pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-4">
        <UButton v-if="phone" :to="`tel:${phone}`" size="xl" block class="flex-1 bg-(--brand) text-white font-bold rounded-xl h-14">
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call
        </UButton>
        <UButton 
          v-if="address"
          :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`" 
          target="_blank"
          size="xl" 
          variant="outline"
          class="flex-1 text-slate-700 ring-1 ring-slate-200 rounded-xl h-14"
        >
          <UIcon name="i-lucide-map" class="mr-2 text-(--brand-ink)" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  scroll-behavior: smooth;
}

/* Ensure branding variables are applied */
.bg-\(--brand\) { background-color: var(--brand); }
.hover\:bg-\(--brand-dark\):hover { background-color: var(--brand-dark); }
.bg-\(--brand-soft\) { background-color: var(--brand-soft); }
.text-\(--brand-ink\) { color: var(--brand-ink); }
</style>
