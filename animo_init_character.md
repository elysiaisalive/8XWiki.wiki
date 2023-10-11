# animo_init_character
## animo_init_character( string )

This function is used to populate a global map entry with animations based on the inputted tag.

```GML
animo_init_character( tag_key );
```

**Example Usage:**

This will populate the 'Character1' entry with all the sprite assets that contain 'Character1'.
**By default, all animations are initialized with the speed that you set inside of the IDE**
```GML
animo_init_character( "Character1" );
```

**Returns**
```GML
void
```