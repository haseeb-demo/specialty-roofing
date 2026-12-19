<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Brand Styling Variables
const brand = '#0e7490' // Cyan-800
const brandDark = '#155e75' // Cyan-900
const brandSoft = '#ecfeff' // Cyan-50
const brandInk = '#164e63' // Cyan-900

const rootStyle = computed(() => ({
  '--brand': brand,
  '--brand-dark': brandDark,
  '--brand-soft': brandSoft,
  '--brand-ink': brandInk
}))

// Fetch Data
const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Normalization Helpers
const clean = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const hasContent = (val: string) => val.length > 0 && val.toLowerCase() !== 'n/a'

// SEO and Meta
const businessName = computed(() => b.value?.title || 'Roofing Services')
const fullTitle = computed(() => `${businessName.value} | Roofing Contractor in Fresno`)
const description = computed(() => `Expert roofing contractor in Fresno, CA. Professional roof repair, maintenance, and installation services. Call ${b.value?.phone || ''} for assistance.`)

useSeoMeta({
  title: fullTitle.value,
  description: description.value,
  ogTitle: fullTitle.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: fullTitle.value,
  twitterDescription: description.value
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// Navigation
const navOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Contact', href: '#contact' }
]

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@specialtyroofing.com'}?subject=${encodeURIComponent('Enquiry via Website')}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  
  window.location.href = mailto
  status.value = 'success'
}

onMounted(() => {
  useHead({ htmlAttrs: { lang: 'en', class: 'scroll-smooth' } })
})
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" :style="rootStyle">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur border-b border-gray-100">
      <nav class="container mx-auto px-4 py-4 flex items-center justify-between">
        <a href="#" class="font-bold text-2xl text-(--brand)">{{ businessName }}</a>
        
        <div class="hidden md:flex gap-6 items-center">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-gray-600 hover:text-(--brand)">{{ link.name }}</a>
          <UButton :to="`tel:${b?.phone}`" variant="solid" color="cyan" class="bg-(--brand)">Call Now</UButton>
        </div>

        <button @click="navOpen = !navOpen" class="md:hidden" aria-label="Menu" :aria-expanded="navOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div v-if="navOpen" class="md:hidden border-t p-4 bg-white flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="navOpen = false">{{ link.name }}</a>
      </div>
    </header>

    <!-- Hero -->
    <section class="container mx-auto px-4 py-16 md:py-24 text-center">
      <h1 class="text-5xl md:text-6xl font-extrabold text-gray-900 mb-6">Expert Roofing Solutions in Fresno</h1>
      <p class="text-xl text-gray-600 max-w-2xl mx-auto mb-10">Professional, reliable roofing contractor serving the Fresno area. We specialize in high-quality repairs and installation.</p>
      <div class="flex flex-wrap justify-center gap-4">
        <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-(--brand)">Call (559) 449-1514</UButton>
        <UButton href="#contact" variant="outline" size="xl" color="gray">Send Enquiry</UButton>
      </div>
    </section>

    <!-- About -->
    <section id="about" class="bg-gray-50 py-16">
      <div class="container mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8">About Our Services</h2>
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <p class="text-lg leading-relaxed text-gray-700">At Specialty Roofing, we provide dedicated roofing services for residential and commercial properties in Fresno. Our team is committed to delivering durable, high-quality results for every client.</p>
          <div class="bg-white p-6 rounded-xl border border-gray-100">
            <h3 class="font-semibold mb-4">Why Choose Us?</h3>
            <ul class="space-y-2 text-gray-600">
              <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="text-(--brand)" /> Licensed & Insured</li>
              <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="text-(--brand)" /> Transparent Communication</li>
              <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="text-(--brand)" /> Wheelchair accessible parking available</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- Hours & Location -->
    <section id="contact" class="container mx-auto px-4 py-16">
      <div class="grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="text-3xl font-bold mb-6">Contact & Location</h2>
          <div class="space-y-4">
            <p class="flex gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand) shrink-0" /> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
            <p class="flex gap-3"><UIcon name="i-lucide-phone" class="text-(--brand) shrink-0" /> {{ b?.phone }}</p>
            <div class="mt-8">
              <h4 class="font-bold mb-2">Business Hours</h4>
              <ul class="text-sm space-y-1">
                <li v-for="(hours, day) in b?.open_hours" :key="day" class="flex justify-between max-w-xs">
                  <span>{{ day }}</span>
                  <span class="text-gray-600">{{ hours[0] }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>

        <!-- Contact Form -->
        <div class="bg-(--brand-soft) p-8 rounded-2xl">
          <h3 class="text-2xl font-bold mb-4">Send us an enquiry</h3>
          <form @submit.prevent="submitForm" class="space-y-4">
            <input type="text" v-model="form.website" class="hidden" tabindex="-1" aria-hidden="true" />
            
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-3 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input type="email" v-model="form.email" required class="w-full p-3 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required rows="4" class="w-full p-3 border rounded-md"></textarea>
            </div>
            
            <UButton type="submit" :disabled="status === 'sending'" class="w-full justify-center bg-(--brand)">
              {{ status === 'sending' ? 'Sending...' : 'Open Email to Send' }}
            </UButton>
            <p class="text-xs text-gray-500 text-center">This form opens your email app to send your message directly.</p>
            <div v-if="status === 'success'" class="text-sm text-green-700 bg-green-50 p-3 rounded text-center">Your email app should have opened!</div>
          </form>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
      <div class="container mx-auto px-4 text-center">
        <p class="font-bold text-xl mb-4">{{ businessName }}</p>
        <p class="text-gray-400 text-sm">© {{ new Date().getFullYear() }} All rights reserved. Located in Fresno, CA.</p>
      </div>
    </footer>
  </div>
</template>

<style>
:root {
  scroll-behavior: smooth;
}
</style>
