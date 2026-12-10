<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { ArrowDown, ArrowUpRight, Check, Flower2, Leaf, Menu, Sparkles, X } from '@lucide/vue'
import GardenWorld from './components/GardenWorld.vue'

type Ritual = {id:string;name:string;mood:string;time:string;price:number;description:string;image:string}
type GardenSpot = {name:string;whisper:string;image:string}
type Plant = {name:string;latin:string;feeling:string;note:string;image:string}

const rituals:Ritual[]=[
 {id:'moss',name:'Moss & Mineral',mood:'when you need grounding',time:'75 min',price:890,description:'Warm stones, forest oils and slow, unhurried pressure. Let the noise fall away, one breath at a time.',image:'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1600&q=90'},
 {id:'dew',name:'Morning Dew',mood:'when you need a fresh start',time:'60 min',price:720,description:'A cool, water-rich facial with gentle touch and botanical hydration. A little light for tired skin.',image:'https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&w=1600&q=90'},
 {id:'wild',name:'Wildflower Reset',mood:'when you need to let go',time:'90 min',price:1050,description:'A flower-and-mineral body polish, a nourishing wrap and a long slow massage. Shed the week.',image:'https://images.unsplash.com/photo-1519823551278-64ac92734fb1?auto=format&fit=crop&w=1600&q=90'},
 {id:'still',name:'Stillwater Soak',mood:'when you need quiet',time:'45 min',price:560,description:'A private botanical soak with mineral salts, aromatic steam and a pot of garden tea. Nothing more to do.',image:'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1600&q=90'},
 {id:'hush',name:'The Hush Hour',mood:'when you want the whole thing',time:'110 min',price:1390,description:'A soft landing: warm foot ritual, full-body massage, slow facial and a tea pause in the glasshouse.',image:'https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&w=1600&q=90'}
]
const spots:GardenSpot[]=[
 {name:'Fern tunnel',whisper:'Follow the cool shade. Let the outside world stay outside.',image:'https://images.unsplash.com/photo-1441974231531-c6227db76b6e?auto=format&fit=crop&w=1400&q=90'},
 {name:'Listening pond',whisper:'A small pause beside moving water. Nothing to solve here.',image:'https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?auto=format&fit=crop&w=1400&q=90'},
 {name:'The glasshouse',whisper:'Warm stone, soft linen and a room full of green.',image:'https://images.unsplash.com/photo-1497250681960-ef046c08a56e?auto=format&fit=crop&w=1400&q=90'},
 {name:'Tea clearing',whisper:'Stay for another cup. The afternoon can wait.',image:'https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?auto=format&fit=crop&w=1400&q=90'}
]
const plants:Plant[]=[
 {name:'Blue tansy',latin:'Tanacetum annuum',feeling:'soften the edges',note:'A rare blue oil with a gentle, herbaceous scent. A little reminder that strength can be soft.',image:'https://images.unsplash.com/photo-1499002238440-d264edd596ec?auto=format&fit=crop&w=1100&q=90'},
 {name:'Wild rosemary',latin:'Salvia rosmarinus',feeling:'wake the senses',note:'Bright, green and a little unruly. Its scent brings a fresh spark to our steam rituals.',image:'https://images.unsplash.com/photo-1600326145552-327f74b9c189?auto=format&fit=crop&w=1100&q=90'},
 {name:'Evening primrose',latin:'Oenothera biennis',feeling:'take your time',note:'A flower that opens as the day softens. There is no need to bloom on anyone else’s schedule.',image:'https://images.unsplash.com/photo-1490750967868-88aa4486c946?auto=format&fit=crop&w=1100&q=90'}
]

