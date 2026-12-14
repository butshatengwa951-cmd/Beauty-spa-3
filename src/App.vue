<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { ArrowUpRight, Check, Clock3, Menu, Plus, X } from '@lucide/vue'

type Treatment = {
  id: string
  category: string
  name: string
  subtitle: string
  duration: string
  price: number
  description: string
  detail: string
  image: string
  ingredient: string
}

const treatments: Treatment[] = [
  { id: 'slow-touch', category: 'Massages', name: 'The Slow Touch', subtitle: 'A full-body exhale', duration: '60 min', price: 780, description: 'A full-body massage shaped around long, flowing movements and a little room to exhale.', detail: 'A grounding blend of warm oil, unhurried pressure and quiet time. Your therapist adjusts the rhythm to what your body needs on the day.', image: 'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1800&q=90', ingredient: 'WARM OIL · SLOW PRESSURE' },
  { id: 'deep-earth', category: 'Massages', name: 'Deep Release', subtitle: 'For everything you have been carrying', duration: '75 min', price: 950, description: 'Focused, deeper bodywork for tired muscles, held tension and the weight of a long week.', detail: 'A considered combination of firm pressure, slow release and heated compresses. The pace stays attentive, never rushed.', image: 'https://images.unsplash.com/photo-1519823551278-64ac92734fb1?auto=format&fit=crop&w=1800&q=90', ingredient: 'FOCUSED BODYWORK · HEAT' },
  { id: 'morning-dew', category: 'Facials', name: 'The Skin Reset', subtitle: 'A fresher start for your skin', duration: '60 min', price: 820, description: 'A replenishing facial with gentle exfoliation, a cool compress and a deeply hydrating finish.', detail: 'A quiet reset for skin that feels a little dull or thirsty. Includes a skin consultation, cleanse, gentle exfoliation, facial massage and a nourishing mask.', image: 'https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&w=1800&q=90', ingredient: 'COOL COMPRESS · DEEP HYDRATION' },
  { id: 'garden-glow', category: 'Facials', name: 'The Bright Facial', subtitle: 'Let a little light back in', duration: '75 min', price: 990, description: 'A restorative facial designed to leave skin feeling supple, calm and cared for.', detail: 'Layered hydration, a slow facial massage and a comforting mask come together in a treatment that gives your skin time to settle.', image: 'https://images.unsplash.com/photo-1600334129128-685c5582fd35?auto=format&fit=crop&w=1800&q=90', ingredient: 'SOFT EXFOLIATION · GLOW' },
  { id: 'wildflower-polish', category: 'Body rituals', name: 'The Salt Polish', subtitle: 'Smooth from head to toe', duration: '75 min', price: 890, description: 'A full-body exfoliation followed by a slow, nourishing application of body butter.', detail: 'A gentle mineral polish smooths the skin before a rich moisturising ritual. Best enjoyed without anywhere else to be afterwards.', image: 'https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&w=1800&q=90', ingredient: 'MINERAL SALT · BODY BUTTER' },
  { id: 'warmth-wrap', category: 'Body rituals', name: 'The Warmth Wrap', subtitle: 'A cocoon of calm', duration: '90 min', price: 1120, description: 'A comforting body wrap with warm towels, nourishing care and a restorative scalp massage.', detail: 'Your ritual begins with a gentle body preparation, followed by a warm wrap and a slow scalp and shoulder massage while the ingredients settle.', image: 'https://images.unsplash.com/photo-1515377905703-c4788e51af15?auto=format&fit=crop&w=1800&q=90', ingredient: 'WARM TOWELS · FULL-BODY CARE' },
  { id: 'aroma-grounding', category: 'Aromatherapy', name: 'The Scent Session', subtitle: 'Choose a scent. Find a slower pace.', duration: '60 min', price: 760, description: 'A sensory treatment pairing slow massage with an aroma selected for the moment.', detail: 'Begin with a small scent consultation, then settle into a gentle full-body massage using a personalised aromatic blend.', image: 'https://images.unsplash.com/photo-1608571423902-eed4a5ad8108?auto=format&fit=crop&w=1800&q=90', ingredient: 'PERSONALISED AROMA · SLOW MASSAGE' },
  { id: 'steam-and-still', category: 'Aromatherapy', name: 'Steam & Still', subtitle: 'Heat, then quiet', duration: '45 min', price: 590, description: 'A gentle steam ritual followed by a warm foot soak and a cup of something refreshing.', detail: 'A slower sensory pause rather than a massage. Breathe, soak, and take a moment before returning to the day.', image: 'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1800&q=90', ingredient: 'STEAM · WARM SOAK · STILLNESS' }
]

