---
name: web-games
description: Web Game Development - Canvas, WebGL, WebGPU, Phaser, Three.js, PixiJS, Multiplayer, WebRTC, WebAssembly, Performance, Mobile, PWA, Deployment
---

# Web Games Development Skill

Professionelle Browser-Game-Entwicklung: 2D/3D, Multiplayer, Performance, Mobile, PWA.

## Engine & Framework Auswahl

### 2D Engines
| Engine | Größe | Stärken | Best For |
|--------|-------|---------|----------|
| **Phaser 3** | ~1MB | Mature, Physics (Arcade/Matter), Plugins, TypeScript | Platformer, Arcade, RPGs, Mobile |
| **PixiJS 8** | ~150KB | Fastest 2D WebGL, Scene Graph, Filters, Spine | High-Perf 2D, Slots, Casino, UI-heavy |
| **MelonJS** | ~200KB | Lightweight, Tiled Support, ES Modules | Retro, Pixel Art, Simple Games |
| **Excalibur** | ~300KB | TypeScript-first, ECS, Built-in Physics | TypeScript Teams, Architecture-focused |
| **LittleJS** | ~5KB | Tiny, Zero-dep, Fast, Game Jam friendly | Game Jams, Size-coding, Micro-games |
| **Kaplay (Kaboom)** | ~50KB | Beginner-friendly, Game Loop, Scenes | Education, Prototyping, Beginners |

### 3D Engines
| Engine | Größe | Stärken | Best For |
|--------|-------|---------|----------|
| **Three.js r160+** | ~600KB | Standard, Huge Ecosystem, Shaders, Loaders | General 3D, Visualizations, WebXR |
| **BabylonJS 7+** | ~2MB | Complete Tooling, Editor, Physics, GUI | Enterprise 3D, Complex Scenes, WebXR |
| **PlayCanvas** | ~1MB | Cloud Editor, GLTF Optimized, Mobile-first | Team Collab, Mobile 3D, Ads |
| **Godot 4 Web** | ~10-20MB | Full Engine Export, GDScript/C# | Port Existing Godot Projects |
| **Unity WebGL** | ~5-20MB+ | Full Unity Features, Asset Store | Port Unity Projects, Complex 3D |
| **Copper** | ~200KB | Rust/WASM, ECS, Hot Reload | Rust Developers, High Perf |

### Hybrid / Specialized
- **BitECS / ECSY** – Pure ECS Libraries (Framework-agnostic)
- **Rapier / Box2D-WASM** – Physics Engines (WASM)
- **Colyseus / Nakama / Socket.io** – Multiplayer Backends
- **Workbox / Vite PWA** – PWA/Offline Support

## Projektstruktur

```
web-game/
├── src/
│   ├── main.ts              # Entry Point
│   ├── game.ts              # Game Config, Boot
│   ├── core/
│   │   ├── Game.ts          # Main Game Class
│   │   ├── SceneManager.ts  # Scene Lifecycle
│   │   ├── AssetLoader.ts   # Preload, Cache, Progress
│   │   ├── InputManager.ts  # Keyboard, Mouse, Touch, Gamepad
│   │   ├── AudioManager.ts  # Web Audio API, Howler.js
│   │   ├── SaveManager.ts   # IndexedDB, localStorage, Cloud
│   │   └── Debug.ts         # Dev Tools, Stats, Console
│   ├── scenes/
│   │   ├── BootScene.ts
│   │   ├── PreloadScene.ts
│   │   ├── MenuScene.ts
│   │   ├── GameScene.ts
│   │   ├── PauseScene.ts
│   │   └── GameOverScene.ts
│   ├── entities/
│   │   ├── Player.ts
│   │   ├── Enemy.ts
│   │   ├── Projectile.ts
│   │   └── Pickup.ts
│   ├── systems/
│   │   ├── MovementSystem.ts
│   │   ├── CombatSystem.ts
│   │   ├── PhysicsSystem.ts
│   │   ├── ParticleSystem.ts
│   │   └── AISystem.ts
│   ├── components/          # ECS Components
│   │   ├── Transform.ts
│   │   ├── Velocity.ts
│   │   ├── Health.ts
│   │   ├── Sprite.ts
│   │   └── Collider.ts
│   ├── multiplayer/
│   │   ├── NetworkClient.ts
│   │   ├── Interpolation.ts
│   │   ├── Prediction.ts
│   │   └── Reconciliation.ts
│   ├── ui/
│   │   ├── HUD.ts
│   │   ├── Menus.ts
│   │   └── Settings.ts
│   └── utils/
│       ├── Math.ts
│       ├── Pool.ts          # Object Pooling
│       ├── Random.ts
│       └── Time.ts
├── assets/
│   ├── sprites/
│   ├── audio/
│   ├── maps/                # Tiled JSON
│   ├── shaders/
│   └── fonts/
├── public/
├── index.html
├── vite.config.ts
├── tsconfig.json
├── package.json
└── README.md
```

