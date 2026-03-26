<script setup>
import { computed } from 'vue'

const props = defineProps({
  active: { type: String, required: true },
})

const emit = defineEmits(['navigate'])

const items = computed(() => [
  { key: 'accueil', label: 'Accueil' },
  { key: 'a-propos', label: 'À propos' },
  { key: 'contact', label: 'Contact' },
  { key: 'reservation', label: 'Réservation' },
])
</script>

<template>
  <header class="topbar">
    <div class="container topbar-inner">
      <div class="brand" aria-label="Renaissance Institut">
        <span class="brand-mark" aria-hidden="true">R</span>
        <div class="brand-text">
          <div class="brand-name title-serif">Renaissance Institut</div>
          <div class="brand-sub">Maquillage • Beauté • Accessoires</div>
        </div>
      </div>

      <nav class="nav" aria-label="Navigation">
        <button
          v-for="it in items"
          :key="it.key"
          class="nav-btn"
          :class="{ 'nav-btn--active': active === it.key }"
          type="button"
          @click="emit('navigate', it.key)"
        >
          {{ it.label }}
        </button>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.topbar {
  position: sticky;
  top: 0;
  z-index: 20;
  border-bottom: 1px solid rgba(210, 210, 210, 0.8);
  background: rgba(238, 238, 238, 0.55);
  backdrop-filter: blur(10px);
}

.topbar-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 0;
  gap: 16px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  min-width: 240px;
}

.brand-mark {
  width: 44px;
  height: 44px;
  display: grid;
  place-items: center;
  border-radius: 999px;
  background: radial-gradient(circle at 30% 20%, rgba(227, 140, 121, 0.35), transparent 55%),
    rgba(255, 255, 255, 0.6);
  border: 2px solid rgba(180, 103, 87, 0.7);
  font-family: Cinzel Decorative, Georgia, serif;
  font-weight: 700;
  color: rgba(180, 103, 87, 0.95);
}

.brand-text {
  line-height: 1.1;
}

.brand-name {
  font-size: 18px;
}

.brand-sub {
  font-size: 12px;
  color: rgba(42, 42, 42, 0.7);
  margin-top: 2px;
}

.nav {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  justify-content: flex-end;
}

.nav-btn {
  border: 1px solid rgba(210, 210, 210, 0.9);
  background: rgba(255, 255, 255, 0.55);
  padding: 10px 12px;
  border-radius: 999px;
  cursor: pointer;
  font-weight: 700;
  color: rgba(42, 42, 42, 0.85);
}

.nav-btn--active {
  border-color: rgba(180, 103, 87, 0.75);
  background: rgba(255, 255, 255, 0.8);
  box-shadow: 0 10px 30px rgba(180, 103, 87, 0.18);
}

@media (max-width: 820px) {
  .topbar-inner {
    flex-direction: column;
    align-items: flex-start;
  }

  .brand {
    min-width: unset;
  }

  .nav {
    width: 100%;
    justify-content: flex-start;
  }
}
</style>

