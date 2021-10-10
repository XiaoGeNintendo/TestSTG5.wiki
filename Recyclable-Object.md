A new parameter `recyclable` is added to drawable. When setting to true, it will be recycled after manually calling `game.stage.recycle()` or after each stage.

This is patched to support permanent objects like player options and some weird HUD.

Default is true.

# Note
- Player options should set this to true so that they are alive between stages.
- IDK what else this can be used for.