# Item Spawner System 

## Overview
The Item Spawner is a generalized system responsible for placing items into the game world either at the beginning of a level or during gameplay events such as item drops.

Unlike feature-specific spawners (e.g., weapon-only or consumable-only), this system provides a single unified entry point for spawning all categories of items — including weapons, consumables, obstacles, or other world objects.

It works by reading from a configuration file that defines:

* Item type (e.g., Dagger, Rifle, Potion)

* Spawn position (grid coordinates on the map)

* Quantity (how many items should appear at that position)

Once created, items are set as static entities in the physics world, ensuring they stay fixed until picked up or interacted with.

The design is also extensible: new items can be added by extending the configuration and item factory, while new maps can be supported by simply adding their own configuration methods without touching the spawner’s core logic.

This makes the system flexible, scalable, and easy for multiple teams to contribute new content without breaking existing functionality.

# UML

# Implementation

# Adding New Items

# Feature Details

