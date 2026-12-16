<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
useSeoMeta({
  title: `${b.value?.title || 'Professional Lawyers Inn'} | Law Firm in ${b.value?.complete_address?.city || 'Lahore'}`,
  description: 'Professional legal services in Lahore specializing in civil litigation and family law. Trusted, experienced, and dedicated representation for your legal needs.',
  ogTitle: `${b.value?.title || 'Professional Lawyers Inn'}`,
  ogDescription: 'Expert legal counsel in Lahore for civil and family law matters.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Standard landscape OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

// Square WhatsApp image
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Utils
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const isMobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'success' | 'error'>('idle')

const submitForm = () => {
  const { name, email, message } = contactForm.value
  if (!name || !email || !message) return
  
  const mailtoLink = `mailto:${b.value?.phone || 'info@pli-law.pk'}?subject=${encodeURIComponent('Enquiry from ' + name + ' via website')}&body=${encodeURIComponent('Name: ' + name + '\nEmail: ' + email + '\nPhone: ' + contactForm.value.phone + '\n\nMessage:\n' + message)}`
  window.location.href = mailtoLink
  formStatus.value = 'success'
}

// Stats
const rating = b.value?.review_rating || 5
const reviews = b.value?.user_reviews || []
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans" style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-ink: #1e3a8a; --brand-soft: #eff6ff;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#top" class="text-xl font-bold text-(--brand-ink)">{{ b?.title }}</a>
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--brand)">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="bg-(--brand) text-white px-4 py-2 rounded-md text-sm font-medium hover:bg-(--brand-dark)">Contact Us</a>
        </div>
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Mobile Menu -->
    <div v-if="isMobileMenuOpen" class="md:hidden fixed inset-0 z-40 bg-white p-4 pt-24 space-y-4">
      <a href="#about" class="block text-lg" @click="isMobileMenuOpen = false">About</a>
      <a href="#services" class="block text-lg" @click="isMobileMenuOpen = false">Services</a>
      <a href="#reviews" class="block text-lg" @click="isMobileMenuOpen = false">Reviews</a>
      <a href="#contact" class="block text-lg" @click="isMobileMenuOpen = false">Contact</a>
    </div>

    <!-- Hero -->
    <section id="top" class="relative pt-20 pb-32 overflow-hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h1 class="text-5xl font-extrabold tracking-tight mb-6 text-gray-950">Expert Legal Counsel in Lahore</h1>
          <p class="text-xl text-gray-600 mb-8 leading-relaxed">Dedicated professional legal services at Professional Lawyers Inn. We provide expert representation for civil litigation and family law matters.</p>
          <div class="flex gap-4">
            <a href="#contact" class="bg-(--brand) text-white px-8 py-3 rounded-md font-semibold hover:bg-(--brand-dark)">Book Consultation</a>
            <a :href="`tel:${b?.phone}`" class="border border-gray-300 px-8 py-3 rounded-md font-semibold hover:bg-gray-50 flex items-center gap-2">
              <UIcon name="i-lucide-phone" /> Call Now
            </a>
          </div>
          <div class="mt-8 flex items-center gap-2">
            <div class="flex text-amber-400">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5" />
            </div>
            <span class="font-semibold text-gray-900">{{ b?.review_rating }}.0 rating</span>
            <span class="text-gray-500">based on {{ b?.review_count }} reviews</span>
          </div>
        </div>
        <div class="relative h-[400px] rounded-2xl overflow-hidden shadow-2xl">
          <img src="https://images.unsplash.com/photo-1589829545856-d1d4d38c6d4e?q=80&w=1000&auto=format&fit=crop" alt="Legal services environment" class="w-full h-full object-cover" referrerpolicy="no-referrer" fetchpriority="high" />
        </div>
      </div>
    </section>

    <!-- About -->
    <section id="about" class="py-24 bg-gray-50">
      <div class="max-w-3xl mx-auto px-4 text-center">
        <h2 class="text-3xl font-bold mb-8">Professional Excellence</h2>
        <p class="text-lg text-gray-600 mb-6 leading-relaxed">
          Professional Lawyers Inn (PLI) is a dedicated legal firm located in the heart of Lahore. Our practice is built on the pillars of honesty, professionalism, and diligent hard work. We understand that legal matters—whether family disputes or civil litigation—require a steady hand and a clear perspective.
        </p>
        <p class="text-lg text-gray-600 leading-relaxed">
          Our team focuses on providing personalized and strategic legal counsel to ensure our clients' interests are protected throughout the judicial process. We are proud to serve the Lahore community from our Barlas Building offices.
        </p>
      </div>
    </section>

    <!-- Reviews -->
    <section id="reviews" class="py-24">
      <div class="max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-16 text-center">Client Testimonials</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in reviews.slice(0, 3)" :key="review.review_id" class="p-6 border border-gray-100 rounded-xl bg-white shadow-sm">
            <div class="flex text-amber-400 mb-4">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" />
            </div>
            <p class="text-gray-600 italic mb-4">"{{ review.Description }}"</p>
            <p class="font-bold text-sm text-gray-950">— {{ review.Name }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="py-24 bg-(--brand-soft)">
      <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16">
        <div>
          <h2 class="text-3xl font-bold mb-6">Let's Discuss Your Legal Needs</h2>
          <p class="mb-8 text-gray-700">Fill out this form to prepare your enquiry. Once submitted, it will open your email application ready for you to send us the details.</p>
          <div class="space-y-4">
            <div class="flex items-center gap-4">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
              <p>{{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
            </div>
            <div class="flex items-center gap-4">
              <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
              <p>{{ b?.phone }}</p>
            </div>
          </div>
        </div>

        <form @submit.prevent="submitForm" class="bg-white p-8 rounded-xl border border-gray-100 shadow-md">
          <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
          <div class="space-y-4">
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="contactForm.name" required class="w-full p-2 border border-gray-200 rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="contactForm.email" type="email" required class="w-full p-2 border border-gray-200 rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="contactForm.message" required rows="4" class="w-full p-2 border border-gray-200 rounded-md"></textarea>
            </div>
            <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-md font-bold hover:bg-(--brand-dark)">Open Email to Send</button>
            <p class="text-xs text-gray-500 text-center">This form opens your email app with your message ready to send.</p>
          </div>
        </form>
      </div>
    </section>

    <!-- Footer -->
    <footer class="py-12 bg-gray-900 text-white text-center">
      <p class="font-bold mb-2">{{ b?.title }}</p>
      <p class="text-gray-400 text-sm max-w-lg mx-auto">Expert legal representation in Lahore, Pakistan. Professional Lawyers Inn provides dedicated civil and family law support.</p>
      <p class="mt-8 text-xs text-gray-600">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
    </footer>

    <!-- Mobile Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t border-gray-200 flex p-2 pb-[env(safe-area-inset-bottom)] gap-2">
      <a :href="`tel:${b?.phone}`" class="flex-1 bg-(--brand) text-white text-center py-3 rounded font-bold">Call</a>
      <a :href="b?.link" target="_blank" rel="noopener noreferrer" class="flex-1 bg-gray-100 text-center py-3 rounded font-bold">Directions</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
