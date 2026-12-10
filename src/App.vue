<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'
import {
  ArrowDown, ArrowUpRight, CalendarDays, Check, ChevronRight, Clock3,
  Flower2, Leaf, Menu, Minus, Plus, Sparkles, Sprout, Sun, Wind, X
} from 'lucide-vue-next'

type Treatment = { id: string; name: string; category: string; duration: string; price: number; note: string; image: string; accent: string }
type Plant = { name: string; latin: string; quality: string; story: string; image: string }

const treatments: Treatment[] = [
  { id:'moss', name:'Moss & Mineral', category:'Massage', duration:'75 min', price:890, note:'A grounding full-body ritual with warm basalt stones and forest botanicals.', image:'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1000&q=85', accent:'earth' },
  { id:'dew', name:'Morning Dew Facial', category:'Skin', duration:'60 min', price:720, note:'A cool, hydrating facial inspired by the first light on a garden leaf.', image:'https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&w=1000&q=85', accent:'water' },
  { id:'wild', name:'Wildflower Reset', category:'Body', duration:'90 min', price:1050, note:'A gentle exfoliation and nourishing wrap with a slow botanical massage.', image:'https://images.unsplash.com/photo-1519823551278-64ac92734fb1?auto=format&fit=crop&w=1000&q=85', accent:'flower' },
  { id:'still', name:'Stillwater Soak', category:'Bathing', duration:'45 min', price:560, note:'A private mineral bath with aromatic steam, petals and unhurried quiet.', image:'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1000&q=85', accent:'water' }
]
const plants: Plant[] = [
  { name:'Lavender', latin:'Lavandula angustifolia', quality:'Calm · Restore · Sleep', story:'Softly aromatic lavender has long been part of evening rituals. We use its floral notes to help create a slower, quieter transition from the outside world.', image:'https://images.unsplash.com/photo-1499002238440-d264edd596ec?auto=format&fit=crop&w=900&q=85' },
  { name:'Rosemary', latin:'Salvia rosmarinus', quality:'Clarity · Awaken · Focus', story:'Bright and herbaceous, rosemary brings a fresh garden quality to our sensory rituals. Its scent is crisp, green and wonderfully grounding.', image:'https://images.unsplash.com/photo-1600326145552-327f74b9c189?auto=format&fit=crop&w=900&q=85' },
  { name:'Aloe vera', latin:'Aloe barbadensis miller', quality:'Soothe · Cool · Hydrate', story:'A resilient succulent with a cooling presence. Aloe is a familiar botanical in our skin rituals, chosen for its gentle, comforting character.', image:'https://images.unsplash.com/photo-1509423350716-97f9360b4e09?auto=format&fit=crop&w=900&q=85' }
]
const zones = [
  { id:'01', name:'The Fern Walk', detail:'A slow path beneath a canopy of green. Begin by leaving the noise at the gate.', position:'17% 39%' },
  { id:'02', name:'The Stillwater Pool', detail:'A quiet water garden for cooling down, listening and letting the day settle.', position:'49% 47%' },
  { id:'03', name:'The Glasshouse', detail:'Our light-filled treatment sanctuary, surrounded by living botanicals.', position:'77% 31%' },
  { id:'04', name:'The Tea Clearing', detail:'A sheltered place to sip something herbal after your ritual.', position:'68% 77%' }
]
const activeFilter = ref('All')
const filteredTreatments = computed(() => activeFilter.value === 'All' ? treatments : treatments.filter(item => item.category === activeFilter.value))
const selectedTreatment = ref<Treatment | null>(null)
const activePlant = ref<Plant | null>(null)
const activeZone = ref(zones[0])
const bookingOpen = ref(false)
const mobileOpen = ref(false)
const quizOpen = ref(false)
const quizChoice = ref('unwind')
const quizResult = ref('')
const bookingDone = ref(false)
const bookingDate = ref('')
const bookingTime = ref('10:30')
const guestName = ref('')
const guestEmail = ref('')
const bookingNote = ref('')
const addTea = ref(true)
const addBath = ref(false)
const toast = ref('')
const scrollProgress = ref(0)
const pointer = ref({ x: 50, y: 40 })
const selectedPrice = computed(() => (selectedTreatment.value?.price ?? 0) + (addTea.value ? 90 : 0) + (addBath.value ? 250 : 0))
let observer: IntersectionObserver | undefined
let toastTimer: ReturnType<typeof setTimeout> | undefined

