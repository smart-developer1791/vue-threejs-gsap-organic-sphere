<template>
  <div class="relative w-full h-full bg-[#0a0a0f]">
    <!-- Three.js Canvas -->
    <ThreeScene 
      ref="threeScene"
      :config="sphereConfig"
      @fps-update="currentFps = $event"
    />
    
    <!-- Header Overlay -->
    <header class="absolute top-0 left-0 right-0 z-10 p-6 md:p-8">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-violet-500 to-pink-500 
                      flex items-center justify-center shadow-lg shadow-violet-500/25">
            <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 20 20">
              <path d="M10 2a8 8 0 100 16 8 8 0 000-16zm0 14a6 6 0 110-12 6 6 0 010 12z"/>
            </svg>
          </div>
          <div>
            <h1 class="text-lg font-semibold text-white">Organic Sphere</h1>
            <p class="text-xs text-white/50 font-mono">Vue + Three.js + GSAP</p>
          </div>
        </div>
        
        <!-- FPS Counter -->
        <div class="glass-card px-3 py-1.5 font-mono text-xs">
          <span class="text-white/50">FPS</span>
          <span class="ml-2 text-violet-400 font-medium">{{ currentFps }}</span>
        </div>
      </div>
    </header>
    
    <!-- Info Panel -->
    <aside class="absolute bottom-6 left-6 md:bottom-8 md:left-8 z-10 max-w-xs">
      <div class="glass-card p-5 space-y-4">
        <div>
          <h2 class="text-sm font-semibold text-white mb-1">Interactive Controls</h2>
          <p class="text-xs text-white/60 leading-relaxed">
            Move your mouse to interact with the sphere. 
            Use the control panel (top-right) to adjust parameters.
          </p>
        </div>
        
        <div class="flex flex-wrap gap-2">
          <span class="px-2 py-1 bg-violet-500/20 text-violet-300 text-xs rounded-lg font-mono">
            Three.js
          </span>
          <span class="px-2 py-1 bg-pink-500/20 text-pink-300 text-xs rounded-lg font-mono">
            GSAP
          </span>
          <span class="px-2 py-1 bg-emerald-500/20 text-emerald-300 text-xs rounded-lg font-mono">
            Vue 3
          </span>
          <span class="px-2 py-1 bg-amber-500/20 text-amber-300 text-xs rounded-lg font-mono">
            Simplex
          </span>
        </div>
        
        <!-- Quick Controls -->
        <div class="flex gap-2 pt-2 border-t border-white/10">
          <button 
            @click="toggleWireframe"
            :class="['glass-button flex-1 text-xs', sphereConfig.wireframe && 'bg-violet-500/30']"
          >
            {{ sphereConfig.wireframe ? 'Solid' : 'Wireframe' }}
          </button>
          <button 
            @click="randomizeColors"
            class="glass-button flex-1 text-xs"
          >
            Randomize
          </button>
        </div>
      </div>
    </aside>
    
    <!-- Decorative Elements -->
    <div class="absolute top-1/4 left-10 w-32 h-32 bg-violet-500/10 rounded-full 
                blur-3xl pointer-events-none animate-pulse-slow"></div>
    <div class="absolute bottom-1/4 right-10 w-40 h-40 bg-pink-500/10 rounded-full 
                blur-3xl pointer-events-none animate-pulse-slow delay-1000"></div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import ThreeScene from './components/ThreeScene.vue'

const threeScene = ref(null)
const currentFps = ref(60)

const sphereConfig = reactive({
  noiseSpeed: 0.3,
  noiseAmplitude: 0.3,
  wireframe: false,
  colorA: '#8b5cf6',
  colorB: '#ec4899',
  metalness: 0.3,
  roughness: 0.4,
  segments: 128
})

const toggleWireframe = () => {
  sphereConfig.wireframe = !sphereConfig.wireframe
}

const randomizeColors = () => {
  const hue1 = Math.random() * 360
  const hue2 = (hue1 + 30 + Math.random() * 60) % 360
  sphereConfig.colorA = `hsl(${hue1}, 70%, 60%)`
  sphereConfig.colorB = `hsl(${hue2}, 70%, 60%)`
}
</script>
