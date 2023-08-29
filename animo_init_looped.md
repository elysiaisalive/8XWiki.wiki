# animo_init_looped
## animo_init_looped( sprite_asset, float, integer, integer )

This function can be used to initialize an animation with the type 'Looped'. Looped animations animate indefinitely or for a specified amount of iterations. When specifying a repeat amount, make sure to always take into account that the loops will always start at 0. So 7 repeats will actually be 8.

```GML
animo_init_looped( sprite, animation_speed, _repeats, _start_frame );
```

**Example Usage:**

This will initialize one animation that indefinitely loops, and one that loops 9 times.
```GML
loop_forever = animo_init_looped( sprSprite, 0.25, -1, 0 );
loop_nine = animo_init_looped( sprSprite, 0.25, 8, 0 );
```

**Returns**
```GML
new cAnimo {
    sprite : sprite,
    animType :  ANIMO_TYPE.LOOPED,
    animSpeed : animation_speed,
    animRepeats : _repeats,
    animStartIndex : _start_frame
}
```