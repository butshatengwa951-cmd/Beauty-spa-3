<script setup lang="ts">
import { ref } from 'vue'
import { ArrowUpRight, ChevronDown, Menu, X } from '@lucide/vue'

const menuOpen = ref(false)
const openQuestion = ref<number | null>(0)

const treatmentGroups = [
  {
    number: '01',
    title: 'Massage',
    note: 'Let the day leave your shoulders.',
    body: 'Slow down with a restorative massage, shaped around the kind of care your body needs.',
    image: 'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1100&q=85',
    alt: 'A peaceful spa setting prepared for a massage',
    tag: 'RESTORE'
  },
  {
    number: '02',
    title: 'Facials',
    note: 'A little time for your skin.',
    body: 'Replenishing facial care and a moment to switch off, settle in and feel looked after.',
    image: 'https://static.wixstatic.com/media/ae6e1c_af8e6f34baaa468cb8224a66794bfd57~mv2.png/v1/fill/w_1254%2Ch_1254%2Cal_c%2Cq_90%2Cenc_auto/ae6e1c_af8e6f34baaa468cb8224a66794bfd57~mv2.png',
    alt: 'A therapist giving a relaxing facial treatment',
    tag: 'REPLENISH'
  },
  {
    number: '03',
    title: 'Signature rituals',
    note: 'Make room for a proper pause.',
    body: 'Thoughtful combinations of treatments and little luxuries, brought together for an unhurried reset.',
    image: 'https://images.unsplash.com/photo-1519823551278-64ac92734fb1?auto=format&fit=crop&w=1100&q=85',
    alt: 'A warm, calm spa treatment room',
    tag: 'RECONNECT'
  },
  {
    number: '04',
    title: 'Couples & groups',
    note: 'Good company. Even better downtime.',
    body: 'Shared pamper experiences for two or more, arranged around your stay, celebration or special occasion.',
    image: 'https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&w=1100&q=85',
    alt: 'A calming spa treatment prepared with towels and oils',
    tag: 'SHARE'
  }
]

const steps = [
  { number: '01', title: 'Tell us what you have in mind', text: 'Send a WhatsApp with your dates, location and the kind of experience you are after.' },
  { number: '02', title: 'We shape your spa time', text: 'We will talk through suitable treatments, group arrangements and the details for your stay.' },
  { number: '03', title: 'Settle in. We come to you.', text: 'Your chosen space becomes your own little retreat. No travel, no rushing, just time to unwind.' }
]

const faqs = [
  {
    question: 'Where does Healing Touch travel?',
    answer: 'Healing Touch is based in Paternoster and serves the surrounding West Coast. Send your accommodation or location through WhatsApp and Marissa can confirm whether your area can be accommodated.'
  },
  {
    question: 'Where can a treatment take place?',
    answer: 'The mobile spa can be arranged at your guesthouse, hotel, holiday home or private retreat. Your own space becomes the setting for your treatment.'
  },
  {
    question: 'Can I arrange a couples or group experience?',
    answer: 'Yes. Couples and pamper experiences for groups are part of the offering. Get in touch with your group size, occasion and preferred date so the details can be discussed.'
  },
  {
    question: 'How do I see the treatment menu and current prices?',
    answer: 'Message Marissa directly for the latest treatment menu, pricing and availability. This website intentionally directs enquiries to the spa so you receive current information.'
  }
]

function whatsappLink(topic = 'a mobile spa experience') {
  const message = `Hi Marissa, I’m interested in ${topic}. Please share the current menu, pricing and availability. My location is: `
  return `https://wa.me/27621315904?text=${encodeURIComponent(message)}`
}

function toggleQuestion(index: number) {
  openQuestion.value = openQuestion.value === index ? null : index
}
</script>

