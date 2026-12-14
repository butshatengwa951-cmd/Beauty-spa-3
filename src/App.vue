<script setup lang="ts">
import { computed, ref } from 'vue'
import { ArrowUpRight, Check, Clock3, Leaf, Menu, Plus, X } from '@lucide/vue'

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
  { id: 'slow-touch', category: 'Massages', name: 'The Slow Touch', subtitle: 'A softer kind of stillness', duration: '60 min', price: 780, description: 'A full-body massage shaped around long, flowing movements and a little room to exhale.', detail: 'A grounding blend of warm botanical oil, unhurried pressure and quiet time. Your therapist adjusts the rhythm to what your body needs on the day.', image: 'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1800&q=90', ingredient: 'Wild rosemary · warm sesame oil' },
  { id: 'deep-earth', category: 'Massages', name: 'Deep Earth', subtitle: 'For everything you have been carrying', duration: '75 min', price: 950, description: 'Focused, deeper bodywork for tired muscles, held tension and the weight of a long week.', detail: 'A considered combination of firm pressure, slow release and heated compresses. The pace stays attentive, never rushed.', image: 'https://images.unsplash.com/photo-1519823551278-64ac92734fb1?auto=format&fit=crop&w=1800&q=90', ingredient: 'Ginger · cedar · mineral warmth' },
  { id: 'morning-dew', category: 'Facials', name: 'Morning Dew', subtitle: 'A fresh start for your skin', duration: '60 min', price: 820, description: 'A replenishing facial with gentle exfoliation, a cool botanical compress and a deeply hydrating finish.', detail: 'A quiet reset for skin that feels a little dull or thirsty. Includes a skin consultation, cleanse, gentle exfoliation, facial massage and a nourishing mask.', image: 'https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&w=1800&q=90', ingredient: 'Aloe · rose water · hyaluronic hydration' },
  { id: 'garden-glow', category: 'Facials', name: 'Garden Glow', subtitle: 'Let a little light back in', duration: '75 min', price: 990, description: 'A restorative facial ritual designed to leave skin feeling supple, calm and cared for.', detail: 'Layered hydration, a slow facial massage and a comforting botanical mask come together in a treatment that gives your skin time to settle.', image: 'https://images.unsplash.com/photo-1600334129128-685c5582fd35?auto=format&fit=crop&w=1800&q=90', ingredient: 'Calendula · oat · evening primrose' },
  { id: 'wildflower-polish', category: 'Body rituals', name: 'Wildflower Polish', subtitle: 'Make room for a new season', duration: '75 min', price: 890, description: 'A full-body exfoliation followed by a slow, nourishing application of body butter.', detail: 'A gentle mineral and botanical polish smooths the skin before a rich moisturising ritual. Best enjoyed without anywhere else to be afterwards.', image: 'https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&w=1800&q=90', ingredient: 'Fine sea salt · citrus · shea butter' },
  { id: 'warmth-wrap', category: 'Body rituals', name: 'The Warmth Wrap', subtitle: 'A cocoon of calm', duration: '90 min', price: 1120, description: 'A comforting body wrap with warm towels, nourishing botanicals and a restorative scalp massage.', detail: 'Your ritual begins with a gentle body preparation, followed by a warm botanical wrap and a slow scalp and shoulder massage while the ingredients settle.', image: 'https://images.unsplash.com/photo-1515377905703-c4788e51af15?auto=format&fit=crop&w=1800&q=90', ingredient: 'Green clay · lavender · oat milk' },
  { id: 'aroma-grounding', category: 'Aromatherapy', name: 'Aroma Grounding', subtitle: 'Follow the scent back to yourself', duration: '60 min', price: 760, description: 'A sensory treatment pairing slow massage with a botanical aroma selected for the moment.', detail: 'Begin with a small scent consultation, then settle into a gentle full-body massage using a personalised aromatic blend.', image: 'https://images.unsplash.com/photo-1608571423902-eed4a5ad8108?auto=format&fit=crop&w=1800&q=90', ingredient: 'Lavender · bergamot · frankincense' },
  { id: 'steam-and-still', category: 'Aromatherapy', name: 'Steam & Still', subtitle: 'A quiet clearing', duration: '45 min', price: 590, description: 'A gentle aromatic steam ritual followed by a warm foot soak and a cup of garden tea.', detail: 'A slower sensory pause rather than a massage. Breathe in a considered botanical steam blend, soak, and take a moment before returning to the day.', image: 'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1800&q=90', ingredient: 'Eucalyptus · rosemary · garden mint' }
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
}
function selectTreatment(id: string) {
  selectedId.value = id
}
function openBooking(id?: string) {
  if (id) selectedId.value = id
  bookingSent.value = false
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
    <header class="site-nav">
      <a class="wordmark" href="#home"><span class="wordmark-flower">✳</span><span>SŌMA<small>GARDEN SPA · CAPE TOWN</small></span></a>
      <button class="mobile-menu-toggle" type="button" :aria-expanded="menuOpen" aria-controls="soma-mobile-navigation" :aria-label="menuOpen ? 'Close navigation' : 'Open navigation'" @click="menuOpen = !menuOpen">
        <X v-if="menuOpen" :size="21"/><Menu v-else :size="21"/>
      </button>
      <nav id="soma-mobile-navigation" class="desktop-links" :class="{ 'nav-open': menuOpen }" aria-label="Main navigation">
        <a href="#treatments" @click="menuOpen = false">Treatments</a>
        <a href="#approach" @click="menuOpen = false">Our approach</a>
        <a href="#garden" @click="menuOpen = false">The garden</a>
        <button class="mobile-nav-book" type="button" @click="openBooking(); menuOpen = false">Find your ritual <ArrowUpRight :size="15"/></button>
      </nav>
      <button class="nav-book" @click="openBooking()">Find your ritual <ArrowUpRight :size="15"/></button>
    </header>

    <main>
      <section id="home" class="hero">
        <img class="hero-image" src="https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?auto=format&fit=crop&w=2400&q=92" alt="Golden afternoon light falling across a lush garden"/>
        <div class="hero-grain"></div>
        <div class="hero-content">
          <span class="eyebrow light"><i></i> A GARDEN SPA IN CAPE TOWN <i></i></span>
          <h1>Make room<br/>for <em>yourself.</em></h1>
          <p>Thoughtful treatments. Botanical touch.<br/>A little more time to feel like you.</p>
          <a class="hero-link" href="#treatments">Explore the treatments <span>↓</span></a>
        </div>
        <div class="hero-caption"><span>01 / THE ART OF SLOWING DOWN</span><span>33°55' S — 18°25' E</span></div>
        <span class="hero-side-note">GROW SLOW · FEEL MORE</span>
      </section>

      <section id="approach" class="intro">
        <div class="intro-mark">✳</div>
        <div class="intro-heading"><span class="eyebrow">A DIFFERENT KIND OF PAUSE</span><h2>Come as you are.<br/><em>Leave a little lighter.</em></h2></div>
        <div class="intro-copy"><p>Some days ask for a slower touch. Others need a little warmth, a little quiet, or simply an hour that belongs to no one else.</p><p>At SŌMA, every treatment is an invitation to settle in, reconnect and let the outside world wait.</p><a href="#treatments" class="under-link">Find the treatment that calls <ArrowUpRight :size="15"/></a></div>
        <span class="intro-script">a softer<br/>kind of day</span>
      </section>

      <section id="treatments" class="treatment-section">
        <div class="section-top">
          <div><span class="eyebrow">THE SŌMA TREATMENT MENU</span><h2>A little care,<br/><em>in many forms.</em></h2></div>
          <p>Explore by treatment. Stay for the details.<br/>Your time starts here.</p>
        </div>
        <div class="treatment-browser">
          <div class="category-rail" role="tablist" aria-label="Treatment categories">
            <button v-for="category in categories" :key="category" :class="{active: activeCategory === category}" @click="selectCategory(category)" role="tab" :aria-selected="activeCategory === category">
              <span>{{ category }}</span><i></i>
            </button>
            <div class="rail-note"><Leaf :size="15"/> MADE SLOWLY, WITH CARE</div>
          </div>
          <div class="treatment-stage">
            <Transition name="image-shift" mode="out-in">
              <div class="treatment-image" :key="selectedTreatment.id">
                <img :src="selectedTreatment.image" :alt="selectedTreatment.name"/>
                <span class="image-index">SŌMA / {{ String(treatments.findIndex(t => t.id === selectedTreatment.id) + 1).padStart(2, '0') }}</span>
                <span class="image-caption">{{ selectedTreatment.ingredient }}</span>
              </div>
            </Transition>
            <div class="treatment-detail">
              <div class="detail-topline"><span>{{ selectedTreatment.category }}</span><span><Clock3 :size="13"/> {{ selectedTreatment.duration }}</span></div>
              <span class="detail-kicker">A RITUAL TO RETURN TO</span>
              <h3>{{ selectedTreatment.name }}</h3>
              <p class="detail-subtitle">{{ selectedTreatment.subtitle }}</p>
              <p class="detail-description">{{ selectedTreatment.description }}</p>
              <button class="detail-more" @click="note = note === selectedTreatment.id ? '' : selectedTreatment.id">
                <span>{{ note === selectedTreatment.id ? 'A little less' : 'A little more about this treatment' }}</span><Plus :size="17" :class="{turned: note === selectedTreatment.id}"/>
              </button>
              <Transition name="note"><p v-if="note === selectedTreatment.id" class="detail-expanded">{{ selectedTreatment.detail }}</p></Transition>
              <div class="detail-bottom"><div class="detail-price"><strong>R{{ selectedTreatment.price }}</strong><span>PER PERSON</span></div><button class="book-treatment" @click="openBooking(selectedTreatment.id)">Choose this treatment <ArrowUpRight :size="16"/></button></div>
            </div>
          </div>
          <div class="treatment-list">
            <button v-for="(treatment, index) in visibleTreatments" :key="treatment.id" :class="{active: selectedId === treatment.id}" @click="selectTreatment(treatment.id)">
              <span class="list-number">0{{ index + 1 }}</span><span class="list-name">{{ treatment.name }}<small>{{ treatment.subtitle }}</small></span><span class="list-time">{{ treatment.duration }}</span><span class="list-price">R{{ treatment.price }}</span><span class="list-arrow"><ArrowUpRight :size="17"/></span>
            </button>
            <div v-if="!visibleTreatments.length" class="empty-treatments">More rituals are taking root. Please check back soon.</div>
          </div>
        </div>
        <p class="menu-footnote">Treatment descriptions and prices shown are concept content and can be replaced with the confirmed SŌMA service menu.</p>
      </section>

      <section id="garden" class="botanical-interlude">
        <div class="botanical-image"><img src="https://images.unsplash.com/photo-1497250681960-ef046c08a56e?auto=format&fit=crop&w=1600&q=90" alt="Layered green botanical leaves"/></div>
        <div class="botanical-copy"><span class="eyebrow light">THE GARDEN IS PART OF THE RITUAL</span><h2>Rooted in nature.<br/><em>Made for you.</em></h2><p>Fresh botanicals, grounding aromas and considered details find their way into the experience. Not as decoration, but as a way of bringing the senses back into the moment.</p><a href="#treatments" class="light-link">Find your next pause <ArrowUpRight :size="16"/></a></div>
        <span class="botanical-stamp">SŌMA<br/>✳<br/>CAPE TOWN</span>
      </section>

      <section class="closing-invitation">
        <span class="eyebrow">WHENEVER YOU'RE READY</span>
        <h2>There's a little<br/>space <em>for you.</em></h2>
        <p>Choose a treatment. Leave the rest of the day outside.</p>
        <button @click="openBooking()">Make a little time <ArrowUpRight :size="17"/></button>
        <span class="closing-flower">✳</span>
      </section>
    </main>

    <footer class="site-footer"><a class="footer-mark" href="#home">SŌMA <span>✳</span></a><span>GARDEN SPA · CAPE TOWN</span><span>GROW SLOW. FEEL MORE.</span><a href="#home">BACK TO THE TOP ↑</a></footer>

    <Transition name="drawer">
      <div v-if="bookingOpen" class="booking-overlay" @click.self="closeBooking">
        <aside class="booking-panel">
          <div class="booking-head"><span class="eyebrow">YOUR TIME AT SŌMA</span><button class="close-button" @click="closeBooking" aria-label="Close booking"><X/></button></div>
          <template v-if="!bookingSent">
            <h2>Let's make<br/><em>room for you.</em></h2>
            <p class="booking-intro">Choose your treatment and a time that feels right.</p>
            <label class="field-label">YOUR TREATMENT</label>
            <div class="booking-selected"><img :src="selectedTreatment.image" :alt="selectedTreatment.name"/><span><b>{{ selectedTreatment.name }}</b><small>{{ selectedTreatment.duration }} · R{{ selectedTreatment.price }}</small></span><Check :size="17"/></div>
            <label class="field-label" for="booking-date">DATE & TIME</label>
            <div class="booking-fields"><input id="booking-date" v-model="selectedDate" type="date" :min="new Date().toISOString().slice(0,10)"/><select v-model="selectedTime"><option>09:00</option><option>10:30</option><option>12:00</option><option>13:30</option><option>15:00</option><option>16:30</option></select></div>
            <label class="tea-option"><input v-model="includeTea" type="checkbox"/><span><b>Stay for garden tea</b><small>A fragrant cup after your treatment</small></span><strong>+ R85</strong></label>
            <label class="field-label" for="guest-name">YOUR DETAILS</label>
            <input id="guest-name" v-model="guestName" class="booking-input" placeholder="Your name"/>
            <input v-model="guestEmail" class="booking-input" type="email" placeholder="Email address"/>
            <div class="booking-total"><span>ESTIMATED TOTAL</span><b>R{{ total }}</b></div>
            <button class="submit-booking" @click="submitBooking">Send a booking request <ArrowUpRight :size="16"/></button>
            <small class="preview-note">This is a front-end booking preview. Live availability, confirmations and payments are not connected yet.</small>
          </template>
          <div v-else class="booking-success"><span>✳</span><small>A LITTLE NOTE HAS BEEN LEFT</small><h2>We'll keep<br/><em>a place for you.</em></h2><p>Thank you, {{ guestName }}. Your request for {{ selectedTreatment.name }} on {{ selectedDate }} at {{ selectedTime }} has been captured in this preview.</p><button class="submit-booking" @click="closeBooking">Back to SŌMA <ArrowUpRight :size="16"/></button></div>
        </aside>
      </div>
    </Transition>
    <Transition name="toast"><div v-if="toast" class="toast-message">{{ toast }}</div></Transition>
  </div>
</template>
