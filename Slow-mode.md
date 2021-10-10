Slow mode is a feature that you should be extremely careful when using. It is a clumsy implementation of Danmakufu and LuaSTG's counterpart.

# How it works
```java
Thread.sleep()
```

# How to use
Set `game.slowMode=15` to limit the FPS to around 15. `game.slowMode=0` will disable slow mode.

# Implementation
```kotlin
if(slowMode!=0){
    Thread.sleep(1000L/slowMode)
}
```
# Note
- It might be very inaccurate and the real FPS can float around 9-20
- It looks not smooth
- Limiting FPS on a program with less than 60 FPS will cause FPS to be lower than the set number.
- Might break subframe system
