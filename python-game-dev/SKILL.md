---
name: python-game-dev
description: Professionelle Python Game Development - Pygame, Arcade, Panda3D, Godot (Python), Engines, Patterns, Performance, Distribution
---

# Python Game Development Skill

Umfassender Skill für professionelle Game-Entwicklung mit Python.

## Engines & Frameworks

### 2D
| Engine | Stärken | Einsatzbereich |
|--------|---------|----------------|
| **pygame** | Low-level, volle Kontrolle, riesige Community | Arcade, Retro, Prototypes |
| **arcade** | Modernes API, built-in Sprites/Physics, Type Hints | 2D Platformer, Top-Down, Education |
| **pyglet** | OpenGL-Wrapper, Multimedia, No dependencies | Custom Rendering, Audio-heavy |
| **kivy** | Multi-touch, Mobile (Android/iOS), UI-heavy | Mobile Games, Touch-Interfaces |

### 3D
| Engine | Stärken | Einsatzbereich |
|--------|---------|----------------|
| **panda3d** | Mature, C++ Core, Python Scripting, Bullet Physics | 3D Games, Simulationen, VR |
| **ursina** | Einfach, Entity-Component, Shader-Support | Rapid Prototyping, Indie 3D |
| **godot (python)** | Godot 4+ mit Python.NET, volle Engine | Commercial 2D/3D, Export überall |

### Hybrid / Specialized
- **ren'py** – Visual Novels, Story Games
- **evennia** – MUDs, Text-based Multiplayer
- **esper / ecs** – ECS Pattern (Entity Component System)

## Projektstruktur (Best Practice)

```
mygame/
├── src/
│   ├── __init__.py
│   ├── main.py              # Entry point
│   ├── config.py            # Settings, Constants
│   ├── core/
│   │   ├── __init__.py
│   │   ├── engine.py        # Game Loop, State Machine
│   │   ├── scene.py         # Scene Management
│   │   ├── entity.py        # Base Entity / ECS
│   │   └── events.py        # Event System
│   ├── systems/
│   │   ├── __init__.py
│   │   ├── render.py
│   │   ├── physics.py
│   │   ├── input.py
│   │   ├── audio.py
│   │   └── ai.py
│   ├── components/
│   │   ├── __init__.py
│   │   ├── transform.py
│   │   ├── sprite.py
│   │   ├── collider.py
│   │   └── health.py
│   ├── scenes/
│   │   ├── __init__.py
│   │   ├── menu.py
│   │   ├── gameplay.py
│   │   └── gameover.py
│   ├── assets/
│   │   ├── images/
│   │   ├── audio/
│   │   ├── fonts/
│   │   └── data/            # JSON, YAML, CSV
│   └── utils/
│       ├── __init__.py
│       ├── math.py
│       ├── debug.py
│       └── profiler.py
├── tests/
├── assets/                  # Build-time assets
├── build/                   # Distribution output
├── pyproject.toml
├── README.md
└── LICENSE
```

## Core Patterns

### Game Loop (Fixed Timestep)
```python
# src/core/engine.py
import time
from dataclasses import dataclass

@dataclass
class GameConfig:
    fps: int = 60
    fixed_dt: float = 1/60
    max_frame_skip: int = 5

class GameEngine:
    def __init__(self, config: GameConfig):
        self.config = config
        self.running = False
        self.accumulator = 0.0
        self.last_time = time.perf_counter()
    
    def run(self, initial_scene):
        self.running = True
        self.scene = initial_scene
        self.scene.enter()
        
        while self.running:
            current = time.perf_counter()
            frame_time = current - self.last_time
            self.last_time = current
            
            # Input
            self.handle_events()
            
            # Fixed Update (Physics, Logic)
            self.accumulator += frame_time
            steps = 0
            while self.accumulator >= self.config.fixed_dt and steps < self.config.max_frame_skip:
                self.fixed_update(self.config.fixed_dt)
                self.accumulator -= self.config.fixed_dt
                steps += 1
            
            # Variable Update (Animation, UI)
            self.update(frame_time)
            
            # Render
            self.render()
    
    def fixed_update(self, dt): self.scene.fixed_update(dt)
    def update(self, dt): self.scene.update(dt)
    def render(self): self.scene.render()
    def handle_events(self): ...
```

