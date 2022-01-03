Static Laser, aka non-curvy laser, is used to simulate a striaght laser in Touhou games.

Unlike AIO Laser, it cannot bend nor be bombed. However it is easier to create and has fewer bugs(hopefully)

# API
```kotlin
fun staticLaser(
    data: BulletData,
    x: Float,
    y: Float,
    length: Float,
    width: Float,
    angle: Float,
    speed: Float = 0f,
    color: Color = Color.WHITE,
    delay: Int = 60,
    headHit: Float = 0.6f, //horizontal hitbox percent [==LASER==] <>
    widthHit: Float = 0.7f, //vertical hitbox percent [==LASER==] ^v
    style: Int = 0, //0 = luastg mode 1 = danmakufu mode
): StaticLaser {
...
}
```

# Note
- Unlike AIO Laser, the shot sheet will influence your texture!
- Danmakufu warning line's color depends on last `game.drawer` draw color (or red in default)
- To edit width dynamically, use `laserWidth` not `width`!!
# Example
So easy!!!

```kotlin
staticLaser(defaultShotSheet["DS_BALL_M_A_BLUE"],boss.x,boss.y,350f,18f,base,style=1).task{
                var cnt=0f
                while(true){
                    bullet.angle+=sin(cnt)*1.5f
                    yield()
                    cnt++
                }
}
```