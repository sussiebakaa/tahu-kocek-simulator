<script setup>
import { ref, reactive, computed } from 'vue'

import bg from './assets/background-idle.jpg'

import cabaiMangkok from './assets/bahan_bahan/sambel/cabai_mangkok.png'
import cabaiLepas from './assets/bahan_bahan/sambel/cabai_tanpa_mangkok.png'
import bawangMangkok from './assets/bahan_bahan/sambel/bawang_putih_mangkok.png'
import bawangLepas from './assets/bahan_bahan/sambel/bawang_tanpa_mangkok.png'
import garamImg from './assets/bahan_bahan/garam.png'
import kolWadah from './assets/bahan_bahan/sayur_kol/kol_wadah.png'
import kolLepas from './assets/bahan_bahan/sayur_kol/kol_tanpa_mangkok.png'
import minyakImg from './assets/bahan_bahan/minyak_goreng.png'
import tepungMangkok from './assets/bahan_bahan/tepung/tepung_mangkok.png'
import tepungLepas from './assets/bahan_bahan/tepung/tepung_doang.png'
import tahuMatangStack from './assets/bahan_bahan/tahu_goreng/tahu_stack.png'

import cupStack from './assets/bungkus/cup_plastik_numpuk.png'
import cupSingle from './assets/bungkus/cup_plastik.png'
import stickPack from './assets/bungkus/stick_packs.png'
import stickSingle from './assets/bungkus/stick.png'
import plastikStack from './assets/bungkus/plastik_packs.png'
import plastikSingle from './assets/bungkus/plastik_satuan.png'

import finalCup from './assets/tahu_final/tahu_final_cup.png'
import finalCupStik from './assets/tahu_final/tahu_final_cup_stik.png'
import finalCupStikPlastik from './assets/tahu_final/tahu_final_cup_stik_plastik.png'

const items = reactive([
  { id: 'cabai', nama: 'Cabai', x: 75.8, y: 63.4, w: 9.4, img: cabaiMangkok, dragImg: cabaiLepas, target: ['cobek'] },
  { id: 'bawang', nama: 'Bawang', x: 83.4, y: 63.1, w: 9.8, img: bawangMangkok, dragImg: bawangLepas, target: ['cobek'] },
  { id: 'garam', nama: 'Garam', x: 89.6, y: 62.9, w: 9.9, img: garamImg, dragImg: garamImg, target: ['cobek'] },
  { id: 'kol', nama: 'Kol', x: 89.6, y: 77, w: 13, img: kolWadah, dragImg: kolLepas, target: ['cobek'] },
  { id: 'tepung', nama: 'Tepung', x: 54.9, y: 62, w: 9.5, img: tepungMangkok, dragImg: tepungLepas, target: ['wajan'] },
  { id: 'minyak', nama: 'Minyak', x: 8, y: 73, w: 18, img: minyakImg, dragImg: minyakImg, target: ['wajan'] },
  { id: 'cup', nama: 'Cup', x: 36.6, y: 59, w: 8.5, img: cupStack, dragImg: cupSingle, target: ['packing'] },
  { id: 'stik', nama: 'Stik', x: 43.2, y: 59.2, w: 5.9, img: stickPack, dragImg: stickSingle, target: ['packing'] },
  { id: 'plastik', nama: 'Plastik', x: 18.2, y: 100, w: 20, img: plastikStack, dragImg: plastikSingle, target: ['packing'] },
])

const zones = [
  { id: 'wajan', nama: 'Wajan', x: 2, y: 42, w: 28, h: 32 },
  { id: 'cobek', nama: 'Cobek', x: 60, y: 64, w: 28, h: 26 },
  { id: 'packing', nama: 'Packing', x: 36, y: 80, w: 28, h: 18 },
]

const cobekImgMap = {
  'tahu-matang': tahuMatangStack,
  'cabai': cabaiLepas,
  'bawang': bawangLepas,
  'garam': garamImg,
  'kol': kolLepas,
}

const uang = ref(50000)
const pesan = ref('Drag tahu mentah ke wajan')
const lagiGoreng = ref(0)
const tahuMatangStok = ref(0)
const RESEP = ['tahu-matang', 'cabai', 'bawang', 'garam', 'kol']
const cobekIsi = ref([])
const lagiNgulek = ref(false)
const kocekJadi = ref(0)
const packingIsi = ref([])

