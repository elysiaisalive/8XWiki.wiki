# Animo Class Methods

```GML
// Default values of the class.
cAnimo() {
    self.sprite = -1; // Asset index of the sprite
    self.frames = []; // The frame array
    self.currentIterations = 0; // How many times we already have looped.
    self.animRepeats = 0;       // How many times we will loop.
    self.animNext = undefined; // Struct reference of next animation.
    self.animType = ANIMO_TYPE.FINITE; // The animation type
    self.animSpeed = 0; // Animation speed
    self.animStartIndex = 0; // The animation start index
}
```

The Animo class has access to a few Setter and Getter methods that are used to customize properties such as per-frame callbacks, animation end callbacks, and even switching the type. They are all documented in this section.