Skeleton wip page lol.. (This page is very wip, I gotta edit it when I have free time)

# Adding a new character
Unfortunately, the process of adding characters is currently pretty difficult, so we plan for an upcoming player refactor that will hopefully make the process a bit easier. For now, this page will focus on adding new characters.

First, go to Graphics/PlayerAnimations, you will see the scenes that contain the skins of each character. Right click one of the skins that you wanna base your new character off of (most probably Sonic.tscn if your character plays very similar to Sonic, or Tails.tscn if your character has a part that's independently animated like Tails' tails) and press 'Duplicate' (or just select a skin and duplicate by clicking the shortcut 'Ctrl+D') and then give your new skin a name. For the sake of this example, let's call it 'Feels.tscn'. (That if you want Feels the Rabbit)

Second, go to your duplicated skin (Feels.tscn for this example), and from here you can set up your skin. Your animations, spritesheet, super palette, crouch hitbox, etc..

Third, go to Global.gd and add your character's name to the `CHARACTERS` enum.

Fourth, go to Player.gd, and there you can add the (Feels.tscn) scene to the `playerskins` array, and you can also set the hitboxes of your character.

Fifth, go to CharacterSelect.tscn and adjust the character sprites and animations, and then go to CharacterSelect.gd and add your character to the `characters` dictionary. Give your entry a name for the `label` property and the character from `Global.CHARACTERS` in `char1`. (Also you can set `char2` to `Global.CHARACTERS.NONE` if you don't want any partners)

Sixth, you can go to Normal.gd to add ground abilities, and/or go to Air.gd to add double-jump abilities.