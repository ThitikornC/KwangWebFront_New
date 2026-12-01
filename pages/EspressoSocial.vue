<!--
  ESPRESSO X สังคม — /EspressoSocial
  หน้าสำหรับแชร์ เปิดมาเจอการ์ดลิงก์ 2 ใบ (Enlightenment / Student)
-->
<template>
  <KwShell active="forward" eyebrow="ESPRESSO" title="ESPRESSO X สังคม">
    <section class="sect">
      <KwLinkCards :items="CARDS" />
      <hr class="rule" />
      <KwLinkCards :items="CARDS_NEW" />
    </section>
  </KwShell>
</template>

<script setup lang="ts">
import type { KwLinkCard } from '~/components/Kw/LinkCards.vue'

definePageMeta({ layout: false })

useSeoMeta({
  title: 'ESPRESSO X สังคม — KWANG UNLIMITED',
  description: 'ESPRESSO X สังคม — Espresso Enlightenment และ Espresso Student',
  ogTitle: 'ESPRESSO X สังคม — KWANG UNLIMITED',
  ogImage: '/ESPRESSO_logo.png',
})

const CARDS: KwLinkCard[] = [
  { label: 'Espresso Enlightenment', logo: '/ESPRESSO_logo.png', href: '/espresso/EspressoEnlightenment', newTab: true },
  { label: 'Espresso Student', logo: '/ESPRESSO_logo.png', href: '/espresso/EspressoStudent', newTab: true },
  { label: 'Espresso Student Mr.Job', logo: '/ESPRESSO_logo.png', href: '/espresso/EspressoStudentMrJob', newTab: true },
]

const CARDS_NEW: KwLinkCard[] = [
  { label: 'Espresso Enlightenment RE04', logo: '/ESPRESSO_logo.png', href: '/espresso/EnlightenmentRE04', newTab: true },
  { label: 'Espresso Student FSSNU Edition', logo: '/ESPRESSO_logo.png', href: '/espresso/StudentFSSNUEdition', newTab: true },
]
</script>

<style scoped>
.sect { margin-top: clamp(24px, 4vw, 48px); }
.rule { margin: clamp(24px, 4vw, 40px) 0; border: 0; border-top: 1px solid rgba(29, 27, 25, 0.14); }
</style>
