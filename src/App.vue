<script setup lang="ts">
import { computed, ref } from 'vue'
import { ArrowUpRight, Menu, X, Phone, Mail, Clock3, Sparkles, Flower2, ChevronDown } from '@lucide/vue'

type Treatment = { name: string; prices: string[]; note?: string }
type Group = { id: string; title: string; intro: string; treatments: Treatment[] }

const menuOpen = ref(false)
const activeCategory = ref('all')
const expandedGroup = ref('massages')

const groups: Group[] = [
  {
    id: 'massages',
    title: 'Massages',
    intro: 'A treatment for the way you want to feel.',
    treatments: [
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
    ]
  },
  {
    id: 'packages',
    title: 'Packages',
    intro: 'A little more time to completely switch off.',
    treatments: [
      { name: 'Body Scrub & Massage Package', prices: ['90 min · R1,400'] },
      { name: 'Foot Massage & Facial Package', prices: ['90 min · R1,345'] }
    ]
  },
  {
    id: 'hands',
    title: 'Hands & feet',
    intro: 'The finishing touches, from fingertips to toes.',
    treatments: [
      { name: 'Mini Manicure', prices: ['45 min · R250'] },
      { name: 'Manicure', prices: ['60 min · R350'] },
      { name: 'French Manicure', prices: ['60 min · R400'] },
      { name: 'Gelish', prices: ['60 min · R450'] },
      { name: 'Pedicure', prices: ['60 min · R450'] },
      { name: 'Mini Pedicure', prices: ['30 min · R300'] },
      { name: 'French Pedicure', prices: ['60 min · R450'] }
    ]
  },
  {
    id: 'facials',
    title: 'Facials',
    intro: 'A fresh moment of care for your skin.',
    treatments: [
      { name: 'Express Facial', prices: ['30 min · R400'] },
      { name: 'Deep Cleanser', prices: ['45 min · R450'] },
      { name: 'Facial', prices: ['60 min · R600'] }
    ]
  },
  {
    id: 'body',
    title: 'Body treatments',
    intro: 'A little extra care, from head to toe.',
    treatments: [
      { name: 'Caribbean Full Body', prices: ['R520'] },
      { name: 'Self Tan (Spray / Cream)', prices: ['R420'] },
      { name: 'Salt Scrub', prices: ['R450'] }
    ]
  },
  {
    id: 'waxing',
    title: 'Waxing',
    intro: 'Simple, considered finishing touches.',
    treatments: [
      { name: 'Lip / Chin / Brow', prices: ['R85'] },
      { name: 'Bikini', prices: ['R150'] },
      { name: 'Half Leg / Half Chest', prices: ['R210'] },
      { name: 'Full Leg / Full Chest', prices: ['R270'] }
    ]
  }
]

const visibleGroups = computed(() => activeCategory.value === 'all' ? groups : groups.filter(group => group.id === activeCategory.value))
const categories = [{ id: 'all', label: 'Everything' }, ...groups.map(group => ({ id: group.id, label: group.title }))]

function whatsappLink(topic = 'a treatment') {
  const message = `Hello Florie, I would like to enquire about ${topic}. Could you please share availability and any details I should know?`
  return `https://wa.me/27730952179?text=${encodeURIComponent(message)}`
}
function selectCategory(id: string) {
  activeCategory.value = id
  if (id !== 'all') expandedGroup.value = id
}
</script>

