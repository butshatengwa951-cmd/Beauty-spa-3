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
    <linearGradient id="portraitSkin" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#bd8067"/><stop offset=".48" stop-color="#985b46"/><stop offset="1" stop-color="#75402f"/></linearGradient>
    <linearGradient id="portraitHair" x1=".15" y1="0" x2=".85" y2="1"><stop stop-color="#50333a"/><stop offset=".45" stop-color="#24191f"/><stop offset="1" stop-color="#100e13"/></linearGradient>
    <linearGradient id="portraitDress" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#fff3f5"/><stop offset=".48" stop-color="#f5bfd2"/><stop offset="1" stop-color="#dc6c9d"/></linearGradient>
    <linearGradient id="portraitLight" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#f1b59b" stop-opacity=".7"/><stop offset="1" stop-color="#f1b59b" stop-opacity="0"/></linearGradient>
  </defs>

  <!-- soft silhouette and flowing blouse -->
  <path d="M36 430c8-65 27-112 65-143 22-18 47-27 78-27 36 0 70 13 94 39 30 33 44 78 48 131Z" fill="url(#portraitDress)" stroke="#c84d87" stroke-width="2"/>
  <path d="M102 296c18-17 39-28 65-33l16 20 20-21c27 7 50 22 67 43-22 34-55 52-99 52-37 0-68-19-89-49Z" fill="#fff0f3" stroke="#d77b9f" stroke-width="1.8"/>
  <path d="M180 286c-2 31 7 53 20 69m-34-68c-5 24-2 46 8 66" fill="none" stroke="#d98aa9" stroke-width="1.5" opacity=".65"/>
  <path d="M68 430c13-53 36-86 70-104 15 22 32 33 51 34 23 1 43-11 59-35 34 18 55 53 66 105Z" fill="url(#portraitDress)" opacity=".75"/>
  <path d="M137 315c14 19 30 28 49 28 20 0 37-10 52-29" fill="none" stroke="#fff8f7" stroke-width="3" opacity=".75"/>

  <!-- neck and shoulders -->
  <path d="M151 222c3 28-1 47-16 65 12 22 29 33 51 34 22 0 42-13 55-35-17-15-22-37-20-67Z" fill="url(#portraitSkin)"/>
  <path d="M151 241c16 18 39 25 67 14 3 18 8 28 18 37-17 21-35 31-55 30-20-2-37-13-51-34 15-15 21-28 21-47Z" fill="#6f3c32" opacity=".18"/>

  <!-- full natural curls, shaped as one soft silhouette -->
  <path d="M93 179c-18-40-21-91 4-128C119 16 157 4 194 10c44 7 77 35 87 77 8 34-2 68-14 94-9 20-11 49-4 73l-35 28-137-15c14-34 14-61 2-88Z" fill="url(#portraitHair)" stroke="#171116" stroke-width="3"/>
  <g fill="url(#portraitHair)" stroke="#171116" stroke-width="1.8">
    <path d="M91 105C68 82 77 47 104 34c24-12 46 4 43 31-2 23-29 45-56 40Z"/>
    <path d="M119 57c-5-29 18-50 45-44 25 6 30 34 12 53-19 19-53 17-57-9Z"/>
    <path d="M163 34c8-27 39-35 60-18 20 17 15 45-9 56-24 11-59-9-51-38Z"/>
    <path d="M214 42c17-24 48-20 61 4 13 25-4 50-31 49-26-1-46-30-30-53Z"/>
    <path d="M258 79c26-13 51 5 49 32-2 26-29 39-50 22-20-17-21-43 1-54Z"/>
    <path d="M84 132c-18-23-7-53 19-59 25-5 43 18 33 42-10 24-39 38-52 17Z"/>
    <path d="M77 169c-13-24 2-49 27-49 24 0 37 24 23 44-14 20-39 26-50 5Z"/>
    <path d="M91 207c-10-23 7-45 30-41 22 4 31 29 14 46-17 17-36 15-44-5Z"/>
    <path d="M274 133c23-18 49-5 49 20 0 24-25 40-47 27-21-13-22-33-2-47Z"/>
    <path d="M270 174c20-18 45-7 46 16 1 23-21 39-42 29-22-10-23-31-4-45Z"/>
    <path d="M250 211c17-17 40-10 43 11 3 20-16 36-36 29-21-7-24-25-7-40Z"/>
  </g>
  <g fill="none" stroke="#8b6267" stroke-width="2.2" stroke-linecap="round" opacity=".7">
    <path d="M96 57c8-14 22-17 34-7m15-28c12-10 27-7 34 5m16 2c12-9 27-5 32 8m18 13c12-5 23 2 25 14M82 115c-3 12 3 22 14 25m-18 14c-1 12 6 20 17 21m185-87c12 2 18 12 14 24m-17 24c11 4 14 14 8 24m-19 23c10 6 11 16 4 24"/>
    <path d="M121 74c9-8 18-8 25-1m28-43c8-6 17-4 21 4m26 17c8-5 17-2 20 6m-135 79c7-6 14-5 18 2m169-32c7-3 14 1 15 8"/>
  </g>

  <!-- face, gently turned toward the viewer -->
  <path d="M121 123c4-44 31-75 72-78 43-3 74 28 76 73 2 43-12 86-39 110-18 16-40 21-61 11-32-15-52-65-48-116Z" fill="url(#portraitSkin)" stroke="#603a31" stroke-width="1.6"/>
  <path d="M127 111c6-35 29-62 62-68 24-5 48 3 63 20-22-5-39 2-53 19-18 21-39 27-72 29Z" fill="#21171d"/>
  <path d="M122 126c-12 19-13 47-5 70-17-15-23-37-19-59 3-19 11-34 25-45Zm145-9c16 19 19 47 10 74-5 16-14 29-25 39 9-34 4-68-5-91 9-4 15-11 20-22Z" fill="#21171d"/>

  <!-- brows and expressive eyes -->
  <path d="M148 151c10-8 22-10 33-5m31 0c11-5 23-4 32 3" fill="none" stroke="#40252a" stroke-width="4" stroke-linecap="round"/>
  <path d="M151 164c8-8 21-9 30-1-8 10-21 11-30 1Zm62-1c8-9 21-9 30-1-8 10-21 11-30 1Z" fill="#f2d6c8"/>
  <path d="M153 164c8-6 18-7 26-1m36 0c8-6 18-6 26 0" fill="none" stroke="#2a1b20" stroke-width="3" stroke-linecap="round"/>
  <ellipse cx="167" cy="164" rx="3.2" ry="4.2" fill="#24171b"/><ellipse cx="226" cy="164" rx="3.2" ry="4.2" fill="#24171b"/>
  <circle cx="168" cy="162.5" r="1.1" fill="#fff4eb"/><circle cx="227" cy="162.5" r="1.1" fill="#fff4eb"/>
  <path d="M148 158c9-11 24-14 37-6m27 0c12-8 27-5 36 5" fill="none" stroke="#24171b" stroke-width="1.8" stroke-linecap="round"/>
  <!-- nose and soft cheek light -->
  <path d="M195 170c-3 12-8 22-6 27 3 4 9 5 14 2" fill="none" stroke="#633b33" stroke-width="2.3" stroke-linecap="round"/>
  <path d="M137 185c8-7 19-8 28-3m74 0c9-4 18-2 25 5" fill="none" stroke="#d99884" stroke-width="8" opacity=".2" stroke-linecap="round"/>
  <!-- lips -->
  <path d="M174 211c8-7 17-8 24-5 8-4 17-2 23 4-12 12-34 13-47 1Z" fill="#7e3944"/>
  <path d="M179 211c9 2 20 2 32-1" fill="none" stroke="#f0a1a0" stroke-width="2" stroke-linecap="round"/>
  <path d="M184 221c9 4 19 3 27-1" fill="none" stroke="#63352f" stroke-width="1.3" opacity=".55" stroke-linecap="round"/>

  <!-- gold and rose details -->
  <path d="M124 190c-9 7-11 19-3 28 9-5 12-17 3-28Zm143-2c10 7 12 19 4 28-9-5-12-17-4-28Z" fill="none" stroke="#e8b4a1" stroke-width="2.5"/>
  <circle cx="120" cy="219" r="4" fill="#d8a35f"/><circle cx="270" cy="218" r="4" fill="#d8a35f"/>
  <path d="M78 89c-16-9-13-27 2-33 13 8 13 22-2 33Zm0 0c-4-18 10-29 23-21 3 14-8 24-23 21Z" fill="#f28ab9" stroke="#c90070" stroke-width="1.3"/>
  <path d="M300 108c-15-8-12-25 2-31 11 7 11 21-2 31Zm0 0c-4-16 9-26 21-19 3 13-8 22-21 19Z" fill="#f28ab9" stroke="#c90070" stroke-width="1.3"/>
  <path d="M61 340c-18 19-24 43-19 70m220-73c21 20 31 45 31 73" fill="none" stroke="#d84c91" stroke-width="1.8" stroke-linecap="round" opacity=".7"/>
  <g fill="#ec78ad"><circle cx="43" cy="142" r="3"/><circle cx="328" cy="164" r="3"/><circle cx="78" cy="378" r="2.5"/><circle cx="298" cy="383" r="2.5"/></g>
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