const finalImg = computed(() => {
  if (packingIsi.value.includes('plastik')) return finalCupStikPlastik
  if (packingIsi.value.includes('stik')) return finalCupStik
  return finalCup
})
const bisaJual = computed(() => kocekJadi.value > 0 && packingIsi.value.includes('cup'))

const stageEl = ref(null)
const drag = ref(null)

function persen(e) {
  const r = stageEl.value.getBoundingClientRect()
  return { x: ((e.clientX - r.left) / r.width) * 100, y: ((e.clientY - r.top) / r.height) * 100 }
}
function zonaDi(x, y) {
  return zones.find(z => x >= z.x && x <= z.x + z.w && y >= z.y && y <= z.y + z.h)
}
const zonaAktif = computed(() => {
  if (!drag.value) return null
  const z = zonaDi(drag.value.x, drag.value.y)
  return z && drag.value.item.target.includes(z.id) ? z.id : null
})
function mulaiDrag(e, item) {
  e.preventDefault()
  drag.value = { item, ...persen(e) }
  window.addEventListener('pointermove', gerak)
  window.addEventListener('pointerup', lepas)
}
function mulaiDragMatang(e) {
  if (tahuMatangStok.value <= 0) return
  const fakeItem = { id: 'tahu-matang', nama: 'Tahu Matang', w: 8, dragImg: tahuMatangStack, target: ['cobek'] }
  e.preventDefault()
  drag.value = { item: fakeItem, ...persen(e) }
  window.addEventListener('pointermove', gerak)
  window.addEventListener('pointerup', lepas)
}
function gerak(e) { if (drag.value) Object.assign(drag.value, persen(e)) }
function lepas() {
  const { item, x, y } = drag.value
  const z = zonaDi(x, y)
  if (!z) pesan.value = `${item.nama} dikembalikan`
  else if (!item.target.includes(z.id)) pesan.value = `${item.nama} nggak bisa di ${z.nama}`
  else handleDrop(item, z)
  drag.value = null
  window.removeEventListener('pointermove', gerak)
  window.removeEventListener('pointerup', lepas)
}

function handleDrop(item, z) {
  if (z.id === 'wajan') {
    if (item.id === 'tahu-mentah') startGoreng()
    else pesan.value = `${item.nama} siap buat goreng`
  }
  if (z.id === 'cobek') tambahKeCobek(item.id)
  if (z.id === 'packing') {
    if (!packingIsi.value.includes(item.id)) {
      packingIsi.value.push(item.id)
      pesan.value = `${item.nama} siap buat bungkus`
    }
  }
}

function startGoreng() {
  lagiGoreng.value++
  pesan.value = 'Menggoreng... (3 detik)'
  setTimeout(() => {
    lagiGoreng.value--
    tahuMatangStok.value++
    pesan.value = `Tahu matang! Stok tampah: ${tahuMatangStok.value}. Drag ke cobek`
  }, 3000)
}

function tambahKeCobek(id) {
  if (cobekIsi.value.includes(id)) {
    pesan.value = 'Udah ada di cobek'
    return
  }
  if (id === 'tahu-matang' && tahuMatangStok.value <= 0) return
  if (id === 'tahu-matang') tahuMatangStok.value--
  cobekIsi.value.push(id)
  pesan.value = `Masuk cobek: ${cobekIsi.value.join(', ')} (${cobekIsi.value.length}/5)`
  if (RESEP.every(r => cobekIsi.value.includes(r))) {
    setTimeout(() => {
      lagiNgulek.value = true
      pesan.value = 'Ngulek...'
      setTimeout(() => {
        lagiNgulek.value = false
        cobekIsi.value = []
        kocekJadi.value++
        pesan.value = 'Kocek jadi! Drag cup ke bawah, terus Jual'
      }, 1500)
    }, 400)
  }
}

function jual() {
  if (!bisaJual.value) return
  let harga = 8000
  if (packingIsi.value.includes('stik')) harga = 10000
  if (packingIsi.value.includes('plastik')) harga = 11000
  uang.value += harga
  kocekJadi.value--
  packingIsi.value = []
  pesan.value = `Terjual +Rp${harga.toLocaleString('id-ID')}`
}
</script>

