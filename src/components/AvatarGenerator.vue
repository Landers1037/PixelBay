<template>
  <div class="generator">
    <div class="display-box">
      <canvas ref="canvasRef" :width="canvasSize" :height="canvasSize" class="preview-canvas"></canvas>
    </div>

    <div class="controls">
      <div class="row">
        <label>风格：</label>
        <select v-model="styleType" @change="generate">
          <option value="human">人物</option>
          <option value="animal">动物</option>
        </select>

        <label>尺寸：</label>
        <select v-model.number="gridSize" @change="onChangeSize">
          <option :value="16">16 × 16</option>
          <option :value="32">32 × 32</option>
          <option :value="64">64 × 64</option>
        </select>

        <label class="ml">圆角：</label>
        <input type="range" min="0" :max="maxCorner" v-model.number="cornerRadius" @input="renderAll" />
        <span class="value">{{ cornerRadius }}px</span>

        <label class="ml">背景色：</label>
        <input type="color" v-model="bgColor" @input="renderAll" />
      </div>

      <div class="row">
        <label>种子：</label>
        <input class="seed-input" v-model="seed" placeholder="留空为非确定性" @change="generate" />
        <button class="btn" @click="randomizeSeed">🎲 随机种子</button>

        <template v-if="styleType === 'animal'">
          <label class="ml">动物种类：</label>
          <select v-model="animalSpecies" @change="generate">
            <option value="auto">自动</option>
            <option value="cat">猫</option>
            <option value="dog">狗</option>
            <option value="bear">熊</option>
            <option value="rabbit">兔</option>
            <option value="fox">狐</option>
          </select>
        </template>
      </div>

      <div class="row">
        <button class="btn" @click="generate">生成随机头像</button>
        <button class="btn" @click="downloadPng">导出 PNG</button>
        <button class="btn" @click="downloadSvg">导出 SVG</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

// UI state
const gridSize = ref(32) // 16, 32, 64
const bgColor = ref('#e0e0e0')
const cornerRadius = ref(16)
const canvasRef = ref(null)
const styleType = ref('human') // 'human' | 'animal'
const seed = ref('')
const animalSpecies = ref('auto') // auto | cat | dog | bear | rabbit | fox

// Preview canvas size: keep around ~256-384px visually
const pixelScale = computed(() => {
  const target = 320
  return Math.max(4, Math.floor(target / gridSize.value))
})
const canvasSize = computed(() => gridSize.value * pixelScale.value)
const maxCorner = computed(() => Math.floor(canvasSize.value / 2))

// Generated cells data for SVG export
const filledCells = ref([]) // [{x, y, color}]
const fgPalette = ref([]) // foreground colors

function hslToHex(h, s, l) {
  s /= 100; l /= 100
  const c = (1 - Math.abs(2 * l - 1)) * s
  const x = c * (1 - Math.abs(((h / 60) % 2) - 1))
  const m = l - c / 2
  let r = 0, g = 0, b = 0
  if (0 <= h && h < 60) { r = c; g = x; b = 0 }
  else if (60 <= h && h < 120) { r = x; g = c; b = 0 }
  else if (120 <= h && h < 180) { r = 0; g = c; b = x }
  else if (180 <= h && h < 240) { r = 0; g = x; b = c }
  else if (240 <= h && h < 300) { r = x; g = 0; b = c }
  else { r = c; g = 0; b = x }
  const R = Math.round((r + m) * 255)
  const G = Math.round((g + m) * 255)
  const B = Math.round((b + m) * 255)
  return '#' + [R, G, B].map(v => v.toString(16).padStart(2, '0')).join('')
}

function pickPalette() {
  const hue = Math.floor(Math.random() * 360)
  const c1 = hslToHex(hue, 70, 50)
  const c2 = hslToHex((hue + 25) % 360, 80, 40)
  const c3 = hslToHex((hue + 320) % 360, 60, 60)
  return [c1, c2, c3]
}

function randomSkinPalette() {
  // skin tones around warm hues
  const base = (20 + rnd() * 40) % 360
  const skin = hslToHex(base, 35 + rnd() * 20, 70 + rnd() * 10)
  const hair = hslToHex((base + 20) % 360, 25 + rnd() * 20, 20 + rnd() * 10)
  const accent = hslToHex((base + 320) % 360, 60, 50)
  return { skin, hair, accent }
}

