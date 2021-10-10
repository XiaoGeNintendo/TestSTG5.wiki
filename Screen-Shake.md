You can enable screen shaking by modifying the `game.shaking` parameter.

# How to use
`game.shaking=100` will start shaking the screen with 100 intensity.

`game.shaking=0` will disable the shake.

# Warning
To avoid carrying over the shaking effect to the next spell, please remove the shaking in `terminate()`:

```kotlin
    override fun terminate(): Task {
        return object : Task {
            override var alive = true
            override fun tick() {
                game.shaking = 0
                alive = false
            }
        }
    }
```

# Note
- This is a feature with 0 bugs! Feel free to use it!