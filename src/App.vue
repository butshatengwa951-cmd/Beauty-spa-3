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
          <div class="hero-girl-art" role="img" aria-label="A pink fashion illustration of a Black woman with voluminous natural curls">
            <svg viewBox="0 0 360 430" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
              <defs>
                <linearGradient id="curlShade" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#493039"/><stop offset=".55" stop-color="#21171d"/><stop offset="1" stop-color="#100e12"/></linearGradient>
                <linearGradient id="deepSkin" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#a9664f"/><stop offset=".55" stop-color="#824632"/><stop offset="1" stop-color="#653527"/></linearGradient>
                <linearGradient id="dressPink" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#fff0f5"/><stop offset="1" stop-color="#e96aa5"/></linearGradient>
              </defs>
              <!-- soft, flowing pink dress -->
              <path d="M48 414c4-76 22-133 63-169 21-18 46-26 73-26 51 0 98 27 119 75 13 31 16 74 13 120Z" fill="url(#dressPink)" stroke="#c90070" stroke-width="2.2"/>
              <path d="M129 247c18 17 36 25 57 25 22 0 43-9 61-27l31 39c-22 31-52 47-91 47-35 0-66-17-84-47Z" fill="#f8d9e5" stroke="#d95c98" stroke-width="1.8"/>
              <!-- silhouette of voluminous natural curls -->
              <path d="M106 160c-21-54-5-113 39-139 37-22 91-18 122 12 37 36 40 92 13 140-14 26-18 57-12 91l-153 8c10-41 7-78-9-112Z" fill="url(#curlShade)" stroke="#171116" stroke-width="3"/>
              <g fill="url(#curlShade)" stroke="#171116" stroke-width="2">
                <circle cx="115" cy="63" r="28"/><circle cx="145" cy="37" r="29"/><circle cx="180" cy="28" r="29"/><circle cx="216" cy="34" r="29"/><circle cx="247" cy="57" r="29"/><circle cx="270" cy="88" r="28"/>
                <circle cx="101" cy="99" r="27"/><circle cx="96" cy="137" r="25"/><circle cx="108" cy="174" r="25"/><circle cx="121" cy="207" r="24"/>
                <circle cx="270" cy="126" r="27"/><circle cx="265" cy="164" r="25"/><circle cx="253" cy="198" r="25"/><circle cx="239" cy="224" r="22"/>
              </g>
              <g fill="none" stroke="#76505b" stroke-width="2" opacity=".8" stroke-linecap="round">
                <path d="M113 52c8-13 20-14 29-4m15-18c10-11 23-10 31 1m15 0c10-8 23-4 28 6m16 16c10-4 19 3 20 13M91 91c-3 11 2 20 12 23m-9 27c-2 11 4 19 13 22m157-67c10 3 15 12 12 22m-15 30c10 3 13 12 8 21"/>
              </g>
              <!-- face, turned slightly toward the light -->
              <path d="M132 112c4-37 31-62 69-62 39 0 66 27 66 68 0 37-13 76-37 99-17 16-37 22-57 13-29-13-45-57-41-118Z" fill="url(#deepSkin)" stroke="#603529" stroke-width="1.8"/>
              <path d="M133 117c-1-24 10-50 30-65 17-13 43-17 65-8-15 3-25 10-33 22-15 20-35 27-62 51Z" fill="#171116"/>
              <path d="M136 135c-12 21-12 54-1 79-19-13-30-39-27-65 2-19 8-33 20-46Zm126-20c16 20 19 50 9 77-5 14-13 27-23 37 8-33 4-68-5-91 9-3 14-10 19-23Z" fill="#21171d"/>
              <path d="M157 150c8 5 16 5 23 0m34 0c8 5 16 5 23 0" fill="none" stroke="#321b20" stroke-width="2.8" stroke-linecap="round"/>
              <path d="M191 170c-2 7-4 12-2 15m-18 25c14 9 30 9 44-1" fill="none" stroke="#542b2d" stroke-width="2.3" stroke-linecap="round"/>
              <path d="M154 184c-4 5-4 11 0 15m89-15c4 5 4 11 0 15" fill="none" stroke="#b97869" stroke-width="2" opacity=".7"/>
              <path d="M173 226c13 8 28 9 42 1" fill="none" stroke="#d98c8c" stroke-width="2" stroke-linecap="round"/>
              <!-- earrings and pink botanical accents -->
              <path d="M129 182c-13 9-15 24-4 33 11-7 12-22 4-33Zm140 0c13 9 15 24 4 33-11-7-12-22-4-33Z" fill="none" stroke="#e9a2bd" stroke-width="3"/>
              <g fill="#f28ab9" stroke="#c90070" stroke-width="1.2">
                <path d="M77 91c-18-11-14-31 3-37 14 9 14 26-3 37Zm0 0c-5-20 11-32 26-23 3 16-9 27-26 23Zm0 0c18-9 32 2 27 19-15 8-28-1-27-19Z"/>
                <path d="M291 113c-16-9-13-27 2-33 12 8 12 22-2 33Zm0 0c-4-18 10-29 23-21 3 14-8 24-23 21Zm0 0c16-8 29 2 24 17-13 8-25-1-24-17Z"/>
              </g>
              <g fill="none" stroke="#c90070" stroke-width="1.7" stroke-linecap="round"><path d="M77 91c-2 18-13 31-29 39m245-17c9 17 21 26 36 31M111 318c-20 22-27 48-20 78m169-69c20 20 28 46 25 72"/></g>
              <g fill="#f28ab9"><circle cx="48" cy="142" r="3"/><circle cx="324" cy="171" r="3"/><circle cx="79" cy="365" r="2.5"/><circle cx="302" cy="370" r="2.5"/></g>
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