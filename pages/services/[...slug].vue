<template>
  <ccm-section>
    <div class=" | prose-layout | prose">
      <ContentRenderer v-if="service" :value="service" />
      <div v-else>
        <h1>Service not found</h1>
        <NuxtLink to="/services">← Back to Services</NuxtLink>
      </div>
    </div>
  </ccm-section>
</template>

<script setup>
definePageMeta({
  layout: 'default'
})

const route = useRoute()
const slugParam = Array.isArray(route.params.slug) ? route.params.slug.join('/') : route.params.slug
const { data: service } = await useAsyncData(`service-${slugParam}`, () => {
  return queryCollection('services').path(`/services/${slugParam}`).first()
})

const config = useRuntimeConfig()
useSeoMeta({
  title: service.value?.title || 'Services',
  description: service.value?.description || config.public.siteDescription,
  ogTitle: service.value?.title || config.public.siteName,
  ogDescription: service.value?.description || config.public.siteDescription,
  ogUrl: `${config.public.siteUrl}/services/${slugParam}`,
  ogType: 'website'
})

const heroState = useState('hero', () => null)
if (service.value) {
  heroState.value = {
    brow: 'Services',
    title: service.value.title,
    tagline: service.value.tagline
  }
}
</script>
