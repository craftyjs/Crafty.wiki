### 0.4.5
* randRange() renamed to math.randomInt()
* persist component renamed to Persist
* SceneChange event triggered when a scene is played
* Crafty.storage added. It's an abstraction over the different implementations of local storage providing basic save/load functionality across sessions
* New viewport functions: follow, centerOn, zoom, pan, mouselook
* Crafty.scene now optionally accepts an uninit function as a third parameter when defining a scene.

### 0.4.4
* _SAT now also returns normal of side hit
* Changed keys are passed as data for the Change event
* Added support for circle collision with Crafty.circle, which behaves like Crafty.polygon
* Added TweenEnd event. It takes the Tweened property as an argument
* Added HTML component.

### 0.4.3
* .attach() takes multiple objects
* DOM elements get components added as classes
* Animate renamed to SpriteAnimation
* Event names changed to PascalCase
* Sprite takes a tile height if not square

### 0.4.2
* Added a Crafty.settings object
* Added a smaller setter function. Removed getter
* Removed unused components, Group, Health and Score.
* Added a namespace for DOM methods (Crafty.DOM)

### 0.4.1
* Getters and setters added