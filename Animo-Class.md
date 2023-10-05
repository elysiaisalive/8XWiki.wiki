# Animo Class
## Animo Class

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

## GetAnimSpeed

This method will return an animations speed.

```GML
animoAnimation.GetAnimSpeed();
```

**Example Usage:**

This will initialize an animation that animates once.
```GML
var animation_speed= animoAnimation.GetAnimSpeed();
```

**Returns**
```GML
cAnimo.animSpeed;
```

## GetAnimSpeed

This method will return an animations speed.

```GML
animoAnimation.GetAnimSpeed();
```

**Example Usage:**

This will initialize an animation that animates once.
```GML
var animation_speed= animoAnimation.GetAnimSpeed();
```

**Returns**
```GML
cAnimo.animSpeed;
```