## Core: Game Loop (RequestAnimationFrame + Fixed Timestep)

```typescript
// src/core/Game.ts
export class Game {
  private canvas: HTMLCanvasElement;
  private ctx: CanvasRenderingContext2D | WebGL2RenderingContext;
  private lastTime = 0;
  private accumulator = 0;
  private readonly FIXED_DT = 1 / 60; // 60 Hz physics
  private readonly MAX_SUBSTEPS = 5;
  private running = false;
  private currentScene: Scene | null = null;
  
  constructor(canvasId: string, private config: GameConfig) {
    this.canvas = document.getElementById(canvasId) as HTMLCanvasElement;
    this.ctx = this.canvas.getContext(config.renderer)!!;
    this.resize();
    window.addEventListener('resize', () => this.resize());
  }
  
  start(initialScene: Scene) {
    this.currentScene = initialScene;
    this.currentScene.init(this);
    this.running = true;
    this.lastTime = performance.now();
    requestAnimationFrame(this.loop.bind(this));
  }
  
  private loop(time: number) {
    if (!this.running) return;
    
    const frameTime = Math.min((time - this.lastTime) / 1000, 0.1); // Cap at 100ms
    this.lastTime = time;
    
    this.accumulator += frameTime;
    
    // Fixed Update (Physics, Logic)
    let subSteps = 0;
    while (this.accumulator >= this.FIXED_DT && subSteps < this.MAX_SUBSTEPS) {
      this.currentScene!!.fixedUpdate(this.FIXED_DT);
      this.accumulator -= this.FIXED_DT;
      subSteps++;
    }
    
    // Variable Update (Animation, Input)
    const alpha = this.accumulator / this.FIXED_DT; // Interpolation factor
    this.currentScene!!.update(frameTime, alpha);
    
    // Render
    this.currentScene!!.render(this.ctx, alpha);
    
    requestAnimationFrame(this.loop.bind(this));
  }
  
  changeScene(newScene: Scene) {
    this.currentScene!!.destroy();
    this.currentScene = newScene;
    this.currentScene.init(this);
  }
  
  private resize() {
    const { innerWidth, innerHeight, devicePixelRatio } = window;
    this.canvas.width = innerWidth * devicePixelRatio;
    this.canvas.height = innerHeight * devicePixelRatio;
    this.canvas.style.width = `${innerWidth}px`;
    this.canvas.style.height = `${innerHeight}px`;
    this.ctx.scale(devicePixelRatio, devicePixelRatio);
    this.currentScene!!.resize?.(innerWidth, innerHeight);
  }
}
```

## Scene Management

```typescript
// src/core/SceneManager.ts
export abstract class Scene {
  protected game!: Game;
  protected entities: Entity[] = [];
  protected systems: System[] = [];
  
  abstract init(game: Game): void;
  abstract fixedUpdate(dt: number): void;
  abstract update(dt: number, alpha: number): void;
  abstract render(ctx: RenderingContext, alpha: number): void;
  abstract destroy(): void;
  resize?(width: number, height: number): void;
  
  addEntity(entity: Entity) { this.entities.push(entity); }
  removeEntity(entity: Entity) { 
    const i = this.entities.indexOf(entity);
    if (i > -1) this.entities.splice(i, 1);
  }
  addSystem(system: System) { this.systems.push(system); }
}
```

## ECS (Entity Component System) – BitECS Style

```typescript
// src/core/ecs.ts
// Ultra-fast ECS using typed arrays (BitECS pattern)

export const World = {
  create: () => ({
    entities: new Uint32Array(10000),
    entityCount: 0,
    components: new Map<string, ComponentArray>(),
    queries: new Map<string, Query>(),
  }),
  
  addEntity: (world) => {
    const id = world.entityCount++;
    world.entities[id] = 1; // alive flag
    return id;
  },
  
  removeEntity: (world, id) => { world.entities[id] = 0; },
  
  addComponent: (world, name, component: ComponentArray) => {
    world.components.set(name, component);
  },
};

export interface ComponentArray {
  data: Float32Array | Uint32Array | Int32Array;
  size: number; // components per entity
}

export function createComponent<T extends number[]>(world, name, size, defaultValues: T) {
  const array = new Float32Array(10000 * size);
  for (let i = 0; i < 10000; i++) {
    array.set(defaultValues, i * size);
  }
  World.addComponent(world, name, { data: array, size });
  return array;
}

// Usage
const Position = createComponent(world, 'Position', 2, [0, 0]);
const Velocity = createComponent(world, 'Velocity', 2, [0, 0]);
const Health = createComponent(world, 'Health', 1, [100]);

// System
function movementSystem(world, dt) {
  const positions = world.components.get('Position')!!.data;
  const velocities = world.components.get('Velocity')!!.data;
  const entities = world.entities;
  
  for (let i = 0; i < world.entityCount; i++) {
    if (!entities[i]) continue;
    const pi = i * 2, vi = i * 2;
    positions[pi] += velocities[vi] * dt;
    positions[pi + 1] += velocities[vi + 1] * dt;
  }
}
```

