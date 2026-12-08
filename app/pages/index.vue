<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Standard landscape OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

// Square WhatsApp image
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const { data: b } = await useFetch('/api/info.json', { default: () => null })

const language = 'en'
useHead({
  htmlAttrs: { lang: language, class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${b.value?.title || 'Business'} | Dental Clinic in Karachi`,
  description: `Professional dental care services in Karachi. Visit ${b.value?.title || 'our clinic'} for high-quality dental treatments in DHA Phase 6.`,
  ogTitle: `${b.value?.title || 'Business'} | Dental Clinic`,
  ogDescription: `Professional dental care services in Karachi at ${b.value?.title || 'our clinic'}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Business'}`,
  twitterDescription: `Professional dental care services in Karachi.`
})

// Utils
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const navOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const sections = [
  { id: 'about', name: 'About' },
  { id: 'reviews', name: 'Reviews' },
  { id: 'location', name: 'Location' },
  { id: 'contact', name: 'Contact' }
]

// Form State
const form = reactive({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'success'>('idle')

const submitForm = () => {
  if (form.website) return // Honeypot
  if (!form.name || !form.email || !form.message) return

  const mailto = `mailto:${b.value?.emails?.[0] || 'info@lumident.com'}?subject=${encodeURIComponent('Enquiry from ' + form.name + ' via the website')}&body=${encodeURIComponent('Name: ' + form.name + '\nEmail: ' + form.email + '\nPhone: ' + form.phone + '\n\nMessage:\n' + form.message)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-stone-900" style="--brand: #0f766e; --brand-dark: #0f5e57; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur border-b border-stone-200">
      <nav class="container mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold tracking-tight text-(--brand)">{{ b?.title }}</a>
        <div class="hidden md:flex gap-6 items-center">
          <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="text-sm font-medium hover:text-(--brand)">{{ s.name }}</a>
          <UButton :to="`tel:${b?.phone}`" variant="solid" color="primary">Call Now</UButton>
        </div>
        <button class="md:hidden p-2" @click="navOpen = !navOpen" aria-label="Menu" :aria-expanded="navOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="navOpen" class="md:hidden border-t p-4 flex flex-col gap-4">
        <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" @click="navOpen = false" class="text-lg font-medium">{{ s.name }}</a>
      </div>
    </header>

    <main>
      <!-- Hero -->
      <section id="hero" class="py-20 md:py-32 container mx-auto px-4 text-center">
        <UBadge variant="subtle" class="mb-4">Professional Dental Care</UBadge>
        <h1 class="text-5xl md:text-7xl font-extrabold mb-6 tracking-tight">{{ b?.title }}</h1>
        <p class="text-xl text-stone-600 mb-8 max-w-2xl mx-auto">Providing high-quality dental services in the heart of Karachi. Your smile is our priority.</p>
        <div class="flex gap-4 justify-center">
          <UButton :to="`tel:${b?.phone}`" size="xl" variant="solid">Call Now</UButton>
          <a href="#contact" class="px-6 py-3 rounded-lg border border-stone-300 font-medium hover:bg-stone-50">Send Enquiry</a>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="container mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">About Our Clinic</h2>
            <p class="text-lg text-stone-700 leading-relaxed">Located in the bustling Anum Tower, {{ b?.title }} offers a welcoming environment for all your dental needs. Our team is dedicated to providing efficient and professional care to our patients in Defence Housing Authority, Karachi.</p>
          </div>
          <div v-if="b?.thumbnail" class="rounded-2xl overflow-hidden shadow-xl">
            <img :src="b.thumbnail" alt="Clinic interior" class="w-full h-auto" loading="lazy" referrerpolicy="no-referrer">
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 container mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div v-for="rev in b?.user_reviews?.slice(0, 3)" :key="rev.review_id" class="p-6 border rounded-xl shadow-sm">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
              <div>
                <p class="font-bold">{{ rev.Name }}</p>
                <p class="text-xs text-stone-500">{{ rev.When }}</p>
              </div>
            </div>
            <div class="flex text-(--brand) mb-2">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= rev.Rating ? 'opacity-100' : 'opacity-20'" />
            </div>
            <p class="text-stone-700">{{ rev.text_original || 'Excellent service!' }}</p>
          </div>
        </div>
      </section>

      <!-- Location/Contact -->
      <section id="location" class="py-20 border-t">
        <div class="container mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-8">Location & Contact</h2>
            <div class="space-y-4 text-lg">
              <p><UIcon name="i-lucide-map-pin" class="mr-2" /> {{ b?.address }}</p>
              <p><UIcon name="i-lucide-phone" class="mr-2" /> {{ b?.phone }}</p>
            </div>
          </div>
          <div id="contact" class="p-8 bg-stone-50 rounded-2xl">
            <h3 class="text-2xl font-bold mb-6">Send us a message</h3>
            <form @submit.prevent="submitForm" class="space-y-4">
              <input type="hidden" name="website" v-model="form.website" tabindex="-1" aria-hidden="true">
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="form.name" required class="w-full p-2 border rounded-md" maxlength="100">
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="form.email" type="email" required class="w-full p-2 border rounded-md" maxlength="254">
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="form.message" required class="w-full p-2 border rounded-md h-32" maxlength="2000"></textarea>
              </div>
              <p class="text-xs text-stone-500">This form opens your email app with your message ready to send.</p>
              <UButton type="submit" variant="solid" size="lg" class="w-full justify-center">Send Enquiry</UButton>
              <p v-if="status === 'success'" class="text-green-600 text-sm mt-4">Your email app should have opened.</p>
            </form>
          </div>
        </div>
      </section>
    </main>

    <footer class="py-12 bg-stone-900 text-stone-400 text-center text-sm">
      <p class="mb-4 font-bold text-white uppercase tracking-widest">{{ b?.title }}</p>
      <p>&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" class="flex-1 justify-center" variant="solid">Call</UButton>
      <UButton :to="b?.link" target="_blank" icon="i-lucide-map" class="flex-1 justify-center" variant="outline">Directions</UButton>
    </div>
  </div>
</template>

<style>
.size-6 { width: 1.5rem; height: 1.5rem; }
</style>
