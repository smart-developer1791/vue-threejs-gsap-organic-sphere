<template>
  <div ref="containerRef" class="w-full h-full"></div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'
import * as THREE from 'three'
import { gsap } from 'gsap'
import { createNoise3D } from 'simplex-noise'
import GUI from 'lil-gui'

const props = defineProps({
  config: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['fps-update'])

const containerRef = ref(null)

let scene, camera, renderer, sphere, gui
let animationId = null
let clock = new THREE.Clock()
let noise3D = createNoise3D()
let originalPositions = null
let mouse = { x: 0, y: 0, targetX: 0, targetY: 0 }

// FPS calculation
let frameCount = 0
let lastTime = performance.now()

const initScene = () => {
  const container = containerRef.value
  const width = container.clientWidth
  const height = container.clientHeight

  // Scene
  scene = new THREE.Scene()
  scene.fog = new THREE.Fog(0x0a0a0f, 5, 15)

  // Camera
  camera = new THREE.PerspectiveCamera(75, width / height, 0.1, 100)
  camera.position.z = 4

  // Renderer
  renderer = new THREE.WebGLRenderer({ 
    antialias: true, 
    alpha: true,
    powerPreference: 'high-performance'
  })
  renderer.setSize(width, height)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.toneMapping = THREE.ACESFilmicToneMapping
  renderer.toneMappingExposure = 1.2
  container.appendChild(renderer.domElement)

  // Sphere Geometry
  const geometry = new THREE.IcosahedronGeometry(1.5, props.config.segments / 8)
  originalPositions = geometry.attributes.position.array.slice()

  // Material
  const material = new THREE.MeshStandardMaterial({
    color: new THREE.Color(props.config.colorA),
    emissive: new THREE.Color(props.config.colorB).multiplyScalar(0.1),
    metalness: props.config.metalness,
    roughness: props.config.roughness,
    wireframe: props.config.wireframe,
    flatShading: true
  })

  sphere = new THREE.Mesh(geometry, material)
  scene.add(sphere)

  // Lights
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.3)
  scene.add(ambientLight)

  const pointLight1 = new THREE.PointLight(props.config.colorA, 2, 10)
  pointLight1.position.set(3, 3, 3)
  scene.add(pointLight1)

  const pointLight2 = new THREE.PointLight(props.config.colorB, 2, 10)
  pointLight2.position.set(-3, -3, 3)
  scene.add(pointLight2)

  const pointLight3 = new THREE.PointLight(0xffffff, 0.5, 10)
  pointLight3.position.set(0, 5, 0)
  scene.add(pointLight3)

  // Initial animation
  gsap.from(sphere.scale, {
    x: 0,
    y: 0,
    z: 0,
    duration: 1.5,
    ease: 'elastic.out(1, 0.5)'
  })

  gsap.from(camera.position, {
    z: 10,
    duration: 2,
    ease: 'power3.out'
  })
}

const initGUI = () => {
  gui = new GUI({ title: '⚙️ Controls', width: 280 })
  
  const noiseFolder = gui.addFolder('Noise')
  noiseFolder.add(props.config, 'noiseSpeed', 0.05, 1, 0.01).name('Speed')
  noiseFolder.add(props.config, 'noiseAmplitude', 0.1, 1, 0.01).name('Amplitude')
  
  const materialFolder = gui.addFolder('Material')
  materialFolder.addColor(props.config, 'colorA').name('Primary').onChange(updateColors)
  materialFolder.addColor(props.config, 'colorB').name('Secondary').onChange(updateColors)
  materialFolder.add(props.config, 'metalness', 0, 1, 0.01).name('Metalness').onChange(updateMaterial)
  materialFolder.add(props.config, 'roughness', 0, 1, 0.01).name('Roughness').onChange(updateMaterial)
  materialFolder.add(props.config, 'wireframe').name('Wireframe').onChange(updateMaterial)
  
  gui.close()
}