const currentRitualId=ref('moss')
const currentSpot=ref(0)
const currentPlant=ref(0)
const bookingOpen=ref(false)
const mobileOpen=ref(false)
const finderOpen=ref(false)
const finderMood=ref('overfull')
const finderResult=ref('')
const selectedDate=ref('')
const selectedTime=ref('10:30')
const guestName=ref('')
const guestEmail=ref('')
const includeTea=ref(true)
const includeSoak=ref(false)
const bookingSent=ref(false)
const discovered=ref<{title:string;body:string}|null>(null)
const breathing=ref(false)
const breathPhase=ref('BREATHE IN')
const breathSeconds=ref(4)
const breathCount=ref(0)
const scroll=ref(0)
const toast=ref('')
const currentRitual=computed(()=>rituals.find(r=>r.id===currentRitualId.value)??rituals[0])
const total=computed(()=>currentRitual.value.price+(includeTea.value?85:0)+(includeSoak.value?220:0))
let breathTimer:ReturnType<typeof setInterval>|undefined
let toastTimer:ReturnType<typeof setTimeout>|undefined
let tick=0

function go(id:string){mobileOpen.value=false;document.getElementById(id)?.scrollIntoView({behavior:'smooth'})}
function openBooking(id?:string){if(id)currentRitualId.value=id;bookingSent.value=false;bookingOpen.value=true;mobileOpen.value=false}
function chooseRitual(id:string){currentRitualId.value=id;finderResult.value=''}
function notify(message:string){toast.value=message;if(toastTimer)clearTimeout(toastTimer);toastTimer=setTimeout(()=>toast.value='',2800)}
function findRitual(){const map:Record<string,string>={overfull:'moss',flat:'dew',heavy:'wild',quiet:'still',everything:'hush'};chooseRitual(map[finderMood.value]??'moss');finderResult.value=currentRitual.value.name}
function submitBooking(){if(!guestName.value.trim()||!guestEmail.value.trim()||!selectedDate.value){notify('Leave your name, email and a date so we can find you.');return}bookingSent.value=true}
function stopBreathing(){breathing.value=false;if(breathTimer)clearInterval(breathTimer);breathTimer=undefined;breathPhase.value='BREATHE IN';breathSeconds.value=4;breathCount.value=0;tick=0}
function startBreathing(){if(breathing.value){stopBreathing();return}breathing.value=true;breathPhase.value='BREATHE IN';breathSeconds.value=4;breathCount.value=0;tick=0;breathTimer=setInterval(()=>{tick++;breathSeconds.value=4-(tick%4||0);if(tick%4===0){const phase=Math.floor(tick/4)%3;breathPhase.value=['BREATHE IN','LET IT REST','BREATHE OUT'][phase];if(phase===0)breathCount.value++;if(breathCount.value>=3){stopBreathing();notify('Three slow breaths. Keep that little bit of quiet.')}}},1000)}
function onDiscover(payload:{title:string;body:string}){discovered.value=payload}
function closeOverlays(){bookingOpen.value=false;finderOpen.value=false;discovered.value=null;mobileOpen.value=false}
function keydown(event:KeyboardEvent){if(event.key==='Escape')closeOverlays()}
function updateScroll(){const max=document.documentElement.scrollHeight-window.innerHeight;scroll.value=max>0?window.scrollY/max:0}
onMounted(()=>{window.addEventListener('keydown',keydown);window.addEventListener('scroll',updateScroll,{passive:true});updateScroll()})
onUnmounted(()=>{window.removeEventListener('keydown',keydown);window.removeEventListener('scroll',updateScroll);if(breathTimer)clearInterval(breathTimer);if(toastTimer)clearTimeout(toastTimer)})
</script>