## Asset Loading (Vite + Custom Loader)

```typescript
// src/core/AssetLoader.ts
export class AssetLoader {
  private cache = new Map<string, any>();
  private loading = new Map<string, Promise<any>>();
  public onProgress: (loaded: number, total: number) => void = () => {};
  
  async loadManifest(manifest: AssetManifest) {
    const entries = Object.entries(manifest);
    let loaded = 0;
    
    await Promise.all(entries.map(async ([key, url]) => {
      const asset = await this.load(key, url);
      loaded++;
      this.onProgress(loaded, entries.length);
      return asset;
    }));
  }
  
  async load(key: string, url: string): Promise<any> {
    if (this.cache.has(key)) return this.cache.get(key);
    if (this.loading.has(key)) return this.loading.get(key);
    
    const promise = (async () => {
      const response = await fetch(url);
      if (!response.ok) throw new Error(`Failed to load ${url}`);
      
      let asset: any;
      if (url.endsWith('.png') || url.endsWith('.jpg') || url.endsWith('.webp')) {
        asset = await this.loadImage(url);
      } else if (url.endsWith('.json') || url.endsWith('.tmx')) {
        asset = await response.json();
      } else if (url.endsWith('.mp3') || url.endsWith('.ogg') || url.endsWith('.wav')) {
        asset = await this.loadAudio(url, response);
      } else if (url.endsWith('.glb') || url.endsWith('.gltf')) {
        asset = await response.arrayBuffer(); // Three.js GLTFLoader
      } else {
        asset = await response.blob();
      }
      
      this.cache.set(key, asset);
      return asset;
    })();
    
    this.loading.set(key, promise);
    try { return await promise; }
    finally { this.loading.delete(key); }
  }
  
  private loadImage(url: string): Promise<HTMLImageElement> {
    return new Promise((resolve, reject) => {
      const img = new Image();
      img.crossOrigin = 'anonymous';
      img.onload = () => resolve(img);
      img.onerror = reject;
      img.src = url;
    });
  }
  
  private async loadAudio(url: string, response: Response) {
    const arrayBuffer = await response.arrayBuffer();
    const audioContext = AudioManager.getContext();
    return audioContext.decodeAudioData(arrayBuffer);
  }
  
  get(key: string) { return this.cache.get(key); }
}

interface AssetManifest {
  [key: string]: string;
}

// Example manifest
const manifest: AssetManifest = {
  'player': 'assets/sprites/player.png',
  'enemy': 'assets/sprites/enemy.png',
  'tileset': 'assets/sprites/tileset.png',
  'map1': 'assets/maps/level1.json',
  'jump': 'assets/audio/jump.ogg',
  'music': 'assets/audio/music.ogg',
};
```

## Input Management (Keyboard, Mouse, Touch, Gamepad)