### Scene Management
```python
# src/core/scene.py
from abc import ABC, abstractmethod
from typing import Optional

class Scene(ABC):
    def __init__(self, engine: 'GameEngine'):
        self.engine = engine
        self.entities = []
        self.systems = []
    
    @abstractmethod
    def enter(self): ...
    @abstractmethod
    def exit(self): ...
    @abstractmethod
    def fixed_update(self, dt): ...
    @abstractmethod
    def update(self, dt): ...
    @abstractmethod
    def render(self): ...
    
    def switch_scene(self, new_scene: 'Scene'):
        self.exit()
        new_scene.enter()
        self.engine.scene = new_scene
```

### ECS (Entity Component System) – Leichtgewichtig
```python
# src/core/entity.py
from dataclasses import dataclass, field
from typing import Dict, Type, TypeVar, Generic
from uuid import uuid4

T = TypeVar('T')

@dataclass
class Component:
    pass

@dataclass
class Transform(Component):
    x: float = 0
    y: float = 0
    rotation: float = 0
    scale_x: float = 1
    scale_y: float = 1

class Entity:
    def __init__(self, name: str = ""):
        self.id = uuid4()
        self.name = name
        self._components: Dict[Type, Component] = {}
        self.active = True
    
    def add(self, component: Component) -> 'Entity':
        self._components[type(component)] = component
        return self
    
    def get(self, component_type: Type[T]) -> T | None:
        return self._components.get(component_type)
    
    def has(self, component_type: Type) -> bool:
        return component_type in self._components
    
    def remove(self, component_type: Type) -> bool:
        return self._components.pop(component_type, None) is not None

class World:
    def __init__(self):
        self.entities: Dict[uuid4, Entity] = {}
        self._systems = []
    
    def create_entity(self, name: str = "") -> Entity:
        e = Entity(name)
        self.entities[e.id] = e
        return e
    
    def destroy_entity(self, entity: Entity):
        self.entities.pop(entity.id, None)
    
    def query(self, *components: Type) -> list[Entity]:
        return [e for e in self.entities.values() 
                if e.active and all(e.has(c) for c in components)]
    
    def add_system(self, system): self._systems.append(system)
    def update(self, dt): [s.update(self, dt) for s in self._systems]
```

## Asset Management
```python
# src/utils/assets.py
from pathlib import Path
from functools import lru_cache
import pygame  # or arcade, pyglet

class AssetManager:
    def __init__(self, base_path: Path):
        self.base_path = base_path
        self._cache = {}
    
    @lru_cache(maxsize=128)
    def image(self, path: str, convert_alpha: bool = True):
        full = self.base_path / "images" / path
        img = pygame.image.load(str(full))
        return img.convert_alpha() if convert_alpha else img.convert()
    
    @lru_cache(maxsize=64)
    def sound(self, path: str):
        full = self.base_path / "audio" / path
        return pygame.mixer.Sound(str(full))
    
    @lru_cache(maxsize=32)
    def font(self, path: str, size: int):
        full = self.base_path / "fonts" / path
        return pygame.font.Font(str(full), size)
    
    def data(self, path: str):
        import json
        full = self.base_path / "data" / path
        return json.loads(full.read_text())
```

## Input System
```python
# src/systems/input.py
from dataclasses import dataclass
from enum import IntEnum
import pygame

class Action(IntEnum):
    MOVE_LEFT = 1
    MOVE_RIGHT = 2
    JUMP = 3
    ATTACK = 4
    PAUSE = 5

@dataclass
class InputState:
    pressed: set[Action] = field(default_factory=set)
    held: set[Action] = field(default_factory=set)
    released: set[Action] = field(default_factory=set)
    mouse_pos: tuple = (0, 0)
    mouse_pressed: tuple = (False, False, False)

class InputSystem:
    def __init__(self):
        self.state = InputState()
        self.key_map = {
            pygame.K_LEFT: Action.MOVE_LEFT,
            pygame.K_RIGHT: Action.MOVE_RIGHT,
            pygame.K_SPACE: Action.JUMP,
            pygame.K_z: Action.ATTACK,
            pygame.K_ESCAPE: Action.PAUSE,
        }
    
    def process_events(self, events):
        self.state.pressed.clear()
        self.state.released.clear()
        self.state.mouse_pos = pygame.mouse.get_pos()
        self.state.mouse_pressed = pygame.mouse.get_pressed(3)
        
        for event in events:
            if event.type == pygame.KEYDOWN and event.key in self.key_map:
                action = self.key_map[event.key]
                self.state.pressed.add(action)
                self.state.held.add(action)
            elif event.type == pygame.KEYUP and event.key in self.key_map:
                action = self.key_map[event.key]
                self.state.released.add(action)
                self.state.held.discard(action)
    
    def is_pressed(self, action: Action) -> bool: return action in self.state.pressed
    def is_held(self, action: Action) -> bool: return action in self.state.held
    def is_released(self, action: Action) -> bool: return action in self.state.released
```

