# Colliders
A collider is a rigid body with a primitive geometry that exists in the "physics" world when the game is in play. Depending on **the layer** they are in, the collision detection between 2 colliders is activated.

## Component Colliders
You can create a collider for a GameObject as a component. There are 3 shapes available:
* Sphere
* Box
* Capsule

## Particles
Individual particles of a ComponentParticleSystem can also have colliders (with sphere shape). You can activate this option through the tree node *Colliders* inside the ComponentParticleSystem inspector.

# Collision mode
A collider rigidbody can be instantiated in 4 different modes:
1. **Dynamic**: objects that move following exclusively the *physics world* rules (gravity, collision with other bodies, etc). They can't be moved by scripts.
2. **Static**:  objects that are not affected by the physics, but DO affect (contact response) dynamic bodies. They can't be moved by scripts. World elements are usually in this mode.
3. **Kinematic**: bodies that are not affected by the physics, DO affect (contact response) dynamic bodies, and can be moved by scripts. The player, enemies and bullets must be in this mode.
4. **Event**: objects that are not affected by the physics, do NOT affect dynamic bodies and can't be moved by scripts.

# Collision layers
Each collider belongs to a layer group that specifies the groups it collides with.
* **Event trigger**: objects that will collide with *Player* and *Everything* groups.
* **Enemy**: objects that will collide with *World Elements*, *Bullet* and *Everything* groups.
* **Bullet**: objects that will collide with *World Elements*, *Enemy* and *Everything* groups.
* **Bullet Enemy**: objects that will collide with *World Elements*, *Player* and *Everything* groups.
* **World Elements**: objects that will collide with *World Elements*, *Player*, *Enemy*, *Bullet*, *Bullet Enemy* and *Everything* groups.
* **Player**: objects that will collide with *Event trigger*, *World Elements*, *Bullet Enemy* and *Everything* groups.
* **Skills**: objects that will collide with *Bullet Enemy*, *Enemy* and *Everything* groups.
* **Everything**: collides with every other group.