function openBooking(treatment?: Treatment) {
  if (treatment) selectedTreatment.value = treatment
  bookingDone.value = false
  bookingOpen.value = true
  mobileOpen.value = false
}
function closeOverlays() {
  bookingOpen.value = false
  quizOpen.value = false
  activePlant.value = null
}
function showToast(message: string) {
  toast.value = message
  if (toastTimer) clearTimeout(toastTimer)
  toastTimer = setTimeout(() => toast.value = '', 2600)
}
function submitBooking() {
  if (!selectedTreatment.value) {
    showToast('Choose a garden ritual to continue.')
    return
  }
  if (!guestName.value.trim() || !guestEmail.value.trim() || !bookingDate.value) {
    showToast('Please complete your name, email and preferred date.')
    return
  }
  bookingDone.value = true
}
function chooseQuiz() {
  const map: Record<string, string> = { unwind:'moss', glow:'dew', renew:'wild', quiet:'still' }
  selectedTreatment.value = treatments.find(t => t.id === map[quizChoice.value]) ?? treatments[0]
  quizResult.value = selectedTreatment.value.name
}
function goTo(id: string) {
  mobileOpen.value = false
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
}
function handleScroll() {
  const max = document.documentElement.scrollHeight - window.innerHeight
  scrollProgress.value = max > 0 ? window.scrollY / max : 0
}
function handlePointer(event: PointerEvent) {
  pointer.value = { x: (event.clientX / window.innerWidth) * 100, y: (event.clientY / window.innerHeight) * 100 }
}

onMounted(() => {
  observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible')
        observer?.unobserve(entry.target)
      }
    })
  }, { threshold: 0.12 })
  document.querySelectorAll('.reveal').forEach(el => observer?.observe(el))
  window.addEventListener('scroll', handleScroll, { passive: true })
  window.addEventListener('pointermove', handlePointer, { passive: true })
  handleScroll()
})
onUnmounted(() => {
  observer?.disconnect()
  window.removeEventListener('scroll', handleScroll)
  window.removeEventListener('pointermove', handlePointer)
  if (toastTimer) clearTimeout(toastTimer)
})
</script>

