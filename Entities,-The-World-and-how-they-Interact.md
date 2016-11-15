So this isn't finished yet, but I felt the need to document this. So. 

How does interaction between different things work in Dragon2D?

## Entity collision
Entities are easy. They can have different "CollisionMode"s, making them have a radius, a rectangle or turning off collision. This can be controlled via properties of course.
Entities are also aware of all other entites at all times (tracked via a static map in the entity class). This allows for a special CollisionWorker to exsist that, once every tick, tests all entities against each other to detect collisions. This will emit events. The Collision worker is already taken care of in the engine init!

Entity collision is usefull for 
  * Weapon interaction
  * Control Areas (Triggers and whatsoever)
  * Basically Anything not being the interaction with the World. 

## World Collision
First thing to know is that World means "Loaded Map" in this context. Its also importand that Entities, per default, do not interact with the world at all. The interaction needs to be added via user logic or be inherited from classes that are aware of the World. An Example for such a Class is the Player system. 

Tiles in the World can be marked as "Collideable" and as "Walkable" (Walkable is inverse in the map format though, but that doesn't matter here). These are completly seperate! If a specific position is one of these can be tested with a function call. 
### Footprints 
A Footprint is a tool to modify the way the World reports the info about a position. Footprints have a radius and a position. As long as tiles exsist, they add to the report. So They can make a tile unwalkable or collideable! But NOT the other way around. Footprints are especially importand for the Navigation routines because the modifications to World positions are taken into account when the A* does its thing. 

World Interaction can be used for 
  * Players
  * Navigation
  * Projectiles that collide on fences but fly over water (to give a specific example)