```typescript
// src/core/InputManager.ts
export enum Action {
  LEFT = 'left', RIGHT = 'right', UP = 'up', DOWN = 'down',
  JUMP = 'jump', ATTACK = 'attack', PAUSE = 'pause',
}

export class InputManager {
  private keyMap: Map<string, Action> = new Map([
    ['ArrowLeft', Action.LEFT], ['KeyA', Action.LEFT],
    ['ArrowRight', Action.RIGHT], ['KeyD', Action.RIGHT],
    ['ArrowUp', Action.UP], ['KeyW', Action.UP],
    ['ArrowDown', Action.DOWN], ['KeyS', Action.DOWN],
    ['Space', Action.JUMP], ['KeyK', Action.ATTACK],
    ['Escape', Action.PAUSE],
  ]);
  
  private pressed = new Set<Action>();
  private justPressed = new Set<Action>();
  private justReleased = new Set<Action>();
  private mouse = { x: 0, y: 0, buttons: 0 };
  private touch = { x: 0, y: 0, active: false };
  private gamepads: Gamepad[] = [];
  
  constructor() {
    window.addEventListener('keydown', this.onKeyDown.bind(this));
    window.addEventListener('keyup', this.onKeyUp.bind(this));
    window.addEventListener('mousemove', e => { this.mouse.x = e.clientX; this.mouse.y = e.clientY; });
    window.addEventListener('mousedown', e => this.mouse.buttons |= 1 << e.button);
    window.addEventListener('mouseup', e => this.mouse.buttons &= ~(1 << e.button));
    window.addEventListener('touchstart', this.onTouch.bind(this), { passive: false });
    window.addEventListener('touchmove', this.onTouch.bind(this), { passive: false });
    window.addEventListener('touchend', e => { this.touch.active = false; });
    window.addEventListener('gamepadconnected', e => this.gamepads[e.gamepad.index] = e.gamepad);
    window.addEventListener('gamepaddisconnected', e => this.gamepads[e.gamepad.index] = null!!);
  }
  
  update() {
    this.justPressed.clear();
    this.justReleased.clear();
    this.pollGamepads();
  }
  
  private pollGamepads() {
    const pads = navigator.getGamepads();
    for (let i = 0; i < pads.length; i++) {
      if (pads[i]) this.gamepads[i] = pads[i];
    }
    // Map gamepad buttons to actions...
  }
  
  private onKeyDown(e: KeyboardEvent) {
    const action = this.keyMap.get(e.code);
    if (action && !this.pressed.has(action)) {
      this.pressed.add(action);
      this.justPressed.add(action);
    }
  }
  
  private onKeyUp(e: KeyboardEvent) {
    const action = this.keyMap.get(e.code);
    if (action) {
      this.pressed.delete(action);
      this.justReleased.add(action);
    }
  }
  
  private onTouch(e: TouchEvent) {
    e.preventDefault();
    const touch = e.touches[0];
    if (touch) {
      this.touch.x = touch.clientX;
      this.touch.y = touch.clientY;
      this.touch.active = true;
    }
  }
  
  isDown(action: Action) { return this.pressed.has(action); }
  isPressed(action: Action) { return this.justPressed.has(action); }
  isReleased(action: Action) { return this.justReleased.has(action); }
  getMouse() { return { ...this.mouse }; }
  getTouch() { return { ...this.touch }; }
}
```

## Audio (Web Audio API)

```typescript
// src/core/AudioManager.ts
export class AudioManager {
  private static ctx: AudioContext;
  private static masterGain: GainNode;
  private static musicGain: GainNode;
  private static sfxGain: GainNode;
  private static buffers = new Map<string, AudioBuffer>();
  private static musicSource: AudioBufferSourceNode | null = null;
  
  static init() {
    this.ctx = new (window.AudioContext || (window as any).webkitAudioContext)();
    this.masterGain = this.ctx.createGain();
    this.musicGain = this.ctx.createGain();
    this.sfxGain = this.ctx.createGain();
    this.musicGain.connect(this.masterGain);
    this.sfxGain.connect(this.masterGain);
    this.masterGain.connect(this.ctx.destination);
    this.masterGain.gain.value = 1;
    this.musicGain.gain.value = 0.5;
    this.sfxGain.gain.value = 1;
  }
  
  static getContext() { return this.ctx; }
  
  static async load(key: string, url: string) {
    const response = await fetch(url);
    const arrayBuffer = await response.arrayBuffer();
    const buffer = await this.ctx.decodeAudioData(arrayBuffer);
    this.buffers.set(key, buffer);
  }
  
  static playSfx(key: string, options: { volume?: number; rate?: number; loop?: boolean } = {}) {
    const buffer = this.buffers.get(key);
    if (!buffer) return;
    
    const source = this.ctx.createBufferSource();
    source.buffer = buffer;
    source.playbackRate.value = options.rate ?? 1;
    source.loop = options.loop ?? false;
    
    const gain = this.ctx.createGain();
    gain.gain.value = options.volume ?? 1;
    gain.connect(this.sfxGain);
    
    source.connect(gain);
    source.start(0);
    return { stop: () => source.stop() };
  }
  
  static playMusic(key: string, options: { volume?: number; loop?: boolean; fadeIn?: number } = {}) {
    this.stopMusic();
    const buffer = this.buffers.get(key);
    if (!buffer) return;
    
    this.musicSource = this.ctx.createBufferSource();
    this.musicSource.buffer = buffer;
    this.musicSource.loop = options.loop ?? true;
    
    const gain = this.ctx.createGain();
    gain.gain.value = 0;
    gain.connect(this.musicGain);
    
    this.musicSource.connect(gain);
    this.musicSource.start(0);
    
    if (options.fadeIn) {
      gain.gain.setTargetAtTime(options.volume ?? 0.5, this.ctx.currentTime, options.fadeIn / 1000);
    } else {
      gain.gain.value = options.volume ?? 0.5;
    }
  }
  
  static stopMusic(fadeOut = 500) {
    if (this.musicSource) {
      this.musicSource.stop(this.ctx.currentTime + fadeOut / 1000);
      this.musicSource = null;
    }
  }
  
  static setMasterVolume(v: number) { this.masterGain.gain.value = v; }
  static setMusicVolume(v: number) { this.musicGain.gain.value = v; }
  static setSfxVolume(v: number) { this.sfxGain.gain.value = v; }
}
```

