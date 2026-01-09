<template>
  <div class="app-container">
    <div class="canvas-container" ref="container"></div>

    <!-- 加载指示器 -->
    <div v-if="isLoading" class="loading-overlay">
      <div class="loading-content">
        <div class="spinner"></div>
        <p>Loading Assets... {{ loadingProgress }}%</p>
      </div>
    </div>

    <!-- UI 交互层 -->
    <div class="ui-layer" v-show="!isLoading">
      <!-- 顶部信息 -->
      <div class="mode-indicator">
        当前模式: {{ getModeName() }}
      </div>

      <!-- 悬浮提示 Tooltip (仅在 3D 外观模式显示) -->
      <div 
        v-if="hoverInfo.visible && viewMode === '3D' && currentMode === 'exterior'" 
        class="tooltip-card"
        :style="{ top: hoverInfo.y + 'px', left: hoverInfo.x + 'px' }"
      >
        <h3>{{ hoverInfo.data.name }}</h3>
        <p class="tooltip-area">📐 {{ hoverInfo.data.area }}</p>
        <p class="tooltip-status">● {{ hoverInfo.data.status }}</p>
        <div class="tooltip-arrow"></div>
      </div>

      <!-- 底部操作栏 -->
      <div class="bottom-toolbar">
        <div class="toolbar-group left">
          <button class="tool-btn" :class="{ active: viewMode === '2D' }" @click="toggleViewMode('2D')">
            <span class="icon">📄</span> 2D 视图
          </button>
          <button class="tool-btn" :class="{ active: viewMode === '3D' }" @click="toggleViewMode('3D')">
            <span class="icon">🧊</span> 3D 视图
          </button>
        </div>
        
        <div class="toolbar-group center">
           <span v-if="activeFloor" class="floor-tag">当前选中: {{ activeFloor.name }}</span>
           <span v-else class="floor-tag">请选择楼层</span>
        </div>

        <div class="toolbar-group right">
          <button v-if="currentMode === 'interior'" class="tool-btn back-btn" @click="exitRoom">
            🚪 退出房间
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import * as THREE from "three";
import { OrbitControls } from "three/examples/jsm/controls/OrbitControls";
import { RGBELoader } from "three/examples/jsm/loaders/RGBELoader";
import { ref, onMounted, onBeforeUnmount, reactive } from "vue";
import gsap from "gsap";

// --- 状态管理 ---
const container = ref(null);
const isLoading = ref(true);
const loadingProgress = ref(0);
const currentMode = ref("exterior"); // 'exterior' | 'interior'
const viewMode = ref("3D"); // '2D' | '3D'
const activeFloor = ref(null); // 当前选中的楼层数据

// 悬浮提示状态
const hoverInfo = reactive({
  visible: false,
  x: 0,
  y: 0,
  data: { name: '', area: '', status: '' }
});

// --- Three.js 核心变量 ---
let scene, renderer, raycaster, mouse;
let camera3D, camera2D, activeCamera;
let controls3D, controls2D, activeControls;
let buildingGroup, structuresGroup, interiorGroup;
let exteriorClickables = []; // 楼层块交互对象
let hoverObj = null; // 当前鼠标悬停的对象
let animationId;
let exteriorFog = null;
let exteriorToneExposure = 1.1;
let interiorToneExposure = 0.85;

// --- 配置参数 ---
const CONFIG = {
  camera: {
    exteriorPos: { x: 25, y: 20, z: 25 },
    fov: 60
  }
};

// 建筑群配置 (包含楼层信息)
const buildingsConfig = [
  {
    name: "Main Building",
    pos: { x: 0, z: 0 },
    // 主楼特殊处理：分层构建
    isSplit: true, 
    floors: [
      { id: 'L0', name: 'Level 0 (Lobby)', height: 4, yPos: 2, color: 0xe0e0e0, area: '120㎡', status: 'Available' },
      { id: 'L1', name: 'Level 1 (Office)', height: 4, yPos: 6, color: 0xdcdcdc, area: '115㎡', status: 'Leased' },
      { id: 'L2', name: 'Level 2 (Apartment)', height: 4, yPos: 10, color: 0xe0e0e0, area: '115㎡', status: 'Available' },
      { id: 'Roof', name: 'Roof Terrace', height: 1, yPos: 12.5, color: 0xa0a0a0, area: '400㎡', status: 'Common Area', isRoof: true }
    ],
    width: 8,
    depth: 8
  },
  // 其他背景建筑 (保持整体)
  { name: "Side Tower A", pos: { x: -15, z: -5 }, size: { w: 10, h: 16, d: 10 }, texture: './imgs/bedroom/image_2.png' },
  { name: "Side Tower B", pos: { x: 15, z: -2 }, size: { w: 9, h: 10, d: 9 }, texture: './imgs/bedroom/image_2.png' },
  { name: "Back Tower", pos: { x: 5, z: -25 }, size: { w: 12, h: 25, d: 12 }, texture: './imgs/bedroom/image_2.png' }
];