function randomFurPalette() {
  const base = (rnd() * 360)
  const fur = hslToHex(base, 35 + rnd() * 30, 45 + rnd() * 20)
  const inner = hslToHex((base + 20) % 360, 25 + rnd() * 20, 75 + rnd() * 10)
  const dark = hslToHex((base + 200) % 360, 40 + rnd() * 20, 18 + rnd() * 10)
  return { fur, inner, dark }
}

function mirrorXOf(x) { return gridSize.value - 1 - x }
function pushCell(x, y, color) {
  if (x < 0 || y < 0 || x >= gridSize.value || y >= gridSize.value) return
  filledCells.value.push({ x, y, color })
  const mx = mirrorXOf(x)
  if (mx !== x) filledCells.value.push({ x: mx, y, color })
}

function fillCircleSym(cx, cy, r, color) {
  const G = gridSize.value
  const half = Math.ceil(G / 2)
  for (let y = 0; y < G; y++) {
    for (let x = 0; x < half; x++) {
      const dx = (x + 0.5) - cx
      const dy = (y + 0.5) - cy
      if (dx*dx + dy*dy <= r*r) pushCell(x, y, color)
    }
  }
}

function fillEllipseSym(cx, cy, rx, ry, color) {
  const G = gridSize.value
  const half = Math.ceil(G / 2)
  for (let y = 0; y < G; y++) {
    for (let x = 0; x < half; x++) {
      const dx = (x + 0.5) - cx
      const dy = (y + 0.5) - cy
      if ((dx*dx)/(rx*rx) + (dy*dy)/(ry*ry) <= 1) pushCell(x, y, color)
    }
  }
}

function fillDiamondSym(cx, cy, r, color) {
  const G = gridSize.value
  const half = Math.ceil(G / 2)
  for (let y = 0; y < G; y++) {
    for (let x = 0; x < half; x++) {
      const dx = Math.abs((x + 0.5) - cx)
      const dy = Math.abs((y + 0.5) - cy)
      if (dx + dy <= r) pushCell(x, y, color)
    }
  }
}

function fillRectSym(x, y, w, h, color) {
  for (let j = 0; j < h; j++) {
    for (let i = 0; i < w; i++) {
      pushCell(x + i, y + j, color)
    }
  }
}