## Particle System (Canvas2D / WebGL)

```typescript
// src/systems/ParticleSystem.ts
interface Particle {
  x: number; y: number;
  vx: number; vy: number;
  life: number; maxLife: number;
  size: number; startSize: number; endSize: number;
  color: string; alpha: number;
  rotation: number; rotationSpeed: number;
  gravity: number;
}

export class ParticleSystem {
  private particles: Particle[] = [];
  private pool: Particle[] = [];
  private maxParticles = 1000;
  
  emit(config: ParticleConfig) {
    for (let i = 0; i < config.count; i++) {
      const p = this.pool.pop() || this.createParticle();
      this.initParticle(p, config);
      this.particles.push(p);
    }
  }
  
  private createParticle(): Particle {
    return { x: 0, y: 0, vx: 0, vy: 0, life: 0, maxLife: 1, size: 1, startSize: 1, endSize: 0, color: '#fff', alpha: 1, rotation: 0, rotationSpeed: 0, gravity: 0 };
  }
  
  private initParticle(p: Particle, c: ParticleConfig) {
    p.x = c.x + (Math.random() - 0.5) * c.spreadX;
    p.y = c.y + (Math.random() - 0.5) * c.spreadY;
    const angle = c.angle + (Math.random() - 0.5) * c.angleSpread;
    const speed = c.speedMin + Math.random() * (c.speedMax - c.speedMin);
    p.vx = Math.cos(angle) * speed;
    p.vy = Math.sin(angle) * speed;
    p.life = p.maxLife = c.lifeMin + Math.random() * (c.lifeMax - c.lifeMin);
    p.startSize = c.sizeMin + Math.random() * (c.sizeMax - c.sizeMin);
    p.endSize = c.endSize;
    p.size = p.startSize;
    p.color = c.colors[Math.floor(Math.random() * c.colors.length)];
    p.alpha = 1;
    p.rotation = Math.random() * Math.PI * 2;
    p.rotationSpeed = (Math.random() - 0.5) * c.rotationSpeed;
    p.gravity = c.gravity;
  }
  
  update(dt: number) {
    for (let i = this.particles.length - 1; i >= 0; i--) {
      const p = this.particles[i];
      p.life -= dt;
      if (p.life <= 0) {
        this.pool.push(this.particles.splice(i, 1)[0]);
        continue;
      }
      const t = 1 - p.life / p.maxLife;
      p.x += p.vx * dt;
      p.y += p.vy * dt;
      p.vy += p.gravity * dt;
      p.size = p.startSize + (p.endSize - p.startSize) * t;
      p.alpha = 1 - t;
      p.rotation += p.rotationSpeed * dt;
    }
  }
  
  render(ctx: CanvasRenderingContext2D) {
    for (const p of this.particles) {
      ctx.save();
      ctx.globalAlpha = p.alpha;
      ctx.translate(p.x, p.y);
      ctx.rotate(p.rotation);
      ctx.fillStyle = p.color;
      ctx.fillRect(-p.size/2, -p.size/2, p.size, p.size);
      ctx.restore();
    }
  }
}

interface ParticleConfig {
  x: number; y: number;
  count: number;
  spreadX: number; spreadY: number;
  angle: number; angleSpread: number;
  speedMin: number; speedMax: number;
  lifeMin: number; lifeMax: number;
  sizeMin: number; sizeMax: number; endSize: number;
  colors: string[];
  rotationSpeed: number;
  gravity: number;
}
```

## Multiplayer (Client-Side Prediction + Reconciliation)