// --- 辅助方法 ---
const getModeName = () => {
  if (viewMode.value === '2D') return '2D 平面图模式';
  return currentMode.value === 'exterior' ? '3D 建筑外观' : '室内全景 (VR)';
};

const toggleViewMode = (mode) => {
  viewMode.value = mode;
  update2DCamera();
  syncActiveView();
};

const update2DCamera = () => {
  if (!camera2D || !structuresGroup) return;

  const box = new THREE.Box3().setFromObject(structuresGroup);
  if (box.isEmpty()) return;

  const size = new THREE.Vector3();
  const center = new THREE.Vector3();
  box.getSize(size);
  box.getCenter(center);

  const aspect = window.innerWidth / window.innerHeight;
  const margin = 1.2;
  const halfWidth = (size.x / 2) * margin;
  const halfHeight = (size.z / 2) * margin;

  if (halfWidth / halfHeight > aspect) {
    camera2D.left = -halfWidth;
    camera2D.right = halfWidth;
    const halfY = halfWidth / aspect;
    camera2D.top = halfY;
    camera2D.bottom = -halfY;
  } else {
    camera2D.top = halfHeight;
    camera2D.bottom = -halfHeight;
    const halfX = halfHeight * aspect;
    camera2D.left = -halfX;
    camera2D.right = halfX;
  }

  camera2D.near = 0.1;
  camera2D.far = 2000;
  camera2D.position.set(center.x, center.y + 200, center.z);
  camera2D.up.set(0, 0, -1);
  camera2D.lookAt(center);
  camera2D.updateProjectionMatrix();

  if (controls2D) {
    controls2D.target.copy(center);
    controls2D.update();
  }
};

const syncActiveView = () => {
  if (currentMode.value === 'interior') {
    activeCamera = camera3D;
    activeControls = controls3D;
  } else if (viewMode.value === '2D') {
    activeCamera = camera2D;
    activeControls = controls2D;
  } else {
    activeCamera = camera3D;
    activeControls = controls3D;
  }

  if (controls3D) controls3D.enabled = activeControls === controls3D;
  if (controls2D) controls2D.enabled = activeControls === controls2D;

  if (scene) {
    if (viewMode.value === '2D' && currentMode.value === 'exterior') {
      scene.fog = null;
    } else {
      scene.fog = exteriorFog;
    }
  }
};

// --- 初始化系统 ---
const init = () => {
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x111111); // 深色背景显高级
  exteriorFog = new THREE.Fog(0x111111, 20, 100);
  scene.fog = exteriorFog;

  camera3D = new THREE.PerspectiveCamera(CONFIG.camera.fov, window.innerWidth / window.innerHeight, 0.1, 1000);
  camera3D.position.set(CONFIG.camera.exteriorPos.x, CONFIG.camera.exteriorPos.y, CONFIG.camera.exteriorPos.z);

  camera2D = new THREE.OrthographicCamera(-1, 1, 1, -1, 0.1, 2000);
  camera2D.position.set(0, 200, 0);
  camera2D.lookAt(0, 0, 0);
  camera2D.updateProjectionMatrix();

  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  renderer.outputEncoding = THREE.sRGBEncoding;
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 1.1;
  renderer.physicallyCorrectLights = true;
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;
  container.value.appendChild(renderer.domElement);
  exteriorToneExposure = renderer.toneMappingExposure;

  controls3D = new OrbitControls(camera3D, renderer.domElement);
  controls3D.enableDamping = true;
  controls3D.dampingFactor = 0.05;
  controls3D.maxPolarAngle = Math.PI / 2 - 0.05;
  controls3D.minDistance = 5;
  controls3D.maxDistance = 60;

  controls2D = new OrbitControls(camera2D, renderer.domElement);
  controls2D.enableDamping = true;
  controls2D.dampingFactor = 0.08;
  controls2D.enableRotate = false;
  controls2D.enablePan = true;
  controls2D.screenSpacePanning = true;
  controls2D.minZoom = 0.5;
  controls2D.maxZoom = 8;
  controls2D.mouseButtons = {
    LEFT: THREE.MOUSE.PAN,
    MIDDLE: THREE.MOUSE.DOLLY,
    RIGHT: THREE.MOUSE.PAN
  };

  raycaster = new THREE.Raycaster();
  mouse = new THREE.Vector2();

  const manager = new THREE.LoadingManager();
  manager.onProgress = (url, loaded, total) => {
    loadingProgress.value = Math.floor((loaded / total) * 100);
  };
  manager.onLoad = () => {
    isLoading.value = false;
    gsap.from(camera3D.position, { y: 50, duration: 1.5, ease: "power3.out" });
  };

  addLights();
  createSceneContent(manager);
  update2DCamera();
  syncActiveView();
  
  window.addEventListener("resize", onWindowResize);
  window.addEventListener("mousemove", onMouseMove);
  window.addEventListener("click", onMouseClick);
  
  animate();
};