function generateHuman() {
  const G = gridSize.value
  const cx = (G - 1) / 2
  const cy = (G - 1) / 2
  const r = Math.floor(G * (0.38 + rnd() * 0.07))
  const { skin, hair, accent } = randomSkinPalette()

  filledCells.value = []

  // Face shape
  const faceShapes = ['round', 'oval', 'square', 'diamond', 'long']
  const faceShape = rndChoice(faceShapes)
  if (faceShape === 'round') fillCircleSym(cx, cy, r, skin)
  else if (faceShape === 'oval') fillEllipseSym(cx, cy, r, Math.floor(r * 1.2), skin)
  else if (faceShape === 'square') fillRectSym(Math.floor(cx - r), Math.floor(cy - r), Math.floor(r * 2), Math.floor(r * 2), skin)
  else if (faceShape === 'diamond') fillDiamondSym(cx, cy, r, skin)
  else fillEllipseSym(cx, cy, Math.floor(r * 0.9), Math.floor(r * 1.3), skin)

  // Hair styles
  const hairStyles = ['short', 'bangs', 'cap', 'side', 'bald']
  const hairStyle = rndChoice(hairStyles)
  const hairline = Math.floor(cy - r * (0.24 + rnd() * 0.15))
  if (hairStyle !== 'bald') {
    for (let y = 0; y < hairline; y++) {
      for (let x = 0; x < Math.ceil(G / 2); x++) {
        const dx = (x + 0.5) - cx
        const dy = (y + 0.5) - cy
        const inside = (() => {
          if (faceShape === 'round') return dx*dx + dy*dy <= r*r
          if (faceShape === 'oval') return (dx*dx)/(r*r) + (dy*dy)/((r*1.2)*(r*1.2)) <= 1
          if (faceShape === 'square') return Math.abs(dx) <= r && Math.abs(dy) <= r
          if (faceShape === 'diamond') return Math.abs(dx) + Math.abs(dy) <= r
          return (dx*dx)/((r*0.9)*(r*0.9)) + (dy*dy)/((r*1.3)*(r*1.3)) <= 1
        })()
        if (inside) {
          const density = hairStyle === 'cap' ? 0.98 : hairStyle === 'bangs' ? 0.92 : 0.86
          if (rnd() < density) pushCell(x, y, hair)
        }
      }
    }
  }

  // Eyes
  const eyeStyles = ['dot', 'dash', 'block']
  const eyeStyle = rndChoice(eyeStyles)
  const eyeY = Math.floor(cy - r * (0.18 + rnd() * 0.08))
  let eyeW = Math.max(1, Math.floor(G * 0.04))
  let eyeH = Math.max(1, Math.floor(G * 0.04))
  const eyeGap = Math.max(2, Math.floor(r * 0.35))
  if (eyeStyle === 'dash') { eyeW += 1 }
  if (eyeStyle === 'block') { eyeH += 1 }
  const leftEyeX = Math.floor(cx - eyeGap - eyeW)
  fillRectSym(leftEyeX, eyeY, eyeW, eyeH, '#111')

  // Brows
  const browStyles = ['none', 'thin', 'thick']
  const browStyle = rndChoice(browStyles)
  if (browStyle !== 'none') {
    const browY = eyeY - 1
    const browH = browStyle === 'thick' ? 2 : 1
    const browW = eyeW + 1
    const browX = leftEyeX
    fillRectSym(browX, browY, browW, browH, '#222')
  }

  // Nose
  const noseY = Math.floor(cy)
  const noseH = Math.max(1, Math.floor(G * 0.03))
  fillRectSym(Math.floor(cx - 1), noseY, 1, noseH, '#333')

  // Mouth
  const mouthStyles = ['flat', 'smile', 'open']
  const mouthStyle = rndChoice(mouthStyles)
  const mouthY = Math.floor(cy + r * (0.22 + rnd() * 0.08))
  const mouthW = Math.max(2, Math.floor(G * 0.06))
  const mouthXLeft = Math.floor(cx - mouthW - 1)
  if (mouthStyle === 'flat') fillRectSym(mouthXLeft, mouthY, mouthW, 1, accent)
  else if (mouthStyle === 'open') fillRectSym(mouthXLeft, mouthY, mouthW, 2, accent)
  else { // smile: split into two dashes
    const part = Math.max(2, Math.floor(mouthW * 0.45))
    fillRectSym(mouthXLeft, mouthY, part, 1, accent)
    fillRectSym(mouthXLeft + mouthW - part, mouthY, part, 1, accent)
  }

  // Ears
  const earStyles = ['small', 'medium', 'none']
  const earStyle = rndChoice(earStyles)
  if (earStyle !== 'none') {
    const earH = earStyle === 'medium' ? Math.max(2, Math.floor(r * 0.25)) : Math.max(1, Math.floor(r * 0.18))
    const earW = Math.max(1, Math.floor(r * 0.18))
    const earY = Math.floor(cy - r * 0.05)
    const earXLeft = Math.floor(cx - r - earW)
    fillRectSym(earXLeft, earY, earW, earH, skin)
  }
}

