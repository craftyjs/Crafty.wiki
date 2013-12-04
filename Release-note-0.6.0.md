0.6.0 (notes as of Nov Dec 3)

**Notable changes and new features**

See the associated documentation pages for more info
- Substantial reworking of how "SpriteAnimation" works
 - Not backwards compatible
 - Different set of methods, and animation durations defined in ms instead of frames
- The game loop is now customizable to some extent
 - EnterFrame events are now passed the time since the last frame.
 - *Should* allow for better performance for some types of games
 - As a new feature, there might still be some uncaught bugs!
- Refactoring of the viewport functions -- drastically improved performance
- New binding methods
 - One time events with one()
 - Non-duplicated events with uniqueBind()
- The `remove` method of a component is now run on removal/destruction.  (It's like the opposite of `init`)
- New set of Debug components

**Known issues**
- Poor behavior in IE8 
- Some of the viewport transitions do not animate correctly

**Improvements/bug fixes**
- Fix to centerOn for non-zero origins
- DOM sprites now scale to entity size
- Collision hitboxes now automatically match the entities dimensions by default
- Entities trigger a new "Resize" event when their dimensions change
- Optimizations to how _attr and cascade work
- Fix errors with "2D" methods isAt, contains, and within when an entity is rotated.
- Each stage of the game loop now has an associated event that measures how much time passed.
- "SceneChange" now called *before* the scene init function is run.  
- New "SceneDestroy" event.
- "Isometric" place method works now; several other fixes to isometric behavior
- Crafty audio can now play the same sound file multiple times such that it overlaps with itself
 - Audio now has a default limit of 7 simultaneous sounds playing.   (Use audio.setChannels to change.)
- Improvements to WiredHitBox and SolidHitBox
- getId() method added as a more readable way of getting an entity's ID.
- Multiway now works when either x or y speed is 0
- Internal change to use a triggered event for scene rendering instead of a direct function call
- Fix a bug when rotating an entity with rotated child entities
- Fix a bug when stopping a specific sound
- Change to viewport setter/getter to fix an IE problem
- Wrap font-family property in strings to allow fonts with spaces in the name
- Fix image loader bug in IE  (That was caused by a workaround for a Webkit bug!)
- Canvas entities at non-integer positions now correctly calculate their drawing region (no more tracers)
- Sprites properly require the "2D" component
- Fix some odd behavior with isometric entities; 
- Performance improvements in a few cases
- Changes to how Gravity handles collisions with platforms
- Crafty.audio.play now returns the audio element used to play the sound
- A new event fired when an object's hitbox is changed
- Add a new property (avoidCss3dTransform) to DOM elements that disables CSS3D transforms in all browsers
- An event is now triggered when a particle animation ends
- Return something useful when using Crafty.asset
- Improve how TwoWay uses keyboard events
- Improve memory usage of Draggable components
- color and sprite components work together now

**Development features**
- Crafty now uses the [gruntjs](http://gruntjs.com/) framework for building and development work.
 - Adds features like jsvalidation, linting and automated running of qunit tests to the build process
 - New doc generator (written in CoffeeScript)
 - Use browserify+CommonJS to generate crafty.js instead of simple concatenation
 - Source maps in dev builds
 - Everything now requires nodejs instead of php.
- Many more unit tests!