```typescript
// src/multiplayer/NetworkClient.ts
export class NetworkClient {
  private ws: WebSocket | null = null;
  private readonly serverUrl: string;
  private pendingInputs: Map<number, InputSnapshot> = new Map();
  private lastAckedSequence = 0;
  private sequence = 0;
  private interpolationBuffer: EntityState[] = [];
  private onStateUpdate: (state: GameState) => void;
  
  constructor(serverUrl: string, onStateUpdate: (state: GameState) => void) {
    this.serverUrl = serverUrl;
    this.onStateUpdate = onStateUpdate;
  }
  
  connect() {
    this.ws = new WebSocket(this.serverUrl);
    this.ws.binaryType = 'arraybuffer';
    this.ws.onopen = () => console.log('Connected');
    this.ws.onmessage = this.onMessage.bind(this);
    this.ws.onclose = () => setTimeout(() => this.connect(), 2000);
  }
  
  sendInput(input: InputState, timestamp: number) {
    const seq = this.sequence++;
    const snapshot: InputSnapshot = { sequence: seq, input, timestamp };
    this.pendingInputs.set(seq, snapshot);
    
    this.ws!!.send(encode({ type: 'input', sequence: seq, input, timestamp }));
    
    // Client-side prediction: apply immediately
    this.applyInput(input);
  }
  
  private onMessage(event: MessageEvent) {
    const msg = decode(event.data);
    switch (msg.type) {
      case 'state':
        this.reconcile(msg);
        this.interpolationBuffer.push(msg.state);
        if (this.interpolationBuffer.length > 2) this.interpolationBuffer.shift();
        break;
      case 'ack':
        this.lastAckedSequence = msg.sequence;
        this.pendingInputs.delete(msg.sequence);
        break;
      case 'snapshot':
        this.onStateUpdate(msg.state);
        break;
    }
  }
  
  private reconcile(msg: ServerStateMessage) {
    // Find the acknowledged input
    const ackedInput = this.pendingInputs.get(msg.sequence);
    if (!ackedInput) return;
    
    // Re-simulate from server state
    let state = msg.state;
    for (const [seq, input] of this.pendingInputs) {
      if (seq > msg.sequence) {
        state = simulate(state, input.input, 1/60);
      }
    }
    
    // Correct if divergence > threshold
    if (divergence(state, this.predictedState) > 0.1) {
      this.predictedState = state; // Hard correction
    }
  }
  
  getInterpolatedState(alpha: number): GameState {
    if (this.interpolationBuffer.length < 2) return this.interpolationBuffer[0]!!;
    const [prev, curr] = this.interpolationBuffer;
    return interpolate(prev, curr, alpha);
  }
}
```

## Performance Optimization

### Object Pooling
```typescript
// src/utils/Pool.ts
export class Pool<T> {
  private pool: T[] = [];
  private createFn: () => T;
  private resetFn: (obj: T) => void;
  
  constructor(createFn: () => T, resetFn: (obj: T) => void, initialSize = 50) {
    this.createFn = createFn;
    this.resetFn = resetFn;
    for (let i = 0; i < initialSize; i++) this.pool.push(createFn());
  }
  
  acquire(): T { return this.pool.pop() ?? this.createFn(); }
  release(obj: T) { this.resetFn(obj); this.pool.push(obj); }
  clear() { this.pool.length = 0; }
}

// Usage
const bulletPool = new Pool(
  () => ({ x: 0, y: 0, vx: 0, vy: 0, active: false, damage: 10 }),
  (b) => { b.active = false; b.x = b.y = b.vx = b.vy = 0; }
);
```

### Texture Atlas / Sprite Sheets
```typescript
// Phaser 3 Example
this.load.atlas('player', 'assets/player.png', 'assets/player.json');
// player.json contains frame definitions

// PixiJS
const sheet = await PIXI.Assets.load('assets/spritesheet.json');
const frames = sheet.animations['run']; // ['run_0', 'run_1', ...]
```

### Web Workers (Heavy Computation)
```typescript
// src/workers/pathfinding.worker.ts
self.onmessage = (e) => {
  const { grid, start, end } = e.data;
  const path = aStar(grid, start, end);
  self.postMessage({ path, id: e.data.id });
};

// Main thread
const worker = new Worker(new URL('./pathfinding.worker.ts', import.meta.url));
worker.postMessage({ grid, start, end, id: 1 });
worker.onmessage = (e) => { /* handle path */ };
```

## PWA / Offline Support (Vite PWA)

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import { VitePWA } from 'vite-plugin-pwa';

