<template>
  <div class="hb" :class="{ 'hb--ready': ready }">
    <!-- ───────── แถบบน ───────── -->
    <header class="hb__bar">
      <a class="hb__brand" href="/renewablesort/MomayforSaleV2" @click="onBrand">
        <span>
          <strong>MOMAY</strong>
          <small>BEHAVIORAL INTELLIGENCE PLATFORM</small>
        </span>
      </a>

      <div class="hb__tools">
        <span class="hb__count" aria-live="polite">{{ pageLabel }} <i>/ {{ pages.length }}</i></span>
        <button class="hb__icon" type="button" title="ดูภาพทุกหน้า" aria-label="ดูภาพทุกหน้า" @click="gridOpen = true">
          <svg viewBox="0 0 24 24"><path d="M4 4h6v6H4zM14 4h6v6h-6zM4 14h6v6H4zM14 14h6v6h-6z" /></svg>
        </button>
        <button class="hb__icon" type="button" title="ขยายอ่าน" aria-label="ขยายอ่าน" @click="openZoom">
          <svg viewBox="0 0 24 24"><circle cx="11" cy="11" r="6.5" /><path d="M16 16l4.5 4.5M11 8v6M8 11h6" /></svg>
        </button>
        <button v-if="canFullscreen" class="hb__icon hb__hide-sm" type="button" title="เต็มจอ" aria-label="เต็มจอ" @click="toggleFullscreen">
          <svg viewBox="0 0 24 24"><path d="M4 9V4h5M15 4h5v5M20 15v5h-5M9 20H4v-5" /></svg>
        </button>
        <a class="hb__icon" :href="pdfUrl" download title="ดาวน์โหลด PDF" aria-label="ดาวน์โหลด PDF">
          <svg viewBox="0 0 24 24"><path d="M12 4v11M7 10.5l5 5 5-5M5 20h14" /></svg>
        </a>
      </div>
    </header>

    <!-- ───────── ตัวหนังสือ ───────── -->
    <main ref="stage" class="hb__stage">
      <button class="hb__nav hb__nav--prev" type="button" aria-label="หน้าก่อน" :disabled="atStart" @click="prev">
        <svg viewBox="0 0 24 24"><path d="M15 5l-7 7 7 7" /></svg>
      </button>

      <div
        ref="host"
        class="hb__book"
        :style="{ width: bookW + 'px', height: bookH + 'px', '--shift': shift + 'px' }"
        @pointerdown="onPointerDown"
        @pointerup="onPointerUp"
      />

      <button class="hb__nav hb__nav--next" type="button" aria-label="หน้าถัดไป" :disabled="atEnd" @click="next">
        <svg viewBox="0 0 24 24"><path d="M9 5l7 7-7 7" /></svg>
      </button>

      <div v-if="!ready" class="hb__loading"><i /> กำลังเปิดหนังสือ…</div>
    </main>

    <!-- ───────── แถบล่าง: ภาพย่อ ───────── -->
    <footer class="hb__foot">
      <button class="hb__step" type="button" aria-label="หน้าก่อน" :disabled="atStart" @click="prev">
        <svg viewBox="0 0 24 24"><path d="M15 5l-7 7 7 7" /></svg>
      </button>
      <div ref="rail" class="hb__rail">
        <button
          v-for="(p, i) in pages"
          :key="p"
          type="button"
          class="hb__thumb"
          :class="{ 'is-on': visible.includes(i) }"
          :aria-label="`ไปหน้า ${i + 1}`"
          @click="goPage(i)"
        >
          <img :src="p" alt="" loading="lazy" />
          <span>{{ i + 1 }}</span>
        </button>
      </div>
      <button class="hb__step" type="button" aria-label="หน้าถัดไป" :disabled="atEnd" @click="next">
        <svg viewBox="0 0 24 24"><path d="M9 5l7 7-7 7" /></svg>
      </button>
    </footer>

    <!-- ───────── ภาพทุกหน้า ───────── -->
    <transition name="hb-fade">
      <div v-if="gridOpen" class="hb__overlay" @click.self="gridOpen = false">
        <div class="hb__sheet">
          <div class="hb__sheet-head">
            <strong>ทุกหน้า</strong>
            <button class="hb__icon" type="button" aria-label="ปิด" @click="gridOpen = false">
              <svg viewBox="0 0 24 24"><path d="M6 6l12 12M18 6L6 18" /></svg>
            </button>
          </div>
          <div class="hb__grid">
            <button
              v-for="(p, i) in pages"
              :key="`g-${p}`"
              type="button"
              class="hb__gcell"
              :class="{ 'is-on': visible.includes(i) }"
              @click="goPage(i); gridOpen = false"
            >
              <img :src="p" alt="" loading="lazy" />
              <span>{{ String(i + 1).padStart(2, '0') }}</span>
            </button>
          </div>
        </div>
      </div>
    </transition>

    <!-- ───────── ขยายอ่าน (เลื่อน/ซูมด้วยนิ้วได้) ───────── -->
    <transition name="hb-fade">
      <div v-if="zoomOpen" class="hb__zoom">
        <div class="hb__zoom-bar">
          <span>หน้า {{ zoomIndex + 1 }} / {{ pages.length }}</span>
          <div>
            <button class="hb__icon" type="button" aria-label="หน้าก่อน" :disabled="zoomIndex === 0" @click="zoomIndex--">
              <svg viewBox="0 0 24 24"><path d="M15 5l-7 7 7 7" /></svg>
            </button>
            <button class="hb__icon" type="button" aria-label="หน้าถัดไป" :disabled="zoomIndex === pages.length - 1" @click="zoomIndex++">
              <svg viewBox="0 0 24 24"><path d="M9 5l7 7-7 7" /></svg>
            </button>
            <button class="hb__icon" type="button" :aria-label="zoomBig ? 'ย่อ' : 'ขยาย'" @click="zoomBig = !zoomBig">
              <svg v-if="!zoomBig" viewBox="0 0 24 24"><circle cx="11" cy="11" r="6.5" /><path d="M16 16l4.5 4.5M11 8v6M8 11h6" /></svg>
              <svg v-else viewBox="0 0 24 24"><circle cx="11" cy="11" r="6.5" /><path d="M16 16l4.5 4.5M8 11h6" /></svg>
            </button>
            <button class="hb__icon" type="button" aria-label="ปิด" @click="closeZoom">
              <svg viewBox="0 0 24 24"><path d="M6 6l12 12M18 6L6 18" /></svg>
            </button>
          </div>
        </div>
        <div ref="zoomScroll" class="hb__zoom-scroll">
          <img :class="{ 'is-big': zoomBig }" :src="pages[zoomIndex]" :alt="`หน้า ${zoomIndex + 1}`" @dblclick="zoomBig = !zoomBig" />
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onBeforeUnmount, nextTick } from 'vue'

