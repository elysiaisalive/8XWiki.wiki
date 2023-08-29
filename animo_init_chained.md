# animo_init_chained
## animo_init_chained( sprite_asset, struct, float, integer, integer )

This function can be used to initialize an animation with the type 'Chained'. Chained animations are similar to looped animations, except that they will transition into a specified animation when they reach the end of their repeats.

```GML
animo_init_chained( sprite, end_animation, animation_speed, _repeats, _start_frame );
```

**Example Usage:**

This will intialize two animations, 'current' and 'next'. When the animation 'current' is finished, it will swap to 'next'.
```GML
next = animo_init_looped( sprSprite2, 0.25, -1, 0 );
current = animo_init_chained( sprSprite, nextAnimation, 0.25, 0, 0 );
```

**Returns**
```GML
new cAnimo {
    sprite : sprite,
    animNext : end_animation
    animType :  ANIMO_TYPE.CHAINED,
    animSpeed : animation_speed,
    animRepeats : _repeats,
    animStartIndex : _start_frame
}
```