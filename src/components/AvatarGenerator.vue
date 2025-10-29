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
          <option value="plant">植物</option>
          <option value="object">物品</option>
          <option value="emoji">表情</option>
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

        <template v-if="styleType === 'human'">
          <label class="ml">性别：</label>
          <select v-model="humanGender" @change="generate">
            <option value="auto">随机</option>
            <option value="male">男性</option>
            <option value="female">女性</option>
          </select>
        </template>

        <template v-if="styleType === 'animal'">
          <label class="ml">动物种类：</label>
          <select v-model="animalSpecies" @change="generate">
            <option value="auto">自动</option>
            <option value="cat">猫</option>
            <option value="dog">狗</option>
            <option value="bear">熊</option>
            <option value="rabbit">兔</option>
            <option value="fox">狐</option>
            <option value="panda">熊猫</option>
            <option value="tiger">老虎</option>
            <option value="lion">狮子</option>
            <option value="wolf">狼</option>
            <option value="deer">鹿</option>
          </select>
        </template>

        <template v-if="styleType === 'plant'">
          <label class="ml">植物类型：</label>
          <select v-model="plantType" @change="generate">
            <option value="auto">自动</option>
            <option value="flower">花朵</option>
            <option value="tree">树木</option>
            <option value="cactus">仙人掌</option>
            <option value="mushroom">蘑菇</option>
            <option value="leaf">叶子</option>
          </select>
        </template>

        <template v-if="styleType === 'object'">
          <label class="ml">物品类型：</label>
          <select v-model="objectType" @change="generate">
            <option value="auto">自动</option>
            <option value="gem">宝石</option>
            <option value="food">食物</option>
            <option value="tool">工具</option>
            <option value="house">房屋</option>
            <option value="vehicle">交通工具</option>
          </select>
        </template>

        <template v-if="styleType === 'emoji'">
          <label class="ml">表情类型：</label>
          <select v-model="emojiType" @change="generate">
            <option value="auto">自动</option>
            <option value="happy">开心</option>
            <option value="sad">伤心</option>
            <option value="angry">愤怒</option>
            <option value="surprised">惊讶</option>
            <option value="love">爱心</option>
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
const styleType = ref('human') // 'human' | 'animal' | 'plant' | 'object' | 'emoji'
const seed = ref('')
const humanGender = ref('auto') // auto | male | female
const animalSpecies = ref('auto') // auto | cat | dog | bear | rabbit | fox | panda | tiger | lion | wolf | deer
const plantType = ref('auto') // auto | flower | tree | cactus | mushroom | leaf
const objectType = ref('auto') // auto | gem | food | tool | house | vehicle
const emojiType = ref('auto') // auto | happy | sad | angry | surprised | love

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

  // Determine gender
  const genderList = ['male', 'female']
  const gender = humanGender.value === 'auto' ? rndChoice(genderList) : humanGender.value

  filledCells.value = []

  // Face shape (slightly different by gender)
  const maleFaceShapes = ['round', 'square', 'diamond', 'long']
  const femaleFaceShapes = ['round', 'oval', 'heart', 'diamond']
  const faceShapes = gender === 'male' ? maleFaceShapes : femaleFaceShapes
  const faceShape = rndChoice(faceShapes)
  
  if (faceShape === 'round') fillCircleSym(cx, cy, r, skin)
  else if (faceShape === 'oval') fillEllipseSym(cx, cy, r, Math.floor(r * 1.2), skin)
  else if (faceShape === 'square') fillRectSym(Math.floor(cx - r), Math.floor(cy - r), Math.floor(r * 2), Math.floor(r * 2), skin)
  else if (faceShape === 'diamond') fillDiamondSym(cx, cy, r, skin)
  else if (faceShape === 'heart') fillEllipseSym(cx, cy + Math.floor(r * 0.1), Math.floor(r * 1.1), Math.floor(r * 1.0), skin)
  else fillEllipseSym(cx, cy, Math.floor(r * 0.9), Math.floor(r * 1.3), skin)

  // Hair styles (gender-specific)
  const maleHairStyles = ['short', 'buzz', 'side', 'bald', 'messy']
  const femaleHairStyles = ['long', 'bangs', 'curly', 'ponytail', 'bob']
  const hairStyles = gender === 'male' ? maleHairStyles : femaleHairStyles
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
          if (faceShape === 'heart') return (dx*dx)/((r*1.1)*(r*1.1)) + ((dy-Math.floor(r*0.1))*((dy-Math.floor(r*0.1))))/((r*1.0)*(r*1.0)) <= 1
          return (dx*dx)/((r*0.9)*(r*0.9)) + (dy*dy)/((r*1.3)*(r*1.3)) <= 1
        })()
        if (inside) {
          let density = 0.86
          if (hairStyle === 'buzz') density = 0.95
          else if (hairStyle === 'long' || hairStyle === 'curly') density = 0.92
          else if (hairStyle === 'ponytail') density = 0.88
          if (rnd() < density) pushCell(x, y, hair)
        }
      }
    }
    
    // Special hair features
    if (hairStyle === 'ponytail' && gender === 'female') {
      // Add ponytail at back
      const ponytailX = Math.floor(cx + r * 0.8)
      const ponytailY = Math.floor(cy)
      const ponytailH = Math.max(2, Math.floor(r * 0.6))
      fillRectSym(ponytailX, ponytailY, 2, ponytailH, hair)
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
  const speciesList = ['cat', 'dog', 'bear', 'rabbit', 'fox', 'panda', 'tiger', 'lion', 'wolf', 'deer']
  const species = animalSpecies.value === 'auto' ? rndChoice(speciesList) : animalSpecies.value
  const { fur, inner, dark } = randomFurPaletteFor(species)

  filledCells.value = []

  // Head shape per species
  if (species === 'bear' || species === 'panda') fillCircleSym(cx, cy, r, fur)
  else if (species === 'rabbit') fillEllipseSym(cx, cy, Math.floor(r * 0.95), Math.floor(r * 1.15), fur)
  else if (species === 'fox' || species === 'wolf') fillDiamondSym(cx, cy, r, fur)
  else if (species === 'lion') fillCircleSym(cx, cy, Math.floor(r * 1.1), fur)
  else if (species === 'deer') fillEllipseSym(cx, cy, Math.floor(r * 0.9), Math.floor(r * 1.2), fur)
  else if (species === 'tiger') fillEllipseSym(cx, cy, Math.floor(r * 1.05), Math.floor(r * 1.1), fur)
  else fillCircleSym(cx, cy, r, fur)

  // Ears per species
  if (species === 'cat' || species === 'fox' || species === 'tiger') {
    const earSize = Math.max(2, Math.floor(r * 0.35))
    const earY = Math.max(0, Math.floor(cy - r - 1))
    const earX = Math.floor(cx - r * 0.65)
    for (let i = 0; i < earSize; i++) {
      for (let j = 0; j <= i; j++) {
        pushCell(earX + j, earY + i, fur)
        if (rnd() < 0.7) pushCell(earX + j + 1, earY + i + 1, inner)
      }
    }
  } else if (species === 'dog' || species === 'wolf') {
    const earH = Math.max(2, Math.floor(r * 0.40))
    const earW = Math.max(1, Math.floor(r * 0.22))
    const earY = Math.floor(cy - r * 0.10)
    const earXLeft = Math.floor(cx - r - earW)
    fillRectSym(earXLeft, earY, earW, earH, fur)
  } else if (species === 'bear' || species === 'panda') {
    const er = Math.max(1, Math.floor(r * 0.25))
    fillCircleSym(Math.floor(cx - r * 0.55), Math.floor(cy - r * 0.80), er, fur)
    fillCircleSym(Math.floor(cx + r * 0.55), Math.floor(cy - r * 0.80), er, fur)
  } else if (species === 'rabbit') {
    const earH = Math.max(2, Math.floor(r * 0.90))
    const earW = Math.max(1, Math.floor(r * 0.18))
    const earY = Math.max(0, Math.floor(cy - r - earH * 0.2))
    const earXLeft = Math.floor(cx - r * 0.45)
    fillRectSym(earXLeft, earY, earW, earH, inner)
  } else if (species === 'lion') {
    // Lion mane
    const maneR = Math.floor(r * 1.3)
    for (let y = 0; y < G; y++) {
      for (let x = 0; x < Math.ceil(G / 2); x++) {
        const dx = (x + 0.5) - cx
        const dy = (y + 0.5) - cy
        const dist = Math.sqrt(dx*dx + dy*dy)
        if (dist > r && dist <= maneR && rnd() < 0.6) {
          pushCell(x, y, dark)
        }
      }
    }
    // Small round ears
    const er = Math.max(1, Math.floor(r * 0.20))
    fillCircleSym(Math.floor(cx - r * 0.60), Math.floor(cy - r * 0.85), er, fur)
    fillCircleSym(Math.floor(cx + r * 0.60), Math.floor(cy - r * 0.85), er, fur)
  } else if (species === 'deer') {
    // Antlers
    const antlerH = Math.max(2, Math.floor(r * 0.60))
    const antlerY = Math.max(0, Math.floor(cy - r - antlerH * 0.5))
    const antlerXLeft = Math.floor(cx - r * 0.40)
    fillRectSym(antlerXLeft, antlerY, 1, antlerH, dark)
    // Antler branches
    for (let i = 1; i < antlerH; i += 2) {
      fillRectSym(antlerXLeft - 1, antlerY + i, 2, 1, dark)
    }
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

function generatePlant() {
  const G = gridSize.value
  const cx = (G - 1) / 2
  const cy = (G - 1) / 2
  const r = Math.floor(G * (0.35 + rnd() * 0.08))
  
  const plantTypes = ['flower', 'tree', 'cactus', 'mushroom', 'leaf']
  const plant = plantType.value === 'auto' ? rndChoice(plantTypes) : plantType.value
  const { primary, secondary, accent } = randomPlantPalette(plant)
  
  filledCells.value = []
  
  if (plant === 'flower') {
    // Flower center
    fillCircleSym(cx, cy, Math.floor(r * 0.3), accent)
    // Petals
    const petalCount = 5 + Math.floor(rnd() * 3)
    for (let i = 0; i < petalCount; i++) {
      const angle = (i / petalCount) * Math.PI * 2
      const px = cx + Math.cos(angle) * r * 0.6
      const py = cy + Math.sin(angle) * r * 0.6
      fillCircleSym(Math.floor(px), Math.floor(py), Math.floor(r * 0.25), primary)
    }
    // Stem
    const stemH = Math.floor(G * 0.4)
    fillRectSym(Math.floor(cx), Math.floor(cy + r * 0.5), 2, stemH, secondary)
  } else if (plant === 'tree') {
    // Trunk
    const trunkW = Math.max(2, Math.floor(r * 0.3))
    const trunkH = Math.floor(G * 0.4)
    fillRectSym(Math.floor(cx - trunkW/2), Math.floor(cy + r * 0.2), trunkW, trunkH, secondary)
    // Crown
    fillCircleSym(cx, cy - Math.floor(r * 0.2), r, primary)
  } else if (plant === 'cactus') {
    // Main body
    const cactusW = Math.max(3, Math.floor(r * 0.6))
    const cactusH = Math.floor(G * 0.7)
    fillRectSym(Math.floor(cx - cactusW/2), Math.floor(cy - cactusH/2), cactusW, cactusH, primary)
    // Arms
    const armW = Math.max(2, Math.floor(cactusW * 0.7))
    const armH = Math.floor(cactusH * 0.4)
    fillRectSym(Math.floor(cx - cactusW/2 - armW), Math.floor(cy - armH/2), armW, armH, primary)
    fillRectSym(Math.floor(cx + cactusW/2), Math.floor(cy - armH/2), armW, armH, primary)
    // Spikes
    for (let i = 0; i < cactusH; i += 3) {
      pushCell(Math.floor(cx - cactusW/2 - 1), Math.floor(cy - cactusH/2 + i), accent)
      pushCell(Math.floor(cx + cactusW/2 + 1), Math.floor(cy - cactusH/2 + i), accent)
    }
  } else if (plant === 'mushroom') {
    // Cap
    fillEllipseSym(cx, cy - Math.floor(r * 0.3), r, Math.floor(r * 0.6), primary)
    // Spots
    for (let i = 0; i < 5; i++) {
      const spotX = cx + (rnd() - 0.5) * r * 1.5
      const spotY = cy - Math.floor(r * 0.3) + (rnd() - 0.5) * r * 0.8
      fillCircleSym(Math.floor(spotX), Math.floor(spotY), Math.max(1, Math.floor(r * 0.15)), accent)
    }
    // Stem
    const stemW = Math.max(2, Math.floor(r * 0.4))
    const stemH = Math.floor(r * 0.8)
    fillRectSym(Math.floor(cx - stemW/2), Math.floor(cy), stemW, stemH, secondary)
  } else if (plant === 'leaf') {
    // Leaf shape
    fillEllipseSym(cx, cy, Math.floor(r * 0.8), r, primary)
    // Veins
    fillRectSym(Math.floor(cx), Math.floor(cy - r), 1, Math.floor(r * 2), secondary)
    for (let i = 1; i <= 3; i++) {
      const veinY = cy - r + (i * r * 2 / 4)
      const veinW = Math.floor(r * 0.6 / i)
      fillRectSym(Math.floor(cx - veinW), Math.floor(veinY), veinW, 1, secondary)
      fillRectSym(Math.floor(cx + 1), Math.floor(veinY), veinW, 1, secondary)
    }
  }
}

function generateObject() {
  const G = gridSize.value
  const cx = (G - 1) / 2
  const cy = (G - 1) / 2
  const r = Math.floor(G * (0.35 + rnd() * 0.08))
  
  const objectTypes = ['gem', 'food', 'tool', 'house', 'vehicle']
  const obj = objectType.value === 'auto' ? rndChoice(objectTypes) : objectType.value
  const { primary, secondary, accent } = randomObjectPalette(obj)
  
  filledCells.value = []
  
  if (obj === 'gem') {
    // Diamond shape
    fillDiamondSym(cx, cy, r, primary)
    // Facets
    fillDiamondSym(cx, cy, Math.floor(r * 0.7), secondary)
    fillDiamondSym(cx, cy, Math.floor(r * 0.4), accent)
  } else if (obj === 'food') {
    const foods = ['apple', 'cake', 'pizza']
    const food = rndChoice(foods)
    if (food === 'apple') {
      fillCircleSym(cx, cy, r, primary)
      // Stem
      fillRectSym(Math.floor(cx), Math.floor(cy - r), 1, 2, secondary)
      // Leaf
      fillRectSym(Math.floor(cx + 1), Math.floor(cy - r), 2, 1, accent)
    } else if (food === 'cake') {
      // Base
      fillRectSym(Math.floor(cx - r), Math.floor(cy), Math.floor(r * 2), Math.floor(r * 0.8), primary)
      // Frosting
      fillRectSym(Math.floor(cx - r), Math.floor(cy - Math.floor(r * 0.3)), Math.floor(r * 2), Math.floor(r * 0.3), secondary)
      // Cherry
      fillCircleSym(cx, cy - Math.floor(r * 0.5), 1, accent)
    } else { // pizza
      fillCircleSym(cx, cy, r, primary)
      // Toppings
      for (let i = 0; i < 4; i++) {
        const toppingX = cx + (rnd() - 0.5) * r * 1.2
        const toppingY = cy + (rnd() - 0.5) * r * 1.2
        fillCircleSym(Math.floor(toppingX), Math.floor(toppingY), 1, secondary)
      }
    }
  } else if (obj === 'tool') {
    const tools = ['hammer', 'wrench', 'screwdriver']
    const tool = rndChoice(tools)
    if (tool === 'hammer') {
      // Handle
      fillRectSym(Math.floor(cx), Math.floor(cy), 2, Math.floor(r * 1.5), secondary)
      // Head
      fillRectSym(Math.floor(cx - r * 0.5), Math.floor(cy - r * 0.5), Math.floor(r), Math.floor(r * 0.6), primary)
    } else if (tool === 'wrench') {
      // Handle
      fillRectSym(Math.floor(cx), Math.floor(cy + r * 0.3), 2, Math.floor(r), secondary)
      // Head
      fillCircleSym(cx, cy - Math.floor(r * 0.3), Math.floor(r * 0.5), primary)
    } else { // screwdriver
      // Handle
      fillRectSym(Math.floor(cx), Math.floor(cy + r * 0.2), 3, Math.floor(r * 0.8), secondary)
      // Shaft
      fillRectSym(Math.floor(cx + 1), Math.floor(cy - r * 0.5), 1, Math.floor(r * 0.7), primary)
    }
  } else if (obj === 'house') {
    // Base
    fillRectSym(Math.floor(cx - r), Math.floor(cy), Math.floor(r * 2), Math.floor(r), primary)
    // Roof
    for (let i = 0; i < r; i++) {
      fillRectSym(Math.floor(cx - r + i), Math.floor(cy - i), Math.floor((r - i) * 2), 1, secondary)
    }
    // Door
    fillRectSym(Math.floor(cx - 1), Math.floor(cy + Math.floor(r * 0.3)), 2, Math.floor(r * 0.7), accent)
    // Window
    fillRectSym(Math.floor(cx + r * 0.3), Math.floor(cy + Math.floor(r * 0.1)), 2, 2, accent)
  } else if (obj === 'vehicle') {
    const vehicles = ['car', 'plane', 'boat']
    const vehicle = rndChoice(vehicles)
    if (vehicle === 'car') {
      // Body
      fillRectSym(Math.floor(cx - r), Math.floor(cy), Math.floor(r * 2), Math.floor(r * 0.6), primary)
      // Wheels
      fillCircleSym(Math.floor(cx - r * 0.6), Math.floor(cy + r * 0.6), Math.floor(r * 0.3), secondary)
      fillCircleSym(Math.floor(cx + r * 0.6), Math.floor(cy + r * 0.6), Math.floor(r * 0.3), secondary)
      // Windows
      fillRectSym(Math.floor(cx - r * 0.5), Math.floor(cy - Math.floor(r * 0.3)), Math.floor(r), Math.floor(r * 0.3), accent)
    } else if (vehicle === 'plane') {
      // Body
      fillEllipseSym(cx, cy, Math.floor(r * 1.2), Math.floor(r * 0.4), primary)
      // Wings
      fillRectSym(Math.floor(cx - r * 1.5), Math.floor(cy), Math.floor(r * 3), Math.floor(r * 0.2), secondary)
      // Tail
      fillRectSym(Math.floor(cx + r * 0.8), Math.floor(cy - r * 0.5), Math.floor(r * 0.4), Math.floor(r), secondary)
    } else { // boat
      // Hull
      fillEllipseSym(cx, cy + Math.floor(r * 0.3), Math.floor(r * 1.2), Math.floor(r * 0.5), primary)
      // Mast
      fillRectSym(Math.floor(cx), Math.floor(cy - r), 1, Math.floor(r * 1.3), secondary)
      // Sail
      fillRectSym(Math.floor(cx + 1), Math.floor(cy - r * 0.8), Math.floor(r * 0.6), Math.floor(r * 0.8), accent)
    }
  }
}

function generateEmoji() {
  const G = gridSize.value
  const cx = (G - 1) / 2
  const cy = (G - 1) / 2
  const r = Math.floor(G * (0.40 + rnd() * 0.05))
  
  const emojiTypes = ['happy', 'sad', 'angry', 'surprised', 'love']
  const emoji = emojiType.value === 'auto' ? rndChoice(emojiTypes) : emojiType.value
  const { face, accent, feature } = randomEmojiPalette(emoji)
  
  filledCells.value = []
  
  // Base face
  fillCircleSym(cx, cy, r, face)
  
  // Eyes
  const eyeY = Math.floor(cy - r * 0.25)
  const eyeGap = Math.max(2, Math.floor(r * 0.4))
  const leftEyeX = Math.floor(cx - eyeGap)
  
  if (emoji === 'happy') {
    // Smiling eyes
    fillRectSym(leftEyeX, eyeY, 2, 1, feature)
    fillRectSym(leftEyeX, eyeY + 1, 1, 1, feature)
    // Smile
    const mouthY = Math.floor(cy + r * 0.2)
    fillRectSym(Math.floor(cx - r * 0.3), mouthY, Math.floor(r * 0.6), 1, feature)
    fillRectSym(Math.floor(cx - r * 0.2), mouthY + 1, Math.floor(r * 0.4), 1, feature)
  } else if (emoji === 'sad') {
    // Sad eyes
    fillRectSym(leftEyeX, eyeY, 2, 2, feature)
    // Frown
    const mouthY = Math.floor(cy + r * 0.3)
    fillRectSym(Math.floor(cx - r * 0.2), mouthY, Math.floor(r * 0.4), 1, feature)
    fillRectSym(Math.floor(cx - r * 0.3), mouthY - 1, Math.floor(r * 0.6), 1, feature)
    // Tear
    fillRectSym(Math.floor(cx - eyeGap - 1), eyeY + 3, 1, 3, accent)
  } else if (emoji === 'angry') {
    // Angry eyes
    fillRectSym(leftEyeX, eyeY, 2, 2, feature)
    // Angry brows
    fillRectSym(leftEyeX - 1, eyeY - 1, 3, 1, feature)
    // Angry mouth
    const mouthY = Math.floor(cy + r * 0.3)
    fillRectSym(Math.floor(cx - r * 0.2), mouthY, Math.floor(r * 0.4), 2, feature)
  } else if (emoji === 'surprised') {
    // Wide eyes
    fillCircleSym(Math.floor(cx - eyeGap), eyeY, 2, feature)
    fillCircleSym(Math.floor(cx + eyeGap), eyeY, 2, feature)
    // Open mouth
    const mouthY = Math.floor(cy + r * 0.2)
    fillCircleSym(cx, mouthY, Math.floor(r * 0.15), feature)
  } else if (emoji === 'love') {
    // Heart eyes
    fillDiamondSym(Math.floor(cx - eyeGap), eyeY, 2, accent)
    fillDiamondSym(Math.floor(cx + eyeGap), eyeY, 2, accent)
    // Kiss mouth
    const mouthY = Math.floor(cy + r * 0.2)
    fillCircleSym(cx, mouthY, Math.floor(r * 0.12), feature)
  }
}

function generate() {
  updateRng()
  if (styleType.value === 'human') {
    generateHuman()
  } else if (styleType.value === 'animal') {
    generateAnimal()
  } else if (styleType.value === 'plant') {
    generatePlant()
  } else if (styleType.value === 'object') {
    generateObject()
  } else if (styleType.value === 'emoji') {
    generateEmoji()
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

function randomPlantPalette(plant) {
  const palettes = {
    flower: [
      { primary: '#FF69B4', secondary: '#228B22', accent: '#FFD700' },
      { primary: '#FF6347', secondary: '#32CD32', accent: '#FFFF00' },
      { primary: '#9370DB', secondary: '#006400', accent: '#FFA500' },
      { primary: '#FF1493', secondary: '#228B22', accent: '#FFFFFF' }
    ],
    tree: [
      { primary: '#228B22', secondary: '#8B4513', accent: '#32CD32' },
      { primary: '#006400', secondary: '#A0522D', accent: '#90EE90' },
      { primary: '#2E8B57', secondary: '#D2691E', accent: '#98FB98' }
    ],
    cactus: [
      { primary: '#228B22', secondary: '#8B4513', accent: '#FFFF00' },
      { primary: '#32CD32', secondary: '#A0522D', accent: '#FF69B4' },
      { primary: '#006400', secondary: '#D2691E', accent: '#FF6347' }
    ],
    mushroom: [
      { primary: '#FF6347', secondary: '#F5F5DC', accent: '#FFFFFF' },
      { primary: '#8B4513', secondary: '#F5DEB3', accent: '#FFD700' },
      { primary: '#DC143C', secondary: '#FFFAF0', accent: '#FFFF00' }
    ],
    leaf: [
      { primary: '#228B22', secondary: '#006400', accent: '#90EE90' },
      { primary: '#32CD32', secondary: '#2E8B57', accent: '#98FB98' },
      { primary: '#9ACD32', secondary: '#556B2F', accent: '#ADFF2F' }
    ]
  }
  
  const plantPalettes = palettes[plant] || palettes.flower
  return rndChoice(plantPalettes)
}

function randomObjectPalette(obj) {
  const palettes = {
    gem: [
      { primary: '#FF1493', secondary: '#9370DB', accent: '#FFFFFF' },
      { primary: '#00CED1', secondary: '#4169E1', accent: '#E0FFFF' },
      { primary: '#FFD700', secondary: '#FF8C00', accent: '#FFFACD' },
      { primary: '#32CD32', secondary: '#228B22', accent: '#F0FFF0' }
    ],
    food: [
      { primary: '#FF6347', secondary: '#228B22', accent: '#FFFF00' },
      { primary: '#D2691E', secondary: '#FFB6C1', accent: '#FF0000' },
      { primary: '#FFD700', secondary: '#FF4500', accent: '#8B4513' }
    ],
    tool: [
      { primary: '#696969', secondary: '#8B4513', accent: '#FF6347' },
      { primary: '#2F4F4F', secondary: '#D2691E', accent: '#FFD700' },
      { primary: '#708090', secondary: '#A0522D', accent: '#FF4500' }
    ],
    house: [
      { primary: '#8B4513', secondary: '#FF6347', accent: '#FFD700' },
      { primary: '#A0522D', secondary: '#4169E1', accent: '#FFFF00' },
      { primary: '#D2691E', secondary: '#228B22', accent: '#FF69B4' }
    ],
    vehicle: [
      { primary: '#FF6347', secondary: '#000000', accent: '#FFFFFF' },
      { primary: '#4169E1', secondary: '#696969', accent: '#FFD700' },
      { primary: '#32CD32', secondary: '#2F4F4F', accent: '#FF1493' }
    ]
  }
  
  const objectPalettes = palettes[obj] || palettes.gem
  return rndChoice(objectPalettes)
}

function randomEmojiPalette(emoji) {
  const palettes = {
    happy: [
      { face: '#FFD700', accent: '#FF69B4', feature: '#000000' },
      { face: '#FFFF00', accent: '#FF1493', feature: '#2F4F4F' }
    ],
    sad: [
      { face: '#87CEEB', accent: '#4169E1', feature: '#000000' },
      { face: '#B0C4DE', accent: '#6495ED', feature: '#2F4F4F' }
    ],
    angry: [
      { face: '#FF6347', accent: '#DC143C', feature: '#000000' },
      { face: '#FF4500', accent: '#8B0000', feature: '#FFFFFF' }
    ],
    surprised: [
      { face: '#FFE4B5', accent: '#FF8C00', feature: '#000000' },
      { face: '#F5DEB3', accent: '#DAA520', feature: '#2F4F4F' }
    ],
    love: [
      { face: '#FFB6C1', accent: '#FF1493', feature: '#8B0000' },
      { face: '#FFC0CB', accent: '#DC143C', feature: '#000000' }
    ]
  }
  
  const emojiPalettes = palettes[emoji] || palettes.happy
  return rndChoice(emojiPalettes)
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