const addLights = () => {
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
  scene.add(ambientLight);

  const dirLight = new THREE.DirectionalLight(0xffffff, 2.2);
  dirLight.position.set(20, 30, 20);
  dirLight.castShadow = true;
  dirLight.shadow.mapSize.width = 2048;
  dirLight.shadow.mapSize.height = 2048;
  dirLight.shadow.camera.near = 0.5;
  dirLight.shadow.camera.far = 220;
  dirLight.shadow.camera.left = -120;
  dirLight.shadow.camera.right = 120;
  dirLight.shadow.camera.top = 120;
  dirLight.shadow.camera.bottom = -120;
  dirLight.shadow.bias = -0.0004;
  dirLight.shadow.normalBias = 0.02;
  dirLight.shadow.radius = 3;
  scene.add(dirLight);
};

// --- 新增：生成街景/地面纹理 ---
const createStreetTexture = () => {
  const canvas = document.createElement('canvas');
  canvas.width = 1024;
  canvas.height = 1024;
  const ctx = canvas.getContext('2d');

  // 1. 背景（深色沥青）
  ctx.fillStyle = '#1a1a1a';
  ctx.fillRect(0, 0, 1024, 1024);

  // 2. 噪点（模拟路面质感）
  for (let i = 0; i < 50000; i++) {
    ctx.fillStyle = Math.random() > 0.5 ? '#222' : '#111';
    ctx.fillRect(Math.random() * 1024, Math.random() * 1024, 2, 2);
  }

  // 3. 道路网格（十字路口）
  const step = 256; // 街区大小
  ctx.lineWidth = 60; // 街道宽度
  ctx.strokeStyle = '#222'; 
  ctx.beginPath();
  for (let i = 0; i <= 1024; i += step) {
    ctx.moveTo(i, 0); ctx.lineTo(i, 1024);
    ctx.moveTo(0, i); ctx.lineTo(1024, i);
  }
  ctx.stroke();

  // 4. 车道中心线（虚线）
  ctx.strokeStyle = '#555';
  ctx.lineWidth = 2;
  ctx.setLineDash([15, 15]);
  ctx.beginPath();
  for (let i = 0; i <= 1024; i += step) {
     ctx.moveTo(i, 0); ctx.lineTo(i, 1024);
     ctx.moveTo(0, i); ctx.lineTo(1024, i);
  }
  ctx.stroke();

  const texture = new THREE.CanvasTexture(canvas);
  texture.encoding = THREE.sRGBEncoding;
  texture.wrapS = THREE.RepeatWrapping;
  texture.wrapT = THREE.RepeatWrapping;
  if (renderer) texture.anisotropy = renderer.capabilities.getMaxAnisotropy();
  
  return texture;
};