export default defineConfig({
  plugins: [
    VitePWA({
      registerType: 'autoUpdate',
      includeAssets: ['favicon.ico', 'apple-touch-icon.png'],
      manifest: {
        name: 'My Web Game',
        short_name: 'Game',
        description: 'A web game',
        theme_color: '#1a1a2e',
        background_color: '#1a1a2e',
        display: 'fullscreen',
        orientation: 'landscape',
        icons: [
          { src: 'pwa-192x192.png', sizes: '192x192', type: 'image/png' },
          { src: 'pwa-512x512.png', sizes: '512x512', type: 'image/png' },
        ],
      },
      workbox: {
        globPatterns: ['**/*.{js,css,html,ico,png,svg,woff2,json,mp3,ogg}'],
        runtimeCaching: [
          { urlPattern: /^https:\/\/api\./, handler: 'NetworkFirst', options: { cacheName: 'api-cache', expiration: { maxEntries: 50, maxAgeSeconds: 60 * 60 * 24 } } },
        ],
      },
    }),
  ],
});
```

```html
<!-- index.html -->
<link rel="manifest" href="/manifest.webmanifest">
<meta name="theme-color" content="#1a1a2e">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="My Game">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```

```typescript
// src/core/PWAManager.ts
export class PWAManager {
  static async register() {
    if ('serviceWorker' in navigator) {
      const reg = await navigator.serviceWorker.register('/sw.js');
      console.log('SW registered:', reg.scope);
      
      // Update handling
      reg.addEventListener('updatefound', () => {
        const newWorker = reg.installing;
        newWorker!!.addEventListener('statechange', () => {
          if (newWorker.state === 'installed' && navigator.serviceWorker.controller) {
            this.showUpdatePrompt();
          }
        });
      });
    }
  }
  
  static showUpdatePrompt() {
    if (confirm('New version available! Reload?')) {
      window.location.reload();
    }
  }
  
  static async installPrompt() {
    // Handle beforeinstallprompt event for manual install button
  }
}
```

## Mobile Optimization

```css
/* Mobile-first CSS */
:root {
  --safe-area-inset-top: env(safe-area-inset-top);
  --safe-area-inset-bottom: env(safe-area-inset-bottom);
  --safe-area-inset-left: env(safe-area-inset-left);
  --safe-area-inset-right: env(safe-area-inset-right);
}

canvas {
  touch-action: none; /* Disable scroll/zoom */
  -webkit-user-select: none;
  user-select: none;
}

@media (max-width: 768px) {
  .ui-button { min-height: 48px; min-width: 48px; } /* Touch targets */
  .hud { padding: env(safe-area-inset-top) env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left); }
}

@media (hover: none) and (pointer: coarse) {
  /* Touch-only devices */
  .tooltip { display: none; }
}
```

```typescript
// Touch Controls (Virtual Joystick)
export class VirtualJoystick {
  private container: HTMLDivElement;
  private stick: HTMLDivElement;
  private base: HTMLDivElement;
  private active = false;
  private value = { x: 0, y: 0 };
  
  constructor() {
    this.createDOM();
    this.bindEvents();
  }
  
  private createDOM() {
    this.container = document.createElement('div');
    this.container.className = 'virtual-joystick';
    this.container.style.cssText = `
      position: fixed; left: 20px; bottom: 20px; width: 120px; height: 120px;
      touch-action: none; z-index: 100; opacity: 0.7;
    `;
    this.base = this.createCircle(120, 'rgba(255,255,255,0.2)');
    this.stick = this.createCircle(50, 'rgba(255,255,255,0.6)');
    this.container.append(this.base, this.stick);
    document.body.appendChild(this.container);
  }
  
  private bindEvents() {
    this.container.addEventListener('touchstart', this.onStart.bind(this), { passive: false });
    this.container.addEventListener('touchmove', this.onMove.bind(this), { passive: false });
    this.container.addEventListener('touchend', this.onEnd.bind(this));
  }
  
  private onStart(e: TouchEvent) { e.preventDefault(); this.active = true; this.onMove(e); }
  private onMove(e: TouchEvent) { 
    if (!this.active) return;
    e.preventDefault();
    const touch = e.touches[0];
    const rect = this.container.getBoundingClientRect();
    const x = touch.clientX - rect.left - rect.width/2;
    const y = touch.clientY - rect.top - rect.height/2;
    const dist = Math.min(Math.hypot(x, y), rect.width/2 - 25);
    const angle = Math.atan2(y, x);
    this.stick.style.transform = `translate(${Math.cos(angle) * dist}px, ${Math.sin(angle) * dist}px)`;
    this.value = { x: Math.cos(angle) * dist / (rect.width/2), y: Math.sin(angle) * dist / (rect.width/2) };
  }
  private onEnd() { this.active = false; this.value = { x: 0, y: 0 }; this.stick.style.transform = 'translate(0, 0)'; }
  
