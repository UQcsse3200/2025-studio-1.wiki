# Overview
`SoundComponent` is an entity component which handles sound effects for the entity. It creates event listeners when the registerSound method is called and results in the specified sound being played every time the specified event is triggered.

# Usage
In order to use this component you should first instantiate the component and then attach it to the entity before registering any sounds. This requires that
- all sounds are loaded to the `ResourceService` beforehand.

# Constructor
The current constructor takes no arguments and is simply instantiated as follows.
```java
SoundComponent soundComponent = new SoundComponent();
```

# Methods
- ```registerSound``` registers the sound to be played whenever the entity which the component is attached to has the specified event triggered.

# Example
```java
Entity entity = new Entity();
SoundComponent soundComponent = new SoundComponent();
entity.addComponent(soundComponent);
soundComponent.registerSound("shoot_bullet", "sounds/shoot.mp3"); // Assume the sound shoot.mp3 has been registered
```
When the event "shoot_bullet" is triggered on this entity, the sound shoot.mp3 will play once.

# Current Usages
At the moment, this has been used to play damage and death sound effects for the Deepspin entity, to see the usage visit this [file](https://github.com/UQcsse3200/2025-studio-1/blob/main/source/core/src/main/com/csse3200/game/entities/factories/characters/NPCFactory.java)

# Related Components
- `ResourceService` is used to store and retrieve the sounds in the game.