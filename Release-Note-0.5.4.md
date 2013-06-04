##0.5.4

**June 2013**


- Added a workaround for a webkit bug that prevented the load callback from triggering when using images that were already loaded.  (This often caused Tiled-Map-Importer to fail).
- Rotation now works properly for elements with children attached, including collision areas
- The "Text" component now provides a default font size and family ("10px sans-serif") making it possible to set one and not the other; entities no longer share font information; DOM text can be set to be unselectable
- Inputs and textareas should work properly with canvas now
- "Delay" component's `delay` now allows for repeating events; returns the proper result
- Canvas and general drawing performance should be improved
- indexedDB implementation is updated
- Setting `_alpha=0`  and `visible=false` will now work properly
- Keyboard events should now work properly in Opera.
- When initializing Crafty, you can provide an element to use as the stage

*Known Issues*

- Multiple issues when changing the viewport
- Quirks with SpriteAnimation in some corner cases
	
*Misc bug fixes*

- Crafty should now be noticeably less janky on Firefox
- Setting a "2D" attribute to it's current value will no longer trigger a "Move" event
- Setting the viewport scale before the canvas is initialized now works
- "Hitbox" related events are now unbound
- Fixed memory leak in "Delay"
- "Tint" now has sensible defaults
- Missing files added to crafty-local.js
- Crafty.unbind("EventName") will now unbind *all* globally bound functions to an event, if no function is specified.
- The results of Crafty("*") are now consistent with Crafty("ComponentName")
- addComponent now checks to see if the component already exists on an entity
- Bugs fixed when destroying entities which are bound through attach() together
- entity-factory has been removed (It was broken and redundant)
- Fixed some bugs that caused larger than necessary areas of the screen to be redrawn in some cases (such as creating new entities)
- Fixed a bug with "Twoway" when jump speed is zero
- disableDrag no longer triggers "StopDrag" when no drag is in progress
- the "NewComponent" event now passes an array of the new components
- new audio.remove() method for removing sounds
- Fixed a canvas bug where alpha pixels could be drawn multiple times


*Demos*

- Demos now use crafty-local.js rather than crafty.js

*Documentation*

- Many small improvements
- Fixed a bug that prevented documentation for the "Particle" component from being generated


*Tests*

- Core and stage should now all pass
- Several tests added