## Physics Integration (Arcade / Pymunk)
```python
# src/systems/physics.py
import pymunk
from src.core.entity import Entity
from src.components.transform import Transform
from src.components.collider import Collider, ColliderType

class PhysicsSystem:
    def __init__(self, gravity=(0, -900)):
        self.space = pymunk.Space()
        self.space.gravity = gravity
        self._body_map: dict[Entity, pymunk.Body] = {}
    
    def add_entity(self, entity: Entity):
        transform = entity.get(Transform)
        collider = entity.get(Collider)
        if not transform or not collider: return
        
        body = pymunk.Body(
            mass=collider.mass if collider.dynamic else 0,
            moment=pymunk.moment_for_box(collider.mass, (collider.width, collider.height))
            if collider.dynamic else float('inf')
        )
        body.position = transform.x, transform.y
        
        shape = pymunk.Poly.create_box(body, (collider.width, collider.height))
        shape.friction = collider.friction
        shape.elasticity = collider.restitution
        shape.collision_type = collider.collision_type
        shape.entity = entity
        
        self.space.add(body, shape)
        self._body_map[entity] = body
    
    def update(self, world, dt: float):
        self.space.step(dt)
        for entity, body in self._body_map.items():
            if entity.active:
                transform = entity.get(Transform)
                if transform:
                    transform.x, transform.y = body.position
                    transform.rotation = body.angle
```

## Audio System
```python
# src/systems/audio.py
import pygame
from pathlib import Path

class AudioSystem:
    def __init__(self, asset_manager):
        self.assets = asset_manager
        self.channels = {}
        self.music_volume = 0.7
        self.sfx_volume = 1.0
        pygame.mixer.init(frequency=44100, size=-16, channels=2, buffer=512)
    
    def play_sfx(self, name: str, volume: float = 1.0, loops: int = 0):
        sound = self.assets.sound(name)
        channel = sound.play(loops=loops)
        if channel:
            channel.set_volume(volume * self.sfx_volume)
            self.channels[name] = channel
        return channel
    
    def play_music(self, name: str, volume: float = 1.0, loops: int = -1, fade_ms: int = 0):
        path = self.assets.base_path / "audio" / name
        pygame.mixer.music.load(str(path))
        pygame.mixer.music.set_volume(volume * self.music_volume)
        pygame.mixer.music.play(loops=loops, fade_ms=fade_ms)
    
    def stop_music(self, fade_ms: int = 500):
        pygame.mixer.music.fadeout(fade_ms)
    
    def set_music_volume(self, v: float): 
        self.music_volume = v
        pygame.mixer.music.set_volume(v * self.music_volume)
    
    def set_sfx_volume(self, v: float): self.sfx_volume = v
```

## Performance & Profiling
```python
# src/utils/profiler.py
import time
import cProfile
import pstats
from contextlib import contextmanager
from functools import wraps

class Profiler:
    def __init__(self):
        self.profiler = cProfile.Profile()
        self.enabled = False
        self.frame_times = []
    
    @contextmanager
    def profile(self, name: str = "frame"):
        if not self.enabled:
            yield
            return
        self.profiler.enable()
        start = time.perf_counter()
        try:
            yield
        finally:
            elapsed = time.perf_counter() - start
            self.frame_times.append(elapsed)
            self.profiler.disable()
    
    def print_stats(self, sort_by='cumulative', limit=20):
        stats = pstats.Stats(self.profiler).sort_stats(sort_by)
        stats.print_stats(limit)
    
    def get_fps(self) -> float:
        if not self.frame_times: return 0
        return 1.0 / (sum(self.frame_times[-60:]) / min(len(self.frame_times), 60))

# Decorator für Functions
def profile(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        profiler = Profiler()
        with profiler.profile(func.__name__):
            return func(*args, **kwargs)
    return wrapper
```

