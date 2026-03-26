<script setup>
import { defineEmits } from 'vue'

defineEmits(['navigate'])
</script>

<template>
  <div class="hero card">
    <div class="hero-inner">
      <div class="hero-left">
        <div class="chip title-serif">
          <span class="chip-dot" aria-hidden="true" />
          Beauté • Maquillage • Accessoires
        </div>
        <h1 class="hero-title title-serif">
          Renaissance
          <span class="hero-title-accent">Institut</span>
        </h1>
        <p class="hero-sub">
          Un espace dédié à votre éclat: conseils, techniques et accessoires pour sublimer chaque
          moment.
        </p>
        <div class="divider" aria-hidden="true" />
        <div class="hero-badges">
          <span class="badge">Rendez-vous</span>
          <span class="badge">Conseils beauté</span>
          <span class="badge">Services sur-mesure</span>
        </div>
      </div>

      <div class="hero-right" aria-hidden="true">
        <div class="ring">
          <div class="ring-letter">R</div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.hero {
  padding: 26px;
}

.hero-inner {
  display: grid;
  grid-template-columns: 1.35fr 0.65fr;
  align-items: center;
  gap: 18px;
}

.chip {
  width: fit-content;
  margin-bottom: 14px;
}

.chip-dot {
  width: 10px;
  height: 10px;
  border-radius: 999px;
  background: linear-gradient(135deg, var(--brand-brown), var(--brand-salmon));
  box-shadow: 0 10px 20px rgba(180, 103, 87, 0.25);
}

.hero-title {
  font-size: clamp(34px, 4.2vw, 54px);
  margin: 0;
  line-height: 1.02;
  font-weight: 700;
}

.hero-title-accent {
  color: rgba(180, 103, 87, 0.95);
}

.hero-sub {
  margin: 12px 0 0;
  max-width: 60ch;
  font-size: 16px;
  line-height: 1.6;
  color: rgba(42, 42, 42, 0.78);
}

.hero-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 14px;
}

.badge {
  padding: 8px 12px;
  border-radius: 999px;
  border: 1px solid rgba(210, 210, 210, 0.75);
  background: rgba(255, 255, 255, 0.65);
  font-weight: 700;
  font-size: 12px;
}

.hero-right {
  display: grid;
  place-items: center;
}

.ring {
  width: min(280px, 100%);
  aspect-ratio: 1;
  border-radius: 999px;
  border: 2px solid rgba(180, 103, 87, 0.6);
  display: grid;
  place-items: center;
  background: radial-gradient(circle at 35% 30%, rgba(227, 140, 121, 0.3), transparent 50%),
    rgba(255, 255, 255, 0.35);
  position: relative;
}

.ring:after {
  content: '';
  position: absolute;
  width: 92%;
  height: 92%;
  border-radius: 999px;
  border: 2px solid rgba(180, 103, 87, 0.35);
  inset: 4%;
}

.ring-letter {
  font-family: Cinzel Decorative, Georgia, serif;
  font-size: 120px;
  font-weight: 700;
  color: rgba(180, 103, 87, 0.95);
  letter-spacing: -3px;
}

@media (max-width: 900px) {
  .hero-inner {
    grid-template-columns: 1fr;
  }
}
</style>

