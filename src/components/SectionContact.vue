<script setup>
import { reactive, ref } from "vue";
import SocialIcons from "./SocialIcons.vue";

const contactEmail = ref("contact@rennaisance-institut.com");
const form = reactive({
  name: "",
  email: "",
  message: "",
});

function buildMailto() {
  const subject = `Demande de contact - Renaissance Institut`;
  const bodyLines = [
    `Bonjour Renaissance Institut,`,
    ``,
    `Je m'appelle ${form.name || "[Nom]"}.`,
    `Mon email: ${form.email || "[Email]"}.`,
    ``,
    form.message || "[Message]",
    ``,
    `Merci,`,
    `${form.name || ""}`.trim(),
  ];
  const body = bodyLines.join("\n");
  const params = new URLSearchParams({
    subject,
    body,
  });
  return `mailto:${encodeURIComponent(
    contactEmail.value
  )}?${params.toString()}`;
}

function onSubmit(e) {
  e.preventDefault();
  const mailto = buildMailto();
  window.location.href = mailto;
}
</script>

<template>
  <div class="contact-grid">
    <div class="card contact-card">
      <h2 class="title-serif">Contact</h2>
      <p class="lead">
        Écrivez-nous pour toute demande. Réponse rapide et accompagnement
        personnalisé.
      </p>

      <form class="form" @submit="onSubmit">
        <label class="field">
          <span>Nom</span>
          <input
            v-model="form.name"
            type="text"
            autocomplete="name"
            placeholder="Votre nom"
          />
        </label>

        <label class="field">
          <span>Email</span>
          <input
            v-model="form.email"
            type="email"
            autocomplete="email"
            placeholder="vous@exemple.com"
            required
          />
        </label>

        <label class="field">
          <span>Message</span>
          <textarea
            v-model="form.message"
            rows="5"
            placeholder="Dites-nous ce que vous souhaitez…"
            required
          />
        </label>

        <div class="actions">
          <button class="btn btn-primary" type="submit">Envoyer</button>
          <a class="btn" :href="`mailto:${contactEmail}`">Email direct</a>
        </div>
      </form>
    </div>

    <div class="card contact-side">
      <h3 class="title-serif small">Réseaux sociaux</h3>
      <p class="muted">
        Suivez les nouveautés, looks & promotions. (Remplace les liens dans le
        code par tes URLs officielles.)
      </p>
      <SocialIcons class="icons" />

      <div class="divider" aria-hidden="true" />

      <h3 class="title-serif small">Coordonnées</h3>
      <p class="muted">
        Email: <strong>{{ contactEmail }}</strong>
      </p>
      <p class="muted">
        Adresse:
        <span class="placeholder">
          Kavali center AV/ 3, Mutombo Katshi KINSHASA GOMBE
        </span>
      </p>
      <p class="muted">
        Horaires:
        <span class="placeholder"> Lundi à dimanche: 8h30 - 19h00 </span>
      </p>
    </div>
  </div>
</template>

<style scoped>
.contact-grid {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 18px;
}

.contact-card {
  padding: 22px;
}

.contact-side {
  padding: 22px;
}

.lead {
  margin: 8px 0 14px;
  color: rgba(42, 42, 42, 0.78);
  line-height: 1.7;
}

.form {
  display: grid;
  gap: 12px;
}

.field {
  display: grid;
  gap: 6px;
  font-weight: 700;
  color: rgba(42, 42, 42, 0.86);
}

input,
textarea {
  border: 1px solid rgba(210, 210, 210, 0.95);
  border-radius: var(--radius-sm);
  padding: 10px 12px;
  background: rgba(255, 255, 255, 0.7);
  font: inherit;
  outline: none;
}

textarea {
  resize: vertical;
}

input:focus,
textarea:focus {
  border-color: rgba(180, 103, 87, 0.75);
  box-shadow: 0 0 0 4px rgba(180, 103, 87, 0.12);
}

.actions {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  margin-top: 4px;
}

.small {
  font-size: 18px;
  margin: 0 0 10px;
}

.muted {
  color: rgba(42, 42, 42, 0.65);
  line-height: 1.7;
}

.placeholder {
  color: rgba(42, 42, 42, 0.45);
}
</style>

