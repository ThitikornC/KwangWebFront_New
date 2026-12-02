<template>
  <div class="w-screen h-screen">
    <iframe v-if="url" :src="url" class="w-full h-full border-0"></iframe>
  </div>
</template>

<script setup lang="ts">
definePageMeta({ name: 'momay-splat' })
const route = useRoute()
const targets: Record<string, string> = {
  momay_BanKlongResort: 'https://momaysukhothai.web.app/',
  wongpanit_sukhothai: 'https://wongpanit-sukhothai.web.app/',
  hospital_Noenmaprang: 'https://momayretro-production.up.railway.app/',
  hospital_Noenmaprang_v1: 'https://momay-4a073.web.app/',
  clinic: 'https://momayclinic.web.app/',
  momay02:'https://momay02-production.up.railway.app/',
  momayBUU: 'https://momaybuu-production.up.railway.app/',
  naresuan_library: 'https://momaylib-production.up.railway.app/',
  Momay_pharmacy: 'https://my.spline.design/espresopharmacy-a21edee004531a425af1c2768331add8/',
  Mpmay_human: 'https://my.spline.design/espresohumen-dde33c067dcf5aa8cf10d9d16cfe66b2/',
  '99/99': 'https://momaydoc-production.up.railway.app/',
  momay_88_31_khun_deer: 'https://momaydeer-production.up.railway.app/',
  momay_khun_sand: 'https://momaysand-production.up.railway.app/',
  momay_khun_nak: 'https://momaynug-production.up.railway.app/',
  momaynew: 'https://momaynew-production.up.railway.app/',
  momay_bangkrong: 'https://momaybangkrong-production.up.railway.app/',
  demo: 'https://momaydemo-production.up.railway.app/',
  dashboard: 'https://dasaut-production.up.railway.app/',
  momay_khun_taeng: 'https://momaytang-production.up.railway.app/',
  momay_khun_eat: 'https://momayeat-production.up.railway.app/',
  momay_mom: 'https://momaymom-production.up.railway.app/',
  momay_kae: 'https://momaykae-production.up.railway.app/',
  MomayHMV1: 'https://resplendent-charm-productionhm.up.railway.app/V1',
  MomayGreedy: 'https://layergreedy-production.up.railway.app/',
  MomayDP: 'https://layerdp-production.up.railway.app/',
  MomayModel: 'https://momayhmmodel-production.up.railway.app/model',
  MomayChamp: 'https://momaychamp-production.up.railway.app/',
  'MomayBUU-Executive': 'https://momaymodelbuu-production.up.railway.app/momay-exec',
  'MomayBUU-Student': 'https://momaymodelbuu-production.up.railway.app/momay-student',
  'MomayBUU-ByJob': 'https://momaymodelbuu-production.up.railway.app/momaymodel-by-job',
  MomayBUU: 'https://momaymodelbuu-production.up.railway.app/momaymodel',
  MomayTopSoccer: 'https://momaycastomertopsoccer-production.up.railway.app/momaymodel',
  MomayAnan: 'https://momaycastomeranan-production.up.railway.app/momaymodel',
  MomayKorn: 'https://momaycastomerkorrn-production.up.railway.app/momaymodel',
  MomayUChangNoi: 'https://momaycastomerkorrn-production.up.railway.app/momaymodel',
  MomayPRG: 'https://momayprg-production.up.railway.app/momaymodel',
  qr: 'https://qr-production-a38b.up.railway.app/',
  MomayPrototype: 'https://momaymodelbuu-production.up.railway.app/allmomay',
  SmartLibrary: 'https://smartlib-production-4aca.up.railway.app/',
  MomayInsights: 'https://momaymodelbuu-production.up.railway.app/usage',
  MomayBUUStudent: 'https://momaymodelbuu-production.up.railway.app/buustudent',
  MomayTemplate: 'https://momaymodelbuu-production-dafb.up.railway.app/allmomay',
  // ชุดเดโมของหน้าขาย MomayforSale (โฮสต์ -dafb ใต้ /demo)
  'MomayDemo-StudentPixel': 'https://momaymodelbuu-production-dafb.up.railway.app/demo/buustudent8bit',
  'MomayDemo-Executive': 'https://momaymodelbuu-production-dafb.up.railway.app/demo/momay-exec',
  'MomayDemo-ByJob': 'https://momaymodelbuu-production-dafb.up.railway.app/demo/momaymodel-by-job',
  'Momay-Student-Pixel': 'https://momaymodelbuu-production.up.railway.app/buustudent8bit',
  'Momay-Student-Pixel-V2': 'https://momaymodelbuu-production.up.railway.app/buustudent8bitv2',
  'Momay-Student-Pixel-VSettings': 'https://momaymodelbuu-production.up.railway.app/buustudent8bitVsettings',
  MomayBUUV230926: 'https://momaymodelbuu-production.up.railway.app/MomayBUUV230926',
  MomayBUUV280926: 'https://momaymodelbuu-production.up.railway.app/MomayBUUV280926',
  MomayReport: 'https://momaymodelbuu-production.up.railway.app/momay-report',
  MomayReportV1: 'https://momaymodelbuu-production.up.railway.app/momay-report-classic',
  MomayExecV290926: 'https://momaymodelbuu-production.up.railway.app/MomayExecV290926',
  '061026waitJobAppove': 'https://momaymodelbuu-production.up.railway.app/allmomay-v',
  MomayV251026: 'https://momaymodelbuu-production.up.railway.app/allmomay-V251026',
  MomayV31126: 'https://momaymodelbuu-production.up.railway.app/allmomay-V31126',
  // ส่งงาน Final BUU (03/11/26) — แยกทีละระบบ
  BUUFinalAll: 'https://momaymodelbuu-production.up.railway.app/allmomay-V31126',
  BUUFinalEnlightenment: 'https://momaymodelbuu-production.up.railway.app/allmomay-V31126/enlightenment',
  BUUFinalExec: 'https://momaymodelbuu-production.up.railway.app/allmomay-V31126/exec',
  BUUFinalReport: 'https://momaymodelbuu-production.up.railway.app/allmomay-V31126/report',
  BUUFinalStudent: 'https://momaymodelbuu-production.up.railway.app/allmomay-V31126/student',
  MomayV101126: 'https://momaymodelbuu-production.up.railway.app/allmomay-V71126',   // V101126 (10/11/26)
  BUUBookingV301126: 'https://momaymodelbuu-production.up.railway.app/mrbs-V301126',   // ระบบจองห้อง (30/11/26)
  BUUBookingV23: 'https://momaymodelbuu-production.up.railway.app/booking-V2.3/index.html',   // ระบบจองห้อง MOMAY V2.3 (2/12/26)
  MomayNuV271026: 'https://momaynu-production.up.railway.app/allmomay-V271026',
  MomayNuV301026: 'https://momaynu-production.up.railway.app/allmomay-V301026',
  MomayNuV301026B: 'https://momaynu-production.up.railway.app/allmomay-V301026B',
  MomayNuV11226: 'https://momaynu-production.up.railway.app/allmomay-V11226',
  MomayNuV11126B: 'https://momaynu-production.up.railway.app/allmomay-V11126B',
  MomayNuV31126: 'https://momaynu-production.up.railway.app/allmomay-V31126',
  // หลังบ้านสำหรับควบคุมแอร์ (ไม่มีปุ่มบนหน้า momay)
  MomayControl: 'https://momaymodelbuu-production.up.railway.app/settings'
}

const raw = route.params.slug
const slug = Array.isArray(raw) ? raw.join('/') : String(raw)
const url = targets[slug]
console.log('[momay slug debug]', { raw, slug, url, found: !!url })
if (!url) await navigateTo('/', { replace: true })
</script>
