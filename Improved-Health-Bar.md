Due to an oversight, boss' health bar can only hold 1 full circle. In TestSTG5, we fix it!

BTW, we added animation on health bar as well!!

# Example

```kotlin
boss.healthBar.startWithSpell(Stage2Spell1,Stage2Spell2) //add a circle with 2 spells
Stage2Spell1.build().attachAndWait()
Stage2Spell2.build().attachAndWait()

boss.healthBar.startWithSpell(Stage2Spell3,Stage2Spell4,Stage2Spell5) //then 3!
Stage2Spell3.build().attachAndWait()
Stage2Spell4.build().attachAndWait()
Stage2Spell5.build().attachAndWait()
```
