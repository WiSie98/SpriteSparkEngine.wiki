## Demo Project: Metroid-Like Platformer

Currently, the SpriteSparkEngine repository includes a single demo project, designed as a Metroid-like platformer. This demo serves to demonstrate the functionality of the engine, highlighting its capabilities in rendering, physics, audio integration, and entity management.

![image](https://github.com/user-attachments/assets/603cd0de-e5ae-496f-9976-34daeeb04c10)

### Code Structure (`App.cpp`)

The `App.cpp` file is the main entry point for the demo. Here’s an overview of its structure:

- **TestLayer Class**:
  - This class inherits from `Layer` and represents the main gameplay layer.
  - The `OnInit` method initializes the layer, loading textures, sounds, and entities.
  - The `OnUpdate` method handles the game logic, including player input and system updates (movement, physics, collision).
  - The `OnRender` method manages the rendering of sprites using the `spriteSystem`.
  
- **Entity Setup**:
  - The demo initializes a player entity with various components such as `Transform`, `RigidBody`, `Collision`, and `Sprite`.
  - These components work together to define the player's behavior and appearance in the game.

- **Sound Integration**:
  - The demo integrates sound using the `Sound` class, with background music loaded and controlled via user input.

### Tilemaps and Sprites

- **Tilemaps**:
  - The tilemaps used in the demo were created using [Tiled](https://www.mapeditor.org/), a popular open-source map editor. The level data is stored in JSON format, making it easy to load and manage within the engine.

- **Spritesheets**:
  - The spritesheets used for the demo are sourced from [OpenGameArt](https://opengameart.org/content/metroid-like). These sprites provide the visual elements for the player and environment, contributing to the classic Metroid aesthetic.

### Platform Availability

The current release of the demo is available only for 64-bit Windows PCs. You can download it from the [Demo Release](https://github.com/WiSie98/SpriteSparkEngine/releases/tag/Demo) page. Future updates may expand compatibility to other platforms.

### Controls

- **W**: Jump
- **A**: Move left
- **D**: Move right
- **ESC**: Reset position

