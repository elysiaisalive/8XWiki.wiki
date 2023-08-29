# animo_draw_sprite_ext
### animo_draw_sprite_ext( instance_id, struct, string, float, float, float, float, float, hex-colour, float  )

This function is used to draw animo animations. It takes 3 arguments to function properly; _scope_, _animo_struct_ref_ and _variable_name_

**scope** must be a valid instance ID.

**animo_struct_ref** must be the name of the animo struct as a string.

**variable_name** must be the name of the image_index variable or equivalent so when the animo_draw() functions are called, it will be drawn properly.

```GML
animo_draw_sprite( scope, animo_struct_ref, variable_name, x, y, xscale, yscale, angle, colour, opacity );
```

**Example Usage:**

This will draw the animo animation in 'currentAnimation' with image_index of 'animIndex' with some additional arguments to control the drawing.
```GML
// Draw Event 
animo_draw_sprite( self.id, "currentAnimation", "animIndex", x, y, 1, 1, 360, c_white, 1 );
```