<template>
  <div class="healing-site">
    <div class="announcement"><span>THE HEALING TOUCH</span><i>✳</i><span>MOBILE MASSAGE THERAPIST</span><i>✳</i><span>TIME TO EXHALE</span></div>
    <header class="site-header">
      <a class="brand" href="#home" aria-label="The Healing Touch home" @click="menuOpen = false">
        <span class="brand-symbol"><Flower2 :size="25" stroke-width="1.2" /></span>
        <span class="brand-name">The Healing Touch<small>MOBILE MASSAGE THERAPIST</small></span>
      </a>
      <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-label="Toggle navigation" @click="menuOpen = !menuOpen">
        <X v-if="menuOpen" :size="21" /><Menu v-else :size="21" />
      </button>
      <nav class="main-nav" :class="{ 'is-open': menuOpen }">
        <a href="#about" @click="menuOpen = false">The experience</a>
        <a href="#treatments" @click="menuOpen = false">Treatments</a>
        <a href="#day-spa" @click="menuOpen = false">Spa days</a>
        <a href="#contact" class="nav-cta" @click="menuOpen = false">Make an enquiry <ArrowUpRight :size="15" /></a>
      </nav>
    </header>

    <main>
      <section id="home" class="hero">
        <div class="hero-wash"></div>
        <div class="hero-grain"></div>
        <div class="hero-copy">
          <p class="eyebrow"><span></span> A MOMENT THAT BELONGS TO YOU</p>
          <h1>Let the world<br/>wait <em>a little.</em></h1>
          <p class="hero-intro">Step away from the noise. Find your pause in a thoughtful collection of massage, beauty and body treatments from The Healing Touch.</p>
          <div class="hero-actions">
            <a class="button button-dark" :href="whatsappLink('a massage or spa treatment')" target="_blank" rel="noreferrer">Find your treatment <ArrowUpRight :size="17" /></a>
            <a class="quiet-link" href="#treatments">Explore the menu <span>↓</span></a>
          </div>
        </div>
        <div class="hero-image">
          <img src="https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1500&q=88" alt="A calm spa treatment space with warm natural light" fetchpriority="high" />
          <span class="image-caption">A LITTLE SPACE TO RESET</span>
        </div>
        <div class="hero-side-note">CARE, WITH A PERSONAL TOUCH <span>✳</span></div>
        <div class="hero-orbit"></div>
      </section>

      <section id="about" class="intro-section">
        <div class="intro-mark">✳</div>
        <p class="eyebrow"><span></span> WELCOME TO THE HEALING TOUCH</p>
        <h2>Come as you are.<br/><em>Leave a little lighter.</em></h2>
        <p class="intro-text">Some days call for stillness. Others call for a little extra care. Choose the treatment that feels right, take your time, and let the moment be yours.</p>
        <div class="intro-rule"><span>THE ART OF TAKING A PAUSE</span><i></i><span>EST. IN CARE</span></div>
      </section>

      <section class="feature-strip">
        <div class="feature-photo"><img src="https://images.unsplash.com/photo-1519823551278-64ac92734fb1?auto=format&fit=crop&w=1200&q=85" alt="Massage treatment with warm towels and soft light" loading="lazy" /></div>
        <div class="feature-copy">
          <span class="feature-number">01 / THE FEELING</span>
          <p class="eyebrow"><span></span> MAKE ROOM FOR YOURSELF</p>
          <h2>Not another thing<br/>on your list. <em>A moment off it.</em></h2>
          <p>From a focused back and neck massage to a longer, unhurried ritual, the menu brings together ways to slow down and feel cared for.</p>
          <a class="underlined-link" href="#treatments">Find the treatment for you <ArrowUpRight :size="16" /></a>
        </div>
      </section>

      <section id="treatments" class="treatments-section">
        <div class="treatments-heading">
          <div><p class="eyebrow"><span></span> THE TREATMENT MENU</p><h2>Your time.<br/><em>Your kind of care.</em></h2></div>
          <p>Explore the treatments and prices below. When something catches your eye, get in touch with Florie to enquire about arrangements and availability.</p>
        </div>
        <div class="category-bar" role="group" aria-label="Filter treatment categories">
          <button v-for="category in categories" :key="category.id" type="button" :class="{ active: activeCategory === category.id }" @click="selectCategory(category.id)">{{ category.label }}</button>
        </div>
        <div class="menu-layout">
          <aside class="menu-aside"><span>THE MENU</span><strong>01—06</strong><p>Good care is not one-size-fits-all. Take a look around and find what feels right for you.</p><div class="aside-flower">✳</div></aside>
          <div class="menu-groups">
            <article v-for="(group, index) in visibleGroups" :key="group.id" class="menu-group" :class="{ expanded: expandedGroup === group.id || activeCategory !== 'all' }">
              <button class="group-heading" type="button" :aria-expanded="expandedGroup === group.id || activeCategory !== 'all'" @click="expandedGroup = expandedGroup === group.id ? '' : group.id">
                <span class="group-index">0{{ groups.findIndex(item => item.id === group.id) + 1 }}</span>
                <span class="group-title-wrap"><strong>{{ group.title }}</strong><small>{{ group.intro }}</small></span>
                <ChevronDown :size="20" />
              </button>
              <div v-if="expandedGroup === group.id || activeCategory !== 'all'" class="group-content">
                <div v-for="treatment in group.treatments" :key="treatment.name" class="treatment-row">
                  <div><strong>{{ treatment.name }}</strong><small v-if="treatment.note">{{ treatment.note }}</small></div>
                  <div class="treatment-prices"><span v-for="price in treatment.prices" :key="price">{{ price }}</span></div>
                </div>
              </div>
            </article>
          </div>
        </div>
        <p class="menu-footnote">Prices shown are transcribed from the supplied Healing Touch brochure. Please enquire to confirm current availability and details.</p>
      </section>

      <section id="day-spa" class="day-spa-section">
        <div class="day-spa-image"><img src="https://images.unsplash.com/photo-1515377905703-c4788e51af15?auto=format&fit=crop&w=1200&q=85" alt="A relaxing facial treatment" loading="lazy" /></div>
        <div class="day-spa-copy">
          <p class="eyebrow"><span></span> MAKE A DAY OF IT</p>
          <h2>A little more<br/><em>time for you.</em></h2>
          <p>For when one treatment simply isn't enough. Choose a spa day and settle into a few hours devoted to feeling good.</p>
          <div class="spa-day-card"><div><span>THE FULL DAY SPA</span><strong>R1,950</strong></div><p>1 hour hot stone massage · 1 hour facial · 1 hour pedicure</p></div>
          <div class="spa-day-card"><div><span>THE MINI DAY SPA</span><strong>R1,800</strong></div><p>1 hour deep tissue massage · 1 hour facial · 45 min body scrub / body wrap</p></div>
          <a class="button button-light" :href="whatsappLink('the Full Day Spa or Mini Day Spa')" target="_blank" rel="noreferrer">Enquire about a spa day <ArrowUpRight :size="16" /></a>
          <small>Room service packages, as listed in the supplied brochure.</small>
        </div>
      </section>

      <section class="personal-section">
        <div class="personal-copy"><span class="personal-star">✳</span><p class="eyebrow"><span></span> A PERSONAL TOUCH</p><h2>Care begins<br/>with a <em>conversation.</em></h2><p>Not sure which treatment to choose? Tell Florie what you have in mind and ask about the best fit, pricing and arrangements.</p><a class="underlined-link" :href="whatsappLink('some advice choosing a treatment')" target="_blank" rel="noreferrer">Ask Florie <ArrowUpRight :size="16" /></a></div>
        <div class="personal-image"><img src="https://images.unsplash.com/photo-1600334129128-685c5582fd35?auto=format&fit=crop&w=1200&q=85" alt="A peaceful massage treatment in progress" loading="lazy" /><span>THE HEALING TOUCH · MASSAGE & BEAUTY</span></div>
      </section>

      <section id="contact" class="contact-section">
        <div class="contact-deco">✳</div>
        <p class="eyebrow"><span></span> WHEN YOU'RE READY</p>
        <h2>Your pause<br/>starts <em>here.</em></h2>
        <p class="contact-intro">Reach out to Florie to ask about treatments, pricing and availability.</p>
        <a class="button button-pink" :href="whatsappLink('a treatment at The Healing Touch')" target="_blank" rel="noreferrer">Start a WhatsApp conversation <ArrowUpRight :size="17" /></a>
        <div class="contact-details">
          <a href="tel:+27730952179"><Phone :size="17" /><span><small>CALL FLORIE</small>+27 (0) 73 095 2179</span></a>
          <a href="tel:+27839670301"><Phone :size="17" /><span><small>ALTERNATIVE NUMBER</small>+27 (0) 83 967 0301</span></a>
          <a href="mailto:florida.zidibube@gmail.com"><Mail :size="17" /><span><small>EMAIL</small>florida.zidibube@gmail.com</span></a>
        </div>
        <a class="website-link" href="https://www.healingtouchmobilespa.net" target="_blank" rel="noreferrer">healingtouchmobilespa.net <ArrowUpRight :size="14" /></a>
      </section>
    </main>

    <footer class="site-footer">
      <a class="footer-brand" href="#home"><span class="brand-symbol"><Flower2 :size="24" stroke-width="1.2" /></span><span class="brand-name">The Healing Touch<small>MOBILE MASSAGE THERAPIST</small></span></a>
      <span class="footer-note">A moment of care, made just for you.</span>
      <a href="#home" class="back-top">BACK TO TOP ↑</a>
      <div class="footer-bottom"><span>© {{ new Date().getFullYear() }} THE HEALING TOUCH</span><span>MADE WITH CARE</span></div>
    </footer>
    <a class="floating-contact" :href="whatsappLink()" target="_blank" rel="noreferrer" aria-label="Enquire on WhatsApp"><span>ENQUIRE</span><ArrowUpRight :size="18" /></a>
  </div>
</template>