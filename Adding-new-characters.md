# Adding a new character in 4.3-release
Unfortunately, the process of adding characters is currently pretty difficult, so we plan for an upcoming player refactor that will hopefully make the process a bit easier. For now, this page will focus on just adding new characters and not on making them have their own mechanics.

1. First, go to the Filesystem tab and open the folder 'Graphics/PlayerAnimations' - here you will see the scenes that contain the sprite objects, animators, and other character-specific elements of each character. Select one of the character-specific scenes that you want to use as a base (usually Sonic.tscn). Duplicate this scene (either right click + Duplicate or Ctrl+D while the character scene is selected) and then give this scene a name (usually the name of your new character). For the sake of this example, we will pretend we are making a character based off of "Feels the Rabbit". We would duplicate 'Sonic.tscn' as 'Feels.tscn' within the same folder.

<img alt="image" src="https://github.com/user-attachments/assets/bb03989f-5b43-49aa-8e34-3f79be42c112" />

2. Open your duplicated scene (Graphics/PlayerAnimations/Feels.tscn). Assuming the character has similar proportions to Sonic, your first step after duplicating the scene will be to start editing the graphics resources used for the character's sprite and perhaps adjust animations in the AnimationPlayer object to create new animations, cull animations not relevant to the character, edit existing animations, as well as just clean up the animations that were already there. If you want to use included gimmicks in your project, you should make sure your AnimationPlayer keeps any animations related to those gimmicks. If your sprite sheet doesn't have the needed frames you will either need to use proxy animations in the interim or create your own. If you delete animations simply because you don't have sprite animation for them, you will break anything that relies on those animations. Animations are complicated and will very likely represent the majority of your time spent on character work in this project, so you need to build a solid understanding of Sprite2D (especially what Animation->Hframes and Vframes mean as well as how to expand your sprite sheet if needed, or the Offset property to adjust the offset of your sprite) and AnimationPlayer to get the most out of making your characters. Additionally, there are other nodes that can be helpful. For example, there's the CenterReference node that can be used to adjust the position of the hitbox and the shield if you want to make new animations for a gimmick of your own that works similarly to horizontal bars from Mushroom Hill Zone or the vertical pylon from Flying Battery Zone. There's also a CrouchBox if you want to adjust the player's hitbox offset when crouching (this is not really practical and it's going to be removed in the upcoming PlayerRefactor).

<img alt="image" src="https://github.com/user-attachments/assets/78def924-43b5-4472-a107-9ada828ec8fa" />

3. Once you have your player scene created and in a state that you like, open Scripts/Global/Global.gd and add your character's name to the `CHARACTERS` enum.

<img alt="image" src="https://github.com/user-attachments/assets/2f93430f-b33c-4e0f-9c80-d6fa0eaf882d" />


4. Open Scripts/Player/Player.gd - Find the section where character scenes are populated in the `playerskins` array. Add your character here. Optionally you may go above and create a hitboxes entry for your character, but for this tutorial we are assuming Feels proportions are identical to Sonic's and are just reusing his hitboxes array.

<img alt="image" src="https://github.com/user-attachments/assets/92b70ec6-9595-4513-8b0a-9a113cf9d524" />

<img alt="image" src="https://github.com/user-attachments/assets/a15c3b6b-40b4-48bd-8913-1fb8898b801c" />

5. Open Scene/Presentation/CharacterSelect.tscn - Here you will add a new Sprite2D node for your character. You may repurpose your sprite sheet here (which will make things easier to animate) or you can just cheat like we did for this tutorial and add a standalone sprite sheet just for the purpose of displaying here on the character select screen. The contents here aren't important, just that you have something that will tell the player that they have selected your new character. Position this character accordingly. Of course all of this step only applies if you want to keep the default character/level select screen. You may also use CharacterAnimations to animate your selected character sprites for this scene.

<img alt="image" src="https://github.com/user-attachments/assets/65bc9d8e-6717-420f-893d-38fb068e4844" />

<img alt="image" src="https://github.com/user-attachments/assets/94104a1b-1d97-46d8-afba-e11448027ba6" />

NOTE: Order of the nodes is important and is used to decide which element to show in CharacterSelect.gd -- if you need multiples things for one character on the screen, mimic what is going on with SonicAndTails -- create a separate Node2D to act as a parent for your Feels-specific visual elements. Now the script will control the appearance of that parent instead of the specific Feels sprite object. Always make sure the root node for your character selection matches the order in the CharacterSelect.gd `CHARACTER_ID` enum and `characterLabels` array (which we will set in the step below).

6. Open Scripts/Level/CharacterSelect.gd and add your character to the `CHARACTER_ID` enum. Be sure to also include a label in the `characterLabels` array that represents your new character selection. You may also make additional entries for any partner character setups you want to include similar to how Sonic And Tails works.

<img alt="image" src="https://github.com/user-attachments/assets/5bbf7443-6c34-4561-ab41-1632cec7e884" />

Now add your character selections to the match-case block responsible for relating character selections here to the global character objects from Global.gd.

<img width="834" height="660" src="https://github.com/user-attachments/assets/290e07c6-6eb5-4a94-b3c8-f4c33f56682c" />

7. Open Scripts/Player/States/Normal.gd (yes, this is messy - stay tuned for how PlayerRefactor will change this) - find the part of the script
that defines arrays of idle animations per character and add a set for your new character. Be sure to add a comma after what was previously the
last entry in this array.

<img alt="image" src="https://github.com/user-attachments/assets/0446860b-cd61-4899-bf54-b0e25b7840b0" />

8. Open Scripts/Misc/HUD.gd and add a label for your new character here as well.

<img width="797" height="273" alt="image" src="https://github.com/user-attachments/assets/22aab1a3-2636-4980-821f-771a17cc1aea" />

9. Test it out!

<img alt="image" src="https://github.com/user-attachments/assets/9496eff3-a820-47b2-8c1f-31ab6fb468c8" />

Oh, Feels is just light blue Sonic without insta-shield, drop dash or super peel-out. Well that's natural since in the 4.3 version of the framework, abilities are set per character in the individual state scripts. You didn't expect us to make a full-blown Feels sprite sheet for this tutorial, did you? You might also notice the life icon at the bottom left is showing Shadow. This is because Shadow has been part of our UI graphics for a long enough period of time that he has already basically been designated as our fifth character. The easiest way to fix that in this version will be to go to Graphics/HUD/hud_lives.png and manually edit Shadow's position to show your character instead. This may be improved in the future so that characters are standalone enough to provide their own HUD graphics.

<img alt="image" src="https://github.com/user-attachments/assets/00eb459b-6d7b-4e02-af50-4ce9cbc93a4a" />

(No, I don't know why Sonic and Tails have multiple entries.)

Also don't forget the graphics for the monitor life icons and the goalpost

[Needs two screenshots for the monitor spritesheet and the goalpost spritesheet]

Optionally, if you want to set up the super palette for the player, you can get to Player.gd, and in the _ready function where the super palettes are initialized per character in a match case (yes, this part will also get resolved in the PlayerRefactor), you can manually set the parameters for the super palette of your character, including the palette texture.

```GDScript
            Global.CHARACTERS.FEELS:
                # Keep in mind that shader texture sizes need to be to the power of 2
                playerPal.set_shader_parameter("amount", 4)
                playerPal.set_shader_parameter("palRows", 16)
                playerPal.set_shader_parameter("row", 0)
# This just sets the palette texture to the super sonic palette, but it might not work since Feels' colors don't align with the first row of colors
                playerPal.set_shader_parameter("paletteTexture", load("res://Graphics/Palettes/SuperSonicPal.png"))
```

And here we go!

<img alt="image" src="https://github.com/user-attachments/assets/41c7e6f5-b6a2-4645-9160-c3920a8ebafc" />

<FULL TUTORIAL COMING LATER TO PLAYER-REFACTOR BRANCH> After that, you can go to Normal.gd to add ground abilities, and/or go to Air.gd to add double-jump abilities. Character abilities can be as simple as a double jump or as complex as you can conceive. The upcoming Player Refactor work will do more to make it so that you don't have to touch pre-coded state objects (which makes it harder to maintain your code as well as to take new changes from the engine as they become available) and instead keep all of your per-character action code with your character, so stay tuned...