definePageMeta({ layout: false })

useHead({
  title: 'MOMAY Handbook — Product Handbook V1.0',
  meta: [
    { name: 'description', content: 'MOMAY Product Handbook — แพลตฟอร์มอัจฉริยะที่เข้าใจพฤติกรรมและความสัมพันธ์' },
    { name: 'theme-color', content: '#06060a' },
  ],
  link: [
    { rel: 'preconnect', href: 'https://fonts.googleapis.com' },
    { rel: 'preconnect', href: 'https://fonts.gstatic.com', crossorigin: '' },
    { rel: 'stylesheet', href: 'https://fonts.googleapis.com/css2?family=Poppins:wght@500;600;700&family=Noto+Sans+Thai:wght@400;500&display=swap' },
  ],
  style: [{ children: 'html,body{background:#06060a !important;margin:0;}' }],
})

const BASE = '/momay-handbook'
const PAGE_COUNT = 8
const RATIO = 595.28 / 841.89 // กว้าง/สูง ของหน้า A4 ในไฟล์
const pages = Array.from({ length: PAGE_COUNT }, (_, i) => `${BASE}/page-${String(i + 1).padStart(2, '0')}.webp`)
const pdfUrl = `${BASE}/MOMAY_Product_Handbook_V1_0.pdf`

