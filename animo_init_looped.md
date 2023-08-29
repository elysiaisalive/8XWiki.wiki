**animo_init_finite( {sprite_asset}, {float}, {integer}, {integer} )**

This function can be used to initialize an animation with the type 'Looped'. Looped animations animate indefinitely or for a specified amount of iterations. When specifying a repeat amount, make sure to always take into account that the loops will always start at 0. So 7 repeats will actually be 8.

```GML
animo_init_looped( sprite, animation_speed, _repeats, _start_frame );
```

**Example Usage:**
```GML
currentAnimation = animo_init_looped( sprSprite, 0.25, -1, 0 );
// OR
// This will looped 9 times because repeats start at 0.
currentAnimation = animo_init_looped( sprSprite, 0.25, 8, 0 );
```