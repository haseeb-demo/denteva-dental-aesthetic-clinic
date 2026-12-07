<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const siteTitle = computed(() => {
  const name = b.value?.title || 'Dental Clinic'
  const city = b.value?.complete_address?.city
  return city ? `${name} | Dental Clinic in ${city}` : `${name} | Dental Clinic`
})

useSeoMeta({
  title: siteTitle,
  description: `Professional dental and aesthetic clinic in ${b.value?.complete_address?.city || 'Karachi'}. Offering expert dental care, HydraFacial, and aesthetic treatments.`,
  ogTitle: siteTitle,
  ogDescription: `Visit ${b.value?.title || 'our clinic'} for professional dental and aesthetic services.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: siteTitle,
  twitterDescription: `Expert dental and aesthetic care.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// State
const mobileMenuOpen = ref(false)
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return s.toLowerCase() === 'n/a' ? '' : s
}

const clinicName = computed(() => cleanString(b.value?.title))
const clinicPhone = computed(() => cleanString(b.value?.phone))
const clinicAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return ''
  return `${addr.street || ''}, ${addr.borough || ''}, ${addr.city || ''}`.replace(/^, |, $/g, '')
})

// Form Logic
function submitForm() {
  if (form.value.website) return // Honeypot
  if (!form.value.name || !form.value.email || !form.value.message) {
    status.value = 'error'
    return
  }
  
  const body = `Name: ${form.value.name}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@denteva.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name + ' via website')}&body=${encodeURIComponent(body)}`
  
  window.location.href = mailto
  status.value = 'success'
}

onMounted(() => {
  // Logic for UI state if needed
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans antialiased" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#top" class="font-bold text-xl text-(--brand-ink)">{{ clinicName }}</a>
        
        <nav class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </nav>
        
        <UButton class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)" to="#contact">Book Now</UButton>
        <button class="md:hidden" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </div>
    </header>

    <!-- Mobile Menu -->
    <div v-if="mobileMenuOpen" class="md:hidden fixed inset-0 z-40 bg-white pt-20 px-4">
      <nav class="flex flex-col gap-6 text-lg" @click="mobileMenuOpen = false">
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#reviews">Reviews</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>

    <main id="top">
      <!-- Hero -->
      <section class="py-20 md:py-32 px-4 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto text-center space-y-6">
          <h1 class="text-5xl md:text-6xl font-extrabold tracking-tight text-slate-900">{{ clinicName }}</h1>
          <p class="text-xl text-slate-600 text-balance">Professional dental care and aesthetic treatments in {{ b?.complete_address?.city || 'Karachi' }}.</p>
          <div class="flex gap-4 justify-center pt-4">
            <UButton size="lg" class="bg-(--brand)" to="#contact">Book an Appointment</UButton>
            <UButton size="lg" variant="outline" to="tel:+923000765401">Call {{ clinicPhone }}</UButton>
          </div>
          <div v-if="b?.review_rating" class="pt-8 flex items-center justify-center gap-2">
            <UIcon name="i-lucide-star" class="text-amber-400" />
            <span class="font-bold">{{ b.review_rating }}</span>
            <span class="text-slate-500">based on {{ b.review_count }} reviews</span>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 px-4 max-w-5xl mx-auto">
        <h2 class="text-3xl font-bold mb-8">About Our Clinic</h2>
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <p class="text-lg text-slate-700 leading-relaxed">
            Welcome to {{ clinicName }}. We are dedicated to providing high-quality dental and aesthetic services with a focus on hygiene, professionalism, and patient comfort. Our expert team ensures you receive honest advice and personalized care.
          </p>
          <div class="bg-(--brand-soft) p-8 rounded-2xl border border-(--brand-ink)/10">
            <h3 class="font-bold mb-4">Why choose us?</h3>
            <ul class="space-y-3">
              <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-(--brand)" /> Professional Doctors</li>
              <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-(--brand)" /> Highly Hygienic Environment</li>
              <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="text-(--brand)" /> Modern Aesthetic Treatments</li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 px-4 bg-slate-50">
        <div class="max-w-5xl mx-auto">
          <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
          <div class="grid md:grid-cols-3 gap-6">
            <div v-for="rev in (b?.user_reviews || []).slice(0, 3)" :key="rev.review_id" class="bg-white p-6 rounded-xl border border-slate-200">
              <div class="flex items-center gap-2 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
                <div>
                  <div class="font-bold text-sm">{{ rev.Name }}</div>
                  <div class="flex text-amber-400 text-xs">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i > rev.Rating ? 'text-slate-200' : ''" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 text-sm line-clamp-4">{{ rev.text_original || rev.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 px-4 max-w-5xl mx-auto">
        <h2 class="text-3xl font-bold mb-12">Get in Touch</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div class="space-y-6">
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-map-pin" class="text-(--brand) mt-1" />
              <div>
                <p class="font-bold">Address</p>
                <p class="text-slate-600">{{ clinicAddress }}</p>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-phone" class="text-(--brand) mt-1" />
              <div>
                <p class="font-bold">Phone</p>
                <a :href="'tel:' + clinicPhone" class="text-(--brand-ink) hover:underline">{{ clinicPhone }}</a>
              </div>
            </div>
          </div>

          <form @submit.prevent="submitForm" class="space-y-4">
            <input type="hidden" name="website" v-model="form.website" tabindex="-1" aria-hidden="true" />
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required class="w-full p-2 border rounded-md h-32" />
            </div>
            <p class="text-xs text-slate-500">This form opens your email app with your message ready to send.</p>
            <UButton type="submit" class="bg-(--brand)" :disabled="status === 'sending'">Send Message</UButton>
            <div v-if="status === 'success'" class="text-green-600 text-sm">Your email app should have opened.</div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-8 bg-slate-900 text-slate-400 text-center text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ clinicName }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton class="flex-1 bg-(--brand)" to="tel:+923000765401">Call Now</UButton>
      <UButton class="flex-1 bg-(--brand)" to="#contact">Book</UButton>
    </div>
  </div>
</template>

<style>
/* Basic utility overrides */
.scroll-smooth { scroll-behavior: smooth; }
</style>
