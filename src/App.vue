<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { ArrowUpRight, ChevronDown, Menu, X, Phone, Mail, Search } from '@lucide/vue'

type Treatment = { name: string; prices: string[]; note?: string }
type Group = { id: string; title: string; intro: string; treatments: Treatment[] }

const menuOpen = ref(false)
const activeCategory = ref('all')
const expandedGroup = ref('massages')
const searchTerm = ref('')

let revealObserver: IntersectionObserver | undefined

onMounted(() => {
  const revealTargets = document.querySelectorAll(
    '.about-image, .about-copy, .section-heading, .service-card, .treatments-heading, .menu-group, .day-spa-visual, .day-spa-copy, .personal-section > *, .contact-heading, .contact-details > a'
  )
  revealTargets.forEach((element) => element.classList.add('scroll-reveal'))

  const plant = document.querySelector('.growing-plant')
  if (plant) plant.classList.add('is-growing')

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
    <div class="announcement"><span>MOBILE MASSAGE THERAPIST</span><span class="announcement-dot">✳</span><span>CARE, WHERE YOU NEED IT</span></div>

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
          <p class="eyebrow"><span></span> A MOMENT TO YOURSELF</p>
          <h1>Feel good<br/><em>in your own skin.</em></h1>
          <p class="hero-intro">Massage, beauty and body treatments designed to help you slow down, reset and feel cared for — wherever you need us.</p>
          <div class="hero-actions">
            <a class="button button-dark" href="#treatments">Explore treatments <ArrowUpRight :size="17" /></a>
            <a class="text-link" :href="whatsappLink('a massage or spa treatment')" target="_blank" rel="noreferrer">Enquire with Florie</a>
          </div>
          <div class="hero-note"><span>THE HEALING TOUCH</span><span>·</span><span>MOBILE MASSAGE THERAPIST</span></div>
        </div>
        <div class="hero-visual">
          <img src="https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1500&q=88" alt="A peaceful spa treatment space in soft natural light" fetchpriority="high" />
          <div class="hero-image-label"><span>MAKE SPACE</span><span>TO FEEL LIKE YOU</span></div>
        </div>
      </section>

      <section id="about" class="about-section">
        <div class="about-image">
          <img src="https://images.unsplash.com/photo-1600334129128-685c5582fd35?auto=format&fit=crop&w=1100&q=85" alt="A relaxing massage treatment" loading="lazy" />
        </div>
        <div class="about-copy">
          <p class="eyebrow"><span></span> A PERSONAL KIND OF CARE</p>
          <h2>Make room<br/>for <em>feeling better.</em></h2>
          <p>Some days call for stillness. Others call for a little extra care. Choose the treatment that feels right, take your time, and let the moment be yours.</p>
          <p>From focused massages to facials and body treatments, The Healing Touch brings a thoughtful menu of care to you.</p>
          <a class="underlined-link" href="#treatments">Browse the treatment menu <ArrowUpRight :size="16" /></a>
        </div>
        <div class="growing-plant" aria-hidden="true">
          <svg viewBox="0 0 180 230" role="presentation">
            <path class="plant-stem" d="M90 184 C88 148 92 119 91 88 C90 65 82 43 72 26" />
            <path class="plant-branch branch-left" d="M91 132 C70 120 55 106 43 88" />
            <path class="plant-branch branch-right" d="M91 112 C112 99 126 81 134 61" />
            <path class="plant-leaf leaf-one" d="M72 91 C43 91 28 73 31 51 C54 51 75 64 72 91Z" />
            <path class="plant-leaf leaf-two" d="M108 101 C108 76 126 58 148 58 C151 81 132 101 108 101Z" />
            <path class="plant-leaf leaf-three" d="M59 129 C37 136 18 126 13 106 C34 97 54 108 59 129Z" />
            <path class="plant-leaf leaf-four" d="M100 143 C107 120 128 111 148 120 C142 141 121 151 100 143Z" />
            <path class="plant-leaf leaf-five" d="M82 67 C64 49 68 26 85 13 C102 29 101 51 82 67Z" />
            <path class="plant-pot" d="M58 181 H122 L113 222 H67Z" />
            <path class="plant-pot-rim" d="M52 178 H128 V188 H52Z" />
          </svg>
          <span>GROW INTO YOUR GLOW</span>
        </div>
      </section>

      <section class="services-section">
        <div class="section-heading">
          <div><p class="eyebrow"><span></span> FIND YOUR KIND OF CARE</p><h2>A little something<br/><em>for yourself.</em></h2></div>
          <p>Start with what you need today. Explore the collections below to find your next moment of care.</p>
        </div>
        <div class="service-grid">
          <a class="service-card" href="#treatments" @click="selectCategory('massages')">
            <div class="service-image"><img src="https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&w=900&q=85" alt="Massage treatment" loading="lazy" /></div>
            <div class="service-card-copy"><span>01 / UNWIND</span><h3>Massages</h3><p>Release tension and settle into stillness.</p><b>Explore massages <ArrowUpRight :size="15" /></b></div>
          </a>
          <a class="service-card" href="#treatments" @click="selectCategory('facials')">
            <div class="service-image"><img src="https://images.unsplash.com/photo-1515377905703-c4788e51af15?auto=format&fit=crop&w=900&q=85" alt="Facial treatment" loading="lazy" /></div>
            <div class="service-card-copy"><span>02 / REFRESH</span><h3>Skin & body</h3><p>Thoughtful treatments from head to toe.</p><b>Explore treatments <ArrowUpRight :size="15" /></b></div>
          </a>
          <a class="service-card" href="#treatments" @click="selectCategory('hands')">
            <div class="service-image"><img src="https://images.unsplash.com/photo-1604654894610-df63bc536371?auto=format&fit=crop&w=900&q=85" alt="Manicure and nail care" loading="lazy" /></div>
            <div class="service-card-copy"><span>03 / FINISH</span><h3>Hands & feet</h3><p>Little details that leave you feeling polished.</p><b>Explore beauty care <ArrowUpRight :size="15" /></b></div>
          </a>
        </div>
      </section>

      <section id="treatments" class="treatments-section">
        <div class="treatments-heading">
          <div><p class="eyebrow"><span></span> THE TREATMENT MENU</p><h2>Find what feels<br/><em>right for you.</em></h2></div>
          <p>{{ treatmentCount }} treatments across six collections. Browse the menu and prices, then contact Florie to ask about availability and arrangements.</p>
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
          <p>For when one treatment simply isn't enough. Set aside a few hours devoted to feeling good.</p>
          <div class="spa-day-card"><div><span>THE FULL DAY SPA</span><strong>R1,950</strong></div><p>1 hour hot stone massage · 1 hour facial · 1 hour pedicure</p><a :href="whatsappLink('the Full Day Spa')" target="_blank" rel="noreferrer">Enquire about this day <ArrowUpRight :size="14" /></a></div>
          <div class="spa-day-card"><div><span>THE MINI DAY SPA</span><strong>R1,800</strong></div><p>1 hour deep tissue massage · 1 hour facial · 45 min body scrub / body wrap</p><a :href="whatsappLink('the Mini Day Spa')" target="_blank" rel="noreferrer">Enquire about this day <ArrowUpRight :size="14" /></a></div>
          <small>Room service packages, as listed in the supplied brochure.</small>
        </div>
      </section>

      <section class="personal-section">
        <p class="eyebrow"><span></span> NEED A LITTLE GUIDANCE?</p>
        <h2>Not sure where to start?</h2>
        <p>Tell Florie what you have in mind. She can help you enquire about the right treatment, pricing and arrangements.</p>
        <a class="underlined-link" :href="whatsappLink('help choosing a treatment')" target="_blank" rel="noreferrer">Ask Florie <ArrowUpRight :size="16" /></a>
      </section>

      <section id="contact" class="contact-section">
        <div class="contact-heading"><p class="eyebrow"><span></span> WHEN YOU'RE READY</p><h2>Your time<br/><em>starts here.</em></h2><p>Reach out to Florie to ask about treatments, pricing and availability.</p>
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
      <span class="footer-note">A moment of care, made just for you.</span>
      <a href="#home" class="back-top">BACK TO TOP ↑</a>
      <div class="footer-bottom"><span>© {{ new Date().getFullYear() }} THE HEALING TOUCH</span><span>MADE WITH CARE</span></div>
    </footer>
    <a class="floating-contact" :href="whatsappLink()" target="_blank" rel="noreferrer" aria-label="Enquire on WhatsApp"><span>ENQUIRE</span><ArrowUpRight :size="18" /></a>
  </div>
</template>