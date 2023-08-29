# animo_init_finite
## animo_init_finite( sprite_asset, float, integer )

This function can be used to initialize an animation with the type 'Finite'. Finite animations only animate once and then execute a callback on reaching their end frame index.

```GML
animo_init_finite( sprite, animation_speed, _start_frame );
```

**Example Usage:**

This will initialize an animation that animates once and then resides at its start index.
```GML
currentAnimation = animo_init_finite( sprSprite, 0.25, 0 );
```

**Returns**
```GML
new cAnimo {
    sprite : sprite,
    animType : ANIMO_TYPE.FINITE,
    animSpeed : animation_speed,
    animStartIndex : _start_frame
}
```