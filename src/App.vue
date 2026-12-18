<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { ArrowUpRight, ChevronDown, Menu, X, Phone, Mail, Search } from '@lucide/vue'

type Treatment = { name: string; prices: string[]; note?: string }
type Group = { id: string; title: string; intro: string; treatments: Treatment[] }

const menuOpen = ref(false)
const activeCategory = ref('all')
const expandedGroup = ref('massages')
const searchTerm = ref('')
const plantGrown = ref(false)

let revealObserver: IntersectionObserver | undefined

onMounted(() => {
  const revealTargets = document.querySelectorAll(
    '.about-image, .about-copy, .section-heading, .service-card, .treatments-heading, .menu-group, .day-spa-visual, .day-spa-copy, .personal-section > *, .contact-heading, .contact-details > a'
  )
  revealTargets.forEach((element) => element.classList.add('scroll-reveal'))

  if (!('IntersectionObserver' in window)) {
    revealTargets.forEach((element) => element.classList.add('is-visible'))
    return
  }

  revealObserver = new IntersectionObserver((entries, observer) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible')
        observer.unobserve(entry.target)
      }
    })
  }, { threshold: 0.14, rootMargin: '0px 0px -45px 0px' })

  revealTargets.forEach((element) => revealObserver?.observe(element))
})

onUnmounted(() => revealObserver?.disconnect())

const groups: Group[] = [
  { id: 'massages', title: 'Massages', intro: 'A treatment for the way you want to feel.', treatments: [
    { name: 'Deep Tissue', prices: ['30 min · R450'] },
    { name: 'Swedish Massage', prices: ['45 min · R750', '60 min · R900', '90 min · R1,200', '120 min · R1,400'] },
    { name: 'Sports Massage', prices: ['30 min · R600', '45 min · R750', '60 min · R950', '90 min · R1,050', '120 min · R1,250'] },
    { name: 'Hot Stone Massage', prices: ['30 min · R650', '45 min · R800', '60 min · R950', '90 min · R1,000', '120 min · R1,100'] },
    { name: 'Synchronised Massage (4 hands)', prices: ['30 min · R950', '45 min · R1,400', '60 min · R1,600', '90 min · R1,900', '120 min · R2,300'] },
    { name: 'Back & Neck Massage', prices: ['30 min · R400', '45 min · R700', '60 min · R750', '90 min · R880', '120 min · R1,000'] },
    { name: 'Pregnancy Massage', prices: ['60 min · R745', '90 min · R880', '120 min · R950'] },
    { name: 'Indian Head Massage', prices: ['30 min · R400'] },
    { name: 'Foot Massage', prices: ['60 min · R745'] },
    { name: 'Calabash', prices: ['60 min · R890'] },
    { name: 'Couples Massage', prices: ['From 30 min · R880', 'From 60 min · R1,550', 'From 90 min · R1,950'], note: 'Includes one bottle of red, white or sparkling wine.' }
  ]},
  { id: 'packages', title: 'Packages', intro: 'A little more time to completely switch off.', treatments: [
    { name: 'Body Scrub & Massage Package', prices: ['90 min · R1,400'] },
    { name: 'Foot Massage & Facial Package', prices: ['90 min · R1,345'] }
  ]},
  { id: 'hands', title: 'Hands & feet', intro: 'The finishing touches, from fingertips to toes.', treatments: [
    { name: 'Mini Manicure', prices: ['45 min · R250'] }, { name: 'Manicure', prices: ['60 min · R350'] },
    { name: 'French Manicure', prices: ['60 min · R400'] }, { name: 'Gelish', prices: ['60 min · R450'] },
    { name: 'Pedicure', prices: ['60 min · R450'] }, { name: 'Mini Pedicure', prices: ['30 min · R300'] },
    { name: 'French Pedicure', prices: ['60 min · R450'] }
  ]},
  { id: 'facials', title: 'Facials', intro: 'A fresh moment of care for your skin.', treatments: [
    { name: 'Express Facial', prices: ['30 min · R400'] }, { name: 'Deep Cleanser', prices: ['45 min · R450'] },
    { name: 'Facial', prices: ['60 min · R600'] }
  ]},
  { id: 'body', title: 'Body treatments', intro: 'A little extra care, from head to toe.', treatments: [
    { name: 'Caribbean Full Body', prices: ['R520'] }, { name: 'Self Tan (Spray / Cream)', prices: ['R420'] },
    { name: 'Salt Scrub', prices: ['R450'] }
  ]},
  { id: 'waxing', title: 'Waxing', intro: 'Simple, considered finishing touches.', treatments: [
    { name: 'Lip / Chin / Brow', prices: ['R85'] }, { name: 'Bikini', prices: ['R150'] },
    { name: 'Half Leg / Half Chest', prices: ['R210'] }, { name: 'Full Leg / Full Chest', prices: ['R270'] }
  ]}
]