const categories = ['All treatments', 'Massages', 'Facials', 'Body rituals', 'Aromatherapy']
const menuOpen = ref(false)
const activeCategory = ref('All treatments')
const selectedId = ref('slow-touch')
const bookingOpen = ref(false)
const bookingSent = ref(false)
const guestName = ref('')
const guestEmail = ref('')
const selectedDate = ref('')
const selectedTime = ref('10:30')
const includeTea = ref(true)
const note = ref('')
const toast = ref('')
const showSteamIntro = ref(true)

onMounted(() => {
  const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  const alreadySeen = sessionStorage.getItem('soma-steam-intro-seen') === '1'

  if (reducedMotion || alreadySeen) {
    showSteamIntro.value = false
    return
  }

  sessionStorage.setItem('soma-steam-intro-seen', '1')
  window.setTimeout(() => {
    showSteamIntro.value = false
  }, 2800)
})

const visibleTreatments = computed(() =>
  activeCategory.value === 'All treatments'
    ? treatments
    : treatments.filter(treatment => treatment.category === activeCategory.value)
)
const selectedTreatment = computed(() =>
  treatments.find(treatment => treatment.id === selectedId.value) ?? treatments[0]
)
const total = computed(() => selectedTreatment.value.price + (includeTea.value ? 85 : 0))

function selectCategory(category: string) {
  activeCategory.value = category
  const first = category === 'All treatments'
    ? treatments[0]
    : treatments.find(treatment => treatment.category === category)
  if (first) selectedId.value = first.id
  note.value = ''
}
function selectTreatment(id: string) {
  selectedId.value = id
  note.value = ''
}
function openBooking(id?: string) {
  if (id) selectedId.value = id
  bookingSent.value = false
  menuOpen.value = false
  bookingOpen.value = true
}
function submitBooking() {
  if (!guestName.value.trim() || !guestEmail.value.trim() || !selectedDate.value) {
    toast.value = 'Add your name, email and a date to continue.'
    window.setTimeout(() => { toast.value = '' }, 2600)
    return
  }
  bookingSent.value = true
}
function closeBooking() {
  bookingOpen.value = false
}
</script>