// --- 新增：生成建筑外立面纹理 ---
const createFacadeTextures = () => {
  const size = 512;

  const colorCanvas = document.createElement("canvas");
  colorCanvas.width = size;
  colorCanvas.height = size;
  const ctx = colorCanvas.getContext("2d");

  const heightCanvas = document.createElement("canvas");
  heightCanvas.width = size;
  heightCanvas.height = size;
  const hctx = heightCanvas.getContext("2d");

  ctx.fillStyle = "#efefef";
  ctx.fillRect(0, 0, size, size);

  hctx.fillStyle = "#808080";
  hctx.fillRect(0, 0, size, size);

  for (let i = 0; i < 12000; i++) {
    ctx.fillStyle = Math.random() > 0.5 ? "#e6e6e6" : "#f8f8f8";
    ctx.fillRect(Math.random() * size, Math.random() * size, 2, 2);

    const v = 118 + Math.floor(Math.random() * 20);
    hctx.fillStyle = `rgb(${v},${v},${v})`;
    hctx.fillRect(Math.random() * size, Math.random() * size, 2, 2);
  }

  const rows = 6;
  const cols = 6;
  const padX = 18;
  const padY = 22;
  const winW = (size - padX * (cols + 1)) / cols;
  const winH = (size - padY * (rows + 1)) / rows;

  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      const jitterX = (Math.random() - 0.5) * 4;
      const jitterY = (Math.random() - 0.5) * 4;
      const x = padX + c * (winW + padX) + jitterX;
      const y = padY + r * (winH + padY) + jitterY;

      ctx.fillStyle = "#2a2a2a";
      ctx.fillRect(x - 2, y - 2, winW + 4, winH + 4);

      const grad = ctx.createLinearGradient(x, y, x, y + winH);
      grad.addColorStop(0, "#1e2a38");
      grad.addColorStop(0.45, "#2f6fa6");
      grad.addColorStop(1, "#1f4f78");
      ctx.fillStyle = grad;
      ctx.fillRect(x, y, winW, winH);

      ctx.fillStyle = "rgba(255,255,255,0.18)";
      ctx.beginPath();
      ctx.moveTo(x + winW * 0.05, y + winH * 0.05);
      ctx.lineTo(x + winW * 0.7, y + winH * 0.05);
      ctx.lineTo(x + winW * 0.05, y + winH * 0.65);
      ctx.fill();

      hctx.fillStyle = "#b0b0b0";
      hctx.fillRect(x - 2, y - 2, winW + 4, winH + 4);
      hctx.fillStyle = "#707070";
      hctx.fillRect(x, y, winW, winH);
    }
  }

  const colorMap = new THREE.CanvasTexture(colorCanvas);
  colorMap.encoding = THREE.sRGBEncoding;
  colorMap.wrapS = THREE.RepeatWrapping;
  colorMap.wrapT = THREE.RepeatWrapping;

  const bumpMap = new THREE.CanvasTexture(heightCanvas);
  bumpMap.wrapS = THREE.RepeatWrapping;
  bumpMap.wrapT = THREE.RepeatWrapping;

  if (renderer) {
    const aniso = renderer.capabilities.getMaxAnisotropy();
    colorMap.anisotropy = aniso;
    bumpMap.anisotropy = aniso;
  }

  return { colorMap, bumpMap };
};

