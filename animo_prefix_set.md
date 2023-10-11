# animo_prefix_set
## animo_prefix_set( array )

**By default, Animo is set-up to trim prefixes 'spr' and 'spr_' from asset names.**

This function is used to set the prefix pattern that Animo will use when adding animations. This function essentially trims the sprite name "spr_sprite" to "sprite". Animo will ONLY trim the first instance of a prefix that it finds.


```GML
animo_prefix_set( _pattern );
```

**Example Usage:**

This will set the naming prefix pattern to the new inputted one.
```GML
animo_prefix_set( ["spr_", "spr"] );
```

**Returns**
```GML
void
```