<template>
 <div class="soma">
  <div class="scroll-vine" :style="{transform:'scaleX('+scroll+')'}"></div>
  <header class="floating-nav">
   <a href="#home" class="brand" @click.prevent="go('home')"><span>✿</span><b>SŌMA<small>BOTANICAL GARDEN SPA</small></b></a>
   <nav><button @click="go('wander')">Wander</button><button @click="go('rituals')">Rituals</button><button @click="go('plants')">Our botanicals</button></nav>
   <button class="nav-cta" @click="openBooking()">Come visit <ArrowUpRight :size="15"/></button>
   <button class="nav-toggle" @click="mobileOpen=!mobileOpen" :aria-label="mobileOpen?'Close navigation':'Open navigation'"><X v-if="mobileOpen"/><Menu v-else/></button>
  </header>
  <Transition name="menu"><nav v-if="mobileOpen" class="mobile-nav"><button @click="go('wander')">Wander</button><button @click="go('rituals')">Rituals</button><button @click="go('plants')">Our botanicals</button><button @click="openBooking()">Come visit ↗</button></nav></Transition>

  <main>
   <section id="home" class="hero-world">
    <GardenWorld @discover="onDiscover"/>
    <div class="hero-veil"></div>
    <div class="hero-copy">
     <span class="hero-whisper"><i></i> A SECRET GARDEN FOR THE SENSES <i></i></span>
     <h1>Come a little<br/><em>untamed.</em></h1>
     <p>Where the leaves move slowly<br/>and the day loosens its grip.</p>
     <div class="hero-actions"><button class="walk-in" @click="go('wander')">Wander in <ArrowDown :size="16"/></button><button class="hero-book" @click="openBooking()">Save me a little space <ArrowUpRight :size="16"/></button></div>
    </div>
    <div class="hero-bottom"><span>CAPE TOWN / 33°55' S — 18°25' E</span><span>THE GARDEN IS ALIVE. SO ARE YOU.</span></div>
    <div class="hero-side">MOVE YOUR MOUSE / LET THE WORLD MOVE BACK</div>
   </section>

   <section class="welcome">
    <div class="welcome-flower">✿</div>
    <div class="welcome-photo"><img src="https://images.unsplash.com/photo-1501004318641-b39e6451bec6?auto=format&fit=crop&w=1400&q=90" alt="Sunlight on a cluster of tropical leaves"/></div>
    <div class="welcome-copy rise"><span class="soft-kicker">A PLACE TO PUT THE DAY DOWN</span><h2>Not a spa with<br/>a garden. <em>A garden<br/>that holds you.</em></h2><p>There are paths that lead nowhere in particular. Plants that catch the afternoon light. Warm hands, warm water, time that belongs to you.</p><button class="text-drift" @click="go('wander')">Take the long way <span>↗</span></button></div>
    <span class="welcome-handwriting">stay<br/>awhile</span>
   </section>

   <section id="wander" class="wander">
    <div class="wander-lead rise"><span class="soft-kicker">FOLLOW THE FEELING</span><h2>Every little corner<br/>has a <em>mood.</em></h2></div>
    <div class="wander-scene">
     <div class="wander-photo"><img :key="spots[currentSpot].name" :src="spots[currentSpot].image" :alt="spots[currentSpot].name"/><span class="photo-scribble">you are<br/>here ✳</span></div>
     <div class="wander-info rise"><div class="spot-switch"><button v-for="(spot,i) in spots" :key="spot.name" :class="{active:currentSpot===i}" @click="currentSpot=i"><span>{{spot.name}}</span><i></i></button></div><span class="wander-number">0{{currentSpot+1}} / A LITTLE PLACE TO PAUSE</span><h3>{{spots[currentSpot].name}}</h3><p>{{spots[currentSpot].whisper}}</p></div>
     <div class="wander-flower">✾</div>
    </div>
    <div class="wander-closer">NO MAP REQUIRED <span>✿</span> JUST FOLLOW YOUR CURIOSITY</div>
   </section>

   <section id="rituals" class="rituals">
    <div class="rituals-heading rise"><span class="soft-kicker">SOME THINGS ARE BETTER FELT THAN EXPLAINED</span><h2>Find the feeling.<br/><em>We'll find the ritual.</em></h2><p>Pick a little something for the version of you that showed up today.</p><button class="find-button" @click="finderOpen=true">Help me choose <Sparkles :size="15"/></button></div>
    <div class="ritual-flow">
     <div class="ritual-big-image"><img :key="currentRitual.id" :src="currentRitual.image" :alt="currentRitual.name"/><span>{{currentRitual.mood}}</span></div>
     <div class="ritual-note">
      <div class="ritual-orbit">✿</div><span class="soft-kicker">{{currentRitual.time}} OF YOUR OWN TIME</span><h3>{{currentRitual.name}}</h3><p>{{currentRitual.description}}</p><div class="ritual-cost"><b>R{{currentRitual.price}}</b><span> / PERSON</span></div><button @click="openBooking(currentRitual.id)">This one feels right <ArrowUpRight :size="16"/></button>
     </div>
     <div class="ritual-scroll">
      <button v-for="(ritual,i) in rituals" :key="ritual.id" :class="{active:currentRitualId===ritual.id}" @click="chooseRitual(ritual.id)"><span>0{{i+1}}</span>{{ritual.name}}<i></i></button>
     </div>
    </div>
   </section>

   <section class="botanicals">
    <div class="botanical-copy rise"><span class="soft-kicker">GROWN HERE / USED WITH LOVE</span><h2>Green things<br/>make <em>good things</em><br/>happen.</h2><p>Crushed herbs on warm skin. A little rosemary in the steam. Petals floating on water. Nature is not decoration here; it's part of the ritual.</p></div>
    <div id="plants" class="botanical-play">
     <div class="plant-halo"></div>
     <button v-for="(plant,i) in plants" :key="plant.name" class="plant-piece" :class="'plant-piece-'+i" @click="currentPlant=i">
      <img :src="plant.image" :alt="plant.name"/><span>{{plant.name}}</span>
     </button>
     <div class="botanical-orbit">✿<small>THE LIVING<br/>INGREDIENTS</small></div>
     <Transition name="plant-note"><div class="plant-note"><span>A LITTLE NOTE FROM THE GARDEN</span><b>{{plants[currentPlant].name}}</b><i>{{plants[currentPlant].latin}}</i><p>{{plants[currentPlant].note}}</p><small>{{plants[currentPlant].feeling}}</small></div></Transition>
    </div>
   </section>

   <section class="breath-space">
    <div class="breath-back"></div><div class="breath-copy rise"><span class="soft-kicker">A LITTLE SOMETHING TO TAKE WITH YOU</span><h2>Take a breath.<br/><em>Take your time.</em></h2><p>Press the flower. Follow its rhythm. Three slow rounds, just for you.</p></div>
    <button class="breath-portal" :class="{active:breathing}" @click="startBreathing"><span class="breath-petal">✿</span><b>{{breathing?breathPhase:'BREATHE'}}</b><small>{{breathing?breathSeconds+' SEC':'WITH ME'}}</small></button>
    <div class="breath-marks"><i v-for="n in 3" :key="n" :class="{complete:breathCount>=n}"></i></div><span class="breath-end">{{breathing?'LET THE FLOWER SET THE PACE':'THERE IS NO RUSH HERE'}}</span>
   </section>

   <section class="closing">
    <img class="closing-image" src="https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?auto=format&fit=crop&w=2000&q=90" alt="Soft golden light in a lush garden"/>
    <div class="closing-shade"></div><div class="closing-copy rise"><span>A LITTLE SPACE IN THE GREEN</span><h2>Come as<br/>you <em>are.</em></h2><p>We'll leave the gate open.</p><button @click="openBooking()">Come spend a little time <ArrowUpRight :size="17"/></button></div><span class="closing-asterisk">✿</span>
   </section>
  </main>

  <footer class="footer"><a href="#home" @click.prevent="go('home')">SŌMA <span>✿</span></a><span>BOTANICAL GARDEN SPA / CAPE TOWN</span><span>GROW SLOW. FEEL MORE.</span><button @click="go('home')">BACK TO THE GARDEN ↑</button></footer>

  <Transition name="discovery"><div v-if="discovered" class="discovery-note"><button @click="discovered=null"><X :size="15"/></button><span>YOU FOUND A LITTLE SOMETHING</span><b>{{discovered.title}}</b><p>{{discovered.body}}</p></div></Transition>
  <Transition name="overlay"><div v-if="finderOpen" class="mood-overlay" @click.self="finderOpen=false"><div class="mood-pop"><button class="close" @click="finderOpen=false"><X/></button><span class="soft-kicker">A LITTLE CHECK-IN</span><h2>How are you<br/><em>feeling, really?</em></h2><p>Pick the answer your shoulders would choose.</p><div class="mood-list"><button v-for="item in [{id:'overfull',title:'My mind is a little crowded.',sub:'I need to feel grounded.'},{id:'flat',title:'I feel a bit washed out.',sub:'I want a fresh start.'},{id:'heavy',title:'I have been carrying a lot.',sub:'I want to let go.'},{id:'quiet',title:'I want the world to hush.',sub:'I need a pocket of quiet.'},{id:'everything',title:'I want the whole lovely thing.',sub:'Please take care of everything.'}]" :key="item.id" :class="{active:finderMood===item.id}" @click="finderMood=item.id"><span>{{item.title}}<small>{{item.sub}}</small></span><Check v-if="finderMood===item.id"/></button></div><button class="mood-submit" @click="findRitual">Find my ritual ↗</button><div v-if="finderResult" class="mood-result">YOUR MATCH <b>{{finderResult}}</b><button @click="finderOpen=false;openBooking(currentRitual.id)">Let's book it ↗</button></div></div></div></Transition>

  <Transition name="drawer"><div v-if="bookingOpen" class="booking-shade" @click.self="bookingOpen=false"><aside class="booking-drawer"><div class="drawer-top"><span class="soft-kicker">YOUR LITTLE GARDEN APPOINTMENT</span><button class="close" @click="bookingOpen=false"><X/></button></div><template v-if="!bookingSent"><h2>Let's make<br/><em>room for you.</em></h2><p>A few small details. Then we'll get the garden ready.</p><label>CHOOSE A RITUAL</label><div class="booking-rituals"><button v-for="ritual in rituals" :key="ritual.id" :class="{active:currentRitualId===ritual.id}" @click="chooseRitual(ritual.id)"><span><b>{{ritual.name}}</b><small>{{ritual.time}} · R{{ritual.price}}</small></span><i></i></button></div><div class="form-row"><label><span>DATE</span><input v-model="selectedDate" type="date" :min="new Date().toISOString().slice(0,10)"/></label><label><span>TIME</span><select v-model="selectedTime"><option>09:00</option><option>10:30</option><option>12:00</option><option>13:30</option><option>15:00</option><option>16:30</option></select></label></div><label class="extra"><input v-model="includeTea" type="checkbox"/><span><b>Garden tea service</b><small>Something fragrant after your ritual</small></span><strong>+ R85</strong></label><label class="extra"><input v-model="includeSoak" type="checkbox"/><span><b>Pre-ritual botanical soak</b><small>Twenty quiet minutes in warm botanicals</small></span><strong>+ R220</strong></label><div class="form-row"><label><span>YOUR NAME</span><input v-model="guestName" placeholder="Name"/></label><label><span>YOUR EMAIL</span><input v-model="guestEmail" type="email" placeholder="Email"/></label></div><div class="booking-total"><span>ESTIMATED TOTAL</span><b>R{{total}}</b></div><button class="send-booking" @click="submitBooking">Send a booking request <ArrowUpRight :size="16"/></button><small class="booking-disclaimer">Front-end preview only. Live confirmations and payments will be connected before launch.</small></template><div v-else class="booking-thanks"><span>✿</span><small>A LITTLE NOTE HAS BEEN LEFT</small><h2>We'll keep<br/><em>a place for you.</em></h2><p>Thank you, {{guestName}}. Your request for {{currentRitual.name}} on {{selectedDate}} at {{selectedTime}} is captured in this preview.</p><button class="send-booking" @click="bookingOpen=false">Back to the garden ↗</button></div></aside></div></Transition>
  <Transition name="toast"><div v-if="toast" class="toast">{{toast}}</div></Transition>
 </div>
</template>