const categories = [{ id: 'all', label: 'All treatments' }, ...groups.map(group => ({ id: group.id, label: group.title }))]
const visibleGroups = computed(() => {
  const query = searchTerm.value.trim().toLowerCase()
  return groups
    .filter(group => activeCategory.value === 'all' || group.id === activeCategory.value)
    .map(group => ({ ...group, treatments: group.treatments.filter(treatment =>
      !query || (treatment.name + ' ' + treatment.prices.join(' ') + ' ' + (treatment.note ?? '') + ' ' + group.title).toLowerCase().includes(query)
    )}))
    .filter(group => group.treatments.length > 0)
})
const treatmentCount = computed(() => groups.reduce((total, group) => total + group.treatments.length, 0))

function whatsappLink(topic = 'a treatment') {
  const message = 'Hello Florie, I would like to enquire about ' + topic + '. Could you please share availability and any details I should know?'
  return 'https://wa.me/27730952179?text=' + encodeURIComponent(message)
}
function selectCategory(id: string) {
  activeCategory.value = id
  searchTerm.value = ''
  expandedGroup.value = id === 'all' ? 'massages' : id
}
function toggleGroup(id: string) {
  expandedGroup.value = expandedGroup.value === id ? '' : id
}
</script>

<template>
  <div class="healing-site">
    <header class="site-header">
      <a class="brand" href="#home" aria-label="The Healing Touch home" @click="menuOpen = false">
        <img class="brand-logo" src="/healing-touch-logo.svg" alt="The Healing Touch Mobile Massage Therapist" />
      </a>
      <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-label="Toggle navigation" @click="menuOpen = !menuOpen">
        <X v-if="menuOpen" :size="21" /><Menu v-else :size="21" />
      </button>
      <nav class="main-nav" :class="{ 'is-open': menuOpen }" aria-label="Main navigation">
        <a href="#about" @click="menuOpen = false">Our approach</a>
        <a href="#treatments" @click="menuOpen = false">Treatments</a>
        <a href="#day-spa" @click="menuOpen = false">Spa days</a>
        <a href="#contact" class="nav-cta" @click="menuOpen = false">Contact Florie <ArrowUpRight :size="15" /></a>
      </nav>
    </header>

    <main>
      <section id="home" class="hero">
        <div class="hero-copy">
          <p class="eyebrow"><span></span> THE HEALING TOUCH</p>
          <h1>Feel good<br/><em>in your own skin.</em></h1>
          <p class="hero-intro">Massage, beauty and body treatments, brought to you.</p>
          <div class="hero-actions">
            <a class="button button-dark" href="#treatments">Explore treatments <ArrowUpRight :size="17" /></a>
            <a class="text-link" :href="whatsappLink('a massage or spa treatment')" target="_blank" rel="noreferrer">Enquire with Florie</a>
          </div>
          <div class="hero-note"><span>MOBILE MASSAGE & BEAUTY</span></div>
        </div>
        <div class="hero-visual">
          <img src="https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1500&q=88" alt="A peaceful spa treatment space in soft natural light" fetchpriority="high" />
          <div class="hero-girl-art" role="img" aria-label="Rose-pink feminine profile silhouette with flowing ornamental curls">
            <svg viewBox="0 0 360 430" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
  <g fill="#e96f8d">
    <!-- Swept crown and back silhouette with a loose side curl -->
    <path d="M67 190
      C48 151 48 105 68 70
      C91 30 135 8 183 10
      C232 12 276 41 299 83
      C323 127 319 180 300 221
      C291 240 277 257 269 275
      C263 290 266 306 276 315
      C286 325 302 322 310 311
      C318 300 314 284 307 275
      C329 280 338 301 329 320
      C318 344 288 350 269 334
      C247 317 249 291 261 267
      C273 244 283 218 277 190
      C271 161 258 143 253 121
      C239 144 210 149 179 144
      C145 139 116 154 103 181
      C90 208 102 235 123 249
      C95 238 77 214 67 190Z"/>
    <!-- Long, flowing hair descending into a spiral curl -->
    <path d="M151 261
      C121 276 96 303 91 333
      C86 365 107 392 140 407
      C170 422 207 420 225 402
      C242 384 234 363 215 352
      C195 341 176 352 174 369
      C172 383 184 392 197 389
      C188 400 170 396 162 383
      C149 361 168 338 195 335
      C224 331 248 351 253 377
      C259 412 230 431 196 431
      C155 431 114 411 91 382
      C65 350 73 311 105 283
      C120 270 137 264 151 261Z"/>
    <path d="M102 286
      C80 311 74 337 84 363
      C91 383 107 397 126 405
      C105 387 98 369 103 349
      C108 328 124 310 144 296Z"/>
    <!-- Small ornamental curl beside the cheek -->
    <path d="M113 173
      C98 184 93 204 101 221
      C108 237 128 243 141 232
      C153 221 150 204 138 198
      C127 193 117 200 120 211
      C122 219 132 221 138 214
      C137 226 122 230 113 220
      C101 207 106 188 120 180Z"/>
  </g>
  <!-- Face left white as negative space, in right-facing profile -->
  <path fill="#fff" d="M246 125
    C258 143 261 160 263 177
    C264 187 271 194 283 201
    C276 206 267 207 262 213
    C260 219 266 223 264 229
    C262 235 255 237 250 240
    C251 248 257 253 253 261
    C247 274 231 281 216 276
    C203 271 194 262 185 251
    C202 235 211 215 208 193
    C205 169 191 151 171 141
    C199 146 231 143 246 125Z"/>
  <!-- Fine white engraved strands -->
  <g fill="none" stroke="#fff" stroke-linecap="round">
    <path stroke-width="3.6" d="M70 164 C77 104 112 53 164 34 C203 20 246 34 273 66"/>
    <path stroke-width="2.8" d="M87 136 C111 94 152 81 191 89 C224 96 247 93 265 78"/>
    <path stroke-width="3.1" d="M100 154 C125 127 154 120 187 126 C218 132 241 129 257 113"/>
    <path stroke-width="3" d="M112 185 C120 164 137 151 157 149"/>
    <path stroke-width="3.2" d="M113 291 C91 319 88 350 105 376 C119 396 145 410 168 415"/>
    <path stroke-width="3.4" d="M128 301 C108 327 106 358 122 379 C134 397 154 407 173 411"/>
    <path stroke-width="3" d="M143 307 C127 331 128 354 143 372 C155 386 173 393 190 390"/>
    <path stroke-width="3" d="M175 360 C181 347 199 344 212 354 C225 364 226 380 216 391"/>
  </g>
