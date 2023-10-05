# Animo Class
## cAnimo

```GML
// Default values of the class.
cAnimo() {
    sprite = -1;                   // Asset index of the sprite
    frames = [];                   // The frame array
    currentIterations = 0;         // How many times we already have looped.
    animRepeats = 0;               // How many times we will loop.
    animNext = undefined;          // Struct reference of next animation.
    animType = ANIMO_TYPE.FINITE;  // The animation type
    animSpeed = 0;                 // Animation speed
    animStartIndex = 0;            // The animation start index
}
```

The Animo class has access to a few Setter and Getter methods that are used to customize properties such as per-frame callbacks, animation end callbacks, and even switching the type. They are all documented in this section.

# Methods

## Getters

### GetSprite()

This method will return an animations sprite.

```GML
animoAnimation.GetSprite();
```

**Example Usage:**

```GML
var animation_sprite = animoAnimation.GetSprite();
```

**Returns**
```GML
cAnimo.sprite;
```

### GetAnimSpeed()

This method will return an animations speed.

```GML
animoAnimation.GetAnimSpeed();
```

**Example Usage:**

```GML
var animation_speed = animoAnimation.GetAnimSpeed();
```

**Returns**
```GML
cAnimo.animSpeed;
```


### GetAnimType()

This method will return an animations type.

```GML
animoAnimation.GetAnimType();
```

**Example Usage:**

```GML
var animation_type = animoAnimation.GetAnimType();
```

**Returns**
```GML
cAnimo.animType;
```

### GetRepeats()

This method will return the amount of repeats an animation will perform if it is a chain or a loop.

```GML
animoAnimation.GetRepeats();
```

**Example Usage:**

```GML
var animation_repeats = animoAnimation.GetRepeats();
```

**Returns**
```GML
cAnimo.animRepeats;
```

### GetFrameCallback()

This method will return the function that is stored inside of the desired frame.

```GML
animoAnimation.GetFrameCallback();
```

**Example Usage:**

```GML
var animation_function = animoAnimation.GetFrameCallback();
```

**Returns**
```GML
cAnimo.frame[index][function];
```

## Setters

### SetSprite( sprite_asset )
This method will set an animations sprite.

```GML
animoAnimation.SetSprite( sprite_asset );
```

**Example Usage:**

This will initialize a finite animation, and then immediately change the sprite to 'sprIdle'.
```GML
var animation = animo_init_finite( sprWalking, 0.15 );
animation.SetSprite( sprIdle );
```

**Returns**
```GML
void
```

### SetAnimSpeed( float )

This method will set an animations speed.

```GML
animoAnimation.SetAnimSpeed( anim_speed );
```

**Example Usage:**

```GML
var animation = animo_init_finite( sprWalking, 0.15 );
animation.SetAnimSpeed( 0.75 );
```

**Returns**
```GML
void
```

### SetAnimType( enum )
This method will set an animations speed.

```GML
animoAnimation.SetAnimType( ANIMO_TYPE );
```

**Example Usage:**

This will initialize a finite animation, and then immediately change the type to a loop.
```GML
var animation = animo_init_finite( sprWalking, 0.15 );
animation.SetAnimType( ANIMO_TYPE.LOOPED );
```

**Returns**
```GML
void
```

### SetRepeats( integer )
This method will set an animations repeat amount.

```GML
animoAnimation.SetRepeats( repeats );
```

**Example Usage:**

This will initialize a looped animation, and then set its repeat amount to 5.
```GML
var animation = animo_init_looped( sprSpinning, 0.25, 0 );
animation.SetRepeats( 5 );
```

**Returns**
```GML
void
```

### SetFrameCallback( function )

This method will set the callback that will be performed on the desired frame.

```GML
animoAnimation.SetFrameCallback( anon_function );
```

**Example Usage:**

This will make the 4th frame of the animation play a 'step' sound.
```GML
var animation = animo_init_finite( sprWalking, 0.15 );
animation.SetFrameCallback( 5, function() {
    audio_play_sound( sndStep, -1, false );
} );
```

**Returns**
```GML
void
```


### SetAnimEndCallback( function )

This method will set the callback that will be performed when the animation ends.

```GML
animoAnimation.SetAnimEndCallback( anon_function );
```

**Example Usage:**

When the animation ends, it will change the objects state.
```GML
var animation = animo_init_finite( sprDeathAnimation, 0.35 );
animation.SetAnimEndCallback( function() {
    state = STATE_DEAD;
} );
```

**Returns**
```GML
void
```