function generateAnimal() {
  const G = gridSize.value
  const cx = (G - 1) / 2
  const cy = (G - 1) / 2
  const r = Math.floor(G * (0.40 + rnd() * 0.06))

  // Species choose + palette
  const speciesList = ['cat', 'dog', 'bear', 'rabbit', 'fox']
  const species = animalSpecies.value === 'auto' ? rndChoice(speciesList) : animalSpecies.value
  const { fur, inner, dark } = randomFurPaletteFor(species)

  filledCells.value = []

  // Head shape per species
  if (species === 'bear') fillCircleSym(cx, cy, r, fur)
  else if (species === 'rabbit') fillEllipseSym(cx, cy, Math.floor(r * 0.95), Math.floor(r * 1.15), fur)
  else if (species === 'fox') fillDiamondSym(cx, cy, r, fur)
  else fillCircleSym(cx, cy, r, fur)

  // Ears per species
  if (species === 'cat' || species === 'fox') {
    const earSize = Math.max(2, Math.floor(r * 0.35))
    const earY = Math.max(0, Math.floor(cy - r - 1))
    const earX = Math.floor(cx - r * 0.65)
    for (let i = 0; i < earSize; i++) {
      for (let j = 0; j <= i; j++) {
        pushCell(earX + j, earY + i, fur)
        if (rnd() < 0.7) pushCell(earX + j + 1, earY + i + 1, inner)
      }
    }
  } else if (species === 'dog') {
    const earH = Math.max(2, Math.floor(r * 0.40))
    const earW = Math.max(1, Math.floor(r * 0.22))
    const earY = Math.floor(cy - r * 0.10)
    const earXLeft = Math.floor(cx - r - earW)
    fillRectSym(earXLeft, earY, earW, earH, fur)
  } else if (species === 'bear') {
    const er = Math.max(1, Math.floor(r * 0.25))
    fillCircleSym(Math.floor(cx - r * 0.55), Math.floor(cy - r * 0.80), er, fur)
    fillCircleSym(Math.floor(cx + r * 0.55), Math.floor(cy - r * 0.80), er, fur)
  } else if (species === 'rabbit') {
    const earH = Math.max(2, Math.floor(r * 0.90))
    const earW = Math.max(1, Math.floor(r * 0.18))
    const earY = Math.max(0, Math.floor(cy - r - earH * 0.2))
    const earXLeft = Math.floor(cx - r * 0.45)
    fillRectSym(earXLeft, earY, earW, earH, inner)
  }

  // Eyes
  const eyeY = Math.floor(cy - r * 0.20)
  const eyeW = Math.max(1, Math.floor(G * 0.05))
  const eyeH = Math.max(1, Math.floor(G * 0.05))
  const eyeGap = Math.max(2, Math.floor(r * 0.30))
  const leftEyeX = Math.floor(cx - eyeGap - eyeW)
  fillRectSym(leftEyeX, eyeY, eyeW, eyeH, '#111')

  // Nose
  const noseY = Math.floor(cy)
  const noseXLeft = Math.floor(cx - 1)
  fillRectSym(noseXLeft, noseY, 1, 1, dark)
  fillRectSym(noseXLeft, noseY + 1, 1, 1, dark)

  // Muzzle
  const muzzleY = noseY + 1
  const muzzleW = Math.max(2, Math.floor(G * 0.10))
  const muzzleH = Math.max(1, Math.floor(G * 0.06))
  const muzzleXLeft = Math.floor(cx - muzzleW - 1)
  fillRectSym(muzzleXLeft, muzzleY, muzzleW, muzzleH, inner)

  // Whiskers
  const whiskerY = muzzleY + Math.max(0, Math.floor(muzzleH / 2))
  for (let k = 0; k < 2; k++) {
    const y = whiskerY + k
    const w = Math.max(2, Math.floor(G * 0.12))
    const xLeft = Math.floor(cx - w - 2)
    fillRectSym(xLeft, y, w, 1, dark)
  }
}

function generate() {
  updateRng()
  if (styleType.value === 'human') {
    generateHuman()
  } else {
    generateAnimal()
  }
  renderAll()
}

// -------- Seeded RNG & helpers ---------
function xmur3(str) {
  let h = 1779033703 ^ str.length
  for (let i = 0; i < str.length; i++) {
    h = Math.imul(h ^ str.charCodeAt(i), 3432918353)
    h = h << 13 | h >>> 19
  }
  return function() {
    h = Math.imul(h ^ (h >>> 16), 2246822507)
    h = Math.imul(h ^ (h >>> 13), 3266489909)
    h = h ^ (h >>> 16)
    return h >>> 0
  }
}
function mulberry32(a) {
  return function() {
    let t = a += 0x6D2B79F5
    t = Math.imul(t ^ (t >>> 15), t | 1)
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61)
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296
  }
}
let randomFn = Math.random
function updateRng() {
  const s = (seed.value || '').trim()
  if (!s) { randomFn = Math.random; return }
  const h = xmur3(s)()
  randomFn = mulberry32(h)
}
function rnd() { return randomFn() }
function rndInt(min, max) { return Math.floor(rnd() * (max - min + 1)) + min }
function rndChoice(arr) { return arr[Math.floor(rnd() * arr.length)] }

function randomizeSeed() {
  const chars = 'abcdefghijklmnopqrstuvwxyz0123456789'
  let s = ''
  for (let i = 0; i < 8; i++) s += chars[Math.floor(Math.random() * chars.length)]
  seed.value = s
  generate()
}

function randomFurPaletteFor(spec) {
  const hue = {
    cat: rndChoice([25, 30, 200, 210, 0, 15]),
    dog: rndChoice([20, 30, 40, 200, 0]),
    bear: rndChoice([25, 30, 35]),
    rabbit: rndChoice([210, 220, 10]),
    fox: rndChoice([20, 25])
  }[spec] ?? rnd() * 360
  const fur = hslToHex(hue, 30 + rnd() * 25, 40 + rnd() * 20)
  const inner = hslToHex((hue + 20) % 360, 20 + rnd() * 25, 75 + rnd() * 10)
  const dark = hslToHex((hue + 200) % 360, 50, 18 + rnd() * 10)
  return { fur, inner, dark }
}