const stage = ref(null)
const host = ref(null)
const rail = ref(null)
const zoomScroll = ref(null)

const ready = ref(false)
const current = ref(0)
const portrait = ref(false)
const bookW = ref(0)
const bookH = ref(0)
const gridOpen = ref(false)
const zoomOpen = ref(false)
const zoomBig = ref(false)
const zoomIndex = ref(0)
const canFullscreen = ref(false)

let PageFlip = null
let flip = null
let layoutKey = ''

/* หน้าที่กำลังเห็นอยู่ — หน้าปก/ปกหลังเปิดเดี่ยว นอกนั้นเปิดคู่ (2-3, 4-5, 6-7) */
const visible = computed(() => {
  const i = current.value
  if (portrait.value || i === 0) return [i]
  const left = i % 2 === 1 ? i : i - 1
  return left + 1 < PAGE_COUNT ? [left, left + 1] : [left]
})
const pageLabel = computed(() => visible.value.map((i) => i + 1).join('–'))
const atStart = computed(() => current.value === 0)
const atEnd = computed(() => visible.value[visible.value.length - 1] >= PAGE_COUNT - 1)

/* คำนวณขนาดหนังสือให้พอดีพื้นที่ทั้งกว้างและสูง
   จอแคบ/แนวตั้ง → เปิดทีละหน้า, จอกว้าง → เปิดคู่เหมือนหนังสือจริง */
const measure = () => {
  const el = stage.value
  if (!el) return null
  const navSpace = window.innerWidth >= 900 ? 150 : 16
  const W = Math.max(200, el.clientWidth - navSpace)
  const H = Math.max(240, el.clientHeight - (window.innerWidth >= 900 ? 36 : 16))
  const spreadW = Math.min(W, H * RATIO * 2)
  const isPortrait = W < 640 || spreadW / 2 < 260 || W / H < RATIO * 1.35
  let pageW = isPortrait ? Math.min(W, H * RATIO) : spreadW / 2
  pageW = Math.floor(pageW)
  const pageH = Math.floor(pageW / RATIO)
  return { portrait: isPortrait, pageW, pageH }
}

const buildBook = async (startPage = 0) => {
  const m = measure()
  if (!m || !host.value) return
  layoutKey = `${m.portrait}-${m.pageW}`
  portrait.value = m.portrait
  bookW.value = m.portrait ? m.pageW : m.pageW * 2
  bookH.value = m.pageH

  if (flip) {
    try { flip.destroy() } catch (e) { /* ไม่เป็นไร */ }
    flip = null
  }
  host.value.innerHTML = ''
  await nextTick()

  // page-flip ลบ element รากทิ้งตอน destroy จึงสร้างใหม่ทุกครั้ง
  const root = document.createElement('div')
  root.className = 'hb__flip'
  pages.forEach((src, i) => {
    const pg = document.createElement('div')
    pg.className = 'hb__page'
    const img = document.createElement('img')
    img.src = src
    img.alt = `หน้า ${i + 1}`
    img.draggable = false
    img.decoding = 'async'
    pg.appendChild(img)
    root.appendChild(pg)
  })
  host.value.appendChild(root)

  flip = new PageFlip(root, {
    width: m.pageW,
    height: m.pageH,
    size: 'fixed',
    usePortrait: m.portrait,
    showCover: !m.portrait,
    drawShadow: true,
    maxShadowOpacity: 0.45,
    flippingTime: 750,
    mobileScrollSupport: false,
    swipeDistance: 24,
    showPageCorners: true,
    startPage,
  })
  flip.loadFromHTML(root.querySelectorAll('.hb__page'))
  const origPrev = flip.flipPrev.bind(flip)
  flip.flipPrev = (corner) => (portrait.value ? portraitBack(current.value - 1) : origPrev(corner))
  flip.on('flip', (e) => { current.value = e.data; target.value = e.data })
  // เริ่มพลิกจริง → เลื่อนหนังสือไปตำแหน่งปลายทางพร้อมกัน / พลิกเสร็จหรือยกเลิก → ยึดตามหน้าจริง
  flip.on('changeState', (e) => {
    if (e.data === 'flipping') target.value = guessTarget(pendingDir || dragDir)
    else if (e.data === 'read') { pendingDir = 0; target.value = flip.getCurrentPageIndex() }
  })
  current.value = target.value = flip.getCurrentPageIndex()
  ready.value = true
}

