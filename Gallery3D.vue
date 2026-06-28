<template>
  <div class="gallery-container">
    <div ref="canvasContainer" class="canvas-container"></div>
    
    <!-- 卡片遮罩 -->
    <transition name="fade">
      <div v-if="activeCard" class="card-overlay" @click="closeCard"></div>
    </transition>
    
    <!-- 信息卡片 -->
    <transition name="card-pop">
      <div v-if="activeCard" class="info-card" :style="cardStyle">
        <button class="close-btn" @click.stop="closeCard">
          <span class="close-icon">×</span>
        </button>
        <div class="card-icon">
          <span>✨</span>
        </div>
        <div class="card-content">
          <h3>{{ activeCard.title }}</h3>
          <div class="card-divider"></div>
          <p>{{ activeCard.description }}</p>
          <div class="card-actions">
            <a v-if="activeCard.url" :href="activeCard.url" target="_blank" class="card-link">
              <span class="link-icon">🔗</span>
              查看详情
            </a>
            <button class="card-close-btn" @click="closeCard">
              关闭
            </button>
          </div>
        </div>
      </div>
    </transition>
    
    <!-- 控制面板 -->
    <div class="control-panel">
      <h2>软糖梦境展厅</h2>
      <p>拖拽旋转 | 悬停弹跳 | 点击查看详情</p>
      <button @click="toggleAutoRotate" class="control-btn">
        {{ isAutoRotating ? '[暂停] 暂停环绕' : '[播放] 开始环绕' }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const canvasContainer = ref(null)
const activeCard = ref(null)
const isAutoRotating = ref(true)
let scene, camera, renderer, controls
let exhibits = []
let animationId
let raycaster, mouse

// 马卡龙色系配置 - 饱和度中等，柔和温暖
const macaronColors = {
  pink: 0xFFB5BA,
  yellow: 0xFFE4B8,
  mint: 0xA7F0C4,
  lavender: 0xC9B8FF,
  cream: 0xFFF8D7,
  peach: 0xFFCBA4
}

// 展品数据 - 可配置URL
const exhibitData = [
  {
    position: [-2.5, 0.5, 1],
    color: macaronColors.pink,
    geometry: 'sphere',
    scale: 0.8,
    title: '梦幻泡泡',
    description: '一个柔软的粉色泡泡球，轻盈地漂浮在空间中。',
    url: 'https://example.com/bubble'
  },
  {
    position: [2, 0.8, -1],
    color: macaronColors.yellow,
    geometry: 'cube',
    scale: 0.6,
    title: '奶黄方块',
    description: '温暖的奶黄色方块，像是刚出炉的软糖。',
    url: 'https://example.com/candy'
  },
  {
    position: [0, 0.6, 2],
    color: macaronColors.mint,
    geometry: 'torus',
    scale: 0.7,
    title: '薄荷圆环',
    description: '清新爽口的薄荷绿圆环，带来凉爽的感觉。',
    url: 'https://example.com/ring'
  },
  {
    position: [-1.5, 0.4, -2],
    color: macaronColors.lavender,
    geometry: 'dodecahedron',
    scale: 0.5,
    title: '薰衣草晶球',
    description: '神秘的紫色十二面体，散发着淡淡的香味。',
    url: 'https://example.com/crystal'
  },
  {
    position: [2.5, 0.7, 2],
    color: macaronColors.peach,
    geometry: 'cone',
    scale: 0.65,
    title: '蜜桃甜筒',
    description: '可爱的桃色圆锥，像美味的冰淇淋甜筒。',
    url: 'https://example.com/cone'
  },
  {
    position: [0.5, 0.3, -0.5],
    color: macaronColors.cream,
    geometry: 'octahedron',
    scale: 0.55,
    title: '奶油星星',
    description: '小巧可爱的奶油色八面体，像一颗闪亮的星星。',
    url: 'https://example.com/star'
  }
]

// 信息卡片样式
const cardStyle = computed(() => ({
  '--card-color': `#${activeCard.value?.color?.toString(16).padStart(6, '0') || 'ffb3ba'}`
}))

// 初始化场景
const initScene = () => {
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0xFFF5EE)
  scene.fog = new THREE.FogExp2(0xFFF5EE, 0.03)

  // 创建相机
  camera = new THREE.PerspectiveCamera(
    50,
    canvasContainer.value.clientWidth / canvasContainer.value.clientHeight,
    0.1,
    100
  )
  camera.position.set(0, 4, 10)
  camera.lookAt(0, 0, 0)

  // 创建渲染器 - 柔和效果
  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(canvasContainer.value.clientWidth, canvasContainer.value.clientHeight)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.shadowMap.enabled = true
  renderer.shadowMap.type = THREE.PCFSoftShadowMap
  renderer.toneMapping = THREE.ACESFilmicToneMapping
  renderer.toneMappingExposure = 1.2
  canvasContainer.value.appendChild(renderer.domElement)

  // 添加控制器
  controls = new THREE.OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.08
  controls.maxPolarAngle = Math.PI / 2.2
  controls.minDistance = 5
  controls.maxDistance = 20
  controls.autoRotate = true
  controls.autoRotateSpeed = 0.5

  // 添加柔和灯光
  addSoftLights()

  // 创建柔和地面
  createSoftFloor()

  // 创建展品
  createExhibits()

  // 设置射线检测
  raycaster = new THREE.Raycaster()
  mouse = new THREE.Vector2()

  // 添加事件监听
  window.addEventListener('resize', onWindowResize)
  renderer.domElement.addEventListener('mousemove', onMouseMove)
  renderer.domElement.addEventListener('click', onClick)
}

