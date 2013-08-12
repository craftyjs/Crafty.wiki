0.6.0-alpha (notes as of  Jul 12)

**Improvements/bug fixes**

- Substantial reworking of how "SpriteAnimation" works.  **Not backwards compatible.**
- Refactoring of the viewport functions.  **Needs testing!**
 - Should improve performance, but likely to break stuff
- Fix to centerOn for non-zero origins
- DOM sprites now scale to entity size
- Collision hitboxes now automatically match the entities dimensions by default
- Entities trigger a new "Resize" event when their dimensions change
- New binding methods
 - One time events with one()
 - Non-duplicated events with uniqueBind()
- The `remove` method of a component is now run on removal/destruction.  (It's like the opposite of `init`)
- Optimizations to how _attr and cascade work
- Fix errors with "2D" methods isAt, contains, and within when an entity is rotated.
- EnterFrame events are now passed the time since the last frame.
- Each stage of the game loop now has an associated event that measures how much time passed.
- "SceneChange" now called *before* the scene init function is run.  
- New "SceneDestroy" event.
- "Isometric" place method works now
- Crafty audio can now play the same sound file multiple times such that it overlaps with itself
 - Audio now has a default limit of 7 simultaneous sounds playing.   (Use audio.setChannels to change.)
- New canvas layer for debugging info, and some associated components
- Improvements to WiredHitBox and SolidHitBox
- getId() method added as a more readable way of getting an entity's ID.
- Multiway now works when either x or y speed is 0
- Internal change to use a triggered event for scene rendering instead of a direct function call

**Project features**
- Crafty now uses the [gruntjs](http://gruntjs.com/) framework for building and development work.
 - Adds features like jsvalidation and automated running of qunit tests to the build process
 - New doc generator (written in CoffeeScript)
 - Requires node instead of php.  (The PHP builder will stick around for a little bit, but its days are numbered!)
- Better compatibility with bower
