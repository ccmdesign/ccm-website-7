<template>
  <article class="trust-page">
    <section v-for="block in privacyPage.sections" :key="block.heading">
      <h2>{{ block.heading }}</h2>
      <p v-for="paragraph in block.paragraphs" :key="paragraph">{{ paragraph }}</p>
    </section>
  </article>
</template>

<style scoped>
.trust-page {
  max-width: 68ch;
  margin-inline: auto;
  padding: var(--space-xl);
}

h2 {
  font-size: var(--size-1);
  font-weight: 500;
  margin-block: var(--space-l) var(--space-s);
}

p {
  margin-block-end: var(--space-m);
  line-height: 1.5;
}
</style>

<script setup lang="ts">
import { privacyPage } from '~/utils/agentContent'

definePageMeta({
  hero: {
    brow: 'Legal',
    title: 'Privacy Policy',
    tagline: 'What ccmdesign.ca collects, and how to ask for it to be deleted.',
    variant: 'minimal',
  },
})

const config = useRuntimeConfig()
useSeoMeta({
  title: 'Privacy',
  description: privacyPage.description,
  ogTitle: `Privacy - ${config.public.siteName}`,
  ogDescription: privacyPage.description,
  ogUrl: `${config.public.siteUrl}/privacy`,
  ogType: 'website',
  twitterCard: 'summary',
})
</script>
