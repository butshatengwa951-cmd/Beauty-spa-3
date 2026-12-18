<script setup lang="ts">
import { computed, ref } from 'vue'
import { ArrowUpRight, ChevronDown, Menu, X, Phone, Mail, Search } from '@lucide/vue'

type Treatment = { name: string; prices: string[]; note?: string }
type Group = { id: string; title: string; intro: string; treatments: Treatment[] }

const menuOpen = ref(false)
const activeCategory = ref('all')
const expandedGroup = ref('massages')
const searchTerm = ref('')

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
    <div class="announcement"><div class="announcement-track">
      <span>THE HEALING TOUCH</span><i>✳</i><span>MOBILE MASSAGE THERAPIST</span><i>✳</i><span>TIME TO EXHALE</span><i>✳</i>
      <span>THE HEALING TOUCH</span><i>✳</i><span>MOBILE MASSAGE THERAPIST</span><i>✳</i><span>TIME TO EXHALE</span><i>✳</i>
    </div></div>

    <header class="site-header">
      <a class="brand" href="#home" aria-label="The Healing Touch home" @click="menuOpen = false">
        <img class="brand-logo" src="/healing-touch-logo.svg" alt="The Healing Touch Mobile Massage Therapist" />
      </a>
      <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-label="Toggle navigation" @click="menuOpen = !menuOpen">
        <X v-if="menuOpen" :size="21" /><Menu v-else :size="21" />
      </button>
      <nav class="main-nav" :class="{ 'is-open': menuOpen }" aria-label="Main navigation">
        <a href="#about" @click="menuOpen = false">The feeling</a>
        <a href="#treatments" @click="menuOpen = false">The menu</a>
        <a href="#day-spa" @click="menuOpen = false">Spa days</a>
        <a href="#contact" class="nav-cta" @click="menuOpen = false">Let's talk <ArrowUpRight :size="15" /></a>
      </nav>
    </header>

    <main>
      <section id="home" class="hero">
        <div class="hero-bg-orbit hero-bg-orbit-one"></div><div class="hero-bg-orbit hero-bg-orbit-two"></div>
        <div class="hero-copy">
          <p class="eyebrow"><span></span> A LITTLE BEAUTY IN THE EVERYDAY</p>
          <p class="hero-pretitle">THE ART OF</p>
          <h1>Feeling<br/><em>like you.</em></h1>
          <p class="hero-intro">A slower breath. Softer shoulders. A little time that is entirely your own. Find your kind of care with The Healing Touch.</p>
          <div class="hero-actions">
            <a class="button button-dark" href="#treatments">Find your treatment <ArrowUpRight :size="17" /></a>
            <a class="quiet-link" :href="whatsappLink('a massage or spa treatment')" target="_blank" rel="noreferrer">Speak to Florie <span>↗</span></a>
          </div>
          <div class="hero-footnote"><span>01</span><i></i><span>MAKE SPACE FOR YOURSELF</span></div>
        </div>

        <div class="hero-art">
          <div class="hero-photo hero-photo-main"><img src="https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1500&q=88" alt="A calm spa treatment space with warm natural light" fetchpriority="high" /></div>
          <div class="hero-photo hero-photo-detail"><img src="https://images.unsplash.com/photo-1519823551278-64ac92734fb1?auto=format&fit=crop&w=760&q=85" alt="Massage treatment with warm towels and soft light" /></div>
          <div class="hero-photo hero-photo-small"><img src="https://images.unsplash.com/photo-1515377905703-c4788e51af15?auto=format&fit=crop&w=600&q=85" alt="A relaxing facial treatment" /></div>
          <div class="hero-stamp"><span>PAUSE</span><b>✳</b><span>RESET</span><i>THE HEALING TOUCH</i></div>
          <span class="hero-image-caption">CARE THAT COMES TO YOU</span>
          <span class="hero-side-note">A MOMENT TO EXHALE · A MOMENT TO EXHALE ·</span>
        </div>
        <a class="scroll-cue" href="#about"><span>SCROLL TO UNWIND</span><i>↓</i></a>
      </section>

      <div class="ticker" aria-hidden="true"><div class="ticker-track">
        <span>SOFTEN</span><i>✳</i><span>RESTORE</span><i>✳</i><span>RECONNECT</span><i>✳</i><span>FEEL GOOD</span><i>✳</i>
        <span>SOFTEN</span><i>✳</i><span>RESTORE</span><i>✳</i><span>RECONNECT</span><i>✳</i><span>FEEL GOOD</span><i>✳</i>
      </div></div>

      <section id="about" class="about-section">
        <div class="about-vertical">THE HEALING TOUCH / A PERSONAL KIND OF CARE</div>
        <div class="about-copy">
          <p class="eyebrow"><span></span> WELCOME, TAKE A BREATH</p>
          <h2>There is a whole<br/>world in <em>slowing down.</em></h2>
          <p class="about-description">Some days call for stillness. Others call for a little extra care. Choose the treatment that feels right, take your time, and let the moment be yours.</p>
          <a class="underlined-link" href="#treatments">Explore the treatment menu <ArrowUpRight :size="16" /></a>
        </div>
        <div class="about-art">
          <div class="about-image"><img src="https://images.unsplash.com/photo-1600334129128-685c5582fd35?auto=format&fit=crop&w=1100&q=85" alt="A peaceful massage treatment in progress" loading="lazy" /></div>
          <div class="about-doodle">✳</div><div class="about-caption"><span>THE LITTLE THINGS</span><b>make a difference.</b></div>
        </div>
        <div class="about-bottom"><span>01 — BREATHE</span><span>02 — LET GO</span><span>03 — FEEL LIKE YOU</span></div>
      </section>

      <section class="ritual-section">
        <div class="ritual-heading">
          <div><p class="eyebrow"><span></span> FIND YOUR FEEL-GOOD</p><h2>What does your<br/><em>body need today?</em></h2></div>
          <p>Wander through the menu. Start with a feeling, then find the treatment that sounds just right.</p>
        </div>
        <div class="ritual-grid">
          <a class="ritual-card ritual-card-massage" href="#treatments" @click="selectCategory('massages')"><img src="https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&w=1000&q=85" alt="Massage treatment" loading="lazy" /><span class="ritual-card-no">01 / RELEASE</span><div><h3>Massage</h3><span>Unwind from the outside in <b>↗</b></span></div></a>
          <a class="ritual-card ritual-card-face" href="#treatments" @click="selectCategory('facials')"><img src="https://images.unsplash.com/photo-1515377905703-c4788e51af15?auto=format&fit=crop&w=900&q=85" alt="Facial treatment" loading="lazy" /><span class="ritual-card-no">02 / REFRESH</span><div><h3>Facials</h3><span>A fresh start for your skin <b>↗</b></span></div></a>
          <a class="ritual-card ritual-card-body" href="#treatments" @click="selectCategory('body')"><img src="https://images.unsplash.com/photo-1600334129128-685c5582fd35?auto=format&fit=crop&w=900&q=85" alt="Body treatment" loading="lazy" /><span class="ritual-card-no">03 / RECONNECT</span><div><h3>Body care</h3><span>Time to give a little back <b>↗</b></span></div></a>
          <a class="ritual-card ritual-card-finish" href="#treatments" @click="selectCategory('hands')"><img src="https://images.unsplash.com/photo-1604654894610-df63bc536371?auto=format&fit=crop&w=900&q=85" alt="Manicure and nail care" loading="lazy" /><span class="ritual-card-no">04 / FINISH</span><div><h3>Hands & feet</h3><span>Little details, lovely results <b>↗</b></span></div></a>
        </div>
        <div class="ritual-foot"><span>✳</span> A GOOD DAY CAN START WITH ONE SMALL THING.</div>
      </section>

      <section id="treatments" class="treatments-section">
        <div class="treatments-topline"><span>THE HEALING TOUCH</span><span>{{ treatmentCount }} TREATMENTS · 06 COLLECTIONS</span></div>
        <div class="treatments-heading">
          <div><p class="eyebrow"><span></span> TAKE YOUR TIME</p><h2>The treatment<br/><em>menu.</em></h2></div>
          <p>Every good pause is personal. Browse the full menu and prices, then message Florie to enquire about arrangements and availability.</p>
        </div>
        <div class="menu-tools">
          <div class="category-bar" role="group" aria-label="Filter treatment categories">
            <button v-for="category in categories" :key="category.id" type="button" :class="{ active: activeCategory === category.id }" @click="selectCategory(category.id)">{{ category.label }}</button>
          </div>
          <label class="menu-search"><Search :size="16" /><input v-model="searchTerm" type="search" placeholder="Find a treatment..." aria-label="Search treatments" /><button v-if="searchTerm" type="button" aria-label="Clear search" @click="searchTerm = ''">×</button></label>
        </div>
        <div class="menu-layout">
          <aside class="menu-aside"><span>THE MENU NOTES</span><strong>Take your pick.</strong><p>Good care is not one-size-fits-all. Take a look around, compare the options and find what feels right for you.</p><div class="menu-aside-mark">✳</div><span class="menu-aside-bottom">SOMETHING FOR EVERY BODY</span></aside>
          <div class="menu-groups">
            <article v-for="group in visibleGroups" :key="group.id" class="menu-group" :class="{ expanded: expandedGroup === group.id || activeCategory !== 'all' || !!searchTerm }">
              <button class="group-heading" type="button" :aria-expanded="expandedGroup === group.id || activeCategory !== 'all' || !!searchTerm" @click="toggleGroup(group.id)">
                <span class="group-index">0{{ groups.findIndex(item => item.id === group.id) + 1 }}</span>
                <span class="group-title-wrap"><strong>{{ group.title }}</strong><small>{{ group.intro }}</small></span><ChevronDown :size="20" />
              </button>
              <div v-if="expandedGroup === group.id || activeCategory !== 'all' || !!searchTerm" class="group-content">
                <div v-for="treatment in group.treatments" :key="treatment.name" class="treatment-row">
                  <div><strong>{{ treatment.name }}</strong><small v-if="treatment.note">{{ treatment.note }}</small></div>
                  <div class="treatment-prices"><span v-for="price in treatment.prices" :key="price">{{ price }}</span></div>
                </div>
              </div>
            </article>
            <p v-if="visibleGroups.length === 0" class="no-results">Nothing found just yet. Try another treatment name or category.</p>
          </div>
        </div>
        <p class="menu-footnote">Prices shown are transcribed from the supplied Healing Touch brochure. Please enquire to confirm current availability and details.</p>
      </section>

      <section id="day-spa" class="day-spa-section">
        <div class="day-spa-art">
          <div class="day-spa-photo day-spa-photo-back"><img src="https://images.unsplash.com/photo-1515377905703-c4788e51af15?auto=format&fit=crop&w=800&q=85" alt="Relaxing facial treatment" loading="lazy" /></div>
          <div class="day-spa-photo day-spa-photo-front"><img src="https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1000&q=85" alt="Spa treatment environment" loading="lazy" /></div>
          <span class="day-spa-seal">A DAY<br/>JUST FOR<br/>YOU <b>✳</b></span><span class="day-spa-note">THE ROOM SERVICE COLLECTION</span>
        </div>
        <div class="day-spa-copy">
          <p class="eyebrow"><span></span> MAKE A DAY OF IT</p>
          <h2>More than a<br/>moment. <em>A whole day.</em></h2>
          <p class="day-spa-intro">For when one treatment simply isn't enough. Choose a spa day and settle into a few hours devoted to feeling good.</p>
          <div class="spa-day-card"><div><span>THE FULL DAY SPA</span><strong>R1,950</strong></div><p>1 hour hot stone massage · 1 hour facial · 1 hour pedicure</p><a :href="whatsappLink('the Full Day Spa')" target="_blank" rel="noreferrer">ENQUIRE ABOUT THIS DAY <ArrowUpRight :size="14" /></a></div>
          <div class="spa-day-card"><div><span>THE MINI DAY SPA</span><strong>R1,800</strong></div><p>1 hour deep tissue massage · 1 hour facial · 45 min body scrub / body wrap</p><a :href="whatsappLink('the Mini Day Spa')" target="_blank" rel="noreferrer">ENQUIRE ABOUT THIS DAY <ArrowUpRight :size="14" /></a></div>
          <small>Room service packages, as listed in the supplied brochure.</small>
        </div>
      </section>

      <section class="personal-section">
        <div class="personal-copy"><span class="personal-star">✳</span><p class="eyebrow"><span></span> A PERSONAL TOUCH</p><h2>Let's make<br/>time for <em>you.</em></h2><p>Not sure which treatment to choose? Tell Florie what you have in mind and ask about the best fit, pricing and arrangements.</p><a class="underlined-link" :href="whatsappLink('some advice choosing a treatment')" target="_blank" rel="noreferrer">Ask Florie <ArrowUpRight :size="16" /></a></div>
        <div class="personal-image"><img src="https://images.unsplash.com/photo-1600334129128-685c5582fd35?auto=format&fit=crop&w=1200&q=85" alt="A peaceful massage treatment in progress" loading="lazy" /><span>THE HEALING TOUCH · MASSAGE & BEAUTY</span></div>
      </section>

      <section id="contact" class="contact-section">
        <div class="contact-flower contact-flower-one">✳</div><div class="contact-flower contact-flower-two">✳</div>
        <p class="eyebrow"><span></span> WHEN YOU'RE READY</p><h2>Give yourself<br/><em>the good part.</em></h2>
        <p class="contact-intro">Reach out to Florie to ask about treatments, pricing and availability. Your little pause can start with a message.</p>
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
      <a class="footer-brand" href="#home"><img class="brand-logo" src="/healing-touch-logo.svg" alt="The Healing Touch Mobile Massage Therapist" /></a>
      <span class="footer-note">A moment of care, made just for you.</span><a href="#home" class="back-top">BACK TO TOP ↑</a>
      <div class="footer-bottom"><span>© {{ new Date().getFullYear() }} THE HEALING TOUCH</span><span>MADE WITH CARE</span></div>
    </footer>
    <a class="floating-contact" :href="whatsappLink()" target="_blank" rel="noreferrer" aria-label="Enquire on WhatsApp"><span>LET'S TALK</span><ArrowUpRight :size="18" /></a>
  </div>
</template>