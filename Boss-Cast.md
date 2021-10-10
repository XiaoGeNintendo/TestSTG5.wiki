Boss casts can show ~~beautiful~~ basic animation to simulate Touhou's cast.

It contains two components: suck (leaves) and release (leaves).

# API
```kotlin
//Cast.kt

/**
 * declare a cast animation. This does not need cast posture to be on to use (though it is better on)
 *
 * It sucks particles(?)
 */
suspend fun CoroutineScope.cast(x: Float, y: Float, intensity:Int = 10, length: Int = 10){
    ...
}

/**
 * declare a cast2 animation. This does not need cast posture to be on to use (though it is better on)
 *
 * It releases sucked particles(?)
 */
suspend fun CoroutineScope.cast2(x: Float, y: Float, intensity:Int = 10, length: Int = 10){
    ...
}
```

`intensity` - how many particles to create each frame

`length` - how long will the effect last

# Boss Death Explosion
```kotlin

/**
 * declare an explosion animation. It is boss explode animation
 *
 * It releases sucked particles and create colorful circles
 */
suspend fun CoroutineScope.cast3(x: Float, y: Float, intensity:Int = 3, length: Int = 180){
...
}
```

You can combine this with Slow mode for extra spice!

# Note
- It takes another 60 frames for the particles to be fully sucked/released. Try using `wait` after this command for better effects.
- It will block the coroutine during creation, same as `wander` in Koto STL Lib.