<template>
  <div class="layar">
    <div class="stage" ref="stageEl">
      <img class="bg" :src="bg" draggable="false" />
      <div v-for="z in zones" :key="z.id" class="zona" :class="{ aktif: zonaAktif === z.id }"
        :style="{ left: z.x + '%', top: z.y + '%', width: z.w + '%', height: z.h + '%' }"></div>
      <img v-for="it in items" :key="it.id" class="bahan" :src="it.img"
        :style="{ left: it.x + '%', top: it.y + '%', width: it.w + '%', zIndex: 10 + Math.round(it.y) }"
        draggable="false" @pointerdown="mulaiDrag($event, it)" />
      <div v-if="tahuMatangStok > 0" class="tampah" style="left:46%; top:79%; width:16%" @pointerdown="mulaiDragMatang">
        <img :src="tahuMatangStack" draggable="false" />
        <b>x{{ tahuMatangStok }}</b>
      </div>
      <div class="cobek-fx" style="left:73%; top:76%; width:18%" :class="{ ngulek: lagiNgulek }">
        <img v-for="id in cobekIsi" :key="id" :src="cobekImgMap[id]" draggable="false" />
      </div>
      <div v-if="lagiGoreng > 0" class="goreng-fx" style="left:15%; top:36%">🔥 x{{ lagiGoreng }}</div>
      <div v-if="kocekJadi > 0" class="hasil" style="left:50%; top:88%; width:13%">
        <img v-if="packingIsi.includes('cup')" :src="finalImg" draggable="false" />
        <div v-else class="kocek-mentah">kocek x{{ kocekJadi }}<br />(drag cup ke sini)</div>
        <button v-if="bisaJual" @click="jual">Jual</button>
      </div>
      <img v-if="drag" class="bahan ghost" :src="drag.item.dragImg"
        :style="{ left: drag.x + '%', top: drag.y + '%', width: drag.item.w + '%' }" draggable="false" />
      <div class="pesan">{{ pesan }}</div>
    </div>
  </div>
</template>

<style>
html,body,#app{margin:0;width:100%;height:100%}
.layar{width:100%;height:100%;background:#1a1210;display:grid;place-items:center;overflow:hidden}
.stage{position:relative;aspect-ratio:7/5;width:min(100vw,calc(100vh*7/5));user-select:none}
.bg{width:100%;height:100%;display:block}
.bahan{position:absolute;transform:translate(-50%,-50%);cursor:grab;touch-action:none;filter:drop-shadow(0 6px 6px rgba(0,0,0,.3))}
.bahan:hover{filter:drop-shadow(0 6px 6px rgba(0,0,0,.3)) brightness(1.1)}
.ghost{pointer-events:none;z-index:100;cursor:grabbing}
.zona{position:absolute;border-radius:16px;pointer-events:none;z-index:5}
.zona.aktif{background:rgba(255,225,77,.35);outline:3px solid #ffe14d}
.tampah{position:absolute;transform:translate(-50%,-50%);cursor:grab;text-align:center;z-index:30}
.tampah img{width:100%;display:block}
.tampah b{background:#000;color:#fff;border-radius:8px;padding:2px 8px}
.cobek-fx{position:absolute;transform:translate(-50%,-50%);pointer-events:none;display:flex;gap:4px;flex-wrap:wrap;justify-content:center;z-index:30}
.cobek-fx img{width:38%;margin:-8px;filter:drop-shadow(0 4px 4px rgba(0,0,0,.4));animation:jatuh .3s ease}
.cobek-fx.ngulek{animation:goyang .25s infinite alternate}
@keyframes jatuh{from{transform:translateY(-20px) scale(1.4);opacity:0}to{transform:none;opacity:1}}
@keyframes goyang{from{transform:translate(-50%,-50%) rotate(-3deg)}to{transform:translate(-50%,-50%) rotate(3deg)}}
.goreng-fx{position:absolute;transform:translate(-50%,-50%);background:rgba(0,0,0,.7);color:#fff;padding:6px 12px;border-radius:10px;font:600 14px sans-serif;z-index:40}
.hasil{position:absolute;transform:translate(-50%,-50%);text-align:center;z-index:90;background:rgba(255,255,255,.95);padding:8px;border-radius:12px;box-shadow:0 8px 20px rgba(0,0,0,.4)}
.hasil img{width:100%;display:block}
.hasil button{background:#2a7;color:#fff;border:0;border-radius:8px;padding:6px 16px;font:600 14px sans-serif;cursor:pointer;margin-top:6px}
.kocek-mentah{background:#7a2d12;color:#fff;padding:8px;border-radius:10px;font:14px sans-serif}
.pesan{position:absolute;top:2%;right:2%;background:rgba(255,255,255,.9);padding:8px 14px;border-radius:10px;font:14px sans-serif;max-width:45%;z-index:95}
</style>