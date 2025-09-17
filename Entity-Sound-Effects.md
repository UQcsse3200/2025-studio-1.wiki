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

# Example