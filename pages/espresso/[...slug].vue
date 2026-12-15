<template>
  <div class="w-screen h-screen">
    <iframe v-if="url" :src="url" class="w-full h-full border-0"></iframe>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { useRoute, navigateTo } from '#imports'

const route = useRoute()
// /espresso/<key>/<path ต่อท้าย> เช่น /espresso/EnlightenmentKnowledge/skills/03.2.5 → เปิดหน้านั้นใน iframe
const parts = ([] as string[]).concat(route.params.slug as any || [])
const slug = String(parts[0] || '')
const rest = parts.slice(1).map(encodeURIComponent).join('/')
// query (?manual=1 ฯลฯ) ส่งต่อเข้า iframe ด้วย · รีเฟรชแล้วอยู่หน้าเดิม
const qs = route.fullPath.includes('?') ? route.fullPath.slice(route.fullPath.indexOf('?')) : ''
const withRest = (u: string) => (rest ? u.replace(/\/+$/, '') + '/' + rest : u) + (qs ? (u.includes('?') ? '&' + qs.slice(1) : qs) : '')

const targets: Record<string, string> = {
  espresso_pharmacy: 'https://my.spline.design/espresopharmacy-a21edee004531a425af1c2768331add8/',
  espresso_human: 'https://my.spline.design/espresohumen-dde33c067dcf5aa8cf10d9d16cfe66b2/',
  espresso: 'https://huaroa-production.up.railway.app/',
  MaeHongSon: 'https://huaroa-production.up.railway.app/',
  maehongson3: 'https://espressotemplate-production-cf70.up.railway.app/',
  Huaroa: 'https://espressohuaroa-production.up.railway.app/',
  huaroa2: 'https://espressohuaroa-production.up.railway.app/',
  huaroa3: 'https://espressohuaroa2-production.up.railway.app/',
  huaroa4: 'https://espressohuaroa3-production.up.railway.app/',
  huaroa5: 'https://espressohuaroa4-production.up.railway.app/',
  huaroa6: 'https://espressohuaroa5-production.up.railway.app/',
  // ── 5 ศูนย์ในหน้า City — slug อ่านง่ายเป็นภาษาอังกฤษ ──
  Huaroi1: 'https://espressohuaroa-production.up.railway.app/',       // หัวรอ 1
  Huaroi2: 'https://espresso2-production.up.railway.app/',            // หัวรอ 2
  Srakhlo1: 'https://espressohuaroa2-production.up.railway.app/',     // สระโคล่ 1
  Srakhlo2: 'https://espresso2-production-1891.up.railway.app/',      // หัวรอ 3 (ชื่อเดิม สระโคล่ 2)
  Mahawanaram: 'https://espressohuaroa3-production.up.railway.app/',  // มหาวนาราม
  naresuan_library: 'https://momaylib-production.up.railway.app/',
  // ── Espresso demo (ฐานข้อมูล Espresso_Demo) ──
  EspressoDemo: 'https://espressotemplate-production-94ae.up.railway.app/',
  // ── Espresso HMNU (vercel) ──
  EspressoEnlightenment: 'https://espressohmnu.vercel.app/data',
  EspressoStudent: 'https://espressohmnu.vercel.app/s',
  EspressoStudentMrJob: 'https://espressohmnu.vercel.app/s?as=2',
  // ── Espresso HMNU V.ใหม่ (railway) ──
  EnlightenmentRE04: 'https://espressohmnu-production.up.railway.app/EnlightenmentRE04',
  StudentFSSNUEdition: 'https://espressohmnu-production.up.railway.app/FSSNU-Edition-11226',
  EnlightenmentRE41: 'https://espressohmnu-production.up.railway.app/EnlightenmentVRE4.1',
  StudentFSSNUEdition81226: 'https://espressohmnu-production.up.railway.app/FSSNU-Edition-81226',
  EnlightenmentHiddenFigures: 'https://espressohmnu-production.up.railway.app/EnlightenmentVRE4.2/v2', // กระดานดำ VRE4.2 V2
  EnlightenmentKnowledge: 'https://espressohmnu-production.up.railway.app/EnlightenmentKnowledge', // ESPRESSO Knowledge (คลังทักษะ)
  EnlightenmentGrabTheAnxiety: 'https://espressohmnu-production.up.railway.app/EnlightenmentIntelligence', // V.Grab the Anxiety (1.1 Work Order REV 02)
  Enlightenment141226: 'https://espressohmnu-production.up.railway.app/EnlightenmentV141226', // V.แยกทางเข้า Data (ปรับหน้า Home + เพิ่มหน้าก่อน Data)
  StudentPrototype151226: 'https://espressohmnu-production.up.railway.app/FSSNU-Prototype-151226' // Student Prototype (ข้อมูลชุดสำเนา · ป๊อปอัป New Quest วน)
}

const url = ref<string | null>(null)

onMounted(async () => {
  // Try backend lookup first (if /api/espresso exists and returns list)
  try {
    const res: any = await $fetch('/api/espresso')
    if (res && res.success && Array.isArray(res.list)) {
      const found = res.list.find((l: any) => {
        const s = slug.toLowerCase()
        return (String(l.slug || '').toLowerCase() === s) || (String(l.dbSlug || '').toLowerCase() === s) || (String(l.name || '').toLowerCase() === s) || (String(l.url || '').toLowerCase().endsWith('/' + s))
      })
      if (found && found.deployedUrl) {
        url.value = withRest(String(found.deployedUrl))
        return
      }
    }
  } catch (err) {
    // ignore and fallback to local targets
    console.warn('espresso lookup failed:', err)
  }

  // fallback to local mapping
  const base = targets[slug] || targets[slug.toLowerCase()] || null
  if (!base) return navigateTo('/', { replace: true })
  url.value = withRest(base)
  // หน้าใน iframe ส่ง path ใหม่มา (postMessage) → อัปเดต URL ของหน้านี้ให้ตรง (รีเฟรช/แชร์แล้วอยู่ที่เดิม)
  const origin = new URL(base).origin
  const basePath = new URL(base).pathname.replace(/\/+$/, '')
  onMsg = (ev: MessageEvent) => {
    if (ev.origin !== origin) return
    const type = ev.data?.type
    if (type !== 'espresso-path' && type !== 'espresso-open') return
    const p = String(ev.data.path || '')
    if (!p.startsWith(basePath) || !/^($|[/?])/.test(p.slice(basePath.length))) return
    const kw = `/espresso/${slug}${p.slice(basePath.length)}`
    if (type === 'espresso-path') return history.replaceState(history.state, '', kw)
    // หน้าใน iframe ขอเปิดหน้าต่างใหม่ → เปิดเป็นลิงก์ของ Kwang (ไม่หลุดไปโดเมน railway) แล้วตอบกลับว่าเปิดแล้ว
    window.open(kw, '_blank')
    ;(ev.source as Window | null)?.postMessage({ type: 'espresso-open-ok', path: p }, ev.origin)
  }
  window.addEventListener('message', onMsg)
})
let onMsg: ((ev: MessageEvent) => void) | null = null
onBeforeUnmount(() => { if (onMsg) window.removeEventListener('message', onMsg) })
</script>