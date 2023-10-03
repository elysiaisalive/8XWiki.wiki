# animo_set_prefix
## animo_set_prefix( array )

This function is used to set the prefix pattern that Animo will use when adding animations. This is intended so you don't have to worry about inputting 'spr_character_animation' as a tag.

```GML
animo_set_prefix( _pattern );
```

**Example Usage:**

This will initialize a new entry into the global map with the name "Character1".
```GML
animo_set_prefix( ["spr_", "spr"] );
```

**Returns**
```GML
void
```