const updateColors = () => {
  if (!sphere) return
  sphere.material.color.set(props.config.colorA)
  sphere.material.emissive.set(props.config.colorB).multiplyScalar(0.1)
  
  // Update lights
  scene.children.forEach(child => {
    if (child instanceof THREE.PointLight) {
      if (child.position.x > 0) {
        child.color.set(props.config.colorA)
      } else if (child.position.x < 0) {
        child.color.set(props.config.colorB)
      }
    }
  })
}

const updateMaterial = () => {
  if (!sphere) return
  sphere.material.metalness = props.config.metalness
  sphere.material.roughness = props.config.roughness
  sphere.material.wireframe = props.config.wireframe
}

const updateGeometry = (time) => {
  if (!sphere || !originalPositions) return

  const positions = sphere.geometry.attributes.position.array
  const { noiseSpeed, noiseAmplitude } = props.config

  for (let i = 0; i < positions.length; i += 3) {
    const ox = originalPositions[i]
    const oy = originalPositions[i + 1]
    const oz = originalPositions[i + 2]

    const noiseValue = noise3D(
      ox * 1.5 + time * noiseSpeed,
      oy * 1.5 + time * noiseSpeed,
      oz * 1.5 + time * noiseSpeed
    )

    const displacement = 1 + noiseValue * noiseAmplitude

    positions[i] = ox * displacement
    positions[i + 1] = oy * displacement
    positions[i + 2] = oz * displacement
  }

  sphere.geometry.attributes.position.needsUpdate = true
  sphere.geometry.computeVertexNormals()
}

const animate = () => {
  animationId = requestAnimationFrame(animate)

  const elapsedTime = clock.getElapsedTime()

  // Smooth mouse following
  mouse.x += (mouse.targetX - mouse.x) * 0.05
  mouse.y += (mouse.targetY - mouse.y) * 0.05

  // Update geometry with noise
  updateGeometry(elapsedTime)

  // Rotate sphere based on mouse
  if (sphere) {
    sphere.rotation.x = mouse.y * 0.5
    sphere.rotation.y = mouse.x * 0.5 + elapsedTime * 0.1
  }

  // FPS calculation
  frameCount++
  const currentTime = performance.now()
  if (currentTime - lastTime >= 1000) {
    emit('fps-update', frameCount)
    frameCount = 0
    lastTime = currentTime
  }

  renderer.render(scene, camera)
}

const onMouseMove = (event) => {
  mouse.targetX = (event.clientX / window.innerWidth) * 2 - 1
  mouse.targetY = -(event.clientY / window.innerHeight) * 2 + 1
}

const onTouchMove = (event) => {
  if (event.touches.length > 0) {
    mouse.targetX = (event.touches[0].clientX / window.innerWidth) * 2 - 1
    mouse.targetY = -(event.touches[0].clientY / window.innerHeight) * 2 + 1
  }
}

const onResize = () => {
  const container = containerRef.value
  if (!container) return

  const width = container.clientWidth
  const height = container.clientHeight

  camera.aspect = width / height
  camera.updateProjectionMatrix()

  renderer.setSize(width, height)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
}

// Watchers
watch(() => props.config.wireframe, updateMaterial)
watch(() => props.config.colorA, updateColors)
watch(() => props.config.colorB, updateColors)

onMounted(() => {
  initScene()
  initGUI()
  animate()

  window.addEventListener('mousemove', onMouseMove)
  window.addEventListener('touchmove', onTouchMove)
  window.addEventListener('resize', onResize)
})

onUnmounted(() => {
  if (animationId) cancelAnimationFrame(animationId)
  if (gui) gui.destroy()
  if (renderer) {
    renderer.dispose()
    containerRef.value?.removeChild(renderer.domElement)
  }

  window.removeEventListener('mousemove', onMouseMove)
  window.removeEventListener('touchmove', onTouchMove)
  window.removeEventListener('resize', onResize)
})
</script>