// 添加柔和灯光 - 马卡龙风格
const addSoftLights = () => {
  // 柔和的环境光
  const ambientLight = new THREE.AmbientLight(0xfff5eb, 0.9)
  scene.add(ambientLight)

  // 主方向光 - 温暖柔和
  const mainLight = new THREE.DirectionalLight(0xfff0e0, 0.6)
  mainLight.position.set(5, 10, 5)
  mainLight.castShadow = true
  mainLight.shadow.mapSize.width = 1024
  mainLight.shadow.mapSize.height = 1024
  mainLight.shadow.camera.near = 0.5
  mainLight.shadow.camera.far = 30
  mainLight.shadow.camera.left = -10
  mainLight.shadow.camera.right = 10
  mainLight.shadow.camera.top = 10
  mainLight.shadow.camera.bottom = -10
  mainLight.shadow.radius = 4
  scene.add(mainLight)

  // 柔和补光
  const fillLight = new THREE.DirectionalLight(0xe8f4ff, 0.3)
  fillLight.position.set(-5, 5, -5)
  scene.add(fillLight)

  // 顶部点光源
  const topLight = new THREE.PointLight(0xfff5e6, 0.4, 25)
  topLight.position.set(0, 8, 0)
  scene.add(topLight)
}

// 创建柔和地面
const createSoftFloor = () => {
  // 创建渐变纹理地面
  const canvas = document.createElement('canvas')
  canvas.width = 512
  canvas.height = 512
  const ctx = canvas.getContext('2d')
  
  // 创建柔和渐变 - 温暖奶白色调
  const gradient = ctx.createRadialGradient(256, 256, 0, 256, 256, 256)
  gradient.addColorStop(0, '#FFFDF8')
  gradient.addColorStop(0.5, '#FFFAF0')
  gradient.addColorStop(1, '#FFEDE0')
  ctx.fillStyle = gradient
  ctx.fillRect(0, 0, 512, 512)
  
  // 添加柔和网格
  ctx.strokeStyle = 'rgba(255, 200, 180, 0.25)'
  ctx.lineWidth = 1
  for (let i = 0; i <= 16; i++) {
    ctx.beginPath()
    ctx.moveTo(i * 32, 0)
    ctx.lineTo(i * 32, 512)
    ctx.stroke()
    ctx.beginPath()
    ctx.moveTo(0, i * 32)
    ctx.lineTo(512, i * 32)
    ctx.stroke()
  }
  
  const texture = new THREE.CanvasTexture(canvas)
  texture.wrapS = THREE.RepeatWrapping
  texture.wrapT = THREE.RepeatWrapping
  texture.repeat.set(3, 3)
  
  const floorGeometry = new THREE.PlaneGeometry(25, 25)
  const floorMaterial = new THREE.MeshStandardMaterial({
    map: texture,
    roughness: 0.75,
    metalness: 0.05
  })
  const floor = new THREE.Mesh(floorGeometry, floorMaterial)
  floor.rotation.x = -Math.PI / 2
  floor.receiveShadow = true
  scene.add(floor)
}

