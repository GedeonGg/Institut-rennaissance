<script setup>
const socials = [
  {
    key: 'instagram',
    label: 'Instagram',
    href: 'https://instagram.com/',
  },
  {
    key: 'facebook',
    label: 'Facebook',
    href: 'https://facebook.com/',
  },
  {
    key: 'tiktok',
    label: 'TikTok',
    href: 'https://tiktok.com/',
  },
  {
    key: 'whatsapp',
    label: 'WhatsApp',
    href: 'https://wa.me/',
  },
]
</script>

<template>
  <div class="socials" aria-label="Réseaux sociaux">
    <a
      v-for="s in socials"
      :key="s.key"
      :href="s.href"
      class="social"
      target="_blank"
      rel="noopener noreferrer"
      :aria-label="s.label"
    >
      <span class="icon" aria-hidden="true">
        <svg
          v-if="s.key === 'instagram'"
          viewBox="0 0 24 24"
          width="22"
          height="22"
          fill="none"
          xmlns="http://www.w3.org/2000/svg"
        >
          <path
            d="M7 2h10a5 5 0 0 1 5 5v10a5 5 0 0 1-5 5H7a5 5 0 0 1-5-5V7a5 5 0 0 1 5-5Z"
            stroke="currentColor"
            stroke-width="1.8"
          />
          <path
            d="M12 17a5 5 0 1 0 0-10 5 5 0 0 0 0 10Z"
            stroke="currentColor"
            stroke-width="1.8"
          />
          <path
            d="M17.5 6.6h.01"
            stroke="currentColor"
            stroke-width="3"
            stroke-linecap="round"
          />
        </svg>
        <svg
          v-else-if="s.key === 'facebook'"
          viewBox="0 0 24 24"
          width="22"
          height="22"
          fill="none"
          xmlns="http://www.w3.org/2000/svg"
        >
          <path
            d="M14 9h3V6h-3c-2.2 0-4 1.8-4 4v3H7v3h3v6h3v-6h3l1-3h-4v-3c0-.6.4-1 1-1Z"
            fill="currentColor"
          />
        </svg>
        <svg
          v-else-if="s.key === 'tiktok'"
          viewBox="0 0 24 24"
          width="22"
          height="22"
          fill="none"
          xmlns="http://www.w3.org/2000/svg"
        >
          <path
            d="M14 3v12.5a3.8 3.8 0 1 1-3-3.7V8.6c1.1.7 2.5 1 4 1V3h-1Z"
            fill="currentColor"
          />
          <path
            d="M14 3h2c.6 1.9 2 3.1 4 3.3V8c-2.1-.1-3.6-1-4.5-2.1V3Z"
            fill="currentColor"
            opacity="0.55"
          />
        </svg>
        <svg
          v-else
          viewBox="0 0 24 24"
          width="22"
          height="22"
          fill="none"
          xmlns="http://www.w3.org/2000/svg"
        >
          <path
            d="M12 2a10 10 0 0 0-8.7 15l-1 5 5-1A10 10 0 1 0 12 2Z"
            stroke="currentColor"
            stroke-width="1.7"
          />
          <path
            d="M8.5 8.3c.4-.8 1.1-.8 1.6-.4.4.4.8.8 1 1.2.2.4.1.8-.2 1.1l-.4.4c.8 1.5 2 2.7 3.5 3.5l.4-.4c.3-.3.7-.4 1.1-.2.4.2.8.6 1.2 1 .4.5.4 1.2-.4 1.6-.7.4-1.6.5-2.4.2-4-1.3-7.2-4.5-8.5-8.5-.3-.8-.2-1.7.2-2.4Z"
            fill="currentColor"
          />
        </svg>
      </span>
    </a>
  </div>
</template>

<style scoped>
.socials {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.social {
  width: 44px;
  height: 44px;
  border-radius: 999px;
  border: 1px solid rgba(210, 210, 210, 0.9);
  background: rgba(255, 255, 255, 0.7);
  display: grid;
  place-items: center;
  color: rgba(180, 103, 87, 0.92);
  transition: transform 120ms ease, border-color 120ms ease;
}

.social:hover {
  transform: translateY(-1px);
  border-color: rgba(180, 103, 87, 0.7);
}
</style>

