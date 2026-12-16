<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  longitude: 74.3186272,
  title: 'Best lawyer',
  category: 'Law firm',
  categories: ['Law firm'],
  address: 'Regal chowk, Mall Rd, Mozang Chungi, Lahore, 54000, Pakistan',
  open_hours: {
    Friday: ['9 AM–8 PM'],
    Monday: ['9 AM–8 PM'],
    Saturday: ['9 AM–8 PM'],
    Sunday: ['Closed'],
    Thursday: ['9 AM–8 PM'],
    Tuesday: ['9 AM–8 PM'],
    Wednesday: ['9 AM–8 PM']
  },
  phone: '+92 323 6686136',
  review_count: 5,
  review_rating: 5,
  latitude: 31.5617681,
  thumbnail: 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=1200&q=80',
  timezone: 'Asia/Karachi',
  complete_address: {
    borough: 'Mozang Chungi',
    street: 'Regal chowk, Mall Rd',
    city: 'Lahore',
    postal_code: '54000',
    country: 'PK'
  },
  user_reviews: [
    {
      Name: 'Syed Zia Shah',
      ProfilePicture: '',
      Rating: 5,
      Description: "Professional lawyer. Handled my case very professionally and I'm fully satisfied with his work. Keep it up.",
      published_at: '2026-10-23T12:34:48.703944Z'
    },
    {
      Name: 'Burhan Shah',
      ProfilePicture: '',
      Rating: 5,
      Description: 'Brilliant lawyer and a dedicated person az well as a good human being',
      published_at: '2026-10-23T12:41:19.959011Z'
    },
    {
      Name: 'Mian Usama 555',
      ProfilePicture: '',
      Rating: 5,
      Description: 'Best lawyer In Lahore Pakistan CH Mohsin Murtaza Cheema Saab',
      published_at: '2026-10-23T12:29:44.004764Z'
    },
    {
      Name: 'Abubakar Major',
      ProfilePicture: '',
      Rating: 5,
      Description: 'Highly recommend Mohsin Murtaza Cheema advocate',
      published_at: '2026-10-23T12:40:37.862263Z'
    },
    {
      Name: 'shahid warraich',
      ProfilePicture: '',
      Rating: 5,
      Description: 'Best lawyers in world',
      published_at: '2026-10-23T12:36:35.682924Z'
    }
  ]
}

const b = computed(() => (live.value && typeof live.value === 'object' ? live.value : fallbackData))

const businessTitle = computed(() => typeof b.value?.title === 'string' && b.value.title.trim() ? b.value.title.trim() : 'Legal Counsel')
const businessCategory = computed(() => typeof b.value?.category === 'string' && b.value.category.trim() ? b.value.category.trim() : 'Law Firm')
const businessAddress = computed(() => typeof b.value?.address === 'string' && b.value.address.trim() ? b.value.address.trim() : 'Lahore, Pakistan')
const businessPhone = computed(() => typeof b.value?.phone === 'string' && b.value.phone.trim() ? b.value.phone.trim() : '')
const reviewCount = computed(() => Number(b.value?.review_count) || 5)
const reviewRating = computed(() => Number(b.value?.review_rating) || 5.0)

const city = computed(() => {
  const c = b.value?.complete_address?.city
  return typeof c === 'string' && c.trim() ? c.trim() : 'Lahore'
})

const siteTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${city.value}`)
const siteDescription = computed(() => `Trusted legal representation and professional counsel located at ${businessAddress.value}. Rated ${reviewRating.value} out of 5 stars by clients.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: siteTitle,
  description: siteDescription,
  ogTitle: siteTitle,
  ogDescription: siteDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: siteTitle,
  twitterDescription: siteDescription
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

const mobileMenuOpen = ref(false)
const todayKey = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = typeof b.value?.timezone === 'string' ? b.value.timezone : undefined
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayKey.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayKey.value = days[new Date().getDay()]
  }
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