// 创建马卡龙展品
const createExhibits = () => {
  exhibitData.forEach((data, index) => {
    const exhibitGroup = new THREE.Group()
    exhibitGroup.position.set(...data.position)

    // 柔和的展台底座
    const platformGeometry = new THREE.CylinderGeometry(0.6, 0.7, 0.15, 32)
    const platformMaterial = new THREE.MeshStandardMaterial({
      color: 0xffffff,
      roughness: 0.6,
      metalness: 0.1,
      transparent: true,
      opacity: 0.8
    })
    const platform = new THREE.Mesh(platformGeometry, platformMaterial)
    platform.position.y = 0.075
    platform.receiveShadow = true
    exhibitGroup.add(platform)

    // 创建展品几何体 - 软糯质感
    let exhibitGeometry
    switch(data.geometry) {
      case 'sphere':
        exhibitGeometry = new THREE.SphereGeometry(0.5, 32, 32)
        break
      case 'cube':
        exhibitGeometry = new THREE.BoxGeometry(0.7, 0.7, 0.7)
        break
      case 'torus':
        exhibitGeometry = new THREE.TorusGeometry(0.35, 0.12, 16, 50)
        break
      case 'dodecahedron':
        exhibitGeometry = new THREE.DodecahedronGeometry(0.4)
        break
      case 'cone':
        exhibitGeometry = new THREE.ConeGeometry(0.35, 0.7, 32)
        break
      case 'octahedron':
        exhibitGeometry = new THREE.OctahedronGeometry(0.4)
        break
      default:
        exhibitGeometry = new THREE.SphereGeometry(0.5, 32, 32)
    }

    // 软糯材质 - 高粗糙度，营造软糖质感
    const exhibitMaterial = new THREE.MeshStandardMaterial({
      color: data.color,
      roughness: 0.7,
      metalness: 0.08,
      emissive: data.color,
      emissiveIntensity: 0.06
    })
    const exhibit = new THREE.Mesh(exhibitGeometry, exhibitMaterial)
    exhibit.position.y = data.scale * 0.5 + 0.2
    exhibit.castShadow = true
    exhibit.receiveShadow = true
    
    // 展品数据
    exhibit.userData = {
      originalScale: data.scale,
      targetScale: data.scale,
      currentScale: data.scale,
      isHovered: false,
      isAnimating: false,
      bounceOffset: 0,
      bounceSpeed: 2 + Math.random(),
      bounceAmount: 0.08,
      title: data.title,
      description: data.description,
      url: data.url,
      color: data.color,
      index: index
    }
    
    exhibit.scale.set(data.scale, data.scale, data.scale)
    exhibitGroup.add(exhibit)

    // 添加柔和光晕
    const glowGeometry = new THREE.SphereGeometry(data.scale * 0.6, 16, 16)
    const glowMaterial = new THREE.MeshBasicMaterial({
      color: data.color,
      transparent: true,
      opacity: 0.12
    })
    const glow = new THREE.Mesh(glowGeometry, glowMaterial)
    glow.position.y = data.scale * 0.5 + 0.2
    exhibitGroup.add(glow)

    scene.add(exhibitGroup)
    exhibits.push({
      group: exhibitGroup,
      mesh: exhibit,
      glow: glow
    })
  })
}

// 鼠标移动
const onMouseMove = (event) => {
  const rect = renderer.domElement.getBoundingClientRect()
  mouse.x = ((event.clientX - rect.left) / rect.width) * 2 - 1
  mouse.y = -((event.clientY - rect.top) / rect.height) * 2 + 1
}

// 点击事件
const onClick = (event) => {
  raycaster.setFromCamera(mouse, camera)
  const exhibitMeshes = exhibits.map(e => e.mesh)
  const intersects = raycaster.intersectObjects(exhibitMeshes)

  if (intersects.length > 0) {
    const clickedMesh = intersects[0].object
    const userData = clickedMesh.userData
    
    if (userData.title) {
      activeCard.value = {
        title: userData.title,
        description: userData.description,
        url: userData.url,
        color: userData.color
      }
    }
  }
}

// 关闭信息卡片
const closeCard = () => {
  activeCard.value = null
}

// 切换自动环绕
const toggleAutoRotate = () => {
  isAutoRotating.value = !isAutoRotating.value
  if (controls) {
    controls.autoRotate = isAutoRotating.value
  }
}

// 窗口大小调整
const onWindowResize = () => {
  if (!camera || !renderer) return
  
  camera.aspect = canvasContainer.value.clientWidth / canvasContainer.value.clientHeight
  camera.updateProjectionMatrix()
  renderer.setSize(canvasContainer.value.clientWidth, canvasContainer.value.clientHeight)
}

