# Basic Usage Guide
Animo intends to make animation in-code in GameMaker far easier and far simpler than it currently is. Instead of manually checking for sprites and indexes and flooring etc, Animo seeks to flatten and simplify the process so that your animation logic is easier to read.

This basic usage guide will assume that you already have an object set up with your basic create, step and draw events.
To begin using Animo, you will need to define 2 main variables in your creation code, which we will be dubbing _**currentAnimation**_ and **_frameIndex_**.
```GML
// Create
currentAnimation = 0;
frameIndex = 0;
```

'currentAnimation' is the variable that is going to hold the objects current animation.
'frameIndex' is the variable that is going to be used for drawing the individual frames of the animation.

We can define a new Animo animation by using one of the animo_init functions. We will start with a basic looped animation.
```GML
// Create Event
currentAnimation = animo_init_looped( sprPerson, 0.25, -1, 0 );
```

Now that we have defined our animation, we can move on to the Step Event.
In our step event we are going to be using the function [animo_tick_animation]( https://github.com/Dappermang/8XLib/wiki/animo_tick_animation ) in order to tick the animation.
```GML
// Step Event
animo_tick_animation( self.id, "currentAnimation", "frameIndex" );
```

Now that we are ticking our animation we get to draw it!
You can use either [animo_draw_sprite]( https://github.com/Dappermang/8XLib/wiki/animo_draw_sprite ) or [animo_draw_sprite_ext]( https://github.com/Dappermang/8XLib/wiki/animo_draw_sprite_ext ), all depending on your needs.
```GML
// Draw Event
animo_draw_sprite( self.id, "currentAnimation", "frameIndex", x, y );
```

These are just the basics and this guide doesn't cover things like per-frame callbacks, end-animation callbacks and chained animations.

For the individual function documentation:
* [animo_init_finite]( https://github.com/Dappermang/8XLib/wiki/animo_init_finite )
* [animo_init_looped]( https://github.com/Dappermang/8XLib/wiki/animo_init_looped )
* [animo_init_chained]( https://github.com/Dappermang/8XLib/wiki/animo_init_chained )
* [animo_tick_animation]( https://github.com/Dappermang/8XLib/wiki/animo_tick_animation )
* [animo_draw_sprite]( https://github.com/Dappermang/8XLib/wiki/animo_draw_sprite )
* [animo_draw_sprite_ext]( https://github.com/Dappermang/8XLib/wiki/animo_draw_sprite_ext )