<template>
  <div class="healing-site">
    <header class="site-header">
      <a class="brand" href="#home" aria-label="Healing Touch Spa and Wellness home" @click="menuOpen = false">
        <span class="brand-mark"><span>H</span><i></i><span>T</span></span>
        <span class="brand-wording">
          <strong>HEALING TOUCH</strong>
          <small>SPA &amp; WELLNESS</small>
        </span>
      </a>

      <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-controls="main-nav" :aria-label="menuOpen ? 'Close navigation' : 'Open navigation'" @click="menuOpen = !menuOpen">
        <X v-if="menuOpen" :size="20" />
        <Menu v-else :size="20" />
      </button>

      <nav id="main-nav" class="main-nav" :class="{ 'is-open': menuOpen }" aria-label="Main navigation">
        <a href="#rituals" @click="menuOpen = false">Treatments</a>
        <a href="#experience" @click="menuOpen = false">How it works</a>
        <a href="#occasions" @click="menuOpen = false">Group experiences</a>
        <a href="#marissa" @click="menuOpen = false">Meet Marissa</a>
        <a class="nav-contact" :href="whatsappLink('a spa booking')" target="_blank" rel="noreferrer" @click="menuOpen = false">Enquire on WhatsApp <ArrowUpRight :size="15" /></a>
      </nav>
    </header>

    <main>
      <section id="home" class="hero">
        <div class="hero-image" aria-hidden="true">
          <img
            src="https://b-cdn.springnest.com/media/img/zo/marion_lubitz_-_farr_out_-_activites_-_healing_touch_1.jpg?width=1600"
            alt=""
            fetchpriority="high"
          />
        </div>
        <div class="hero-shade"></div>
        <div class="hero-orbit hero-orbit-one"></div>
        <div class="hero-orbit hero-orbit-two"></div>
        <div class="hero-content">
          <p class="eyebrow light-eyebrow"><span></span> PATER NOSTER · WEST COAST</p>
          <p class="hero-overline">YOUR PLACE. YOUR PACE. OUR SPA.</p>
          <h1>The spa<br/>comes <em>to you.</em></h1>
          <p class="hero-intro">A little breathing room, wherever you are. Beautifully considered spa treatments brought to your guesthouse, holiday home or private retreat.</p>
          <div class="hero-actions">
            <a class="button button-light" :href="whatsappLink('a treatment at my accommodation')" target="_blank" rel="noreferrer">Plan your spa time <ArrowUpRight :size="17" /></a>
            <a class="text-link text-link-light" href="#rituals">Explore the experience <span>↓</span></a>
          </div>
        </div>
        <div class="hero-caption">
          <span>HEALING TOUCH SPA &amp; WELLNESS</span>
          <span>BRINGING THE SPA TO YOU</span>
        </div>
        <div class="hero-stamp"><span>TAKE</span><b>A</b><span>MOMENT</span><i>✳</i></div>
      </section>

      <section class="welcome section-pad">
        <div class="welcome-label"><span class="section-index">01 / THE MOBILE SPA</span><span class="tiny-flower">✳</span></div>
        <div class="welcome-content">
          <p class="eyebrow"><span></span> A CHANGE OF SCENERY. A CHANGE OF PACE.</p>
          <h2>All the lovely<br/>parts of a spa day.<br/><em>None of the going.</em></h2>
          <div class="welcome-aside">
            <p>Leave the drive, the traffic and the to-do list behind. Healing Touch brings the treatment, the touch and the atmosphere to the place you are already calling home.</p>
            <p>Whether you are away for a weekend, planning a little celebration or simply in need of time for yourself, your reset can happen right where you are.</p>
            <a class="underlined-link" href="#experience">A closer look at how it works <ArrowUpRight :size="16" /></a>
          </div>
        </div>
        <div class="welcome-foot"><span>01 — SLOW DOWN</span><span>02 — SETTLE IN</span><span>03 — FEEL THE DIFFERENCE</span></div>
      </section>

      <section id="rituals" class="rituals section-pad">
        <div class="section-heading">
          <div>
            <p class="eyebrow"><span></span> FIND YOUR KIND OF PAUSE</p>
            <h2>Care that meets<br/><em>you where you are.</em></h2>
          </div>
          <p class="section-heading-note">From a quiet moment alone to a shared afternoon of pampering, let's make your time away feel even better.</p>
        </div>

        <div class="treatment-grid">
          <article v-for="(item, index) in treatmentGroups" :key="item.number" class="treatment-card" :class="`treatment-card-${index + 1}`">
            <div class="treatment-image">
              <img :src="item.image" :alt="item.alt" loading="lazy" />
              <span class="image-index">{{ item.number }}</span>
              <span class="image-tag">{{ item.tag }}</span>
            </div>
            <div class="treatment-info">
              <p class="treatment-note">{{ item.note }}</p>
              <h3>{{ item.title }}</h3>
              <p>{{ item.body }}</p>
              <a :href="whatsappLink(item.title.toLowerCase())" target="_blank" rel="noreferrer" :aria-label="`Enquire about ${item.title}`">Ask about this <ArrowUpRight :size="16" /></a>
            </div>
          </article>
        </div>
        <div class="menu-note"><span>✳</span> Ask Marissa for the latest treatment menu, pricing and availability.</div>
      </section>

      <section id="occasions" class="occasions">
        <div class="occasion-image">
          <img src="https://afriquedusud-decouverte.com/wp-content/uploads/2018/11/paternoster-village-afrique-du-sud-decouverte.jpg" alt="Whitewashed coastal cottages overlooking the sea in Paternoster" loading="lazy" />
          <span class="occasion-image-label">THE WEST COAST, AT YOUR OWN PACE</span>
        </div>
        <div class="occasion-copy">
          <p class="eyebrow"><span></span> GOOD COMPANY. GOOD REASONS TO PAUSE.</p>
          <h2>Make a day<br/>of <em>being together.</em></h2>
          <p>Some moments deserve more than a dinner reservation. Bring a little extra care to a birthday, a girls' weekend, a bridal gathering or a family escape.</p>
          <div class="occasion-list">
            <span><i>✳</i> Birthdays &amp; celebrations</span>
            <span><i>✳</i> Girls' weekends &amp; bridal parties</span>
            <span><i>✳</i> Couples &amp; family getaways</span>
            <span><i>✳</i> Corporate wellness moments</span>
          </div>
          <a class="button button-dark" :href="whatsappLink('a group pamper experience')" target="_blank" rel="noreferrer">Create your group experience <ArrowUpRight :size="17" /></a>
          <small>Tell us the occasion, group size and where you're staying. We'll take it from there.</small>
        </div>
      </section>

      <section id="experience" class="experience section-pad">
        <div class="experience-heading">
          <p class="eyebrow"><span></span> EASY DOES IT</p>
          <h2>Your retreat.<br/><em>Our little ritual.</em></h2>
          <p>No travelling across town. No rushing to get there. Just a few simple steps to make space for yourself.</p>
        </div>
        <div class="steps-list">
          <article v-for="step in steps" :key="step.number" class="step">
            <span class="step-number">{{ step.number }}</span>
            <div><h3>{{ step.title }}</h3><p>{{ step.text }}</p></div>
            <span class="step-spark">✳</span>
          </article>
          <a class="step-cta" :href="whatsappLink('a mobile spa appointment')" target="_blank" rel="noreferrer">Start with a message <ArrowUpRight :size="17" /></a>
        </div>
      </section>

      <section id="marissa" class="meet-section">
        <div class="meet-photo">
          <img src="https://b-cdn.springnest.com/media/img/zo/marion_lubitz_-_farr_out_-_activites_-_healing_touch_1.jpg?width=1100" alt="A Healing Touch therapist preparing a relaxing outdoor treatment" loading="lazy" />
          <span class="meet-photo-note">A PERSONAL TOUCH, EVERY TIME</span>
        </div>
        <div class="meet-copy">
          <p class="eyebrow"><span></span> THE PERSON BEHIND THE PAUSE</p>
          <h2>Meet <em>Marissa.</em></h2>
          <p>Healing Touch is led by Marissa, a qualified therapist whose work brings professional spa care into the comfort of your own space.</p>
          <p>With ITEC, CIDESCO and SAAHSP diplomas, she brings a considered, personal approach to every treatment — so you can settle in and enjoy the moment.</p>
          <div class="credentials"><span>ITEC</span><span>CIDESCO</span><span>SAAHSP</span></div>
          <a class="underlined-link" :href="whatsappLink('a treatment with Marissa')" target="_blank" rel="noreferrer">Say hello to Marissa <ArrowUpRight :size="16" /></a>
        </div>
      </section>

      <section class="faq-section section-pad" id="faq">
        <div class="faq-heading">
          <p class="eyebrow"><span></span> A FEW USEFUL THINGS</p>
          <h2>Before you<br/><em>settle in.</em></h2>
          <p>Something on your mind? Here are a few details to help you plan your time.</p>
        </div>
        <div class="faq-list">
          <article v-for="(faq, index) in faqs" :key="faq.question" class="faq-item" :class="{ 'faq-open': openQuestion === index }">
            <button type="button" :aria-expanded="openQuestion === index" @click="toggleQuestion(index)">
              <span><i>0{{ index + 1 }}</i>{{ faq.question }}</span>
              <ChevronDown :size="19" />
            </button>
            <Transition name="faq">
              <p v-if="openQuestion === index">{{ faq.answer }}</p>
            </Transition>
          </article>
        </div>
      </section>

      <section class="contact-banner">
        <div class="contact-decoration">HT <span>✳</span> HT</div>
        <p class="eyebrow light-eyebrow"><span></span> YOUR TIME IS WAITING</p>
        <h2>Let's bring a little<br/><em>wellness to you.</em></h2>
        <p>Tell us where you are and what kind of pause you need. We'll help you plan the rest.</p>
        <a class="button button-light" :href="whatsappLink('a spa experience at my accommodation')" target="_blank" rel="noreferrer">Chat to Marissa on WhatsApp <ArrowUpRight :size="17" /></a>
        <span class="contact-small">WHATSAPP IS OUR PREFERRED WAY TO CHAT</span>
      </section>
    </main>

    <footer class="site-footer">
      <a class="footer-brand" href="#home"><span class="brand-mark"><span>H</span><i></i><span>T</span></span><span>HEALING TOUCH<small>SPA &amp; WELLNESS</small></span></a>
      <div class="footer-location"><span>BASED IN PATER NOSTER</span><strong>Serving the surrounding West Coast</strong></div>
      <div class="footer-contact"><a href="tel:+27621315904">+27 62 131 5904</a><a href="mailto:info@healingtouchmobilespa.co.za">info@healingtouchmobilespa.co.za</a></div>
      <a class="footer-top" href="#home">BACK TO THE TOP ↑</a>
      <div class="footer-bottom"><span>© {{ new Date().getFullYear() }} HEALING TOUCH SPA &amp; WELLNESS</span><span>BRINGING THE SPA TO YOU.</span><span>PATER NOSTER · SOUTH AFRICA</span></div>
    </footer>

    <a class="floating-whatsapp" :href="whatsappLink('a mobile spa booking')" target="_blank" rel="noreferrer" aria-label="Contact Healing Touch on WhatsApp">
      <span>LET'S CHAT</span><ArrowUpRight :size="18" />
    </a>
  </div>
</template>