/* หน้าปก/ปกหลังเปิดเดี่ยว ครึ่งหนึ่งของหนังสือจึงว่าง — เลื่อนหนังสือให้หน้าที่เปิดอยู่กลางจอ
   เลื่อนไปพร้อมจังหวะพลิก ไม่ใช่กระตุกหลังพลิกเสร็จ */
const target = ref(0)
let pendingDir = 0
let dragDir = 0
const isLastAlone = (i) => i === PAGE_COUNT - 1 && (PAGE_COUNT - 1) % 2 === 1
const shift = computed(() => {
  if (portrait.value || !bookW.value) return 0
  const half = bookW.value / 4
  if (target.value === 0) return -half
  if (isLastAlone(target.value)) return half
  return 0
})
const guessTarget = (dir) => {
  const i = current.value
  if (portrait.value || !dir) return i
  if (dir > 0) return i === 0 ? 1 : Math.min(PAGE_COUNT - 1, (i % 2 === 1 ? i : i - 1) + 2)
  const left = i % 2 === 1 ? i : i - 1
  return left <= 1 ? 0 : left - 2
}
let down = null
const onPointerDown = (e) => {
  const r = host.value.getBoundingClientRect()
  dragDir = e.clientX > r.left + r.width / 2 ? 1 : -1
  down = { x: e.clientX, y: e.clientY, t: Date.now(), type: e.pointerType }
}
/* แตะเร็ว ๆ บนจอสัมผัส: page-flip จะเริ่มรับการแตะก็ต่อเมื่อนิ้วค้างเกิน 250ms
   แตะปกติจึงไม่มีผล ต้องแตะซ้ำ — รับแตะสั้นเองแทน (เมาส์ปล่อยให้ page-flip จัดการเหมือนเดิม) */
const TAP_MS = 240
const onPointerUp = (e) => {
  const d = down
  down = null
  if (!d || !flip || d.type === 'mouse') return
  const moved = Math.hypot(e.clientX - d.x, e.clientY - d.y)
  if (moved > 10 || Date.now() - d.t >= TAP_MS) return
  if (flip.getState() !== 'read') return
  const r = host.value.getBoundingClientRect()
  if (e.clientX > r.left + r.width / 2) next()
  else prev()
}
const next = () => { if (!flip || turning) return; pendingDir = 1; flip.flipNext() }
const prev = () => { if (!flip || turning) return; pendingDir = -1; flip.flipPrev() }

/* โหมดหน้าเดียว (มือถือ) page-flip วาดหน้าที่พลิกย้อนไว้นอกจอฝั่งซ้าย
   ผู้ใช้จึงเห็นแค่หน้าเปลี่ยนทันที — ทำแอนิเมชันย้อนเอง: หน้าก่อนหน้าพับกลับเข้ามาจากสันซ้าย */
const BACK_MS = 700
let turning = false
const portraitBack = (to) => {
  if (!flip || turning || to < 0 || to >= current.value) return
  turning = true
  const leaf = document.createElement('div')
  leaf.className = 'hb__leaf'
  leaf.style.setProperty('--ms', BACK_MS + 'ms')
  leaf.innerHTML = `<img src="${pages[to]}" alt="" draggable="false"><i class="hb__leaf-shade"></i>`
  host.value.appendChild(leaf)
  const done = () => {
    flip.turnToPage(to)
    current.value = target.value = to
    // รอให้ page-flip วาดหน้าใหม่ก่อน แล้วค่อยเอาแผ่นที่พลิกออก — กันกระพริบ
    requestAnimationFrame(() => requestAnimationFrame(() => { leaf.remove(); turning = false }))
  }
  leaf.addEventListener('animationend', done, { once: true })
  setTimeout(() => { if (leaf.isConnected) done() }, BACK_MS + 300)
}
const goPage = (i) => {
  if (!flip) return
  // หน้าที่อยู่ไกลกระโดดไปเลย หน้าติดกันพลิกให้เห็น
  if (portrait.value && i === current.value - 1) return portraitBack(i)
  if (Math.abs(i - current.value) <= 2) {
    pendingDir = i > current.value ? 1 : -1
    target.value = i
    flip.flip(i)
  } else {
    flip.turnToPage(i)
    current.value = target.value = flip.getCurrentPageIndex()
  }
}

