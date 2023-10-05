# animo_set_prefix
## animo_set_prefix( array )

**By default, Animo is set-up to trim prefixes 'spr' and 'spr_' from asset names.**

This function is used to set the prefix pattern that Animo will use when adding animations. This function essentially trims the sprite name "spr_sprite" to "sprite". Animo will ONLY trim the first instance of a prefix that it finds.


```GML
animo_set_prefix( _pattern );
```

**Example Usage:**

This will set the naming prefix pattern to the new inputted one.
```GML
animo_set_prefix( ["spr_", "spr"] );
```

**Returns**
```GML
void
```