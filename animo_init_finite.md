# animo_init_finite
## animo_init_finite( sprite_asset, float, integer ) -> struct
**Returns a new animo animation struct.**

This function can be used to initialize an animation with the type 'Finite'. Finite animations only animate once and then play a callback on reaching their end frame index.

```GML
animo_init_finite( sprite, animation_speed, _start_frame );
```

**Example Usage:**

This will initialize an animation that animates once and then resides at its start index.
```GML
currentAnimation = animo_init_finite( sprSprite, 0.25, 0 );
```