/* เลื่อนภาพย่อที่กำลังเปิดอยู่ให้อยู่ในสายตา */
watch(visible, async () => {
  await nextTick()
  const on = rail.value?.querySelector('.hb__thumb.is-on')
  on?.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' })
})

const openZoom = () => {
  zoomIndex.value = visible.value[0]
  zoomBig.value = false
  zoomOpen.value = true
}
const closeZoom = () => {
  zoomOpen.value = false
  if (flip && !visible.value.includes(zoomIndex.value)) goPage(zoomIndex.value)
}
watch(zoomIndex, () => { if (zoomScroll.value) zoomScroll.value.scrollTop = 0 })

const toggleFullscreen = () => {
  if (document.fullscreenElement) document.exitFullscreen()
  else document.documentElement.requestFullscreen?.()
}

/* ถ้าเปิดมาจากแท็บใหม่ กดโลโก้ = ปิดแท็บนี้กลับไปหน้าเดิม */
const onBrand = (e) => {
  if (window.opener && !window.opener.closed) {
    e.preventDefault()
    window.close()
  }
}

const onKey = (e) => {
  if (e.key === 'Escape') { gridOpen.value = false; if (zoomOpen.value) closeZoom(); return }
  if (zoomOpen.value) {
    if (e.key === 'ArrowRight' && zoomIndex.value < PAGE_COUNT - 1) zoomIndex.value++
    if (e.key === 'ArrowLeft' && zoomIndex.value > 0) zoomIndex.value--
    return
  }
  if (e.key === 'ArrowRight' || e.key === 'PageDown') next()
  if (e.key === 'ArrowLeft' || e.key === 'PageUp') prev()
  if (e.key === 'Home') goPage(0)
  if (e.key === 'End') goPage(PAGE_COUNT - 1)
}

let resizeTimer = null
const onResize = () => {
  clearTimeout(resizeTimer)
  resizeTimer = setTimeout(() => {
    const m = measure()
    if (!m) return
    const key = `${m.portrait}-${m.pageW}`
    if (key !== layoutKey) buildBook(current.value)
  }, 180)
}

onMounted(async () => {
  canFullscreen.value = !!document.documentElement.requestFullscreen
  const mod = await import('page-flip')
  PageFlip = mod.PageFlip
  // โหลดภาพหน้าแรก ๆ ไว้ก่อน หนังสือจะเปิดมาไม่กระพริบ
  await Promise.all(pages.slice(0, 3).map((src) => new Promise((res) => {
    const im = new Image()
    im.onload = im.onerror = res
    im.src = src
  })))
  await buildBook(0)
  window.addEventListener('resize', onResize)
  window.addEventListener('orientationchange', onResize)
  window.addEventListener('keydown', onKey)
})

onBeforeUnmount(() => {
  clearTimeout(resizeTimer)
  window.removeEventListener('resize', onResize)
  window.removeEventListener('orientationchange', onResize)
  window.removeEventListener('keydown', onKey)
  if (flip) { try { flip.destroy() } catch (e) { /* ไม่เป็นไร */ } }
})
</script>