</svg>
          </div>
        </div>
      </section>

      <section id="about" class="about-section">
        <div class="about-image">
          <img src="https://images.unsplash.com/photo-1600334129128-685c5582fd35?auto=format&fit=crop&w=1100&q=85" alt="A relaxing massage treatment" loading="lazy" />
        </div>
        <div class="about-copy">
          <p class="eyebrow"><span></span> A LITTLE TIME FOR YOU</p>
          <h2>Make room<br/>for <em>feeling better.</em></h2>
          <p>Relaxing massages and beauty treatments, in the comfort of your own space.</p>
          <a class="underlined-link" href="#treatments">Browse the treatment menu <ArrowUpRight :size="16" /></a>
        </div>
        <button class="growing-plant" :class="{ 'is-growing': plantGrown }" type="button" :aria-pressed="plantGrown" :aria-label="plantGrown ? 'Reset the growing plant' : 'Make the plant grow'" @click="plantGrown = !plantGrown">
          <span class="plant-prompt" aria-hidden="true">{{ plantGrown ? 'so cute!' : 'click me!' }} <span class="plant-prompt-heart">♡</span></span>
          <svg viewBox="0 0 180 230" role="presentation">
            <path class="plant-stem" d="M91 188 C88 155 94 124 91 94 C90 78 93 64 103 48" />
            <path class="plant-branch branch-left" d="M91 145 C70 133 55 119 43 101" />
            <path class="plant-branch branch-right" d="M92 123 C112 111 126 94 135 76" />
            <path class="plant-leaf leaf-one" d="M72 110 C43 110 28 92 31 70 C54 70 75 83 72 110Z" />
            <path class="plant-leaf leaf-two" d="M108 111 C108 86 126 68 148 68 C151 91 132 111 108 111Z" />
            <path class="plant-leaf leaf-three" d="M59 151 C37 158 18 148 13 128 C34 119 54 130 59 151Z" />
            <path class="plant-leaf leaf-four" d="M100 157 C107 134 128 125 148 134 C142 155 121 165 100 157Z" />
            <g class="rose-bloom">
              <path class="rose-petal petal-back" d="M103 57 C79 51 75 29 92 17 C106 21 113 34 103 57Z" />
              <path class="rose-petal petal-left" d="M101 51 C77 61 60 46 69 27 C85 21 99 32 101 51Z" />
              <path class="rose-petal petal-right" d="M103 51 C111 27 134 24 145 42 C140 59 120 65 103 51Z" />
              <path class="rose-petal petal-front" d="M91 48 C89 27 105 12 124 21 C136 38 122 57 103 61Z" />
              <path class="rose-petal petal-cup" d="M80 49 C90 37 116 35 130 50 C126 69 104 78 88 65Z" />
              <path class="rose-core" d="M99 52 C105 43 118 46 119 56 C116 65 103 66 99 57Z" />
            </g>
            <path class="plant-pot" d="M58 181 H122 L113 222 H67Z" />
            <path class="plant-pot-rim" d="M52 178 H128 V188 H52Z" />
          </svg>
        </button>
      </section>

      <section class="services-section">
        <div class="section-heading">
          <div><p class="eyebrow"><span></span> FIND YOUR KIND OF CARE</p><h2>A little something<br/><em>for yourself.</em></h2></div>
          
        </div>
        <div class="service-grid">
          <a class="service-card" href="#treatments" @click="selectCategory('massages')">
            <div class="service-image"><img src="https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&w=900&q=85" alt="Massage treatment" loading="lazy" /></div>
            <div class="service-card-copy"><span>01 / UNWIND</span><h3>Massages</h3><b>Explore massages <ArrowUpRight :size="15" /></b></div>
          </a>
          <a class="service-card" href="#treatments" @click="selectCategory('facials')">
            <div class="service-image"><img src="https://images.unsplash.com/photo-1515377905703-c4788e51af15?auto=format&fit=crop&w=900&q=85" alt="Facial treatment" loading="lazy" /></div>
            <div class="service-card-copy"><span>02 / REFRESH</span><h3>Skin & body</h3><b>Explore treatments <ArrowUpRight :size="15" /></b></div>
          </a>
          <a class="service-card" href="#treatments" @click="selectCategory('hands')">
            <div class="service-image"><img src="https://images.unsplash.com/photo-1604654894610-df63bc536371?auto=format&fit=crop&w=900&q=85" alt="Manicure and nail care" loading="lazy" /></div>
            <div class="service-card-copy"><span>03 / FINISH</span><h3>Hands & feet</h3><b>Explore beauty care <ArrowUpRight :size="15" /></b></div>
          </a>
        </div>
      </section>

      <section id="treatments" class="treatments-section">
        <div class="treatments-heading">
          <div><p class="eyebrow"><span></span> THE TREATMENT MENU</p><h2>Find what feels<br/><em>right for you.</em></h2></div>
          <p>Treatments & prices</p>
        </div>
        <div class="menu-tools">
          <div class="category-bar" role="group" aria-label="Filter treatment categories">
            <button v-for="category in categories" :key="category.id" type="button" :class="{ active: activeCategory === category.id }" @click="selectCategory(category.id)">{{ category.label }}</button>
          </div>
          <label class="menu-search"><Search :size="16" /><input v-model="searchTerm" type="search" placeholder="Search treatments" aria-label="Search treatments" /><button v-if="searchTerm" type="button" aria-label="Clear search" @click="searchTerm = ''">×</button></label>
        </div>
        <div class="menu-groups">
          <article v-for="group in visibleGroups" :key="group.id" class="menu-group">
            <button class="group-heading" type="button" :aria-expanded="expandedGroup === group.id || activeCategory !== 'all' || !!searchTerm" @click="toggleGroup(group.id)">
              <span class="group-index">0{{ groups.findIndex(item => item.id === group.id) + 1 }}</span>
              <span class="group-title-wrap"><strong>{{ group.title }}</strong><small>{{ group.intro }}</small></span>
              <ChevronDown :size="20" />
            </button>
            <div v-if="expandedGroup === group.id || activeCategory !== 'all' || !!searchTerm" class="group-content">
              <div v-for="treatment in group.treatments" :key="treatment.name" class="treatment-row">
                <div><strong>{{ treatment.name }}</strong><small v-if="treatment.note">{{ treatment.note }}</small></div>
                <div class="treatment-prices"><span v-for="price in treatment.prices" :key="price">{{ price }}</span></div>
              </div>
            </div>
          </article>
          <p v-if="visibleGroups.length === 0" class="no-results">No treatments found. Try another search.</p>
        </div>
        <p class="menu-footnote">Prices shown are transcribed from the supplied Healing Touch brochure. Please enquire to confirm current availability and details.</p>
      </section>

      <section id="day-spa" class="day-spa-section">
        <div class="day-spa-visual"><img src="https://images.unsplash.com/photo-1515377905703-c4788e51af15?auto=format&fit=crop&w=1200&q=85" alt="A relaxing facial treatment" loading="lazy" /></div>
        <div class="day-spa-copy">
          <p class="eyebrow"><span></span> MAKE A DAY OF IT</p>
          <h2>Take a little<br/><em>longer for you.</em></h2>
          
          <div class="spa-day-card"><div><span>THE FULL DAY SPA</span><strong>R1,950</strong></div><p>1 hour hot stone massage · 1 hour facial · 1 hour pedicure</p><a :href="whatsappLink('the Full Day Spa')" target="_blank" rel="noreferrer">Enquire about this day <ArrowUpRight :size="14" /></a></div>
          <div class="spa-day-card"><div><span>THE MINI DAY SPA</span><strong>R1,800</strong></div><p>1 hour deep tissue massage · 1 hour facial · 45 min body scrub / body wrap</p><a :href="whatsappLink('the Mini Day Spa')" target="_blank" rel="noreferrer">Enquire about this day <ArrowUpRight :size="14" /></a></div>
          
        </div>
      </section>

      <section class="personal-section">
        <p class="eyebrow"><span></span> NEED HELP CHOOSING?</p>
        <h2>Ask Florie.</h2>
        <a class="underlined-link" :href="whatsappLink('help choosing a treatment')" target="_blank" rel="noreferrer">Ask Florie <ArrowUpRight :size="16" /></a>
      </section>

      <section id="contact" class="contact-section">
        <div class="contact-heading"><p class="eyebrow"><span></span> WHEN YOU'RE READY</p><h2>Your time<br/><em>starts here.</em></h2>
          <a class="button button-pink" :href="whatsappLink('a treatment at The Healing Touch')" target="_blank" rel="noreferrer">Enquire on WhatsApp <ArrowUpRight :size="17" /></a>
        </div>
        <div class="contact-details">
          <a href="tel:+27730952179"><Phone :size="17" /><span><small>CALL FLORIE</small>+27 (0) 73 095 2179</span></a>
          <a href="tel:+27839670301"><Phone :size="17" /><span><small>ALTERNATIVE NUMBER</small>+27 (0) 83 967 0301</span></a>
          <a href="mailto:florida.zidibube@gmail.com"><Mail :size="17" /><span><small>EMAIL</small>florida.zidibube@gmail.com</span></a>
          <a href="https://www.healingtouchmobilespa.net" target="_blank" rel="noreferrer"><ArrowUpRight :size="17" /><span><small>WEBSITE</small>healingtouchmobilespa.net</span></a>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <a class="footer-brand" href="#home"><img class="brand-logo" src="/healing-touch-logo.svg" alt="The Healing Touch Mobile Massage Therapist" /></a>
      
      <a href="#home" class="back-top">BACK TO TOP ↑</a>
      <div class="footer-bottom"><span>© {{ new Date().getFullYear() }} THE HEALING TOUCH</span><span>MADE WITH CARE</span></div>
    </footer>
    <a class="floating-contact" :href="whatsappLink()" target="_blank" rel="noreferrer" aria-label="Enquire on WhatsApp"><span>ENQUIRE</span><ArrowUpRight :size="18" /></a>
  </div>
</template>