  getValue() { return this.value; }
}
```

## Build & Deploy (Vite)

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import { resolve } from 'path';

export default defineConfig({
  root: '.',
  publicDir: 'public',
  build: {
    outDir: 'dist',
    assetsDir: 'assets',
    minify: 'terser',
    terserOptions: {
      compress: { drop_console: true, drop_debugger: true, pure_funcs: ['console.log'] },
      mangle: true,
    },
    rollupOptions: {
      input: { main: resolve(__dirname, 'index.html') },
      output: {
        manualChunks: { phaser: ['phaser'], pixi: ['pixi.js'], three: ['three'] },
        assetFileNames: 'assets/[name]-[hash][extname]',
        chunkFileNames: 'assets/[name]-[hash].js',
        entryFileNames: 'assets/[name]-[hash].js',
      },
    },
    target: 'es2020',
    cssCodeSplit: true,
    reportCompressedSize: true,
    chunkSizeWarningLimit: 500,
  },
  server: { port: 3000, open: true, headers: { 'Cross-Origin-Embedder-Policy': 'require-corp', 'Cross-Origin-Opener-Policy': 'same-origin' } },
  preview: { port: 4173 },
  esbuild: { treeShaking: true, legalComments: 'none' },
});
```

```bash
# Build commands
npm run dev          # Dev server
npm run build        # Production build
npm run preview      # Preview production build
npm run deploy       # Deploy to Netlify/Vercel/Cloudflare Pages
```

## Deployment Targets

| Platform | Config | Advantages |
|----------|--------|------------|
| **Netlify** | `netlify.toml` | Forms, Functions, Edge, Free tier |
| **Vercel** | `vercel.json` | Edge Network, Analytics, Free tier |
| **Cloudflare Pages** | `_redirects` | Workers, KV, D1, Free unlimited |
| **GitHub Pages** | `.github/workflows/` | Free, Custom Domain |
| **Firebase Hosting** | `firebase.json` | CDN, Rewrites, Free tier |
| **Surge.sh** | `surge` CLI | Simple, Free, Custom Domain |

```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    Cache-Control = "public, max-age=31536000, immutable"
```

## Testing & Debugging

```typescript
// src/core/Debug.ts
export class Debug {
  static enabled = import.meta.env.DEV;
  static stats = new Stats(); // stats.js
  static panels = new Map<string, Dat.GUI>(); // dat.gui
  
  static init() {
    if (!this.enabled) return;
    document.body.appendChild(this.stats.dom);
    this.stats.showPanel(0); // FPS
  }
  
  static update() { if (this.enabled) this.stats.update(); }
  
  static addPanel(name: string, obj: any) {
    if (!this.enabled) return;
    const gui = new dat.GUI({ name });
    this.panels.set(name, gui);
    return gui;
  }
  
  static log(...args: any[]) { if (this.enabled) console.log('[DEBUG]', ...args); }
  static warn(...args: any[]) { if (this.enabled) console.warn('[WARN]', ...args); }
  static error(...args: any[]) { console.error('[ERROR]', ...args); }
}

// Performance Monitoring
export function measurePerformance(name: string, fn: () => void) {
  const start = performance.now();
  fn();
  const end = performance.now();
  if (end - start > 16.67) { // > 1 frame
    Debug.warn(`${name} took ${(end - start).toFixed(2)}ms`);
  }
}
```

## Referenzen & Ressourcen

- **Phaser 3**: https://phaser.io/phaser3, Examples: https://phaser.io/examples
- **PixiJS v8**: https://pixijs.com/, Guides: https://pixijs.com/guides/
- **Three.js**: https://threejs.org/, Manual: https://threejs.org/manual/
- **Babylon.js**: https://babylonjs.com/, Docs: https://doc.babylonjs.com/
- **WebGPU**: https://gpuweb.github.io/gpuweb/, Samples: https://webgpu.github.io/webgpu-samples/
- **Web Audio API**: https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API
- **Gamepad API**: https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API
- **WebRTC**: https://webrtc.org/, Multiplayer: https://github.com/colyseus/colyseus
- **BitECS**: https://github.com/bitecs/bitecs
- **Rapier.js**: https://rapier.rs/docs/user_guides/javascript/getting_started_js
- **PWA**: https://web.dev/progressive-web-apps/, Workbox: https://developer.chrome.com/docs/workbox/
- **Vite PWA**: https://vite-pwa-org.netlify.app/
- **Performance**: https://web.dev/fast/, https://developer.chrome.com/docs/lighthouse/performance/
- **Mobile**: https://web.dev/mobile/, Touch: https://developer.mozilla.org/en-US/docs/Web/API/Touch_events