<style scoped>
.hb {
  --ink: #06060a;
  --line: rgba(255, 255, 255, 0.09);
  --red: #ed1b2e;
  --txt: #f2f2f5;
  --muted: #9b9ba6;
  --ease: cubic-bezier(0.22, 1, 0.36, 1);
  position: fixed;
  inset: 0;
  display: grid;
  grid-template-rows: auto minmax(0, 1fr) auto;
  grid-template-columns: minmax(0, 1fr);
  background:
    radial-gradient(ellipse 60% 50% at 50% 45%, rgba(237, 27, 46, 0.09), transparent 70%),
    radial-gradient(ellipse 80% 60% at 50% 120%, rgba(86, 160, 211, 0.06), transparent 70%),
    var(--ink);
  color: var(--txt);
  font-family: 'Poppins', 'Noto Sans Thai', 'Inter', sans-serif;
  overflow: hidden;
  -webkit-tap-highlight-color: transparent;
}

/* ── แถบบน ── */
.hb__bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px clamp(14px, 3vw, 36px);
  padding-top: max(12px, env(safe-area-inset-top));
  border-bottom: 1px solid var(--line);
  background: rgba(6, 6, 10, 0.7);
  backdrop-filter: blur(12px);
  z-index: 5;
}
.hb__brand { display: inline-flex; align-items: center; gap: 12px; color: inherit; text-decoration: none; min-width: 0; }
.hb__brand > span { display: flex; flex-direction: column; line-height: 1.05; min-width: 0; }
.hb__brand strong { font-family: 'Poppins', 'Inter', sans-serif; font-weight: 700; font-size: 1.75rem; letter-spacing: 0.09em; white-space: nowrap; }
.hb__brand small { font-size: 0.8rem; font-weight: 400; letter-spacing: 0.1em; color: var(--muted); white-space: nowrap; }

.hb__tools { display: flex; align-items: center; gap: 6px; }
.hb__count {
  font-variant-numeric: tabular-nums;
  font-weight: 600;
  font-size: 0.95rem;
  margin-right: 8px;
  letter-spacing: 0.04em;
  white-space: nowrap;
}
.hb__count i { font-style: normal; color: var(--muted); font-weight: 500; }

.hb__icon {
  display: inline-grid;
  place-items: center;
  width: 38px;
  height: 38px;
  border-radius: 10px;
  border: 1px solid var(--line);
  background: rgba(255, 255, 255, 0.03);
  color: var(--txt);
  cursor: pointer;
  transition: background 0.3s var(--ease), border-color 0.3s var(--ease), color 0.3s var(--ease);
}
.hb__icon:hover:not(:disabled) { background: rgba(237, 27, 46, 0.14); border-color: rgba(237, 27, 46, 0.5); }
.hb__icon:disabled { opacity: 0.3; cursor: default; }
.hb svg { width: 19px; height: 19px; fill: none; stroke: currentColor; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }

