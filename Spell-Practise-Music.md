The `buildSpellPractice` now need an extra Int `musicID` to determine the music to play during practice.

```kotlin
fun <T : BasicBoss> buildSpellPractice(musicID: Int, bossBuilder: () -> T): Task = CoroutineTask {
//...
}
```