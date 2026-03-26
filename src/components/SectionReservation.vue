<script setup>
import { computed, reactive, ref } from 'vue'
import { services } from '../data/services.js'

const reservationEmail = ref('contact@rennaisance-institut.com')

const selectedId = ref(services[0]?.id ?? '')
const selectedService = computed(() => services.find((s) => s.id === selectedId.value))

const form = reactive({
  name: '',
  phone: '',
  preferredDate: '',
  note: '',
})

function buildMailto() {
  const s = selectedService.value
  const subject = `Demande de réservation - ${s ? s.name : 'Service'}`
  const bodyLines = [
    `Bonjour Renaissance Institut,`,
    ``,
    `Je souhaite réserver le service: ${s ? s.name : '[Service]'}.`,
    `Durée: ${s ? s.duration : '[Durée]'}`,
    `Prix: ${s ? s.price : '[Prix]'}`,
    ``,
    `Nom: ${form.name || '[Nom]'}`,
    `Téléphone: ${form.phone || '[Téléphone]'}`,
    `Date souhaitée: ${form.preferredDate || '[Date souhaitée]'}`,
    ``,
    `Note: ${form.note || '[Note]'}`,
    ``,
    `Merci,`,
    `${form.name || ''}`.trim(),
  ]
  const body = bodyLines.join('\n')

  const params = new URLSearchParams({
    subject,
    body,
  })

  return `mailto:${encodeURIComponent(reservationEmail.value)}?${params.toString()}`
}

function onSubmit(e) {
  e.preventDefault()
  window.location.href = buildMailto()
}
</script>

<template>
  <div class="reservation-grid">
    <div class="card reservation-card">
      <h2 class="title-serif">Réservation</h2>
      <p class="lead">
        Choisissez un service dans la liste déroulante, puis indiquez vos informations. Nous vous
        contactons rapidement pour confirmer.
      </p>

      <form class="form" @submit="onSubmit">
        <label class="field">
          <span>Service</span>
          <select v-model="selectedId" required>
            <option v-for="s in services" :key="s.id" :value="s.id">
              {{ s.name }}
            </option>
          </select>
        </label>

        <div class="service-preview card subtle" v-if="selectedService">
          <div class="preview-title">
            <span class="dot" aria-hidden="true" />
            <strong>{{ selectedService.name }}</strong>
          </div>
          <div class="preview-meta">
            <span><strong>Durée:</strong> {{ selectedService.duration }}</span>
            <span><strong>Prix:</strong> {{ selectedService.price }}</span>
          </div>
          <div class="preview-desc">{{ selectedService.description }}</div>
        </div>

        <label class="field">
          <span>Nom</span>
          <input v-model="form.name" type="text" autocomplete="name" placeholder="Votre nom" />
        </label>

        <label class="field">
          <span>Téléphone</span>
          <input
            v-model="form.phone"
            type="tel"
            autocomplete="tel"
            placeholder="Numéro de téléphone"
          />
        </label>

        <label class="field">
          <span>Date souhaitée (optionnel)</span>
          <input
            v-model="form.preferredDate"
            type="text"
            placeholder="Ex: Samedi après-midi"
          />
        </label>

        <label class="field">
          <span>Message (optionnel)</span>
          <textarea
            v-model="form.note"
            rows="4"
            placeholder="Dites-nous ce que vous cherchez (événement, style, etc.)"
          />
        </label>

        <div class="actions">
          <button class="btn btn-primary" type="submit">Demander une réservation</button>
          <a class="btn" :href="`mailto:${reservationEmail}`">Email direct</a>
        </div>
      </form>
    </div>

    <div class="card reservation-side">
      <h3 class="title-serif small">Comment ça se passe</h3>
      <div class="steps">
        <div class="step">
          <div class="step-num">1</div>
          <div>
            <strong>Choisissez</strong>
            <div class="muted">Le service qui correspond à votre besoin.</div>
          </div>
        </div>
        <div class="step">
          <div class="step-num">2</div>
          <div>
            <strong>Envoyez</strong>
            <div class="muted">Votre demande par email via le formulaire.</div>
          </div>
        </div>
        <div class="step">
          <div class="step-num">3</div>
          <div>
            <strong>Confirmation</strong>
            <div class="muted">On revient vers vous pour valider le rendez-vous.</div>
          </div>
        </div>
      </div>

      <div class="divider" aria-hidden="true" />
      <!-- <div class="muted">
        Astuce: remplace le contenu des services dans `src/data/services.js` et les liens emails
        dans les composants.
      </div> -->
    </div>
  </div>
</template>

<style scoped>
.reservation-grid {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 18px;
}

.reservation-card,
.reservation-side {
  padding: 22px;
}

.lead {
  margin: 8px 0 16px;
  line-height: 1.7;
  color: rgba(42, 42, 42, 0.78);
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

select,
input,
textarea {
  border: 1px solid rgba(210, 210, 210, 0.95);
  border-radius: var(--radius-sm);
  padding: 10px 12px;
  background: rgba(255, 255, 255, 0.7);
  font: inherit;
  outline: none;
}

select:focus,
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

.subtle {
  background: rgba(255, 255, 255, 0.6);
}

.service-preview {
  padding: 14px;
}

.preview-title {
  display: flex;
  align-items: center;
  gap: 10px;
}

.dot {
  width: 12px;
  height: 12px;
  border-radius: 999px;
  background: linear-gradient(135deg, var(--brand-brown), var(--brand-salmon));
  box-shadow: 0 10px 20px rgba(180, 103, 87, 0.25);
}

.preview-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 8px;
  color: rgba(42, 42, 42, 0.78);
}

.preview-desc {
  margin-top: 10px;
  color: rgba(42, 42, 42, 0.72);
  line-height: 1.6;
}

.steps {
  display: grid;
  gap: 14px;
  margin-top: 10px;
}

.step {
  display: grid;
  grid-template-columns: 34px 1fr;
  gap: 12px;
  align-items: flex-start;
}

.step-num {
  width: 34px;
  height: 34px;
  border-radius: 999px;
  display: grid;
  place-items: center;
  background: rgba(180, 103, 87, 0.12);
  border: 1px solid rgba(180, 103, 87, 0.25);
  color: rgba(180, 103, 87, 0.95);
  font-weight: 800;
}

.muted {
  color: rgba(42, 42, 42, 0.65);
  line-height: 1.7;
  font-size: 13px;
  margin-top: 3px;
}

@media (max-width: 900px) {
  .reservation-grid {
    grid-template-columns: 1fr;
  }
}
</style>