<template>
  <div class="site-shell" :style="{ '--pointer-x': pointer.x + '%', '--pointer-y': pointer.y + '%' }">
    <div class="scroll-progress" :style="{ transform: 'scaleX(' + scrollProgress + ')' }"></div>
    <div class="ambient ambient-one"></div><div class="ambient ambient-two"></div>
    <div class="pollen-field" aria-hidden="true">
      <i v-for="n in 18" :key="n" :style="{ '--i': n, '--drift': (n % 2 ? 1 : -1) * (12 + n * 2) + 'px' }"></i>
    </div>

    <header class="topbar">
      <a class="brand" href="#home" @click.prevent="goTo('home')" aria-label="Soma home">
        <span class="brand-mark"><Sprout :size="25" stroke-width="1.25" /></span>
        <span class="brand-word">SŌMA<span>BOTANICAL GARDEN SPA</span></span>
      </a>
      <nav class="desktop-nav">
        <a href="#garden" @click.prevent="goTo('garden')">The garden</a>
        <a href="#rituals" @click.prevent="goTo('rituals')">Rituals</a>
        <a href="#botanicals" @click.prevent="goTo('botanicals')">Botanicals</a>
        <a href="#visit" @click.prevent="goTo('visit')">Your visit</a>
      </nav>
      <button class="nav-book" @click="openBooking()">Reserve a visit <ArrowUpRight :size="15" /></button>
      <button class="mobile-menu" @click="mobileOpen = !mobileOpen" :aria-label="mobileOpen ? 'Close menu' : 'Open menu'">
        <X v-if="mobileOpen" /><Menu v-else />
      </button>
    </header>
    <Transition name="menu">
      <nav v-if="mobileOpen" class="mobile-nav">
        <a href="#garden" @click.prevent="goTo('garden')">The garden</a><a href="#rituals" @click.prevent="goTo('rituals')">Rituals</a><a href="#botanicals" @click.prevent="goTo('botanicals')">Botanicals</a><a href="#visit" @click.prevent="goTo('visit')">Your visit</a>
        <button @click="openBooking()">Reserve a visit <ArrowUpRight :size="16" /></button>
      </nav>
    </Transition>

    <main>
      <section id="home" class="hero">
        <div class="hero-image"></div>
        <div class="hero-shade"></div>
        <div class="hero-plant hero-plant-left"><img src="https://images.unsplash.com/photo-1501004318641-b39e6451bec6?auto=format&fit=crop&w=900&q=85" alt="" /></div>
        <div class="hero-plant hero-plant-right"><img src="https://images.unsplash.com/photo-1518531933037-91b2f5f229cc?auto=format&fit=crop&w=800&q=85" alt="" /></div>
        <div class="hero-copy">
          <p class="eyebrow light"><span></span> A sanctuary grown from nature <span></span></p>
          <h1>Find your way<br /><em>back to bloom.</em></h1>
          <p class="hero-sub">A living garden. A slower rhythm. A softer place to land.</p>
          <div class="hero-actions">
            <button class="button button-light" @click="goTo('garden')">Wander the garden <ArrowDown :size="16" /></button>
            <button class="text-link light-link" @click="openBooking()">Book a garden ritual <ArrowUpRight :size="16" /></button>
          </div>
        </div>
        <div class="hero-side-note"><span>33°55' S — 18°25' E</span><i></i><span>GROW SLOW, FEEL MORE</span></div>
        <div class="hero-bottom"><span>01 / THE ART OF SLOW LIVING</span><span class="scroll-cue">SCROLL TO EXPLORE <ArrowDown :size="13" /></span></div>
        <div class="hero-orbit orbit-a"></div><div class="hero-orbit orbit-b"></div>
      </section>

      <section class="intro-section section-pad">
        <div class="intro-side reveal"><span class="section-index">01 — A DIFFERENT KIND OF ESCAPE</span><div class="vertical-rule"></div><span class="vertical-label">ROOTED IN NATURE</span></div>
        <div class="intro-content reveal">
          <p class="eyebrow"><Leaf :size="14" /> THE SŌMA PHILOSOPHY</p>
          <h2>Wellbeing isn't<br />a destination. <em>It's a way<br />of growing.</em></h2>
          <div class="intro-bottom"><p>Step through the garden gate and let the outside world fall away. Here, every path invites you to pause, every treatment is rooted in the natural world, and every moment belongs entirely to you.</p><button class="circle-link" @click="goTo('garden')" aria-label="Explore the garden"><ArrowDown /></button></div>
        </div>
        <div class="intro-image reveal"><img src="https://images.unsplash.com/photo-1441974231531-c6227db76b6e?auto=format&fit=crop&w=1100&q=85" alt="Sunlight falling through a lush green forest" /><span class="image-caption">A LITTLE CLOSER TO NATURE</span></div>
      </section>

      <section id="garden" class="garden-section section-pad">
        <div class="section-heading reveal"><div><p class="eyebrow"><Sprout :size="14" /> TAKE THE SCENIC ROUTE</p><h2>A garden with<br /><em>room to breathe.</em></h2></div><p class="section-intro">Follow the winding paths. Discover quiet corners. Let curiosity lead you through our little world.</p></div>
        <div class="garden-explorer reveal">
          <div class="garden-map">
            <img src="https://images.unsplash.com/photo-1416879595882-3373a0480b5b?auto=format&fit=crop&w=1800&q=90" alt="Lush botanical garden with winding green pathways" />
            <div class="map-wash"></div>
            <svg class="path-drawing" viewBox="0 0 1000 570" preserveAspectRatio="none" aria-hidden="true"><path d="M80 430 C180 420 170 270 310 280 S430 430 540 340 S620 160 740 190 S820 390 930 300" /><path d="M80 430 C180 420 170 270 310 280 S430 430 540 340 S620 160 740 190 S820 390 930 300" class="path-glow"/></svg>
            <button v-for="(zone, i) in zones" :key="zone.id" class="map-pin" :class="{ active: activeZone.id === zone.id }" :style="{ left: ['12%','34%','68%','84%'][i], top: ['75%','47%','30%','65%'][i] }" @click="activeZone = zone">
              <span>{{ zone.id }}</span><i></i>
            </button>
            <div class="map-stamp"><span>THE GROUNDS</span><b>SŌMA</b><span>EST. IN STILLNESS</span></div>
            <div class="map-coordinates">BOTANICAL SANCTUARY · CAPE TOWN</div>
          </div>
          <div class="garden-detail">
            <div class="detail-top"><span>EXPLORE THE GROUNDS</span><span>{{ activeZone.id }} / 04</span></div>
            <div class="detail-number">{{ activeZone.id }}</div>
            <h3>{{ activeZone.name }}</h3>
            <p>{{ activeZone.detail }}</p>
            <div class="zone-selector"><button v-for="zone in zones" :key="zone.id" :class="{ active: activeZone.id === zone.id }" @click="activeZone = zone"><span>{{ zone.id }}</span>{{ zone.name }}<ChevronRight :size="15" /></button></div>
          </div>
        </div>
      </section>

      <section id="rituals" class="ritual-section section-pad">
        <div class="ritual-top reveal"><div><p class="eyebrow light"><Flower2 :size="14" /> GROWN WITH INTENTION</p><h2>Choose your<br /><em>kind of calm.</em></h2></div><p>Inspired by the elements of the garden, each ritual is an invitation to return to yourself.</p></div>
        <div class="ritual-filters reveal"><button v-for="filter in ['All','Massage','Skin','Body','Bathing']" :key="filter" :class="{ active: activeFilter === filter }" @click="activeFilter = filter">{{ filter }}</button><span class="filter-note">{{ filteredTreatments.length }} GARDEN RITUALS</span></div>
        <TransitionGroup name="rituals" tag="div" class="ritual-grid">
          <article v-for="(item, index) in filteredTreatments" :key="item.id" class="ritual-card" :style="{ '--card-index': index }">
            <button class="ritual-image" @click="selectedTreatment = item" :aria-label="'Discover ' + item.name"><img :src="item.image" :alt="item.name" /><span class="image-open"><ArrowUpRight :size="18" /></span><span class="ritual-number">0{{ index + 1 }}</span></button>
            <div class="ritual-meta"><span>{{ item.category }}</span><span>{{ item.duration }}</span></div>
            <h3>{{ item.name }}</h3><p>{{ item.note }}</p>
            <div class="ritual-card-bottom"><span>FROM <b>R{{ item.price }}</b></span><button @click="openBooking(item)">Explore ritual <ArrowUpRight :size="15" /></button></div>
          </article>
        </TransitionGroup>
        <div class="ritual-foot reveal"><span>ALL RITUALS INCLUDE TIME TO ARRIVE, BREATHE & UNWIND.</span><button class="text-link light-link" @click="quizOpen = true">Not sure what you need? <Sparkles :size="15" /> Find your ritual</button></div>
      </section>

      <section id="botanicals" class="botanical-section section-pad">
        <div class="botanical-heading reveal"><div><p class="eyebrow"><Leaf :size="14" /> THE LIVING INGREDIENTS</p><h2>Nature knows<br /><em>what we need.</em></h2></div><p>We look to the garden for inspiration: familiar plants, beautiful scents and simple rituals that reconnect us with the natural world.</p></div>
        <div class="botanical-grid">
          <button v-for="(plant, i) in plants" :key="plant.name" class="plant-card reveal" :class="'plant-' + i" @click="activePlant = plant">
            <div class="plant-photo"><img :src="plant.image" :alt="plant.name" /><span class="plant-discover">DISCOVER <ArrowUpRight :size="14" /></span></div>
            <span class="plant-index">BOTANICAL STUDY 0{{ i + 1 }}</span><h3>{{ plant.name }}</h3><i>{{ plant.latin }}</i><p>{{ plant.quality }}</p>
          </button>
        </div>
        <div class="botanical-note reveal"><span class="note-flower"><Flower2 :size="34" stroke-width="1" /></span><p>Every plant has a story.<br /><em>Every ritual begins with respect.</em></p><span class="note-end">GATHERED WITH CARE · ALWAYS</span></div>
      </section>

      <section class="interlude">
        <div class="interlude-image"></div><div class="interlude-shade"></div>
        <div class="interlude-copy reveal"><p class="eyebrow light"><Sun :size="14" /> A MOMENT, JUST FOR YOU</p><h2>Let the day<br /><em>grow quiet.</em></h2><p>Put down the list. Leave your phone in your bag. Listen to the leaves moving overhead.</p><button class="button button-light" @click="openBooking()">Make space for yourself <ArrowUpRight :size="16" /></button></div>
        <div class="interlude-side">BREATHE IN / LET GO / BEGIN AGAIN</div>
      </section>

      <section id="visit" class="visit-section section-pad">
        <div class="visit-heading reveal"><p class="eyebrow"><Wind :size="14" /> YOUR TIME IN THE GARDEN</p><h2>Arrive as you are.<br /><em>Leave a little lighter.</em></h2><p>From the first cup of herbal tea to the last slow breath, we'll take care of the details.</p></div>
        <div class="visit-steps">
          <article class="visit-step reveal"><span>01</span><div class="step-icon"><CalendarDays /></div><h3>Choose your day</h3><p>Find a time that feels unhurried. We'll have everything ready when you arrive.</p></article>
          <article class="visit-step reveal"><span>02</span><div class="step-icon"><Sprout /></div><h3>Settle into nature</h3><p>Take a garden walk, sip something herbal and let your senses find their pace.</p></article>
          <article class="visit-step reveal"><span>03</span><div class="step-icon"><Flower2 /></div><h3>Enjoy your ritual</h3><p>Your therapist will guide you through a treatment shaped around how you feel.</p></article>
        </div>
        <div class="visit-cta reveal"><div><span>YOUR LITTLE ESCAPE IS CLOSER THAN YOU THINK</span><h3>Shall we save you<br /><em>a place in the garden?</em></h3></div><button class="button button-dark" @click="openBooking()">Reserve your visit <ArrowUpRight :size="16" /></button><div class="cta-leaf"><Leaf :size="110" stroke-width=".7" /></div></div>
      </section>
    </main>

    <footer class="footer">
      <div class="footer-main"><div class="footer-brand"><a class="brand footer-logo" href="#home" @click.prevent="goTo('home')"><span class="brand-mark"><Sprout :size="25" /></span><span class="brand-word">SŌMA<span>BOTANICAL GARDEN SPA</span></span></a><p>A softer place to land.<br />A little closer to nature.</p></div><div class="footer-links"><span>EXPLORE</span><a href="#garden" @click.prevent="goTo('garden')">The garden</a><a href="#rituals" @click.prevent="goTo('rituals')">Our rituals</a><a href="#botanicals" @click.prevent="goTo('botanicals')">Botanicals</a></div><div class="footer-links"><span>FIND US</span><p>Cape Town<br />South Africa</p><a href="mailto:hello@somagarden.co.za">hello@somagarden.co.za</a></div><div class="footer-news"><span>NOTES FROM THE GARDEN</span><p>Occasional inspiration for a slower kind of day.</p><form @submit.prevent="showToast('You are on the garden list. Welcome in!')"><input type="email" placeholder="Your email address" required /><button aria-label="Subscribe"><ArrowUpRight :size="18" /></button></form></div></div>
      <div class="footer-bottom"><span>© 2026 SŌMA BOTANICAL GARDEN SPA</span><span>GROWN SLOWLY, WITH LOVE</span><button @click="goTo('home')">BACK TO THE TOP ↑</button></div>
    </footer>

    <Transition name="overlay">
      <div v-if="selectedTreatment" class="modal-backdrop" @click.self="selectedTreatment = null">
        <div class="treatment-modal"><button class="modal-close" @click="selectedTreatment = null"><X /></button><img :src="selectedTreatment.image" :alt="selectedTreatment.name" /><div class="modal-copy"><span class="eyebrow">{{ selectedTreatment.category }} · {{ selectedTreatment.duration }}</span><h2>{{ selectedTreatment.name }}</h2><p>{{ selectedTreatment.note }}</p><div class="modal-price">R{{ selectedTreatment.price }} <small>/ per person</small></div><button class="button button-dark" @click="openBooking(selectedTreatment)">Reserve this ritual <ArrowUpRight :size="16" /></button></div></div>
      </div>
    </Transition>

    <Transition name="overlay">
      <div v-if="activePlant" class="modal-backdrop" @click.self="activePlant = null">
        <div class="plant-modal"><button class="modal-close" @click="activePlant = null"><X /></button><img :src="activePlant.image" :alt="activePlant.name" /><div><span class="eyebrow">A NOTE FROM THE GARDEN</span><h2>{{ activePlant.name }}</h2><i>{{ activePlant.latin }}</i><p class="plant-quality">{{ activePlant.quality }}</p><p>{{ activePlant.story }}</p><button class="text-link" @click="activePlant = null">Back to the garden <ArrowUpRight :size="15" /></button></div></div>
      </div>
    </Transition>

    <Transition name="overlay">
      <div v-if="quizOpen" class="modal-backdrop" @click.self="quizOpen = false">
        <div class="quiz-modal"><button class="modal-close" @click="quizOpen = false"><X /></button><p class="eyebrow"><Sparkles :size="14" /> A LITTLE GARDEN GUIDANCE</p><h2>What would feel<br /><em>good right now?</em></h2><div class="quiz-options"><button v-for="option in [{id:'unwind',label:'I need to unwind',icon:'☼'},{id:'glow',label:'I want to feel refreshed',icon:'✳'},{id:'renew',label:'I need a reset',icon:'❋'},{id:'quiet',label:'I just need quiet',icon:'◌'}]" :key="option.id" :class="{ active: quizChoice === option.id }" @click="quizChoice = option.id"><span>{{ option.icon }}</span>{{ option.label }}<Check v-if="quizChoice === option.id" :size="17" /></button></div><button class="button button-dark quiz-submit" @click="chooseQuiz()">Find my ritual <ArrowUpRight :size="16" /></button><div v-if="quizResult" class="quiz-result">Your garden match: <b>{{ quizResult }}</b><button @click="quizOpen = false; openBooking(selectedTreatment ?? undefined)">Book this ritual <ChevronRight :size="15" /></button></div></div>
      </div>
    </Transition>

    <Transition name="drawer">
      <div v-if="bookingOpen" class="booking-backdrop" @click.self="bookingOpen = false">
        <aside class="booking-drawer">
          <div class="drawer-header"><span class="eyebrow"><Leaf :size="14" /> YOUR TIME IN THE GARDEN</span><button class="modal-close" @click="bookingOpen = false"><X /></button></div>
          <template v-if="!bookingDone">
            <h2>Let's make<br /><em>room for you.</em></h2><p class="drawer-intro">A few little details, then we'll be ready to welcome you.</p>
            <label class="field-label">CHOOSE YOUR RITUAL</label>
            <div class="booking-treatment-list"><button v-for="item in treatments" :key="item.id" :class="{ active: selectedTreatment?.id === item.id }" @click="selectedTreatment = item"><span><b>{{ item.name }}</b><small>{{ item.duration }} · R{{ item.price }}</small></span><span class="radio-dot"><i></i></span></button></div>
            <div class="field-row"><label><span class="field-label">PREFERRED DATE</span><input v-model="bookingDate" type="date" :min="new Date().toISOString().slice(0,10)" /></label><label><span class="field-label">TIME</span><select v-model="bookingTime"><option>09:00</option><option>10:30</option><option>12:00</option><option>13:30</option><option>15:00</option><option>16:30</option></select></label></div>
            <div class="field-label add-on-label">MAKE IT A LITTLE MORE SPECIAL</div>
            <label class="addon"><input v-model="addTea" type="checkbox" /><span><b>Garden tea service</b><small>A pot of seasonal herbal tea · R90</small></span><span>+ R90</span></label>
            <label class="addon"><input v-model="addBath" type="checkbox" /><span><b>Pre-ritual botanical soak</b><small>Twenty quiet minutes · R250</small></span><span>+ R250</span></label>
            <div class="field-row guest-fields"><label><span class="field-label">YOUR NAME</span><input v-model="guestName" placeholder="Name" /></label><label><span class="field-label">EMAIL ADDRESS</span><input v-model="guestEmail" type="email" placeholder="Email" /></label></div>
            <label class="field-label">ANYTHING WE SHOULD KNOW? <small>OPTIONAL</small></label><textarea v-model="bookingNote" rows="2" placeholder="A note for our team…"></textarea>
            <div class="booking-total"><span>ESTIMATED TOTAL</span><b>R{{ selectedPrice }}</b></div>
            <button class="button button-dark booking-submit" @click="submitBooking()">Request my garden visit <ArrowUpRight :size="16" /></button>
            <p class="booking-disclaimer">This is a booking request preview. Our team will confirm availability with you.</p>
          </template>
          <div v-else class="booking-success"><div class="success-flower"><Flower2 :size="48" /></div><span class="eyebrow">YOUR REQUEST IS READY</span><h2>Something lovely<br /><em>is growing.</em></h2><p>Thank you, {{ guestName }}. Your request for {{ selectedTreatment?.name }} on {{ bookingDate }} at {{ bookingTime }} has been noted in this preview.</p><div class="success-summary"><span>YOUR RITUAL</span><b>{{ selectedTreatment?.name }}</b><span>ESTIMATED TOTAL</span><b>R{{ selectedPrice }}</b></div><button class="button button-dark" @click="bookingOpen = false">Back to the garden <ArrowUpRight :size="16" /></button><small>Live confirmations and payment will be connected before launch.</small></div>
        </aside>
      </div>
    </Transition>
    <Transition name="toast"><div v-if="toast" class="toast-message"><Check :size="16" />{{ toast }}</div></Transition>
  </div>
</template>