const createSceneContent = (manager) => {
  buildingGroup = new THREE.Group();
  structuresGroup = new THREE.Group();
  
  // 地面 (使用街景纹理)
  const planeGeo = new THREE.PlaneGeometry(300, 300);
  const streetTexture = createStreetTexture();
  streetTexture.repeat.set(20, 20); // 调整平铺密度
  
  const planeMat = new THREE.MeshStandardMaterial({ 
    map: streetTexture,
    roughness: 0.9,
    metalness: 0.1
  });
  const plane = new THREE.Mesh(planeGeo, planeMat);
  plane.rotation.x = -Math.PI / 2;
  plane.receiveShadow = true;
  buildingGroup.add(plane);
  buildingGroup.add(structuresGroup);

  const textureLoader = new THREE.TextureLoader(manager);
  const pmremGenerator = new THREE.PMREMGenerator(renderer);
  pmremGenerator.compileEquirectangularShader();

  new RGBELoader(manager).load("./imgs/hdr/Living.hdr", (hdr) => {
    const envMap = pmremGenerator.fromEquirectangular(hdr).texture;
    scene.environment = envMap;
    hdr.dispose();
    pmremGenerator.dispose();
  });

  const { colorMap: facadeColorMap, bumpMap: facadeBumpMap } = createFacadeTextures();
  facadeColorMap.repeat.set(2, 1);
  facadeBumpMap.repeat.set(2, 1);

  buildingsConfig.forEach(config => {
    if (config.isSplit) {
      // --- 主楼：分层构建 ---
      config.floors.forEach(floor => {
        // 楼层几何体
        let geo;
        if (floor.isRoof) {
           // 屋顶做成棱锥或薄片，这里做成薄片演示
           geo = new THREE.BoxGeometry(config.width + 0.5, floor.height, config.depth + 0.5);
        } else {
           geo = new THREE.BoxGeometry(config.width, floor.height, config.depth);
        }

        // 材质：区分侧面(贴图)和顶底面(纯色)
        let mat;
        if (floor.isRoof) {
           // 屋顶保持原样
           mat = new THREE.MeshStandardMaterial({
            color: floor.color,
            roughness: 0.9
          });
        } else {
           // 侧面贴图，顶底纯色
           const sideMat = new THREE.MeshStandardMaterial({
             map: facadeColorMap,
             bumpMap: facadeBumpMap,
             bumpScale: 0.08,
             color: 0xffffff,
             roughness: 0.42,
             metalness: 0.0,
             envMapIntensity: 1.2,
             transparent: true,
             opacity: 0.95
           });
           const capMat = new THREE.MeshStandardMaterial({
             color: floor.color,
             roughness: 0.8,
             transparent: true,
             opacity: 0.95
           });
           // 材质数组顺序: x+, x-, y+ (top), y- (bottom), z+, z-
           mat = [sideMat, sideMat, capMat, capMat, sideMat, sideMat];
        }

        const mesh = new THREE.Mesh(geo, mat);
        mesh.position.set(config.pos.x, floor.yPos, config.pos.z);
        mesh.castShadow = true;
        mesh.receiveShadow = true;
        
        // 绑定数据
        mesh.userData = { 
          isFloor: true, 
          id: floor.id,
          name: floor.name,
          area: floor.area,
          status: floor.status,
          originalColor: floor.color,
          isRoof: !!floor.isRoof
        };
        
        // 添加边框线，增强视觉效果
        const edges = new THREE.EdgesGeometry(geo);
        const line = new THREE.LineSegments(edges, new THREE.LineBasicMaterial({ color: 0x000000, transparent: true, opacity: 0.2 }));
        line.userData = { isOutline: true, parentMesh: mesh };
        mesh.add(line);

        // --- 新增：为非屋顶楼层添加 4 个窗户 ---
        if (!floor.isRoof) {
          addWindowsToFloor(mesh, config.width, floor.height, config.depth, floor);
        }

        structuresGroup.add(mesh);
        exteriorClickables.push(mesh);
      });
    } else {
      // --- 背景建筑：整体构建 ---
      const tex = textureLoader.load(config.texture);
      tex.encoding = THREE.sRGBEncoding;
      tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
      
      const geo = new THREE.BoxGeometry(config.size.w, config.size.h, config.size.d);
      const sideMat = new THREE.MeshStandardMaterial({
        map: tex,
        color: 0xffffff,
        roughness: 0.55,
        metalness: 0.0,
        envMapIntensity: 1.0
      });
      const capMat = new THREE.MeshStandardMaterial({
        color: 0xf5f5f5,
        roughness: 0.9,
        metalness: 0.0
      });
      const mat = [sideMat, sideMat, capMat, capMat, sideMat, sideMat];
      const mesh = new THREE.Mesh(geo, mat);
      mesh.position.set(config.pos.x, config.size.h / 2, config.pos.z);
      mesh.castShadow = true;
      mesh.receiveShadow = true;
      structuresGroup.add(mesh);
    }
  });

  scene.add(buildingGroup);
  update2DCamera();
  
  // 初始化全景组（保持原有逻辑，稍作简化）
  createInterior(manager);
};