// 动画循环
const animate = () => {
  animationId = requestAnimationFrame(animate)

  const time = performance.now() * 0.001

  // 更新控制器
  controls.update()

  // 射线检测
  raycaster.setFromCamera(mouse, camera)
  const exhibitMeshes = exhibits.map(e => e.mesh)
  const intersects = raycaster.intersectObjects(exhibitMeshes)

  // 处理每个展品
  exhibits.forEach(exhibit => {
    const mesh = exhibit.mesh
    const userData = mesh.userData
    
    // 悬停检测
    const isHovered = intersects.length > 0 && intersects[0].object === mesh
    userData.isHovered = isHovered
    
    // 目标缩放
    if (isHovered) {
      userData.targetScale = userData.originalScale * 1.25
    } else {
      userData.targetScale = userData.originalScale
    }
    
    // 平滑缩放过渡
    userData.currentScale += (userData.targetScale - userData.currentScale) * 0.12
    
    // 弹跳动画
    if (isHovered) {
      userData.bounceOffset = Math.sin(time * userData.bounceSpeed * 2) * userData.bounceAmount
    } else {
      userData.bounceOffset *= 0.92
    }
    
    // 应用变换
    mesh.scale.setScalar(userData.currentScale)
    mesh.position.y = userData.originalScale * 0.5 + 0.2 + userData.bounceOffset
    
    // 轻微旋转
    mesh.rotation.y += isHovered ? 0.03 : 0.008
    mesh.rotation.x += isHovered ? 0.01 : 0.003
    
    // 光晕效果
    exhibit.glow.material.opacity = isHovered ? 0.25 : 0.12
    exhibit.glow.scale.setScalar(userData.currentScale / userData.originalScale * 1.1)
    exhibit.glow.position.y = mesh.position.y
  })

  renderer.render(scene, camera)
}

// 组件挂载
onMounted(() => {
  const loadThreeJS = () => {
    return new Promise((resolve, reject) => {
      if (typeof THREE !== 'undefined' && typeof THREE.OrbitControls !== 'undefined') {
        resolve()
        return
      }

      const script = document.createElement('script')
      script.src = 'https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js'
      script.onload = () => {
        const controlsScript = document.createElement('script')
        controlsScript.src = 'https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js'
        controlsScript.onload = resolve
        controlsScript.onerror = reject
        document.head.appendChild(controlsScript)
      }
      script.onerror = reject
      document.head.appendChild(script)
    })
  }

  loadThreeJS().then(() => {
    initScene()
    animate()
  }).catch(error => {
    console.error('Failed to load Three.js:', error)
  })
})

// 组件卸载
onUnmounted(() => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
  
  window.removeEventListener('resize', onWindowResize)
  
  if (renderer && renderer.domElement) {
    renderer.domElement.removeEventListener('mousemove', onMouseMove)
    renderer.domElement.removeEventListener('click', onClick)
  }
  
  if (renderer) {
    renderer.dispose()
  }
  
  if (controls) {
    controls.dispose()
  }
})
</script>

<style scoped>
.gallery-container {
  width: 100%;
  height: 100vh;
  position: relative;
  overflow: hidden;
  background: linear-gradient(180deg, #FFFDF8 0%, #FFFAF0 50%, #FFEDE0 100%);
}

.canvas-container {
  width: 100%;
  height: 100%;
}

/* 控制面板 */
.control-panel {
  position: absolute;
  top: 20px;
  left: 20px;
  background: rgba(255, 253, 248, 0.95);
  backdrop-filter: blur(15px);
  padding: 20px 24px;
  border-radius: 24px;
  color: #6B5B5B;
  border: 2px solid rgba(255, 181, 186, 0.4);
  box-shadow: 0 10px 40px rgba(255, 181, 186, 0.18);
  max-width: 280px;
}

.control-panel h2 {
  margin: 0 0 8px 0;
  font-size: 1.4rem;
  font-weight: 600;
  color: #D9888F;
}

.control-panel p {
  margin: 0 0 16px 0;
  font-size: 0.85rem;
  color: #9A8A8A;
  line-height: 1.5;
}

.control-btn {
  background: linear-gradient(135deg, #FFB5BA 0%, #FFCBA4 100%);
  border: none;
  padding: 10px 20px;
  border-radius: 25px;
  color: white;
  font-size: 0.9rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(255, 181, 186, 0.45);
}

.control-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(255, 181, 186, 0.55);
}

/* 卡片遮罩 */
.card-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(5px);
  z-index: 999;
}