/* ── เวที ── */
.hb__stage {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 0;
  padding: 8px;
}
.hb__book {
  position: relative;
  opacity: 0;
  transform: translateY(14px) scale(0.985);
  transition: opacity 0.8s var(--ease), transform 0.8s var(--ease);
  filter: drop-shadow(0 30px 60px rgba(0, 0, 0, 0.6));
}
.hb--ready .hb__book {
  opacity: 1;
  transform: translate3d(var(--shift, 0px), 0, 0);
  transition: opacity 0.8s var(--ease), transform 0.75s cubic-bezier(0.45, 0, 0.25, 1);
}
.hb__book :deep(.hb__page) { background: #f4efe3; overflow: hidden; }
.hb__book :deep(.hb__leaf) {
  position: absolute;
  inset: 0;
  z-index: 50;
  transform-origin: 0 50%;
  background: #f4efe3;
  overflow: hidden;
  backface-visibility: hidden;
  animation: hbLeafIn var(--ms, 700ms) cubic-bezier(0.3, 0.1, 0.25, 1) both;
  box-shadow: 0 0 40px rgba(0, 0, 0, 0.35);
  pointer-events: none;
}
.hb__book :deep(.hb__leaf img) { display: block; width: 100%; height: 100%; object-fit: cover; }
.hb__book :deep(.hb__leaf-shade) {
  position: absolute;
  inset: 0;
  background: linear-gradient(90deg, rgba(0, 0, 0, 0.35), rgba(0, 0, 0, 0.05) 45%, rgba(255, 255, 255, 0.12));
  animation: hbLeafShade var(--ms, 700ms) ease-out both;
}
@keyframes hbLeafIn {
  0% { transform: perspective(1600px) rotateY(-88deg); }
  100% { transform: perspective(1600px) rotateY(0deg); }
}
@keyframes hbLeafShade {
  0% { opacity: 1; }
  100% { opacity: 0; }
}
.hb__book :deep(.hb__page img) { display: block; width: 100%; height: 100%; object-fit: cover; user-select: none; pointer-events: none; }

.hb__nav {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 54px;
  height: 54px;
  border-radius: 50%;
  border: 1px solid var(--line);
  background: rgba(17, 17, 24, 0.72);
  color: var(--txt);
  display: grid;
  place-items: center;
  cursor: pointer;
  z-index: 3;
  transition: background 0.3s var(--ease), border-color 0.3s var(--ease), opacity 0.3s;
}
.hb__nav svg { width: 24px; height: 24px; }
.hb__nav:hover:not(:disabled) { background: rgba(237, 27, 46, 0.2); border-color: rgba(237, 27, 46, 0.6); }
.hb__nav:disabled { opacity: 0.2; cursor: default; }
.hb__nav--prev { left: clamp(10px, 2vw, 32px); }
.hb__nav--next { right: clamp(10px, 2vw, 32px); }

.hb__loading {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  color: var(--muted);
  font-size: 0.9rem;
  letter-spacing: 0.08em;
}
.hb__loading i {
  display: inline-block;
  width: 8px; height: 8px;
  border-radius: 50%;
  background: var(--red);
  margin-right: 8px;
  animation: hbPulse 1.2s ease-in-out infinite;
}
@keyframes hbPulse { 50% { opacity: 0.25; transform: scale(0.7); } }

/* ── แถบล่าง ── */
.hb__foot {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 10px clamp(10px, 3vw, 36px);
  padding-bottom: max(10px, env(safe-area-inset-bottom));
  border-top: 1px solid var(--line);
  background: rgba(6, 6, 10, 0.7);
}
.hb__step {
  display: none;
  flex: none;
  width: 42px;
  height: 42px;
  border-radius: 50%;
  border: 1px solid var(--line);
  background: rgba(255, 255, 255, 0.04);
  color: var(--txt);
  place-items: center;
  cursor: pointer;
}
.hb__step:disabled { opacity: 0.25; }
.hb__rail {
  display: flex;
  gap: 8px;
  overflow-x: auto;
  scrollbar-width: none;
  padding: 2px;
  max-width: 100%;
  min-width: 0;
}
.hb__rail::-webkit-scrollbar { display: none; }
.hb__thumb {
  position: relative;
  flex: none;
  width: 44px;
  aspect-ratio: 595 / 842;
  padding: 0;
  border: 1px solid var(--line);
  border-radius: 4px;
  overflow: hidden;
  background: #222;
  cursor: pointer;
  opacity: 0.45;
  transition: opacity 0.3s var(--ease), border-color 0.3s var(--ease), transform 0.3s var(--ease);
}
.hb__thumb img { width: 100%; height: 100%; object-fit: cover; display: block; }
.hb__thumb span {
  position: absolute;
  right: 2px;
  bottom: 2px;
  font-size: 0.58rem;
  font-weight: 600;
  background: rgba(6, 6, 10, 0.8);
  border-radius: 3px;
  padding: 0 4px;
  color: var(--txt);
}
.hb__thumb:hover { opacity: 0.8; }
.hb__thumb.is-on { opacity: 1; border-color: var(--red); transform: translateY(-2px); box-shadow: 0 0 0 1px var(--red), 0 6px 16px rgba(237, 27, 46, 0.25); }

/* ── ภาพทุกหน้า ── */
.hb__overlay {
  position: fixed;
  inset: 0;
  z-index: 20;
  background: rgba(3, 3, 6, 0.78);
  backdrop-filter: blur(8px);
  display: grid;
  place-items: center;
  padding: 16px;
}
.hb__sheet {
  width: min(960px, 100%);
  max-height: 100%;
  display: flex;
  flex-direction: column;
  background: #0d0d14;
  border: 1px solid var(--line);
  border-radius: 16px;
  overflow: hidden;
}
.hb__sheet-head { display: flex; justify-content: space-between; align-items: center; padding: 14px 18px; border-bottom: 1px solid var(--line); }
.hb__sheet-head strong { letter-spacing: 0.08em; }
.hb__grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
  gap: 16px;
  padding: 18px;
  overflow-y: auto;
}
.hb__gcell {
  position: relative;
  padding: 0;
  border: 1px solid var(--line);
  border-radius: 6px;
  overflow: hidden;
  cursor: pointer;
  background: #222;
  aspect-ratio: 595 / 842;
  transition: transform 0.3s var(--ease), border-color 0.3s var(--ease);
}
.hb__gcell img { width: 100%; height: 100%; object-fit: cover; display: block; }
.hb__gcell span {
  position: absolute;
  left: 8px;
  bottom: 8px;
  font-weight: 700;
  font-size: 0.8rem;
  color: #fff;
  background: rgba(6, 6, 10, 0.82);
  padding: 2px 7px;
  border-radius: 4px;
}
.hb__gcell:hover { transform: translateY(-3px); border-color: rgba(237, 27, 46, 0.6); }
.hb__gcell.is-on { border-color: var(--red); box-shadow: 0 0 0 1px var(--red); }