// 新增辅助函数：给楼层添加 4 个窗户 (四面各一个)
const addWindowsToFloor = (floorMesh, width, height, depth, floorData) => {
  const windowWidth = 2.0;
  const windowHeight = 2.5;
  const windowGeo = new THREE.PlaneGeometry(windowWidth, windowHeight);
  const windowMat = new THREE.MeshStandardMaterial({
    color: 0x88ccff,
    roughness: 0.08,
    metalness: 0.0,
    envMapIntensity: 1.6,
    side: THREE.DoubleSide,
    transparent: true,
    opacity: 0.75,
    emissive: new THREE.Color(0x0a1622),
    emissiveIntensity: 0.35
  });

  // 定义四个面的偏移量
  // 1. 正面 (Z+)
  // 2. 背面 (Z-)
  // 3. 左侧 (X-)
  // 4. 右侧 (X+)
  const positions = [
    { x: 0, y: 0, z: depth / 2 + 0.05, ry: 0 },             // Front
    { x: 0, y: 0, z: -depth / 2 - 0.05, ry: Math.PI },      // Back
    { x: -width / 2 - 0.05, y: 0, z: 0, ry: -Math.PI / 2 }, // Left
    { x: width / 2 + 0.05, y: 0, z: 0, ry: Math.PI / 2 }    // Right
  ];
  
  positions.forEach((pos, index) => {
    const win = new THREE.Mesh(windowGeo, windowMat.clone());
    win.position.set(pos.x, pos.y, pos.z);
    win.rotation.y = pos.ry;
    
    // 绑定数据
    win.userData = { 
      isWindow: true, 
      floorId: floorData.id,
      floorName: floorData.name,
      roomId: `room_${floorData.id}_${index}` 
    };
    
    floorMesh.add(win);
    exteriorClickables.push(win);
  });
};

const createInterior = (manager) => {
  interiorGroup = new THREE.Group();
  interiorGroup.visible = false;
  
  const geometry = new THREE.BoxGeometry(100, 100, 100);
  geometry.scale(1, 1, -1);
  
  const arr = ["4_l", "4_r", "4_u", "4_d", "4_b", "4_f"];
  const textureLoader = new THREE.TextureLoader(manager);
  const materials = arr.map(item => {
    const texture = textureLoader.load(`./imgs/living/${item}.jpg`);
    texture.encoding = THREE.sRGBEncoding;
    if (item === "4_u" || item === "4_d") {
      texture.rotation = Math.PI;
      texture.center = new THREE.Vector2(0.5, 0.5);
    }
    return new THREE.MeshBasicMaterial({ map: texture });
  });

  const skybox = new THREE.Mesh(geometry, materials);
  interiorGroup.add(skybox);
  scene.add(interiorGroup);
};

// --- 交互逻辑 ---
const getPickTarget = (obj) => {
  if (!obj) return obj;
  if (obj.userData && obj.userData.isOutline && obj.userData.parentMesh) return obj.userData.parentMesh;
  return obj;
};

const getMeshMaterials = (mesh) => {
  if (!mesh) return [];
  if (Array.isArray(mesh.material)) return mesh.material;
  if (mesh.material) return [mesh.material];
  return [];
};

const tweenMeshOpacity = (mesh, opacity, duration) => {
  const mats = getMeshMaterials(mesh);
  mats.forEach((m) => {
    if (!m) return;
    m.transparent = true;
    gsap.to(m, { opacity, duration });
  });
};

const tweenMeshColor = (mesh, color, duration) => {
  const mats = getMeshMaterials(mesh);
  mats.forEach((m) => {
    if (!m || !m.color) return;
    gsap.to(m.color, { r: color.r, g: color.g, b: color.b, duration });
  });
};

const restoreFloorMaterial = (mesh, duration) => {
  const mats = getMeshMaterials(mesh);
  const originalCap = new THREE.Color(mesh.userData.originalColor);
  const originalSide = new THREE.Color(0xffffff);

  if (mats.length === 6) {
    [0, 1, 4, 5].forEach((idx) => {
      const m = mats[idx];
      if (m && m.color) gsap.to(m.color, { r: originalSide.r, g: originalSide.g, b: originalSide.b, duration });
    });
    [2, 3].forEach((idx) => {
      const m = mats[idx];
      if (m && m.color) gsap.to(m.color, { r: originalCap.r, g: originalCap.g, b: originalCap.b, duration });
    });
    tweenMeshOpacity(mesh, 0.95, duration);
    return;
  }

  tweenMeshColor(mesh, originalCap, duration);
  tweenMeshOpacity(mesh, 0.95, duration);
};