<template>
  <div class="soma">
    <Transition name="steam-intro">
      <div v-if="showSteamIntro" class="steam-intro" aria-hidden="true">
        <div class="loader-orb">
          <span class="loader-steam loader-steam-one"></span>
          <span class="loader-steam loader-steam-two"></span>
          <span class="loader-steam loader-steam-three"></span>
          <span class="loader-bowl"></span>
        </div>
        <div class="steam-intro-brand">
          <span class="steam-orbit">◉</span>
          <strong>SŌMA</strong>
          <small>TAKE A BREATH. SETTLE IN.</small>
        </div>
        <span class="steam-intro-index">BODY & BATH STUDIO · CAPE TOWN</span>
      </div>
    </Transition>
    <header class="topbar">
      <a class="wordmark" href="#home" aria-label="SŌMA home">
        <span class="brand-orbit">◉</span>
        <span class="brand-type">SŌMA<small>BODY & BATH STUDIO</small></span>
      </a>
      <button class="mobile-menu-toggle" type="button" :aria-expanded="menuOpen" aria-controls="soma-navigation" :aria-label="menuOpen ? 'Close navigation' : 'Open navigation'" @click="menuOpen = !menuOpen">
        <X v-if="menuOpen" :size="21"/><Menu v-else :size="21"/>
      </button>
      <nav id="soma-navigation" class="main-navigation" :class="{ 'nav-open': menuOpen }" aria-label="Main navigation">
        <a href="#treatments" @click="menuOpen = false">Treatments</a>
        <a href="#approach" @click="menuOpen = false">The approach</a>
        <a href="#bathhouse" @click="menuOpen = false">The bathhouse</a>
        <button class="mobile-nav-book" type="button" @click="openBooking()">Book a session <ArrowUpRight :size="15"/></button>
      </nav>
      <button class="topbar-book" type="button" @click="openBooking()">Book a session <ArrowUpRight :size="16"/></button>
    </header>

    <main>
      <section id="home" class="hero">
        <div class="hero-copy">
          <span class="eyebrow"><i></i> CAPE TOWN · BODY & BATH STUDIO</span>
          <p class="hero-index">A PRIVATE COASTAL SANCTUARY</p>
          <h1>Return to<br/><em>your tide.</em></h1>
          <p class="hero-description">Elemental treatments, thoughtful touch, and space to simply be. Come as you are. Leave feeling like yourself.</p>
          <div class="hero-actions">
            <a class="primary-button" href="#treatments">Explore treatments <ArrowUpRight :size="17"/></a>
            <span class="hero-duration">45—90 MINUTES<br/>MADE FOR YOUR RESET</span>
          </div>
          <span class="hero-side-mark">SŌMA / 01</span>
        </div>

        <div class="hero-visual">
          <div class="sun-disc"></div>
          <div class="hero-photo">
            <img src="https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=2200&q=90" alt="Sunlit swimming pool with clean architectural lines"/>
          </div>
          <div class="hero-photo-tag"><b>01</b><span>THE ART OF<br/>FEELING GOOD</span></div>
          <div class="hero-stamp"><span>WATER</span><b>＋</b><span>WELLNESS</span></div>
          <span class="hero-photo-caption">THE WATER IS 38°</span>
        </div>
        <div class="hero-bottom"><span>SCROLL TO FIND YOUR RESET</span><span>33°55' S — 18°25' E</span></div>
      </section>

      <div class="ticker" aria-label="SŌMA: slow down, tune in, come back to yourself">
        <div class="ticker-track"><span>SLOW DOWN <b>✳</b> TUNE IN <b>✳</b> COME BACK TO YOU <b>✳</b> STAY A LITTLE <b>✳</b> </span><span aria-hidden="true">SLOW DOWN <b>✳</b> TUNE IN <b>✳</b> COME BACK TO YOU <b>✳</b> STAY A LITTLE <b>✳</b> </span></div>
      </div>

      <section id="approach" class="approach">
        <div class="approach-number">01 / THE SŌMA METHOD</div>
        <div class="approach-main">
          <h2>Rest isn't<br/>a reward.<br/><em>It's a rhythm.</em></h2>
          <div class="approach-copy">
            <p>Somewhere between the first deep breath and the last warm towel, the noise starts to fall away.</p>
            <p>SŌMA is a place to reset your pace. Come for the treatment. Leave with a little more room in your day.</p>
            <a href="#treatments" class="text-link">Find your treatment <ArrowUpRight :size="16"/></a>
          </div>
        </div>
        <div class="approach-bottom"><span>LESS RUSH. MORE FEELING.</span><span>BUILT AROUND YOU, NEVER THE CLOCK.</span></div>
      </section>

      <section id="treatments" class="treatments">
        <div class="section-heading">
          <div><span class="eyebrow"><i></i> 02 / THE TREATMENT MENU</span><h2>Pick your<br/><em>kind of care.</em></h2></div>
          <p>Massage, skin, body or scent.<br/>Start with what you came for.</p>
        </div>

        <div class="category-bar" role="tablist" aria-label="Treatment categories">
          <button v-for="category in categories" :key="category" type="button" :class="{active: activeCategory === category}" @click="selectCategory(category)" role="tab" :aria-selected="activeCategory === category">{{ category }}</button>
        </div>

        <div class="treatment-feature">
          <div class="feature-photo">
            <Transition name="steam-image" mode="out-in">
              <img :key="selectedTreatment.id" :src="selectedTreatment.image" :alt="selectedTreatment.name"/>
            </Transition>
            <div class="feature-steam" aria-hidden="true"></div>
            <span class="feature-photo-index">SŌMA / {{ String(treatments.findIndex(t => t.id === selectedTreatment.id) + 1).padStart(2, '0') }}</span>
            <span class="feature-photo-label">{{ selectedTreatment.ingredient }}</span>
          </div>
          <article class="feature-detail">
            <div class="feature-topline"><span>{{ selectedTreatment.category }}</span><span><Clock3 :size="14"/> {{ selectedTreatment.duration }}</span></div>
            <span class="feature-kicker">THE ONE YOU'RE LOOKING AT</span>
            <h3>{{ selectedTreatment.name }}</h3>
            <p class="feature-subtitle">{{ selectedTreatment.subtitle }}</p>
            <p class="feature-description">{{ selectedTreatment.description }}</p>
            <button class="detail-more" type="button" @click="note = note === selectedTreatment.id ? '' : selectedTreatment.id">
              <span>{{ note === selectedTreatment.id ? 'A little less' : 'What happens in this treatment' }}</span><Plus :size="17" :class="{turned: note === selectedTreatment.id}"/>
            </button>
            <Transition name="note"><p v-if="note === selectedTreatment.id" class="detail-expanded">{{ selectedTreatment.detail }}</p></Transition>
            <div class="feature-bottom"><div class="feature-price"><strong>R{{ selectedTreatment.price }}</strong><small>PER PERSON</small></div><button class="feature-book" type="button" @click="openBooking(selectedTreatment.id)">Choose this <ArrowUpRight :size="16"/></button></div>
          </article>
        </div>

        <div class="treatment-list">
          <button v-for="(treatment, index) in visibleTreatments" :key="treatment.id" type="button" :class="{active: selectedId === treatment.id}" @click="selectTreatment(treatment.id)">
            <span class="list-number">0{{ index + 1 }}</span>
            <span class="list-name">{{ treatment.name }}<small>{{ treatment.subtitle }}</small></span>
            <span class="list-time">{{ treatment.duration }}</span>
            <span class="list-price">R{{ treatment.price }}</span>
            <span class="list-arrow"><ArrowUpRight :size="17"/></span>
          </button>
          <div v-if="!visibleTreatments.length" class="empty-treatments">More treatments are on their way. Please check back soon.</div>
        </div>
        <p class="menu-footnote">Treatments and prices shown are illustrative concept content and can be replaced with the confirmed SŌMA service menu.</p>
      </section>

      <section id="bathhouse" class="bathhouse">
        <div class="bathhouse-image">
          <img src="https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1800&q=90" alt="Calm modern spa pool and lounge area"/>
          <span>THE BATHHOUSE / CAPE TOWN</span>
        </div>
        <div class="bathhouse-copy">
          <span class="eyebrow"><i></i> 03 / THE SPACE BETWEEN</span>
          <h2>A good soak<br/>changes the<br/><em>whole day.</em></h2>
          <p>Think of this as your permission slip to pause. Step out of the noise, let the warmth do its thing and take your time coming back.</p>
          <div class="bathhouse-details"><span><b>01</b> WARMTH</span><span><b>02</b> WATER</span><span><b>03</b> STILLNESS</span></div>
        </div>
      </section>

      <section class="closing">
        <div class="closing-orbit" aria-hidden="true">SŌMA <span>✳</span> SŌMA <span>✳</span></div>
        <span class="eyebrow"><i></i> YOUR TIME IS YOURS</span>
        <h2>Make a little<br/><em>room for you.</em></h2>
        <p>Choose a treatment. Leave the rest of the day outside.</p>
        <button class="closing-button" type="button" @click="openBooking()">Book a session <ArrowUpRight :size="17"/></button>
        <span class="closing-note">GOOD THINGS TAKE TIME.</span>
      </section>
    </main>

    <footer class="footer">
      <a class="footer-wordmark" href="#home">SŌMA<span>◉</span></a>
      <span>BODY & BATH STUDIO · CAPE TOWN</span>
      <span>TAKE THE LONG WAY BACK TO YOU.</span>
      <a href="#home" class="back-top">BACK TO TOP ↑</a>
    </footer>

    <Transition name="drawer">
      <div v-if="bookingOpen" class="booking-overlay" @click.self="closeBooking">
        <aside class="booking-panel" aria-label="Booking preview">
          <div class="booking-head"><span class="eyebrow"><i></i> YOUR TIME AT SŌMA</span><button class="close-button" type="button" @click="closeBooking" aria-label="Close booking"><X/></button></div>
          <template v-if="!bookingSent">
            <span class="booking-step">SESSION REQUEST / 01</span>
            <h2>Let's make<br/><em>some time.</em></h2>
            <p class="booking-intro">Choose your treatment and a time that feels right.</p>
            <label class="field-label">YOUR TREATMENT</label>
            <div class="booking-selected"><img :src="selectedTreatment.image" :alt="selectedTreatment.name"/><span><b>{{ selectedTreatment.name }}</b><small>{{ selectedTreatment.duration }} · R{{ selectedTreatment.price }}</small></span><Check :size="17"/></div>
            <label class="field-label" for="booking-date">DATE & TIME</label>
            <div class="booking-fields"><input id="booking-date" v-model="selectedDate" type="date" :min="new Date().toISOString().slice(0,10)"/><select v-model="selectedTime"><option>09:00</option><option>10:30</option><option>12:00</option><option>13:30</option><option>15:00</option><option>16:30</option></select></div>
            <label class="tea-option"><input v-model="includeTea" type="checkbox"/><span><b>Stay for something refreshing</b><small>A cold citrus water after your treatment</small></span><strong>+ R85</strong></label>
            <label class="field-label" for="guest-name">YOUR DETAILS</label>
            <input id="guest-name" v-model="guestName" class="booking-input" autocomplete="name" placeholder="Your name"/>
            <input v-model="guestEmail" class="booking-input" type="email" autocomplete="email" placeholder="Email address"/>
            <div class="booking-total"><span>ESTIMATED TOTAL</span><b>R{{ total }}</b></div>
            <button class="submit-booking" type="button" @click="submitBooking">Send a booking request <ArrowUpRight :size="16"/></button>
            <small class="preview-note">This is a front-end booking preview. Live availability, confirmations and payments are not connected yet.</small>
          </template>
          <div v-else class="booking-success"><span>◉</span><small>SESSION REQUEST / RECEIVED</small><h2>We'll keep<br/><em>a place for you.</em></h2><p>Thank you, {{ guestName }}. Your request for {{ selectedTreatment.name }} on {{ selectedDate }} at {{ selectedTime }} has been captured in this preview.</p><button class="submit-booking" type="button" @click="closeBooking">Back to SŌMA <ArrowUpRight :size="16"/></button></div>
        </aside>
      </div>
    </Transition>
    <Transition name="toast"><div v-if="toast" class="toast-message" role="status">{{ toast }}</div></Transition>
  </div>
</template>
