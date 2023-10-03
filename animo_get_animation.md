# animo_get_animation
## animo_get_animation( string, string )

This function is used to retrieve an entry from the global animation map.
```GML
animo_get_animation( tag_key, animation_key );
```

**Example Usage:**

```GML
currentAnimation = animo_get_animation( "Character1", "walking" );
```

**Returns**
```GML
global.__animoAnimationMap {
  character1 : {
    animations : 
      walking : {/*Animation Data*/}
  }
}
```