const handleContactSubmit = () => {
  if (contactForm.value.website.trim() !== '') {
    formStatus.value = 'success'
    formMessage.value = 'Your message has been received.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid email address.'
    return
  }

  const recipient = 'contact@example.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone.trim() || 'N/A'}\n\nMessage:\n${message}`)

  formStatus.value = 'success'
  formMessage.value = 'Your email app should have opened. If it did not, please call us or email directly.'

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
}
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-900 selection:bg-amber-900 selection:text-white font-sans antialiased" style="--brand: #1c1917; --brand-dark: #0c0a09; --brand-soft: #f5f5f4; --brand-ink: #292524;">
    
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-stone-900 focus:text-white">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#top" class="flex items-center gap-3">
          <div class="size-10 rounded-xs bg-stone-900 text-white flex items-center justify-center font-serif font-bold text-xl">
            {{ businessTitle.charAt(0) }}
          </div>
          <div>
            <span class="font-serif font-semibold text-lg tracking-tight block leading-tight">{{ businessTitle }}</span>
            <span class="text-xs text-stone-500 uppercase tracking-widest block">{{ businessCategory }}</span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#services" class="hover:text-stone-900 transition-colors">Practice Areas</a>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Client Reviews</a>
          <a href="#hours" class="hover:text-stone-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-stone-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-medium text-stone-900 bg-stone-100 px-4 py-2.5 rounded-xs hover:bg-stone-200 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-stone-700" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-5 py-2.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xs transition-colors shadow-xs">
            Book Consultation
          </a>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 text-stone-700 hover:text-stone-900"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-stone-700 font-medium border-b border-stone-100" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-stone-700 font-medium border-b border-stone-100" @click="mobileMenuOpen = false">Practice Areas</a>
        <a href="#reviews" class="block py-2 text-stone-700 font-medium border-b border-stone-100" @click="mobileMenuOpen = false">Client Reviews</a>
        <a href="#hours" class="block py-2 text-stone-700 font-medium border-b border-stone-100" @click="mobileMenuOpen = false">Hours</a>
        <a href="#contact" class="block py-2 text-stone-700 font-medium" @click="mobileMenuOpen = false">Contact</a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 text-sm font-medium text-stone-900 bg-stone-100 px-4 py-3 rounded-xs">
            <UIcon name="i-lucide-phone" class="size-4 text-stone-700" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center px-4 py-3 text-sm font-medium text-white bg-(--brand) rounded-xs" @click="mobileMenuOpen = false">
            Book Consultation
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative bg-stone-900 text-white py-24 lg:py-32 overflow-hidden">
        <div class="absolute inset-0 z-0 opacity-30 mix-blend-overlay">
          <img 
            :src="b?.thumbnail || 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=1600&q=80'" 
            alt="Law firm office interior" 
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
        </div>
        <div class="absolute inset-0 bg-gradient-to-r from-stone-950 via-stone-900/90 to-transparent z-1"></div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-xs bg-stone-800 border border-stone-700 text-stone-300 text-xs font-medium tracking-wide uppercase mb-6">
              <UIcon name="i-lucide-scale" class="size-3.5 text-amber-500" />
              <span>{{ businessCategory }} in {{ city }}</span>
            </div>

            <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-normal tracking-tight text-white mb-6 leading-tight">
              {{ businessTitle }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-300 font-light mb-10 leading-relaxed max-w-2xl">
              Professional legal counsel and dedicated advocacy in {{ city }}. Providing rigorous representation with integrity, diligence, and a commitment to achieving favorable outcomes for every client.
            </p>

            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 mb-12">
              <a href="#contact" class="inline-flex items-center justify-center px-8 py-4 text-sm font-medium text-stone-900 bg-white hover:bg-stone-100 rounded-xs transition-colors shadow-sm">
                Request Consultation
              </a>
              <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center gap-3 px-8 py-4 text-sm font-medium text-white bg-stone-800 hover:bg-stone-700 border border-stone-700 rounded-xs transition-colors">
                <UIcon name="i-lucide-phone" class="size-4 text-amber-500" />
                <span>Call {{ businessPhone }}</span>
              </a>
            </div>

            <div class="flex items-center gap-6 pt-6 border-t border-stone-800/80 text-sm text-stone-400">
              <div class="flex items-center gap-1.5">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <span class="font-semibold text-white ml-1">{{ reviewRating.toFixed(1) }}</span>
              </div>
              <span>•</span>
              <div>
                <span class="font-semibold text-white">{{ reviewCount }} Verified Client Reviews</span>
              </div>
              <span class="hidden sm:inline">•</span>
              <div class="hidden sm:flex items-center gap-1.5 text-stone-300">
                <UIcon name="i-lucide-map-pin" class="size-4 text-amber-500" />
                <span>{{ businessAddress }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="bg-white border-b border-stone-200 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
            <div class="flex items-start gap-4 p-4 rounded-xs bg-stone-50 border border-stone-100">
              <div class="p-3 bg-white border border-stone-200 rounded-xs text-stone-900 shadow-2xs">
                <UIcon name="i-lucide-shield-check" class="size-6 text-stone-800" />
              </div>
              <div>
                <h3 class="font-serif font-medium text-stone-900 mb-1">Professional Advocacy</h3>
                <p class="text-xs text-stone-600 leading-relaxed">Rigorous handling of legal cases with total professional dedication.</p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-xs bg-stone-50 border border-stone-100">
              <div class="p-3 bg-white border border-stone-200 rounded-xs text-stone-900 shadow-2xs">
                <UIcon name="i-lucide-award" class="size-6 text-stone-800" />
              </div>
              <div>
                <h3 class="font-serif font-medium text-stone-900 mb-1">Top-Rated Practice</h3>
                <p class="text-xs text-stone-600 leading-relaxed">Consistently rated 5 stars by satisfied clients across {{ city }}.</p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-xs bg-stone-50 border border-stone-100">
              <div class="p-3 bg-white border border-stone-200 rounded-xs text-stone-900 shadow-2xs">
                <UIcon name="i-lucide-map-pin" class="size-6 text-stone-800" />
              </div>
              <div>
                <h3 class="font-serif font-medium text-stone-900 mb-1">Central Location</h3>
                <p class="text-xs text-stone-600 leading-relaxed">Conveniently situated at {{ businessAddress }}.</p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-xs bg-stone-50 border border-stone-100">
              <div class="p-3 bg-white border border-stone-200 rounded-xs text-stone-900 shadow-2xs">
                <UIcon name="i-lucide-clock" class="size-6 text-stone-800" />
              </div>
              <div>
                <h3 class="font-serif font-medium text-stone-900 mb-1">Accessible Hours</h3>
                <p class="text-xs text-stone-600 leading-relaxed">Open Monday through Saturday to address your legal concerns.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-stone-800 text-xs font-semibold uppercase tracking-widest">
                <span class="w-8 h-px bg-stone-400"></span>
                <span>About Our Firm</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 tracking-tight leading-tight">
                Committed to legal excellence and unwavering client support in {{ city }}.
              </h2>
              <p class="text-stone-600 leading-relaxed font-light text-base">
                Operating from our office located at {{ businessAddress }}, <span class="font-medium text-stone-900">{{ businessTitle }}</span> provides dedicated counsel across civil, criminal, and corporate matters. We approach every case with meticulous preparation, strategic depth, and professional integrity.
              </p>
              <p class="text-stone-600 leading-relaxed font-light text-base">
                Our clients consistently emphasize our thoroughness, clear communication, and ethical responsibility. Whether managing complex disputes or providing routine advisory services, our objective remains securing the best possible resolution while maintaining absolute transparency.
              </p>

              <div class="pt-4 grid grid-cols-2 gap-6 border-t border-stone-200">
                <div>
                  <span class="block font-serif text-3xl text-stone-900 font-semibold mb-1">5.0</span>
                  <span class="text-xs text-stone-500 uppercase tracking-wider">Average Client Rating</span>
                </div>
                <div>
                  <span class="block font-serif text-3xl text-stone-900 font-semibold mb-1">100%</span>
                  <span class="text-xs text-stone-500 uppercase tracking-wider">Client Satisfaction</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="relative bg-stone-900 rounded-xs p-2 shadow-xl border border-stone-200">
                <div class="aspect-[4/3] overflow-hidden rounded-xs">
                  <img 
                    src="https://images.unsplash.com/photo-1453945619913-71ec918e5bbe?auto=format&fit=crop&w=1000&q=80" 
                    alt="Legal consultation workspace" 
                    class="w-full h-full object-cover hover:scale-105 transition-transform duration-700"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                  />
                </div>
                <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xs shadow-lg border border-stone-200 max-w-xs hidden sm:block">
                  <div class="flex items-center gap-3 mb-2">
                    <div class="w-2 h-2 rounded-full bg-emerald-600"></div>
                    <span class="text-xs font-semibold text-stone-900 uppercase tracking-wider">Client Focused</span>
                  </div>
                  <p class="text-xs text-stone-600 leading-relaxed">
                    "Handled my case very professionally and I'm fully satisfied with his work." — Syed Zia Shah
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Practice Areas / Services Section -->
      <section id="services" class="py-24 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 text-stone-800 text-xs font-semibold uppercase tracking-widest">
              <span class="w-8 h-px bg-stone-400"></span>
              <span>Practice Areas</span>
              <span class="w-8 h-px bg-stone-400"></span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 tracking-tight">
              Comprehensive Legal Services
            </h2>
            <p class="text-stone-600 font-light">
              Tailored legal representation built on thorough preparation, strategic insight, and professional integrity.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-stone-50 border border-stone-200 p-8 rounded-xs hover:border-stone-400 transition-colors flex flex-col justify-between">
              <div>
                <div class="size-12 bg-stone-900 text-white rounded-xs flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-scale" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-medium text-stone-900 mb-3">Civil Litigation</h3>
                <p class="text-stone-600 font-light text-sm leading-relaxed mb-6">
                  Representing clients in civil disputes, contractual disagreements, property matters, and formal court proceedings with strategic precision.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-2 text-xs font-semibold text-stone-900 uppercase tracking-wider hover:text-amber-700 transition-colors">
                <span>Inquire About Representation</span>
                <UIcon name="i-lucide-arrow-right" class="size-3.5" />
              </a>
            </div>

            <div class="bg-stone-50 border border-stone-200 p-8 rounded-xs hover:border-stone-400 transition-colors flex flex-col justify-between">
              <div>
                <div class="size-12 bg-stone-900 text-white rounded-xs flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-file-text" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-medium text-stone-900 mb-3">Document & Contract Review</h3>
                <p class="text-stone-600 font-light text-sm leading-relaxed mb-6">
                  Drafting, reviewing, and negotiating legal documents, agreements, and corporate instruments to protect your rights and mitigate risk.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-2 text-xs font-semibold text-stone-900 uppercase tracking-wider hover:text-amber-700 transition-colors">
                <span>Request Document Review</span>
                <UIcon name="i-lucide-arrow-right" class="size-3.5" />
              </a>
            </div>

            <div class="bg-stone-50 border border-stone-200 p-8 rounded-xs hover:border-stone-400 transition-colors flex flex-col justify-between">
              <div>
                <div class="size-12 bg-stone-900 text-white rounded-xs flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-user-check" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-medium text-stone-900 mb-3">Legal Consultation & Advisory</h3>
                <p class="text-stone-600 font-light text-sm leading-relaxed mb-6">
                  Providing clear, confidential, and actionable legal advice to help individuals and businesses navigate complex legal landscapes.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-2 text-xs font-semibold text-stone-900 uppercase tracking-wider hover:text-amber-700 transition-colors">
                <span>Schedule Consultation</span>
                <UIcon name="i-lucide-arrow-right" class="size-3.5" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-amber-500 text-xs font-semibold uppercase tracking-widest">
                <span class="w-8 h-px bg-amber-500"></span>
                <span>Why Clients Choose Us</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-normal text-white tracking-tight leading-tight">
                Dedicated advocacy grounded in professional standards.
              </h2>
              <p class="text-stone-300 font-light leading-relaxed">
                Our clients consistently note our dedication, responsiveness, and ethical thoroughness. We treat every case with the seriousness it deserves, ensuring clear communication at every stage of the legal process.
              </p>
              <div class="pt-4">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 text-sm font-medium text-stone-900 bg-white hover:bg-stone-100 rounded-xs transition-colors">
                  Speak With Counsel
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-stone-800/80 border border-stone-700 p-6 rounded-xs">
                <div class="text-amber-500 mb-4">
                  <UIcon name="i-lucide-user-check" class="size-6" />
                </div>
                <h3 class="font-serif font-medium text-lg mb-2 text-white">Dedicated & Approachable</h3>
                <p class="text-xs text-stone-300 leading-relaxed">
                  Described by clients as a dedicated person and a supportive human being who listens carefully to every detail.
                </p>
              </div>

              <div class="bg-stone-800/80 border border-stone-700 p-6 rounded-xs">
                <div class="text-amber-500 mb-4">
                  <UIcon name="i-lucide-briefcase" class="size-6" />
                </div>
                <h3 class="font-serif font-medium text-lg mb-2 text-white">Thorough Case Handling</h3>
                <p class="text-xs text-stone-300 leading-relaxed">
                  Meticulous attention to procedural requirements and case preparation to ensure optimal advocacy.
                </p>
              </div>

              <div class="bg-stone-800/80 border border-stone-700 p-6 rounded-xs">
                <div class="text-amber-500 mb-4">
                  <UIcon name="i-lucide-message-square" class="size-6" />
                </div>
                <h3 class="font-serif font-medium text-lg mb-2 text-white">Clear Communication</h3>
                <p class="text-xs text-stone-300 leading-relaxed">
                  Keeping clients fully informed of legal options, proceedings, and developments without unnecessary jargon.
                </p>
              </div>

              <div class="bg-stone-800/80 border border-stone-700 p-6 rounded-xs">
                <div class="text-amber-500 mb-4">
                  <UIcon name="i-lucide-award" class="size-6" />
                </div>
                <h3 class="font-serif font-medium text-lg mb-2 text-white">Proven Satisfaction</h3>
                <p class="text-xs text-stone-300 leading-relaxed">
                  Backed by consistent five-star ratings and enthusiastic recommendations from individuals and businesses.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-stone-100 border-b border-stone-200">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900">
            Need Professional Legal Guidance in {{ city }}?
          </h2>
          <p class="text-stone-600 font-light max-w-2xl mx-auto">
            Contact us today to discuss your case details and learn how we can assist you with your legal requirements.
          </p>
          <div class="pt-2 flex flex-wrap items-center justify-center gap-4">
            <a href="#contact" class="px-8 py-3.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xs transition-colors shadow-sm">
              Schedule a Consultation
            </a>
            <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="px-8 py-3.5 text-sm font-medium text-stone-900 bg-white hover:bg-stone-50 border border-stone-300 rounded-xs transition-colors">
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4 max-w-xl">
              <div class="inline-flex items-center gap-2 text-stone-800 text-xs font-semibold uppercase tracking-widest">
                <span class="w-8 h-px bg-stone-400"></span>
                <span>Client Feedback</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 tracking-tight">
                Selected Reviews
              </h2>
              <p class="text-stone-600 font-light">
                Read authentic feedback from clients who have experienced our legal representation.
              </p>
            </div>
            
            <div class="flex items-center gap-4 bg-stone-50 p-4 border border-stone-200 rounded-xs">
              <div class="text-3xl font-serif font-bold text-stone-900">{{ reviewRating.toFixed(1) }}</div>
              <div>
                <div class="flex text-amber-400 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <div class="text-xs text-stone-500 uppercase tracking-wider">Based on {{ reviewCount }} Google reviews</div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(review, index) in (b?.user_reviews || [])" 
              :key="review.review_id || index"
              class="bg-stone-50 border border-stone-200 p-8 rounded-xs flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center justify-between mb-6">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="text-xs text-stone-500">{{ review.When || 'Recently' }}</span>
                </div>
                
                <p class="text-stone-700 font-light text-sm leading-relaxed mb-6 italic">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-stone-200">
                <div class="size-10 rounded-full bg-stone-900 text-white font-serif font-medium flex items-center justify-center text-sm">
                  {{ review.Name ? review.Name.charAt(0) : 'C' }}
                </div>
                <div>
                  <span class="font-medium text-stone-900 text-sm block">{{ review.Name || 'Verified Client' }}</span>
                  <span class="text-xs text-stone-500">Google Reviewer</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 text-stone-800 text-xs font-semibold uppercase tracking-widest">
              <span class="w-8 h-px bg-stone-400"></span>
              <span>Availability</span>
              <span class="w-8 h-px bg-stone-400"></span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 tracking-tight">
              Office Hours
            </h2>
            <p class="text-stone-600 font-light">
              Visit our office or schedule a consultation during our regular business hours.
            </p>
          </div>

          <div class="bg-white border border-stone-200 rounded-xs shadow-sm overflow-hidden">
            <div class="divide-y divide-stone-200">
              <div 
                v-for="(hours, day) in (b?.open_hours || {})" 
                :key="day"
                class="flex items-center justify-between px-6 py-4 text-sm"
                :class="{ 'bg-stone-50 font-medium text-stone-900': todayKey === day }"
              >
                <div class="flex items-center gap-2">
                  <span class="text-stone-900">{{ day }}</span>
                  <span v-if="todayKey === day" class="text-xs bg-stone-200 text-stone-800 px-2 py-0.5 rounded-xs">Today</span>
                </div>
                <div class="text-stone-600">
                  <span v-if="Array.isArray(hours) && hours.length > 0">{{ hours.join(', ') }}</span>
                  <span v-else class="text-stone-400">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section class="py-24 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-stone-800 text-xs font-semibold uppercase tracking-widest">
                <span class="w-8 h-px bg-stone-400"></span>
                <span>Location & Office</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 tracking-tight leading-tight">
                Visit Our Office in {{ city }}
              </h2>
              <p class="text-stone-600 font-light leading-relaxed">
                Our office is centrally located to serve clients throughout the region. We welcome scheduled consultations at our primary location.
              </p>

              <div class="space-y-4 pt-4 border-t border-stone-200">
                <div class="flex items-start gap-3">
                  <div class="p-2 bg-stone-100 rounded-xs text-stone-800 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="font-medium text-stone-950 block text-sm">Address</span>
                    <span class="text-stone-600 text-sm">{{ businessAddress }}</span>
                  </div>
                </div>

                <div v-if="businessPhone" class="flex items-start gap-3">
                  <div class="p-2 bg-stone-100 rounded-xs text-stone-800 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="font-medium text-stone-950 block text-sm">Telephone</span>
                    <a :href="`tel:${businessPhone}`" class="text-stone-600 hover:text-stone-900 text-sm transition-colors">{{ businessPhone }}</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-[16/10] bg-stone-200 rounded-xs overflow-hidden border border-stone-200 shadow-sm relative">
                <iframe 
                  v-if="typeof b?.latitude === 'number' && typeof b?.longitude === 'number'"
                  class="w-full h-full border-0 filter grayscale contrast-125"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Law firm office location map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center bg-stone-100 text-stone-500 text-sm">
                  Location map available via external link
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-amber-500 text-xs font-semibold uppercase tracking-widest">
                <span class="w-8 h-px bg-amber-500"></span>
                <span>Get in Touch</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-normal text-white tracking-tight leading-tight">
                Request a Confidential Consultation
              </h2>
              <p class="text-stone-300 font-light leading-relaxed">
                Submit your inquiry through our secure form, or reach out directly via telephone. We look forward to assisting you with your legal needs.
              </p>

              <div class="space-y-4 pt-6 border-t border-stone-800">
                <div v-if="businessPhone" class="flex items-center gap-3 text-stone-300">
                  <div class="p-2.5 bg-stone-800 rounded-xs text-amber-500">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-stone-400 block uppercase tracking-wider">Call Us</span>
                    <a :href="`tel:${businessPhone}`" class="font-medium text-white hover:text-amber-400 transition-colors">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-stone-300">
                  <div class="p-2.5 bg-stone-800 rounded-xs text-amber-500">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-stone-400 block uppercase tracking-wider">Office Location</span>
                    <span class="font-medium text-white text-sm">{{ businessAddress }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-stone-800 border border-stone-700 p-8 sm:p-10 rounded-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div>
                    <label for="name" class="block text-xs font-semibold uppercase tracking-wider text-stone-300 mb-2">Your Name <span class="text-amber-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full bg-stone-900 border border-stone-700 rounded-xs px-4 py-3 text-white text-sm focus:outline-hidden focus:border-amber-500 transition-colors"
                      placeholder="Enter your full name"
                    />
                  </div>

                  <div>
                    <label for="email" class="block text-xs font-semibold uppercase tracking-wider text-stone-300 mb-2">Email Address <span class="text-amber-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full bg-stone-900 border border-stone-700 rounded-xs px-4 py-3 text-white text-sm focus:outline-hidden focus:border-amber-500 transition-colors"
                      placeholder="name@example.com"
                    />
                  </div>
                </div>

                <div>
                  <label for="phone" class="block text-xs font-semibold uppercase tracking-wider text-stone-300 mb-2">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full bg-stone-900 border border-stone-700 rounded-xs px-4 py-3 text-white text-sm focus:outline-hidden focus:border-amber-500 transition-colors"
                    placeholder="+92 ..."
                  />
                </div>

                <div>
                  <label for="message" class="block text-xs font-semibold uppercase tracking-wider text-stone-300 mb-2">Message / Case Details <span class="text-amber-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full bg-stone-900 border border-stone-700 rounded-xs px-4 py-3 text-white text-sm focus:outline-hidden focus:border-amber-500 transition-colors resize-y"
                    placeholder="Describe your inquiry or legal requirement..."
                  ></textarea>
                </div>

                <div v-if="formMessage" aria-live="polite" class="p-3 rounded-xs text-xs" :class="formStatus === 'error' ? 'bg-red-950/80 border border-red-800 text-red-200' : 'bg-emerald-950/80 border border-emerald-800 text-emerald-200'">
                  {{ formMessage }}
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full py-4 px-6 text-sm font-medium text-stone-900 bg-white hover:bg-stone-100 rounded-xs transition-colors shadow-sm flex items-center justify-center gap-2"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-arrow-right" class="size-4" />
                  </button>
                  <p class="text-xs text-stone-400 text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-stone-950 text-stone-400 py-16 border-t border-stone-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-xs bg-white text-stone-950 flex items-center justify-center font-serif font-bold">
                {{ businessTitle.charAt(0) }}
              </div>
              <span class="font-serif font-semibold text-lg text-white tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-sm font-light text-stone-400 max-w-sm leading-relaxed">
              Professional legal counsel and representation located at {{ businessAddress }}. Committed to rigorous advocacy, integrity, and client satisfaction.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="text-xs font-semibold uppercase tracking-wider text-white">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Office Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="text-xs font-semibold uppercase tracking-wider text-white">Contact Info</h3>
            <div class="space-y-2 text-sm text-stone-400">
              <p>{{ businessAddress }}</p>
              <p v-if="businessPhone"><a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a></p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-900 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>{{ businessCategory }} • {{ city }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-stone-200 px-4 py-3 flex items-center gap-3 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <a 
        v-if="businessPhone" 
        :href="`tel:${businessPhone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 text-sm font-medium text-stone-900 bg-stone-100 hover:bg-stone-200 rounded-xs transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-stone-800" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xs transition-colors shadow-2xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4 text-amber-500" />
        <span>Consultation</span>
      </a>
    </div>

  </div>
</template>
