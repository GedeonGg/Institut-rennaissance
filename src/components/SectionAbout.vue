<template>
  <div class="about-grid">
    <div class="card about-card">
      <h2 class="title-serif">À propos</h2>
      <p class="p">
        Renaissance Institut est un salon de beauté spécialisé en maquillage et accessoires.
        Nous mettons l'accent sur l'écoute, la mise en valeur de votre style et des produits
        choisis avec soin.
      </p>
      <div class="divider" aria-hidden="true" />
      <p class="p">
        Que ce soit pour un événement, un rendu naturel ou une transformation complète, notre
        équipe vous accompagne pour vous sentir belle et confiante.
      </p>
    </div>

    <div class="card about-card">
      <h3 class="title-serif small">Notre promesse</h3>
      <div class="list">
        <div class="list-item">
          <span class="bullet" aria-hidden="true" />
          <div>
            <strong>Conseil sur-mesure</strong>
            <div class="muted">Teintes, textures et techniques adaptées à votre visage.</div>
          </div>
        </div>
        <div class="list-item">
          <span class="bullet" aria-hidden="true" />
          <div>
            <strong>Maquillage & beauté</strong>
            <div class="muted">Pour un résultat harmonieux, durable et confortable.</div>
          </div>
        </div>
        <div class="list-item">
          <span class="bullet" aria-hidden="true" />
          <div>
            <strong>Accessoires sélectionnés</strong>
            <div class="muted">Finition, outils et éléments qui font toute la différence.</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.about-grid {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 18px;
}

.about-card {
  padding: 22px;
}

.p {
  margin: 10px 0 0;
  line-height: 1.75;
  color: rgba(42, 42, 42, 0.82);
}

.small {
  font-size: 18px;
  margin: 0 0 10px;
}

.list {
  display: grid;
  gap: 14px;
}

.list-item {
  display: flex;
  gap: 10px;
  align-items: flex-start;
}

.bullet {
  width: 12px;
  height: 12px;
  border-radius: 999px;
  margin-top: 6px;
  background: linear-gradient(135deg, var(--brand-brown), var(--brand-salmon));
  box-shadow: 0 10px 20px rgba(180, 103, 87, 0.25);
}

.muted {
  color: rgba(42, 42, 42, 0.65);
  font-size: 13px;
  margin-top: 2px;
  line-height: 1.5;
}

@media (max-width: 900px) {
  .about-grid {
    grid-template-columns: 1fr;
  }
}
</style>

