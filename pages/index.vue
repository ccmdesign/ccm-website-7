<template>
  <MorphingGradient 
    :colors="gradientColors" 
    class="gradient-background" 
    :blend-mode="blendMode"
    :blur-amount="blurAmount"
    :circle-size="circleSize"
    :interactive-size="interactiveSize"
    :quadrant="quadrant"
    :opacity="gradientOpacity"
  />
  <!-- <typewriter-effect class="typewriter" :words="['Strategy', 'Design', 'Engineering', 'Data', 'Artificial Intelligence']" /> -->
  
  <NuxtLayout name="homepage">
    <template #master-layout-hero>
      <h1 v-if="hero?.tagline" class="home-tagline">{{ hero.tagline }}</h1>
    </template>

    <template #master-layout-main>
      <ccm-featured-work class="featured-work" data-slide-in="from-top" />
    </template>
  </NuxtLayout>

  <section class="home-summary">
    <div class="home-summary__inner">
      <section v-for="block in homeSections" :key="block.heading">
        <h2>{{ block.heading }}</h2>
        <p v-for="paragraph in block.paragraphs" :key="paragraph">{{ paragraph }}</p>
      </section>
      <p class="home-summary__links">
        <nuxt-link to="/about">About</nuxt-link>
        <nuxt-link to="/contact">Contact</nuxt-link>
        <nuxt-link to="/privacy">Privacy</nuxt-link>
        <a href="/llms.txt">llms.txt</a>
      </p>
    </div>
  </section>
</template>

<style scoped>
.gradient-background {
  position: fixed !important;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  z-index: -1 !important;
  pointer-events: none;
}

.featured-work {
  /* A *definite* inline-size (not just max-width) so aspect-ratio can resolve a
     stable height. Otherwise the square sizes to its content and collapses while
     a slide image is still loading, shifting the hero text above it.
     Cap against the viewport (100vw), NOT 100% — a percentage resolves against
     the flexible grid track whose auto edge column is fed by this element's own
     content, creating a feedback loop that jitters the whole grid on each slide. */
  inline-size: min(700px, calc(100vw - 4rem));
  margin-inline-start: auto;
  aspect-ratio: 1;
}

/* On the stacked (non-desktop) layout the square drops below the hero text, so
   the desktop right-hug becomes an overflow. Left-align it there instead. */
@media (max-width: 959px) {
  .featured-work {
    margin-inline-start: 0;
  }
}

.home-tagline {
  padding-block: var(--space-2xl);
  font-size: var(--size-2);
  line-height: 130%;
  font-weight: 100;
}

.home-summary {
  position: relative;
  z-index: 1;
  background: #fdfdfd;
  color: var(--color-base);
  padding: var(--space-3xl) var(--space-l);
}

.home-summary__inner {
  max-width: 68ch;
  margin-inline: auto;
}

.home-summary h2 {
  font-size: var(--size-1);
  font-weight: 500;
  line-height: 140%;
  margin-block: var(--space-l) var(--space-s);
}

.home-summary p {
  margin-block-end: var(--space-m);
  line-height: 1.5;
}

.home-summary__links {
  display: flex;
  gap: var(--space-m);
}

</style>


<script setup lang="ts">
import { homeSections } from '~/utils/agentContent'

definePageMeta({
  layout: false,
  hero: {
    tagline: 'We use design, data, and emerging tech to help our clients stay clear and connected as the world changes',
    typewriterWords: ['Strategy', 'Design', 'Engineering', 'Data', 'Artificial Intelligence']
  }
})

const hero = useHeroContent()

const config = useRuntimeConfig()
// The site title template appends the brand; the home title is the brand alone.
useHead({ titleTemplate: '%s' })
useSeoMeta({
  title: config.public.siteName,
  description: config.public.siteDescription,
  ogTitle: config.public.siteName,
  ogDescription: config.public.siteDescription,
  ogUrl: config.public.siteUrl,
  ogImage: 'https://ccmdesign.ca/assets/meta/social-share.png',
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Helper functions for color conversion
function hexToRgb(hex: string): string {
  const result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex)
  if (!result || !result[1] || !result[2] || !result[3]) return '0, 0, 0'
  return `${parseInt(result[1], 16)}, ${parseInt(result[2], 16)}, ${parseInt(result[3], 16)}`
}


// Gradient settings
const blurAmount = ref(18)
const circleSizeNum = ref(54)
const circleSize = computed(() => `${circleSizeNum.value}%`)
const blendMode = ref('multiply')
const interactiveSizeNum = ref(20)
const interactiveSize = computed(() => `${interactiveSizeNum.value}%`)
const quadrant = ref<'center' | 'bottom-left' | 'bottom-right' | 'top-left' | 'top-right'>('bottom-left')
const gradientOpacity = ref(0.45)

// Color hex values for inputs
const bg1Hex = ref('#ffffff')
const bg2Hex = ref('#fafafa')
const color1Hex = ref('#ffffff')
const color2Hex = ref('#ffffff')
const color3Hex = ref('#ffffff')
const color4Hex = ref('#145078')  // navy: 20, 80, 120
const color5Hex = ref('#ffc832')  // yellow: 255, 200, 50
const interactiveHex = ref('#00466e')  // navy: 0, 70, 110

// Computed gradient colors object
const gradientColors = computed(() => ({
  bg1: `rgb(${hexToRgb(bg1Hex.value)})`,
  bg2: `rgb(${hexToRgb(bg2Hex.value)})`,
  color1: hexToRgb(color1Hex.value),
  color2: hexToRgb(color2Hex.value),
  color3: hexToRgb(color3Hex.value),
  color4: hexToRgb(color4Hex.value),
  color5: hexToRgb(color5Hex.value),
  interactive: hexToRgb(interactiveHex.value)
}))


</script>