/* ── ขยายอ่าน ── */
.hb__zoom {
  position: fixed;
  inset: 0;
  z-index: 30;
  display: flex;
  flex-direction: column;
  background: #0a0a10;
}
.hb__zoom-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  padding: 10px 14px;
  padding-top: max(10px, env(safe-area-inset-top));
  border-bottom: 1px solid var(--line);
  font-weight: 600;
  font-size: 0.92rem;
}
.hb__zoom-bar > div { display: flex; gap: 6px; }
.hb__zoom-scroll {
  flex: 1;
  overflow: auto;
  -webkit-overflow-scrolling: touch;
  touch-action: pan-x pan-y pinch-zoom;
  padding: 12px;
}
.hb__zoom-scroll img {
  display: block;
  margin: 0 auto;
  width: min(100%, 900px);
  height: auto;
  border-radius: 2px;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
}
.hb__zoom-scroll img.is-big { width: max(200%, 1400px); max-width: none; }

.hb-fade-enter-active, .hb-fade-leave-active { transition: opacity 0.3s var(--ease); }
.hb-fade-enter-from, .hb-fade-leave-to { opacity: 0; }

/* ── มือถือ / จอแคบ ── */
@media (max-width: 899px) {
  .hb__nav { display: none; }
  .hb__step { display: grid; }
  .hb__thumb { width: 34px; }
}
@media (max-width: 560px) {
  .hb__brand strong { font-size: 1.2rem; }
  .hb__brand small { font-size: 0.5rem; letter-spacing: 0.06em; }
  .hb__count { font-size: 0.82rem; margin-right: 2px; }
  .hb__icon { width: 34px; height: 34px; }
  .hb__hide-sm { display: none; }
  .hb__tools { gap: 4px; }
  .hb__grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; padding: 14px; }
}
@media (max-width: 420px) {
}
@media (max-width: 380px) {
  .hb__count i { display: none; }
}
/* จอเตี้ยแนวนอนบนมือถือ — ซ่อนภาพย่อ ให้หนังสือได้ความสูงเต็ม */
@media (orientation: landscape) and (max-height: 500px) {
  .hb__bar { padding-top: 6px; padding-bottom: 6px; }
  .hb__brand small { display: none; }
  .hb__rail { display: none; }
  .hb__foot { padding-top: 4px; padding-bottom: 4px; }
  .hb__step { width: 34px; height: 34px; }
}
</style>