function drawRoundedRect(ctx, w, h, r) {
  const radius = Math.max(0, Math.min(r, Math.min(w, h) / 2))
  ctx.beginPath()
  ctx.moveTo(radius, 0)
  ctx.lineTo(w - radius, 0)
  ctx.quadraticCurveTo(w, 0, w, radius)
  ctx.lineTo(w, h - radius)
  ctx.quadraticCurveTo(w, h, w - radius, h)
  ctx.lineTo(radius, h)
  ctx.quadraticCurveTo(0, h, 0, h - radius)
  ctx.lineTo(0, radius)
  ctx.quadraticCurveTo(0, 0, radius, 0)
  ctx.closePath()
}

function renderCanvas() {
  const canvas = canvasRef.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')
  const size = canvasSize.value
  const cell = pixelScale.value

  // Clear
  ctx.clearRect(0, 0, size, size)

  // Background with rounded clip
  ctx.save()
  drawRoundedRect(ctx, size, size, cornerRadius.value)
  ctx.clip()
  ctx.fillStyle = bgColor.value
  ctx.fillRect(0, 0, size, size)

  // Pixels
  for (const c of filledCells.value) {
    ctx.fillStyle = c.color
    ctx.fillRect(c.x * cell, c.y * cell, cell, cell)
  }
  ctx.restore()

  // Outer border for visual clarity
  ctx.strokeStyle = '#d0d6dd'
  ctx.lineWidth = 1
  drawRoundedRect(ctx, size, size, cornerRadius.value)
  ctx.stroke()
}

function buildSvg() {
  const size = canvasSize.value
  const cell = pixelScale.value
  const rx = Math.max(0, Math.min(cornerRadius.value, size / 2))
  const id = 'clip-' + Math.random().toString(36).slice(2)
  const rects = filledCells.value.map(c => `<rect x="${c.x * cell}" y="${c.y * cell}" width="${cell}" height="${cell}" fill="${c.color}"/>`).join('')
  return `<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" width="${size}" height="${size}" viewBox="0 0 ${size} ${size}" shape-rendering="crispEdges">
  <defs>
    <clipPath id="${id}">
      <rect x="0" y="0" width="${size}" height="${size}" rx="${rx}" ry="${rx}" />
    </clipPath>
  </defs>
  <rect x="0" y="0" width="${size}" height="${size}" rx="${rx}" ry="${rx}" fill="${bgColor.value}" />
  <g clip-path="url(#${id})">
    ${rects}
  </g>
</svg>`
}

function download(filename, dataUrlOrBlob) {
  const a = document.createElement('a')
  a.download = filename
  if (typeof dataUrlOrBlob === 'string') {
    a.href = dataUrlOrBlob
  } else {
    const url = URL.createObjectURL(dataUrlOrBlob)
    a.href = url
    a.addEventListener('click', () => setTimeout(() => URL.revokeObjectURL(url), 1000), { once: true })
  }
  document.body.appendChild(a)
  a.click()
  document.body.removeChild(a)
}

function downloadPng() {
  const canvas = canvasRef.value
  if (!canvas) return
  const url = canvas.toDataURL('image/png')
  download(`pixel-${gridSize.value}.png`, url)
}

function downloadSvg() {
  const svg = buildSvg()
  const blob = new Blob([svg], { type: 'image/svg+xml' })
  download(`pixel-${gridSize.value}.svg`, blob)
}

function onChangeSize() {
  // Adjust corner radius to reasonable value when size changes
  cornerRadius.value = Math.min(cornerRadius.value, maxCorner.value)
  generate()
}

function renderAll() {
  renderCanvas()
}

onMounted(() => {
  generate()
})
</script>

<style scoped>
.generator { width: 100%; }
.display-box {
  width: fit-content;
  margin: 12px auto 8px;
  padding: 12px;
  border-radius: 12px;
  border: 1px solid #e3e6ea;
  background: #fff;
}
.preview-canvas {
  image-rendering: pixelated;
  image-rendering: crisp-edges;
}
.controls {
  margin-top: 12px;
}
.row { display: flex; align-items: center; justify-content: center; gap: 10px; margin: 8px 0; flex-wrap: wrap; }
.ml { margin-left: 8px; }
.value { color: #6b7280; font-size: 12px; }
.btn {
  padding: 8px 14px;
  border: 1px solid #e2e5ea;
  background: #fff;
  border-radius: 8px;
  cursor: pointer;
}
.btn:hover { background: #f5f7fa; }
label { color: #444; }
select, input[type="color"], input[type="range"] { cursor: pointer; }
</style>