# Advanced Usage Guide

In your game it may be useful to have a list full of animations from all the characters in your game, or animations with special per-frame callbacks. This guide will cover everything you need to know about these features.

For starters, you should be putting these functions inside of an init script at your game start. If you have lots of sprites for characters it is generally good practice to do so.

Let's start with initializing a character. Let's call him **'Bob'**.
```GML
animo_init_tag( "Bob" );
```

The next step is to start tagging any sprites you want **Bob** to use with the name. Animo is **case-insensitive** so you only need to worry about spelling. 

Now that we have a character that exists in the global map, we can populate their entry with all your sprite assets tagged with **"Bob"**.

We can use [animo_populate_by_tag](https://github.com/Dappermang/8XLib/wiki/animo_populate_by_tag) to accomplish this!
```GML
animo_populate_by_tag( "Bob" );
```

Now we have a character, **"Bob"**, who has all of his animations initialized. By default, all the animations are initialized as loops. You can get and then set animation properties by using [animo_get_animation](https://github.com/Dappermang/8XLib/wiki/animo_get_animation) and the associated [methods](https://github.com/Dappermang/8XLib/wiki/Animo-Class#methods).
Here's an example:
```GML
var _walking_animation = animo_get_animation( "Bob", "walking" );
_walking_animation.SetAnimSpeed( 0.50 );
```