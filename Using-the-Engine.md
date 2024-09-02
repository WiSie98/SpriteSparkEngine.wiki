**Creating a New Project**: Instructions for setting up a new game project using the engine.

# Layer System in SpriteSparkEngine

The SpriteSparkEngine includes a powerful and flexible layer system, designed to manage different aspects of a game’s architecture efficiently. Below is an explanation of how the layer system works and how it can be utilized within your projects.

### Layer System Overview

In SpriteSparkEngine, a **Layer** represents a distinct part of the game or application, such as gameplay, UI, or background processes. Each layer can manage its own set of entities, systems, and logic independently. This modular approach allows for better organization and separation of concerns within your game code.

### Defining a Layer

Layers are defined by creating a class that inherits from the `Layer` base class. Within this custom class, you can override methods like `OnInit`, `OnUpdate`, and `OnRender` to implement the specific functionality of the layer.

For example:

```cpp
class TestLayer : public Layer {

public:
    TestLayer() : Layer("Test") {} // The layer is named "Test" for debugging purposes.

    void OnInit(Camera& camera) override {
        // Initialization code here
    }

    void OnUpdate(float deltaTime, Camera& camera) override {
        // Update code here
    }

    void OnRender(FrameInfo& frameInfo) override {
        // Render code here
    }
};
```

### Naming Layers
One useful feature of the layer system is the ability to name each layer. This is particularly helpful for debugging purposes, allowing developers to easily identify and manage different layers during the development process. In the example above, the layer is named "Test" by passing this string to the Layer constructor.

### Adding Layers
Layers can be added to the application using the PushLayer function. This function takes a pointer to a new instance of your custom layer class and adds it to the application’s layer stack.

For example:
```cpp
TestApp() {
    PushLayer(new TestLayer());
}
```

### Functions of Individual Layers

- **OnInit(Camera& camera)**: This function is called when the layer is first initialized. It’s used to set up resources, load assets, and prepare the layer for use.
  
- **OnUpdate(float deltaTime, Camera& camera)**: This function is called every frame. It’s where the layer’s game logic is processed, such as handling input, updating entities, and managing physics.

- **OnRender(FrameInfo& frameInfo)**: This function is used to render the layer’s content to the screen. It’s called after `OnUpdate` and is responsible for drawing sprites, UI elements, and other visuals.


### Summary
The layer system in SpriteSparkEngine provides a structured way to manage different parts of your game or application. By defining custom layers, naming them for easy debugging, and adding them to the application with PushLayer, you can build complex, organized, and maintainable game architectures. Each layer independently handles initialization, updates, and rendering, making the engine both powerful and flexible for developers.

# Entity Component System (ECS) in SpriteSparkEngine

SpriteSparkEngine utilizes an Entity Component System (ECS) architecture to manage game entities and their behaviors. The ECS is designed for high performance and modularity, making it easy to extend the engine with new features and optimizations.

### Key Concepts

- **Entity**: An entity is a unique identifier that can have multiple components attached to it. Entities are lightweight and represent objects in your game, such as players, enemies, or projectiles.

- **Component**: A component is a plain data structure that holds information. Components are attached to entities to give them specific attributes or behaviors, like position, velocity, or health.

- **System**: A system processes entities that have specific components. Systems contain the game logic, such as updating movement, handling collisions, or rendering sprites.

## Using the ECS in a Project

### Creating an Entity

Entities in SpriteSparkEngine are created using the `EntityManager`. Here's an example of how to create an entity and add components to it:

```cpp
EntityManager entityManager;

// Create an entity
Entity player = entityManager.createEntity();

// Add components to the entity
entityManager.addComponent(player, Transform{ {240.0f, 3194.0f}, {1.0f, 1.0f}, 0.0f });
entityManager.addComponent(player, RigidBody{});
entityManager.addComponent(player, Collision{ 0.0f, 0.0f, 16.0f, 32.0f, CollisionType::DYNAMIC });
entityManager.addComponent(player, Sprite{ playerSprite, {0.0f, 0.0f, 16.0f, 32.0f} });
```

### Creating and Managing Systems
Systems are responsible for operating on entities that possess certain components. Here’s how you can create and update a system:

```cpp
class PlayerMovementSystem : public System<PlayerMovementSystem> {
public:
    void update(EntityManager& entities, Camera& camera, float dt) {
        entities.each<Transform, RigidBody, Player>([&](Entity entity, Transform& transform, RigidBody& rigidBody, Player& player) {
            // Movement logic here
        });
    }
};

```

To use the system, you instantiate it and call its update function in your game loop:

```cpp
PlayerMovementSystem movementSystem;
movementSystem.update(entityManager, camera, deltaTime);
```

### Creating Custom Components
Custom components can be created by defining simple data structures. For example, if you wanted to add a health component:

```cpp
struct Health {
    int currentHealth;
    int maxHealth;

    Health(int maxHealth) : currentHealth(maxHealth), maxHealth(maxHealth) {}
};
```
You can then add this component to any entity:

```cpp
entityManager.addComponent(player, Health{100});
```

### Creating Custom Systems
Custom systems are created by inheriting from the System class template. Here’s an example of a system that could handle health updates:

```cpp
class HealthSystem : public System<HealthSystem> {
public:
    void update(EntityManager& entities, float dt) {
        entities.each<Health>([&](Entity entity, Health& health) {
            if (health.currentHealth <= 0) {
                // Handle entity death or respawn
            }
        });
    }
};
```

This system would iterate over all entities with a Health component and apply the necessary logic.

### Summary
The ECS architecture in SpriteSparkEngine is designed to be intuitive and powerful. By separating data (components) from behavior (systems), the engine allows for easy management of game entities and logic. Developers can extend the engine by creating custom components and systems, making SpriteSparkEngine a flexible tool for various game development needs.