const onMouseMove = (event) => {
  if (currentMode.value !== 'exterior' || viewMode.value !== '3D') {
    hoverInfo.visible = false;
    return;
  }

  mouse.x = (event.clientX / window.innerWidth) * 2 - 1;
  mouse.y = -(event.clientY / window.innerHeight) * 2 + 1;

  raycaster.setFromCamera(mouse, camera3D);
  const intersects = raycaster.intersectObjects(exteriorClickables, true);

  if (intersects.length > 0) {
    const target = getPickTarget(intersects[0].object);
    
    // 如果当前悬停的和上一次不一样
    if (hoverObj !== target) {
      // 恢复上一个对象的颜色
      if (hoverObj) {
        if (hoverObj.userData.isWindow) {
           const targetColor = new THREE.Color(0x88ccff);
           gsap.to(hoverObj.material.color, { r: targetColor.r, g: targetColor.g, b: targetColor.b, duration: 0.3 });
           gsap.to(hoverObj.material, { opacity: 0.75, duration: 0.3 });
           gsap.to(hoverObj.scale, { x: 1, y: 1, duration: 0.3 });
        } else {
           restoreFloorMaterial(hoverObj, 0.3);
           gsap.to(hoverObj.scale, { x: 1, z: 1, duration: 0.3 });
        }
      }
      
      hoverObj = target;

      // 高亮逻辑
      if (hoverObj.userData.isWindow) {
        const highlightColor = new THREE.Color(0xffaa00);
        gsap.to(hoverObj.material.color, { r: highlightColor.r, g: highlightColor.g, b: highlightColor.b, duration: 0.3 });
        gsap.to(hoverObj.material, { opacity: 1, duration: 0.3 });
        gsap.to(hoverObj.scale, { x: 1.1, y: 1.1, duration: 0.3 });
        hoverInfo.data = {
          name: '点击进入房间',
          area: hoverObj.userData.floorName,
          status: 'VR View'
        };
      } else {
        const highlightColor = new THREE.Color(0x44ff88);
        tweenMeshColor(hoverObj, highlightColor, 0.3);
        tweenMeshOpacity(hoverObj, 0.75, 0.3);
        gsap.to(hoverObj.scale, { x: 1.02, z: 1.02, duration: 0.3 });
        hoverInfo.data = target.userData;
      }
    }

    // 更新 Tooltip 位置 (跟随鼠标 + 偏移)
    hoverInfo.visible = true;
    hoverInfo.x = event.clientX + 15;
    hoverInfo.y = event.clientY - 15;
    
  } else {
    // 移出
    if (hoverObj) {
      if (hoverObj.userData.isWindow) {
         const targetColor = new THREE.Color(0x88ccff);
         gsap.to(hoverObj.material.color, { r: targetColor.r, g: targetColor.g, b: targetColor.b, duration: 0.3 });
         gsap.to(hoverObj.material, { opacity: 0.75, duration: 0.3 });
         gsap.to(hoverObj.scale, { x: 1, y: 1, duration: 0.3 });
      } else {
          restoreFloorMaterial(hoverObj, 0.3);
          gsap.to(hoverObj.scale, { x: 1, z: 1, duration: 0.3 });
       }
       hoverObj = null;
     }
    hoverInfo.visible = false;
  }
};

const onMouseClick = (event) => {
  if (currentMode.value !== 'exterior' || viewMode.value !== '3D') return;
  
  if (hoverObj) {
    // 区分点击的是窗户还是楼层主体
    if (hoverObj.userData.isWindow) {
      enterRoom(hoverObj);
    } else {
      activeFloor.value = hoverObj.userData;
      // 移除 2D 视图切换逻辑，仅选中高亮
      // toggleViewMode('2D');
    }
  }
};

const enterRoom = (targetMesh) => {
  const targetPos = new THREE.Vector3();
  targetMesh.getWorldPosition(targetPos);
  
  gsap.to(camera3D.position, {
    x: targetPos.x, y: targetPos.y, z: targetPos.z + 2,
    duration: 1,
    onComplete: () => {
      currentMode.value = 'interior';
      buildingGroup.visible = false;
      interiorGroup.visible = true;
      scene.background = null;
      if (renderer) renderer.toneMappingExposure = interiorToneExposure;
      camera3D.position.set(0, 0, 0.1);
      controls3D.target.set(0, 0, 0);
      syncActiveView();
    }
  });
};

const exitRoom = () => {
  currentMode.value = 'exterior';
  buildingGroup.visible = true;
  interiorGroup.visible = false;
  scene.background = new THREE.Color(0x111111);
  if (renderer) renderer.toneMappingExposure = exteriorToneExposure;
  update2DCamera();
  syncActiveView();
  
  gsap.to(camera3D.position, {
    x: CONFIG.camera.exteriorPos.x,
    y: CONFIG.camera.exteriorPos.y,
    z: CONFIG.camera.exteriorPos.z,
    duration: 1.5
  });
};

