<!--
  ESPRESSO X สังคม — /EspressoSocial
  หน้าสำหรับแชร์ เปิดมาเจอการ์ดลิงก์ 2 ใบ (Enlightenment / Student)
-->
<template>
  <KwShell active="forward" eyebrow="ESPRESSO" title="ESPRESSO X สังคม">
    <section class="sect">
      <p class="date">17 พฤศจิกายน 2569</p>
      <KwLinkCards :items="CARDS" />
      <hr class="rule" />
      <p class="date">1 ธันวาคม 2569</p>
      <KwLinkCards :items="CARDS_NEW" />
      <hr class="rule" />
      <p class="date">2 ธันวาคม 2569</p>
      <KwLinkCards :items="CARDS_41" />
      <hr class="rule" />
      <p class="date">8 ธันวาคม 2569</p>
      <KwLinkCards :items="CARDS_81226" />
      <hr class="rule" />
      <p class="date">9 ธันวาคม 2569</p>
      <KwLinkCards :items="CARDS_91226" />
      <hr class="rule" />
      <p class="date">14 ธันวาคม 2569</p>
      <KwLinkCards :items="CARDS_141226" />
      <hr class="rule" />
      <p class="date">15 ธันวาคม 2569</p>
      <KwLinkCards :items="CARDS_151226" />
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

const CARDS_41: KwLinkCard[] = [
  { label: 'Espresso Enlightenment RE4.1', logo: '/ESPRESSO_logo.png', href: '/espresso/EnlightenmentRE41', newTab: true },
  { label: 'Espresso Student FSSNU Edition', logo: '/ESPRESSO_logo.png', href: '/espresso/StudentFSSNUEdition', newTab: true },
]

const CARDS_81226: KwLinkCard[] = [
  { label: 'Espresso Enlightenment RE4.1', logo: '/ESPRESSO_logo.png', href: '/espresso/EnlightenmentRE41', newTab: true },
  { label: 'Espresso Student Solo Leveling Edition', logo: '/ESPRESSO_logo.png', href: '/espresso/StudentFSSNUEdition81226', newTab: true },
  { label: 'Espresso Enlightenment V.Hidden Figures', logo: '/ESPRESSO_logo.png', href: '/espresso/EnlightenmentHiddenFigures', newTab: true },
]

const CARDS_91226: KwLinkCard[] = [
  { label: 'Espresso Enlightenment V.Espresso Knowledge', logo: '/ESPRESSO_logo.png', href: '/espresso/EnlightenmentKnowledge', newTab: true },
  { label: 'Espresso Enlightenment V.Grab the Anxiety', logo: '/ESPRESSO_logo.png', href: '/espresso/EnlightenmentGrabTheAnxiety', newTab: true },
  { label: 'Espresso Student Solo Leveling Edition', logo: '/ESPRESSO_logo.png', href: '/espresso/StudentFSSNUEdition81226', newTab: true },
]

// V.แยกทางเข้า Data — ปรับรูปแบบหน้า Home และเพิ่มหน้าก่อน Data
const CARDS_141226: KwLinkCard[] = [
  { label: 'Espresso Enlightenment V.แยกทางเข้า Data', logo: '/ESPRESSO_logo.png', href: '/espresso/Enlightenment141226', newTab: true },
  { label: 'Espresso Student Solo Leveling Edition', logo: '/ESPRESSO_logo.png', href: '/espresso/StudentFSSNUEdition81226', newTab: true },
]

// Student Prototype — ข้อมูลชุดสำเนา (ไม่เปลี่ยนตาม Enlightenment จริง) · ป๊อปอัป New Quest วนอัตโนมัติ
const CARDS_151226: KwLinkCard[] = [
  { label: 'Espresso Enlightenment V.แยกทางเข้า Data', logo: '/ESPRESSO_logo.png', href: '/espresso/Enlightenment141226', newTab: true },
  { label: 'Espresso Student Prototype', desc: 'Refresh New Quest Automation', logo: '/ESPRESSO_logo.png', href: '/espresso/StudentPrototype151226', newTab: true },
]
</script>

<style scoped>
.sect { margin-top: clamp(24px, 4vw, 48px); }
.date { margin: 0 0 8px; font-size: 16px; color: rgba(29, 27, 25, 0.6); }
.rule { margin: clamp(14px, 2vw, 20px) 0; border: 0; border-top: 1px solid rgba(29, 27, 25, 0.14); }
/* การ์ดสูงเท่ากันทุกใบ (ชื่อ 1–3 บรรทัด) · เฉพาะหน้านี้ */
.sect :deep(.lc__card) { min-height: 108px; }
</style>
