<template>
  <div class="generator">
    <div class="display-box">
      <canvas ref="canvasRef" :width="canvasSize" :height="canvasSize" class="preview-canvas"></canvas>
    </div>

    <div class="controls">
      <div class="row">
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

function generate() {
  // Choose palette and fill probability
  fgPalette.value = pickPalette()
  const prob = 0.52 // fill probability

  const half = Math.ceil(gridSize.value / 2)
  const cells = []
  for (let y = 0; y < gridSize.value; y++) {
    for (let x = 0; x < half; x++) {
      const fill = Math.random() < prob
      if (fill) {
        const color = fgPalette.value[Math.floor(Math.random() * fgPalette.value.length)]
        cells.push({ x, y, color })
        const mirrorX = gridSize.value - 1 - x
        if (mirrorX !== x) cells.push({ x: mirrorX, y, color })
      }
    }
  }
  filledCells.value = cells
  renderAll()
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