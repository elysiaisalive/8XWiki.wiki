# animo_tick_animation
## animo_tick_animation( instance_id, string, string )

This function is used to perform all the logic of animo animations. It takes 3 arguments; _scope_, _animo_struct_ref_ and _variable_name_

**scope** must be a valid instance ID.

**animo_struct_ref** must be the name of the animo struct as a string.

**variable_name** must be the name of the image_index variable or equivalent so when the animo_draw() functions are called, it will be drawn properly.

```GML
animo_tick_animation( scope, animo_struct_ref, variable_name );
```

**Example Usage:**

This will tick the animo animation in the variable 'currentAnimation' and modify the 'animIndex' variable for drawing and other logic.
```GML
// Step Event
animo_tick_animation( self.id, "currentAnimation", "animIndex" );
```