const onWindowResize = () => {
  if (!renderer) return;
  if (camera3D) {
    camera3D.aspect = window.innerWidth / window.innerHeight;
    camera3D.updateProjectionMatrix();
  }
  update2DCamera();
  renderer.setSize(window.innerWidth, window.innerHeight);
};

const animate = () => {
  animationId = requestAnimationFrame(animate);
  if (activeControls) activeControls.update();
  if (activeCamera) renderer.render(scene, activeCamera);
};

onMounted(init);
onBeforeUnmount(() => {
  cancelAnimationFrame(animationId);
  window.removeEventListener("resize", onWindowResize);
  window.removeEventListener("mousemove", onMouseMove);
  window.removeEventListener("click", onMouseClick);
  if (controls3D) controls3D.dispose();
  if (controls2D) controls2D.dispose();
  if(renderer) renderer.dispose();
});
</script>

<style>
/* 保持原有基础样式，新增 UI 样式 */
.app-container { font-family: 'Segoe UI', Roboto, sans-serif; }

/* 底部操作栏 */
.bottom-toolbar {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  align-items: center;
  background: rgba(20, 20, 20, 0.85);
  backdrop-filter: blur(10px);
  padding: 10px 20px;
  border-radius: 50px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.5);
  border: 1px solid rgba(255,255,255,0.1);
  gap: 20px;
  width: auto;
  min-width: 400px;
  justify-content: space-between;
}

.toolbar-group { display: flex; gap: 10px; align-items: center; }

.tool-btn {
  background: transparent;
  border: none;
  color: #aaa;
  cursor: pointer;
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 14px;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 6px;
  transition: all 0.2s;
}

.tool-btn:hover { color: white; background: rgba(255,255,255,0.1); }
.tool-btn.active { background: white; color: black; }
.tool-btn.back-btn { background: #ff4757; color: white; }
.tool-btn.back-btn:hover { background: #ff6b81; }

.floor-tag { color: white; font-weight: bold; font-size: 14px; }

/* Tooltip 卡片 */
.tooltip-card {
  position: absolute;
  background: rgba(255, 255, 255, 0.95);
  padding: 15px;
  border-radius: 12px;
  box-shadow: 0 5px 20px rgba(0,0,0,0.2);
  pointer-events: none; /* 不阻挡鼠标事件 */
  transform: translate(10px, 10px); /* 偏移一点 */
  min-width: 150px;
  z-index: 100;
  animation: fadeIn 0.2s ease-out;
}

.tooltip-card h3 { margin: 0 0 5px; font-size: 16px; color: #333; }
.tooltip-area { margin: 0; font-size: 14px; color: #666; font-weight: bold; }
.tooltip-status { margin: 5px 0 0; font-size: 12px; color: #2ecc71; text-transform: uppercase; letter-spacing: 1px; }

/* 2D 平面图层 */
.floor-plan-overlay {
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  background: #f0f2f5;
  z-index: 50;
  display: flex;
  justify-content: center;
  align-items: center;
}

.floor-plan-container {
  background: white;
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 20px 50px rgba(0,0,0,0.1);
  text-align: center;
  max-width: 800px;
  width: 90%;
}

.floor-plan-image-placeholder {
  width: 100%;
  height: 400px;
  background: #e1e4e8;
  border: 2px dashed #cbd5e0;
  border-radius: 12px;
  margin: 20px 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: #718096;
  font-size: 20px;
}

.close-plan-btn {
  padding: 12px 30px;
  background: #333;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
}

@keyframes fadeIn { from { opacity: 0; transform: translate(10px, 20px); } to { opacity: 1; transform: translate(10px, 10px); } }

.loading-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: #000; display: flex; justify-content: center; align-items: center; color: white; z-index: 999; }
.spinner { width: 40px; height: 40px; border: 4px solid rgba(255,255,255,0.3); border-top-color: white; border-radius: 50%; animation: spin 1s linear infinite; margin-bottom: 10px; }
@keyframes spin { to { transform: rotate(360deg); } }
.mode-indicator { position: absolute; top: 20px; right: 20px; background: rgba(0,0,0,0.5); color: white; padding: 5px 10px; border-radius: 4px; font-size: 12px; }
</style>
