<script setup>
import { nextTick, ref } from 'vue'
import TopNav from './components/TopNav.vue'
import SectionHome from './components/SectionHome.vue'
import SectionAbout from './components/SectionAbout.vue'
import SectionContact from './components/SectionContact.vue'
import SectionReservation from './components/SectionReservation.vue'

const activeTab = ref('accueil')

function goTo(tab) {
  activeTab.value = tab
  nextTick(() => {
    const el = document.getElementById(`tab-${tab}`)
    if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' })
  })
}
</script>

<template>
  <div>
    <TopNav :active="activeTab" @navigate="goTo" />

    <main>
      <section id="tab-accueil" class="section" v-show="activeTab === 'accueil'">
        <div class="container">
          <SectionHome />
        </div>
      </section>

      <section id="tab-a-propos" class="section" v-show="activeTab === 'a-propos'">
        <div class="container">
          <SectionAbout />
        </div>
      </section>

      <section id="tab-contact" class="section" v-show="activeTab === 'contact'">
        <div class="container">
          <SectionContact />
        </div>
      </section>

      <section id="tab-reservation" class="section" v-show="activeTab === 'reservation'">
        <div class="container">
          <SectionReservation />
        </div>
      </section>
    </main>
  </div>
</template>