## Distribution / Packaging

### pyproject.toml (Modern)
```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "mygame"
version = "1.0.0"
description = "My Awesome Game"
readme = "README.md"
license = {text = "MIT"}
requires-python = ">=3.10"
dependencies = [
    "pygame>=2.5",
    "pymunk>=6.5",
    "numpy>=1.24",
]
optional-dependencies = {
    "dev" = ["pytest", "ruff", "mypy", "pyinstaller"],
    "arcade" = ["arcade>=3.0"],
    "panda3d" = ["panda3d>=1.10"],
}

[project.scripts]
mygame = "src.main:main"

[tool.hatch.build.targets.wheel]
packages = ["src"]

[tool.pyinstaller]
console = false
icon = "assets/images/icon.ico"
add-data = [
    "assets/images/*:assets/images",
    "assets/audio/*:assets/audio",
    "assets/fonts/*:assets/fonts",
    "assets/data/*:assets/data",
]
hidden-imports = ["pygame", "pymunk", "numpy"]
```

### Build Commands
```bash
# Development
pip install -e .[dev]
python -m src.main

# Production Build (PyInstaller)
pyinstaller --clean --noconfirm \
  --add-data "assets:assets" \
  --hidden-import pygame --hidden-import pymunk \
  src/main.py

# Or use hatch
hatch build
hatch run build:wheel

# Mobile (Kivy/Buildozer)
buildozer android debug deploy run
```

## Testing
```python
# tests/test_physics.py
import pytest
from src.core.entity import Entity, World
from src.components.transform import Transform
from src.components.collider import Collider
from src.systems.physics import PhysicsSystem

def test_physics_gravity():
    world = World()
    physics = PhysicsSystem(gravity=(0, -900))
    
    entity = world.create_entity("test")
    entity.add(Transform(x=0, y=100))
    entity.add(Collider(width=32, height=32, mass=1, dynamic=True))
    
    physics.add_entity(entity)
    physics.update(world, 1/60)
    
    # After 1 frame at 60fps, y should decrease
    assert entity.get(Transform).y < 100

def test_collision_detection():
    # Setup two entities, check collision callback
    pass
```

## Debugging Tools
```python
# src/utils/debug.py
import pygame
from src.core.entity import Entity

class DebugDrawer:
    def __init__(self, screen, font):
        self.screen = screen
        self.font = font
        self.enabled = False
        self.show_hitboxes = False
        self.show_fps = True
        self.show_entity_count = True
    
    def draw(self, world, fps: float):
        if not self.enabled: return
        
        y = 10
        if self.show_fps:
            self._draw_text(f"FPS: {fps:.1f}", (10, y)); y += 20
        if self.show_entity_count:
            self._draw_text(f"Entities: {len(world.entities)}", (10, y)); y += 20
        
        if self.show_hitboxes:
            for entity in world.entities.values():
                if entity.active:
                    t = entity.get(Transform)
                    c = entity.get(Collider)
                    if t and c:
                        rect = pygame.Rect(t.x - c.width/2, t.y - c.height/2, c.width, c.height)
                        pygame.draw.rect(self.screen, (255, 0, 0), rect, 1)
    
    def _draw_text(self, text, pos, color=(255, 255, 255)):
        surf = self.font.render(text, True, color)
        self.screen.blit(surf, pos)
```

## Referenzen & Ressourcen
- **pygame**: https://www.pygame.org/docs/
- **Arcade**: https://api.arcade.academy/
- **Panda3D**: https://docs.panda3d.org/
- **Pymunk**: http://www.pymunk.org/
- **Game Programming Patterns**: http://gameprogrammingpatterns.com/
- **Entity Component System**: https://en.wikipedia.org/wiki/Entity_component_system
- **Fix Your Timestep**: https://gafferongames.com/post/fix_your_timestep/