/* 信息卡片 */
.info-card {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: linear-gradient(145deg, #FFFFFF 0%, #FFF9F0 50%, #FFFAF5 100%);
  padding: 36px 40px;
  border-radius: 32px;
  color: #5A4A4A;
  border: 3px solid var(--card-color, #FFB5BA);
  box-shadow: 
    0 25px 60px rgba(0, 0, 0, 0.15),
    0 0 40px rgba(255, 181, 186, 0.2),
    inset 0 1px 0 rgba(255, 255, 255, 0.8);
  max-width: 420px;
  width: 90%;
  z-index: 1000;
  overflow: hidden;
}

.info-card::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -50%;
  width: 100%;
  height: 100%;
  background: radial-gradient(circle, var(--card-color, #FFB5BA) 0%, transparent 70%);
  opacity: 0.05;
  pointer-events: none;
}

.close-btn {
  position: absolute;
  top: 12px;
  right: 16px;
  background: rgba(255, 181, 186, 0.15);
  border: none;
  cursor: pointer;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  display: flex;
  align-items: center;
  justify-content: center;
}

.close-btn:hover {
  background: rgba(255, 181, 186, 0.35);
  transform: scale(1.1);
}

.close-icon {
  font-size: 28px;
  color: #9A8A8A;
  line-height: 1;
}

.card-icon {
  position: absolute;
  top: -15px;
  left: 24px;
  width: 50px;
  height: 50px;
  background: linear-gradient(135deg, var(--card-color, #FFB5BA) 0%, #FFCBA4 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  box-shadow: 0 8px 25px rgba(255, 181, 186, 0.5);
}

.card-content {
  margin-top: 15px;
}

.card-content h3 {
  margin: 0 0 12px 0;
  font-size: 1.7rem;
  font-weight: 700;
  color: var(--card-color, #D9888F);
  text-shadow: 0 2px 4px rgba(255, 181, 186, 0.3);
}

.card-divider {
  height: 3px;
  background: linear-gradient(90deg, var(--card-color, #FFB5BA) 0%, transparent 100%);
  border-radius: 2px;
  margin: 0 0 20px 0;
  width: 80px;
}

.card-content p {
  margin: 0 0 24px 0;
  font-size: 1.05rem;
  color: #7A6A6A;
  line-height: 1.75;
  letter-spacing: 0.3px;
}

.card-actions {
  display: flex;
  gap: 12px;
  align-items: center;
  flex-wrap: wrap;
}

.card-link {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: linear-gradient(135deg, var(--card-color, #FFB5BA) 0%, #FFCBA4 100%);
  color: white;
  padding: 14px 24px;
  border-radius: 30px;
  text-decoration: none;
  font-weight: 600;
  font-size: 0.95rem;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 8px 25px rgba(255, 181, 186, 0.5);
}

.card-link:hover {
  transform: translateY(-4px) scale(1.02);
  box-shadow: 0 15px 40px rgba(255, 181, 186, 0.65);
}

.link-icon {
  font-size: 1rem;
}

.card-close-btn {
  background: transparent;
  border: 2px solid var(--card-color, #FFB5BA);
  color: var(--card-color, #FFB5BA);
  padding: 14px 24px;
  border-radius: 30px;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.card-close-btn:hover {
  background: var(--card-color, #FFB5BA);
  color: white;
  transform: translateY(-2px);
}

/* 卡片淡入动画 */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.35s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* 卡片弹出动画 */
.card-pop-enter-active {
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.card-pop-leave-active {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.card-pop-enter-from {
  opacity: 0;
  transform: translate(-50%, -50%) scale(0.85) translateY(30px);
}

.card-pop-leave-to {
  opacity: 0;
  transform: translate(-50%, -50%) scale(0.9) translateY(-20px);
}

/* 响应式 */
@media (max-width: 768px) {
  .control-panel {
    top: 10px;
    left: 10px;
    right: 10px;
    max-width: none;
    padding: 16px 20px;
  }
  
  .control-panel h2 {
    font-size: 1.2rem;
  }
  
  .control-panel p {
    font-size: 0.8rem;
  }
  
  .info-card {
    padding: 24px;
  }
  
  .card-content h3 {
    font-size: 1.3rem;
  }
  
  .card-content p {
    font-size: 0.95rem;
  }
}
</style>