# 2D-RETRO-Core

**A Modular 2D Game Development Core built with Godot 3.6.3**

2D-RETRO-Core is an experimental 2D game development framework built with Godot 3.6.3.

The project focuses on a modular architecture in which rendering, movement, events, map transitions, and scrolling are handled by independent engine components.

It also integrates Excel VBA as a dedicated data editing and management environment, allowing game data to be created and maintained outside the Godot runtime.

---

## 1. Core Concept

The goal of 2D-RETRO-Core is to build a flexible and expandable foundation for 2D game development.

Rather than relying on a single monolithic system, the project separates core game functions into independent engines.

Key concepts:

- Modular Engine Architecture
- Independent Movement Systems
- Custom 2D Rendering
- Data-driven Game Development
- Excel VBA Integration
- CSV-based Data Exchange

The project is designed to make 2D game creation understandable, expandable, and enjoyable.

## 2. Core Architecture

The core architecture consists of a 2D Renderer and multiple independent engine components.

### 2D Renderer

The rendering system is responsible for displaying maps, layers, and other visual elements.

Grid-based rendering integration is still under development.

### Engine Components

- **Route Engine**  
  Handles route-based character movement using Tween.

- **Grid Engine**  
  Handles grid-based movement using Tween.

- **Extra Engine**  
  Provides flexible movement and motion control for various objects and characters.

- **Transition Engine**  
  Manages map transitions and player position synchronization.

- **Event Engine**  
  Handles event-related game logic and data.

- **Scroll Engine**  
  Controls map scrolling and layer movement, including Parallax Mode.

- **Sprite Engine (Planned)**  
  Will handle sprite display and related visual functionality.

These components are designed to work together while maintaining independent responsibilities.

## 3. Engine Components / Development Status

The project is under active development.

Current development status:

| Component | Status |
|---|---|
| Route Engine | Operational / Refinement |
| Grid Engine | Operational / Refinement |
| Extra Engine | Operational / Refinement |
| Transition Engine | Coordinate Integration |
| Event Engine | Implemented |
| Scroll Engine | Implemented / Refinement |
| Parallax Mode | Coordinate Adjustment |
| 2D Renderer Grid Support | Planned |
| Sprite Engine | Planned |

The architecture and functionality will continue to evolve as development progresses.

## 4. Excel VBA Integration

Excel VBA plays an important role in the development workflow of 2D-RETRO-Core.

Rather than using Excel merely as a spreadsheet, this project uses it as a dedicated data editing and management environment.

Excel VBA is used to create and manage:

- Route and movement data
- Grid movement data
- Event definitions
- Map transition data
- Map and configuration data

These data are exported as CSV files and loaded by Godot at runtime.

**Excel is the editor. Godot is the runtime engine.**

This separation allows complex game data to be created, organized, and modified without directly editing the runtime code.

## 5. Technology

- **Game Engine:** Godot 3.6.3
- **Scripting Language:** GDScript 3
- **Data Editing Environment:** Microsoft Excel VBA
- **Data Exchange:** CSV
- **Rendering:** Custom 2D Rendering System
- **Movement:** Tween-based Movement Systems

The project currently targets Godot 3.6.3.

## 6. Development Status

2D-RETRO-Core is an ongoing development project.

Several core engine components are already operational, while rendering integration, coordinate synchronization, and additional sprite functionality remain under development.

The project prioritizes understanding the internal logic and maintaining a modular architecture over simply assembling ready-made game components.

New functionality will be added progressively.

## 7. Project Philosophy

**RETRO MOTION = RETRO × LOGICAL**

The project values the simplicity and creativity of classic 2D games while applying structured and logical approaches to modern game development.

The goal is not simply to create games, but to build an environment where creating 2D games remains accessible, understandable, and enjoyable.

**READ THE CODE. UNDERSTAND THE LOGIC. CREATE YOUR OWN 2D WORLD.**

---

*This repository presents the concept, architecture, and development direction of 2D-RETRO-Core. Source code and internal development tools are not included in this public repository.*
