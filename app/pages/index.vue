<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const rawData = {
  "longitude": 67.05701669999999,
  "input_id": "5c933587-48f0-4be1-b7fd-b7369534ac30",
  "link": "https://www.google.com/maps/place/The+Dental+Healers/data=!4m7!3m6!1s0x3eb33c3017c0cb7f:0x16d0c49941e11e!8m2!3d24.8420484!4d67.0570167!16s%2Fg%2F11f40l8kh_!19sChIJf8vAFzA8sz4RHuFBmcTQFgA?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "6421992291033374",
  "title": "The Dental Healers",
  "categories": [
    "Dental clinic"
  ],
  "category": "Dental clinic",
  "address": "R3R4+RR6 The Dental Healers, Commercial Area A Phase 2 Karachi, Pakistan",
  "open_hours": {
    "Friday": [
      "4–9 PM"
    ],
    "Monday": [
      "4–9 PM"
    ],
    "Saturday": [
      "4–9 PM"
    ],
    "Sunday": [
      "Closed"
    ],
    "Thursday": [
      "4–9 PM"
    ],
    "Tuesday": [
      "4–9 PM"
    ],
    "Wednesday": [
      "4–9 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 321 2679957",
  "plus_code": "",
  "review_count": 15,
  "review_rating": 4.3,
  "reviews_per_rating": {
    "1": 2,
    "2": 0,
    "3": 0,
    "4": 2,
    "5": 11
  },
  "latitude": 24.8420484,
  "longtitude": 67.05701669999999,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLf5H7IUIROXZqOcSIiAZRPEpi2AXOcJlPI-378Jnt_39Po5G80eCr6lekQaJmDXc1Uj9YCbk-pbN5nNigeAR7bJ-hNLbOEJz7p-zKr_d-Nt0iT4dsj1B66W6cKD3dumH60V226P5g=w408-h249-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33c3017c0cb7f:0x16d0c49941e11e",
  "street_view_url": "",
  "place_id": "ChIJf8vAFzA8sz4RHuFBmcTQFgA",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "",
    "name": "The Dental Healers (Owner)",
    "link": ""
  },
  "complete_address": {
    "borough": "Commercial Area A Phase 2",
    "street": "R3R4+RR6",
    "city": "Karachi",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Hafsa Butt",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocKd4XWavld1UDo8kwn2rMeNpwhDDukRvqoK3uZsLgsniUbwEA=s120-c-rp-mo-br100",
      "Rating": 1,
      "Description": "Very disappointing experience. The doctor was impatient, lacked empathy, and made me feel judged by repeatedly commenting on my previous crowns and extractions. His communication was unprofessional and insensitive. Patients with dental trauma deserve kindness, patience, and clear explanations—not criticism. I left feeling upset and will not recommend this clinic.",
      "Images": null,
      "When": "4 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2pOeFNtWjViMDVIUlRkVmNUVTNUak5KUXkxVmJYYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 1,
      "author_url": "https://www.google.com/maps/contrib/108695836303383003364/reviews?hl=en-US",
      "posted_at_unix_micros": 1784449705115804,
      "updated_at_unix_micros": 1784449705115804,
      "language": "en",
      "translated_lang": "",
      "text_original": "Very disappointing experience. The doctor was impatient, lacked empathy, and made me feel judged by repeatedly commenting on my previous crowns and extractions. His communication was unprofessional and insensitive. Patients with dental trauma deserve kindness, patience, and clear explanations—not criticism. I left feeling upset and will not recommend this clinic.",
      "text_translated": "",
      "published_at": "2026-07-19T08:28:25.115804Z"
    },
    {
      "Name": "Rehana Majeed",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocK4PZvPX57QAzyLIDdlYid0a9n_pslWSZRZiKF89okvW3EDgw=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Respected Dr. Yawar Ali Abidi and Dr. Abbas Mehdi,\n\nI want to express my heartfelt gratitude and deep appreciation for your outstanding work.\n\nDr. Yawar Ali Abidi – Your skillful hands and precision during my implant surgery truly reflect mastery in your field. The way you performed the procedure with such care and expertise gave me full confidence and comfort.\n\nDr. Abbas Mehdi – Your exceptional work as a prosthodontist has completed my treatment with perfection. The artistry and attention to detail you have shown highlight your dedication to restoring smiles beautifully.\n\nTogether, you both are truly the Architects of Dentistry – combining science, skill, and compassion to create results that go beyond expectations. I feel blessed to have been treated by such remarkable professionals.\n\nWith warm regards and sincere appreciation,\nRehana Majeed",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25STmNWRTJSbDkxWWxwU1pHSkNlSEZ1Y1hwVVNuYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/103271765760100646478/reviews?hl=en-US",
      "posted_at_unix_micros": 1759151556589774,
      "updated_at_unix_micros": 1759151556589774,
      "language": "en",
      "translated_lang": "",
      "text_original": "Respected Dr. Yawar Ali Abidi and Dr. Abbas Mehdi,\n\nI want to express my heartfelt gratitude and deep appreciation for your outstanding work.\n\nDr. Yawar Ali Abidi – Your skillful hands and precision during my implant surgery truly reflect mastery in your field. The way you performed the procedure with such care and expertise gave me full confidence and comfort.\n\nDr. Abbas Mehdi – Your exceptional work as a prosthodontist has completed my treatment with perfection. The artistry and attention to detail you have shown highlight your dedication to restoring smiles beautifully.\n\nTogether, you both are truly the Architects of Dentistry – combining science, skill, and compassion to create results that go beyond expectations. I feel blessed to have been treated by such remarkable professionals.\n\nWith warm regards and sincere appreciation,\nRehana Majeed",
      "text_translated": "",
      "published_at": "2025-09-29T13:12:36.589774Z"
    },
    {
      "Name": "Umm_E Haadi",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJdCFQ-eXxyuE13pcCtwg_U8oy1Qwie-LGUQEoXlWaG3TAOjQ=s120-c-rp-mo-br100",
      "Rating": 1,
      "Description": "two years ago I had a root canal done on one tooth previously, and thankfully, I've had no issues with it till now, and I didn't even experience any pain during the procedure. I've recommended that dentist to several people, and they've also benefited from their treatment. Today, I had another root canal, and I'm hoping it will heal quickly. let's see",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2pSbGJHdGtjbUpoUW1wUFdscDFhME5TTWxKNExWRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 1,
      "author_url": "https://www.google.com/maps/contrib/117076892205704861849/reviews?hl=en-US",
      "posted_at_unix_micros": 1762276640778080,
      "updated_at_unix_micros": 1762276927672514,
      "language": "en",
      "translated_lang": "",
      "text_original": "two years ago I had a root canal done on one tooth previously, and thankfully, I've had no issues with it till now, and I didn't even experience any pain during the procedure. I've recommended that dentist to several people, and they've also benefited from their treatment. Today, I had another root canal, and I'm hoping it will heal quickly. let's see",
      "text_translated": "",
      "published_at": "2025-11-04T17:17:20.77808Z"
    },
    {
      "Name": "Muhammad Mubarak",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIB9a1s9VItkCsZxgj--1ZazJCnbqRq7Oi38R98vGQYtILPYs2R=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "I am so glad to have visited The Dental Healers. Dr. Abbas Mehdi is an absolutely fantastic gentleman who provided an honest and caring service. His professionalism, extensive knowledge, and experience make him stand out as a dental expert of the highest standards. From start to finish, I felt cared for and reassured. I look forward to visiting again, InshAllah, and highly recommend his services to anyone seeking exceptional dental care.",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURYMExHaEV3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/103579675307687631276/reviews?hl=en-US",
      "posted_at_unix_micros": 1729653178752341,
      "updated_at_unix_micros": 1729653178752341,
      "language": "en",
      "translated_lang": "",
      "text_original": "I am so glad to have visited The Dental Healers. Dr. Abbas Mehdi is an absolutely fantastic gentleman who provided an honest and caring service. His professionalism, extensive knowledge, and experience make him stand out as a dental expert of the highest standards. From start to finish, I felt cared for and reassured. I look forward to visiting again, InshAllah, and highly recommend his services to anyone seeking exceptional dental care.",
      "text_translated": "",
      "published_at": "2024-10-23T03:12:58.752341Z"
    },
    {
      "Name": "Yes Kid",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXMhZ6TExEzVbld637NYIlIAKO2lKn1Fgp7pBnqv7Q6610lscc=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "I am so glad to have visited The Dental Healers. Dr Abbas Mehdi is an absolutely fantastic gentleman who provided an honest and caring service. He is very knowledgeable and experienced and a professional of the highest standards. I look forward to visiting again InshAllah",
      "Images": null,
      "When": "3 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSUNscThPbnB3RRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/102562124579918160452/reviews?hl=en-US",
      "posted_at_unix_micros": 1701080813847897,
      "updated_at_unix_micros": 1701080813847897,
      "language": "en",
      "translated_lang": "",
      "text_original": "I am so glad to have visited The Dental Healers. Dr Abbas Mehdi is an absolutely fantastic gentleman who provided an honest and caring service. He is very knowledgeable and experienced and a professional of the highest standards. I look forward to visiting again InshAllah",
      "text_translated": "",
      "published_at": "2023-11-27T10:26:53.847897Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const { data: apiData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => apiData.value || rawData)

useSeoMeta({
  title: 'The Dental Healers | Dental clinic in Karachi',
  description: 'Professional dental clinic located in Commercial Area A Phase 2, Karachi, Pakistan. Experienced dental care, implant surgery, and prosthodontics.',
  ogTitle: 'The Dental Healers | Dental clinic in Karachi',
  ogDescription: 'Professional dental clinic located in Commercial Area A Phase 2, Karachi, Pakistan. Experienced dental care, implant surgery, and prosthodontics.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'The Dental Healers | Dental clinic in Karachi',
  twitterDescription: 'Professional dental clinic located in Commercial Area A Phase 2, Karachi, Pakistan. Experienced dental care, implant surgery, and prosthodontics.'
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

useSchemaOrg([
  defineWebPage({
    name: 'The Dental Healers'
  }),
  defineWebSite({
    name: 'The Dental Healers'
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: b.value?.title,
    image: b.value?.thumbnail,
    telephone: b.value?.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

const mobileMenuOpen = ref(false)
const activeDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayIndex = new Date().getDay()
  activeDay.value = days[todayIndex]
})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')
const mailtoHref = ref('')

function handleContactSubmit() {
  if (formWebsite.value) {
    formStatus.value = 'success'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const phone = formPhone.value.trim()
  const message = formMessage.value.trim()

  if (!name || !email || !message) {
    formError.value = 'Please fill out all required fields.'
    formStatus.value = 'error'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formError.value = 'Input exceeds maximum allowed length.'
    formStatus.value = 'error'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formError.value = 'Please provide a valid email address.'
    formStatus.value = 'error'
    return
  }

  formError.value = ''
  formStatus.value = 'sending'

  const recipient = 'info@thedentalhealers.example' // Fallback / actual contact email
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  mailtoHref.value = `mailto:${recipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoHref.value
  formStatus.value = 'success'
}

const faqs = [
  {
    question: 'What are your operating hours?',
    answer: 'We are open Monday through Saturday from 4:00 PM to 9:00 PM. We are closed on Sundays.'
  },
  {
    question: 'Where is the clinic located?',
    answer: 'We are located at Commercial Area A Phase 2, Karachi, Pakistan.'
  },
  {
    question: 'How can I book an appointment?',
    answer: 'You can contact us directly by phone at +92 321 2679957 or use our online contact form to send us a message.'
  },
  {
    question: 'What treatments are offered at the clinic?',
    answer: 'Our experienced professionals provide specialized dental care, including implant surgery and prosthodontics.'
  }
]

const reviewsList = computed(() => {
  const list = b.value?.user_reviews || []
  return list.filter(r => r && r.Description && r.Description.trim().length > 0).slice(0, 6)
})
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #ccfbf1; --brand-ink: #115e59;">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-xl group-hover:bg-(--brand) group-hover:text-white transition-colors">
            DH
          </div>
          <div>
            <span class="block font-bold text-lg leading-tight text-slate-900">{{ b?.title || 'The Dental Healers' }}</span>
            <span class="block text-xs text-slate-500">{{ b?.category || 'Dental Clinic' }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ b.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          type="button"
          class="md:hidden p-2.5 rounded-xl text-slate-600 hover:text-slate-900 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Services</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-2">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-medium shadow-xs">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ b.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-white py-16 md:py-24 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>{{ b?.category || 'Professional Dental Clinic' }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 text-balance leading-tight">
                {{ b?.title || 'The Dental Healers' }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 text-pretty max-w-2xl">
                Dedicated dental care combining clinical precision, modern techniques, and compassionate attention in {{ b?.complete_address?.city || 'Karachi' }}.
              </p>

              <!-- Highlights Row -->
              <div class="flex flex-wrap items-center gap-6 pt-2 text-sm text-slate-700">
                <div v-if="b?.review_rating" class="flex items-center gap-1.5 bg-amber-50 px-3 py-1.5 rounded-lg border border-amber-200">
                  <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                  <span class="font-bold">{{ b.review_rating }}</span>
                  <span class="text-slate-500" v-if="b?.review_count">({{ b.review_count }} reviews)</span>
                </div>

                <div v-if="b?.complete_address?.borough" class="flex items-center gap-1.5 text-slate-600">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-slate-400" />
                  <span>{{ b.complete_address.borough }}, {{ b.complete_address.city }}</span>
                </div>
              </div>

              <!-- CTA Actions -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm">
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call For Appointment</span>
                </a>
                <a href="#contact" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white border border-slate-300 text-slate-700 font-medium hover:bg-slate-50 transition-colors">
                  <UIcon name="i-lucide-mail" class="size-5 text-slate-500" />
                  <span>Send Enquiry</span>
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl border border-slate-200 bg-slate-100 aspect-4/3">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="b?.title || 'Clinic interior'"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center text-slate-400">
                  <UIcon name="i-lucide-stethoscope" class="size-16 mb-2 text-(--brand)" />
                  <span class="font-medium text-slate-600">Professional Dental Practice</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Business Highlights Bar -->
      <section class="bg-white border-b border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-xs uppercase tracking-wider font-semibold text-slate-400 mb-1">Overall Rating</div>
              <div class="text-2xl font-bold text-slate-900 flex items-center justify-center gap-1">
                <span>{{ b?.review_rating || '4.3' }}</span>
                <UIcon name="i-lucide-star" class="size-5 text-amber-500 fill-amber-500" />
              </div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-xs uppercase tracking-wider font-semibold text-slate-400 mb-1">Patient Reviews</div>
              <div class="text-2xl font-bold text-slate-900">{{ b?.review_count || '15' }} Reviews</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-xs uppercase tracking-wider font-semibold text-slate-400 mb-1">Location</div>
              <div class="text-lg font-bold text-slate-900 truncate">{{ b?.complete_address?.city || 'Karachi' }}</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-xs uppercase tracking-wider font-semibold text-slate-400 mb-1">Contact Phone</div>
              <div class="text-lg font-bold text-slate-900 truncate">{{ b?.phone || 'Available' }}</div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-(--brand) font-semibold text-sm uppercase tracking-wider">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Committed to expert dental health and patient reassurance
              </h2>
              <p class="text-slate-600 leading-relaxed">
                {{ b?.description || 'The Dental Healers is a professional dental clinic located in Karachi, Pakistan, offering specialized dental services tailored to patient needs. Our practice focuses on delivering structured dental procedures with careful attention to detail and patient comfort.' }}
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Specialized Dental Care</h3>
                    <p class="text-sm text-slate-500">Expert treatment procedures focused on restorative and surgical dental solutions.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Professional Standards</h3>
                    <p class="text-sm text-slate-500">Dedicated professionals committed to precision and patient reassurance throughout visits.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Convenient Hours</h3>
                    <p class="text-sm text-slate-500">Evening clinic hours operating Monday through Saturday from 4:00 PM to 9:00 PM.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-4">Practice Quick Facts</h3>
                
                <div class="space-y-4 text-sm">
                  <div class="flex justify-between py-2 border-b border-slate-100">
                    <span class="text-slate-500 font-medium">Primary Category</span>
                    <span class="font-semibold text-slate-900">{{ b?.category || 'Dental Clinic' }}</span>
                  </div>
                  <div class="flex justify-between py-2 border-b border-slate-100">
                    <span class="text-slate-500 font-medium">City</span>
                    <span class="font-semibold text-slate-900">{{ b?.complete_address?.city || 'Karachi' }}</span>
                  </div>
                  <div class="flex justify-between py-2 border-b border-slate-100">
                    <span class="text-slate-500 font-medium">Phone Enquiries</span>
                    <span class="font-semibold text-slate-900">{{ b?.phone || 'Available' }}</span>
                  </div>
                  <div class="flex justify-between py-2">
                    <span class="text-slate-500 font-medium">Operating Schedule</span>
                    <span class="font-semibold text-slate-900">Mon - Sat (4:00 PM - 9:00 PM)</span>
                  </div>
                </div>

                <div v-if="b?.phone" class="pt-2">
                  <a :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-xs">
                    <UIcon name="i-lucide-phone" class="size-4" />
                    <span>Contact Clinic</span>
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 bg-white border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Clinical Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">Dental Care Services</h2>
            <p class="text-slate-600">Specialized clinical procedures provided by our experienced dental professionals.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 hover:border-teal-300 transition-colors space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Prosthodontics</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Expert restorative work, crown management, and meticulous attention to detail highlighted by patients in restoring smiles.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 hover:border-teal-300 transition-colors space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Implant Surgery</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Skillful surgical precision and careful procedure execution designed to give patients confidence and reliable comfort.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 hover:border-teal-300 transition-colors space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">General Dental Care</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Comprehensive oral health evaluations, root canal procedures, and ongoing dental maintenance services.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 bg-slate-50 border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Patient Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">Selected Reviews</h2>
            <p class="text-slate-600">Read what patients have shared about their experiences at our clinic.</p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in reviewsList" 
              :key="review.review_id"
              class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="review.ProfilePicture" 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Patient'"
                      class="size-10 rounded-full object-cover bg-slate-200"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                      {{ (review.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-semibold text-slate-900 text-sm">{{ review.Name || 'Patient' }}</h3>
                      <p class="text-xs text-slate-400">{{ review.When || 'Recent review' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 bg-amber-50 px-2 py-1 rounded-md">
                    <UIcon name="i-lucide-star" class="size-3.5 text-amber-500 fill-amber-500" />
                    <span class="text-xs font-bold text-slate-800">{{ review.Rating }}</span>
                  </div>
                </div>

                <p class="text-slate-600 text-sm leading-relaxed line-clamp-6">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>

              <div class="pt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span>Verified Google Review</span>
                <a v-if="review.author_url" :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-(--brand) hover:underline">
                  View source
                </a>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 text-slate-500">
            No patient reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-white border-t border-slate-200 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">Opening Hours</h2>
            <p class="text-slate-600">Plan your visit during our operating hours.</p>
          </div>

          <div class="bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-sm">
            <div class="space-y-3">
              <div 
                v-for="(times, day) in (b?.open_hours || {})" 
                :key="day"
                class="flex items-center justify-between py-3 px-4 rounded-xl transition-colors"
                :class="activeDay === day ? 'bg-teal-50 border border-teal-200 text-teal-900 font-semibold' : 'text-slate-700 hover:bg-slate-100'"
              >
                <div class="flex items-center gap-2">
                  <span>{{ day }}</span>
                  <UBadge v-if="activeDay === day" size="xs" color="primary" variant="subtle">Today</UBadge>
                </div>
                <div>
                  <span v-if="Array.isArray(times) && times.length > 0">
                    {{ times.join(', ') }}
                  </span>
                  <span v-else class="text-rose-600 font-medium">Closed</span>
                </div>
              </div>
            </div>

            <div class="mt-8 pt-6 border-t border-slate-200 text-center text-sm text-slate-500">
              Times are in Asia/Karachi timezone. Please call ahead to confirm availability.
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-slate-50 border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">Our Location</h2>
            <p class="text-slate-600">{{ b?.address || 'Commercial Area A Phase 2 Karachi, Pakistan' }}</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Clinic Address</h3>
                
                <div class="space-y-4 text-slate-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <span>{{ b?.address || 'Commercial Area A Phase 2, Karachi, Pakistan' }}</span>
                  </div>

                  <div v-if="b?.phone" class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                    <a :href="`tel:${b.phone}`" class="hover:text-(--brand) transition-colors font-medium">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="b?.link" class="pt-2">
                  <a :href="b.link" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-xs">
                    <UIcon name="i-lucide-external-link" class="size-4" />
                    <span>Open in Google Maps</span>
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-sm bg-slate-200 h-[400px]">
                <iframe 
                  v-if="b?.latitude && b?.longitude"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-slate-500">
                  Map coordinates not available
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-white border-t border-slate-200 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Common Questions</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">Frequently Asked Questions</h2>
            <p class="text-slate-600">Find answers to common questions about our clinic and services.</p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, index) in faqs" 
              :key="index"
              class="group bg-slate-50 rounded-2xl border border-slate-200 p-6 open:bg-white open:shadow-sm transition-all"
            >
              <summary class="flex items-center justify-between font-semibold text-slate-900 cursor-pointer list-none select-none">
                <span>{{ faq.question }}</span>
                <span class="transition-transform group-open:rotate-180 text-slate-400">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                {{ faq.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 bg-slate-50 border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">Contact The Dental Healers</h2>
            <p class="text-slate-600">Reach out to us by phone or send a direct enquiry through our form.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Direct Contact</h3>

                <div class="space-y-4 text-slate-600 text-sm">
                  <div class="flex items-start gap-3">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs text-slate-400 font-semibold uppercase">Phone Number</span>
                      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="font-semibold text-slate-900 hover:text-(--brand)">{{ b.phone }}</a>
                      <span v-else class="text-slate-500">Not provided</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs text-slate-400 font-semibold uppercase">Location</span>
                      <span class="font-semibold text-slate-900">{{ b?.address || 'Commercial Area A Phase 2, Karachi, Pakistan' }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs text-slate-400 font-semibold uppercase">Hours</span>
                      <span class="font-semibold text-slate-900">Mon - Sat: 4:00 PM – 9:00 PM</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200">
                <h3 class="text-xl font-bold text-slate-900 mb-6">Send an Enquiry</h3>

                <form @submit.prevent="handleContactSubmit" class="space-y-4">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-field">Website</label>
                    <input id="website-field" v-model="formWebsite" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="space-y-1.5">
                      <label for="form-name" class="block text-xs font-semibold text-slate-700 uppercase">Your Name <span class="text-rose-500">*</span></label>
                      <input 
                        id="form-name"
                        v-model="formName"
                        type="text"
                        required
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                        placeholder="Full name"
                      />
                    </div>

                    <div class="space-y-1.5">
                      <label for="form-email" class="block text-xs font-semibold text-slate-700 uppercase">Email Address <span class="text-rose-500">*</span></label>
                      <input 
                        id="form-email"
                        v-model="formEmail"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                        placeholder="name@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-1.5">
                    <label for="form-phone" class="block text-xs font-semibold text-slate-700 uppercase">Phone Number (Optional)</label>
                    <input 
                      id="form-phone"
                      v-model="formPhone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                      placeholder="+92 ..."
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="form-message" class="block text-xs font-semibold text-slate-700 uppercase">Message <span class="text-rose-500">*</span></label>
                    <textarea 
                      id="form-message"
                      v-model="formMessage"
                      required
                      rows="4"
                      maxlength="2000"
                      class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                      placeholder="How can we help you?"
                    ></textarea>
                  </div>

                  <div v-if="formError" class="p-3 rounded-xl bg-rose-50 text-rose-700 text-sm font-medium" aria-live="polite">
                    {{ formError }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-3 rounded-xl bg-teal-50 text-teal-800 text-sm font-medium" aria-live="polite">
                    Your email app should have opened. If it did not, contact us directly at <a :href="`tel:${b?.phone}`" class="underline font-bold">{{ b?.phone }}</a>.
                  </div>

                  <button 
                    type="submit"
                    class="w-full py-3.5 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-xs flex items-center justify-center gap-2 min-h-11"
                    :disabled="formStatus === 'sending'"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>

                  <p class="text-xs text-slate-400 text-center pt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </form>
              </div>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-200 py-12 text-sm text-slate-600">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="flex flex-col md:flex-row items-center justify-between gap-6">
          <div class="flex items-center gap-3">
            <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-sm">
              DH
            </div>
            <span class="font-bold text-slate-900">{{ b?.title || 'The Dental Healers' }}</span>
          </div>

          <div class="flex flex-wrap items-center justify-center gap-6 text-slate-600 font-medium">
            <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
            <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
            <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
            <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
            <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
          </div>
        </div>

        <div class="border-t border-slate-100 pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-400">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ b?.title || 'The Dental Healers' }}. All rights reserved.
          </div>
          <div>
            {{ b?.address || 'Commercial Area A Phase 2 Karachi, Pakistan' }}
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-sm border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-medium shadow-xs">
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-100 text-slate-800 font-medium border border-slate-200">
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>

  </div>
</template>
