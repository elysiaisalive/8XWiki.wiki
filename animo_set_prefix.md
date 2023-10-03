# animo_set_prefix
## animo_set_prefix( array )

**By default, Animo is set-up to deal with prefixes 'spr' and 'spr_'.**

This function is used to set the prefix pattern that Animo will use when adding animations. This is intended so you don't have to worry about inputting 'spr_character_animation' as a tag.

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