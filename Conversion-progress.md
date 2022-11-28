* Converted map to Tiled format TMX.
* Added collision regions to map, once per tile.
* Changed player speed from 2.5 to 1.0.
* Reduced player size from 16,16,16,16 to 8,8,8,8.
* Changed controls from horiz/vert to diag.
* Added debug plugin: copied debugPanel.js in /js folder from [here](https://github.com/melonjs/examples/blob/d929c937990a0bddc6f18b91c556d91c8417a0c2/text/plugin/debug/debugPanel.js) and refereced in index.js as explained [here](http://melonjs.github.io/tutorial-platformer/tutorial_step2/index.html) ; enable by adding #debug at the end of the url, the press S to show/hide data, and click on "hitbox" to show collision areas.

To do:
- convert map from Oric to Tiled  **DONE**
- load map into generic isometric game  **ONLY ONE LEVEL WORKS, add other levels**
- collisions **DONE**
- occlusions **I'm stuck; [swithicing](https://github.com/jumpjack/WrightIsometricTest) to "[Wright!](https://github.com/kesiev/Wright)" engine for testing**
- player sprite
- objects
- achievements
