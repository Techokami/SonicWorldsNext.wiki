# Adding a new character
Unfortunately, the process of adding characters is currently pretty difficult, so we plan for an upcoming player refactor that will hopefully make the process a bit easier. For now, this page will focus on just adding new characters and not on making them have their own mechanics.

# Adding a character in 4.3

1. First, open the project explorer folder 'Graphics/PlayerAnimations' - here you will see the scenes that contain the sprite objects, animators, and other character-specific elements of each character. Select one of the character-specific scenes that you want to use as a base (usually Sonic.tscn). Duplicate this scene (either right click + duplicate or ctrl+d while the character scene is selected) and then give this scene a name (usually the name of your new character). For the sake of this example, we will pretend we are creating a character based off of "Feels the Rabbit". We would duplicate 'Sonic.tscn' as 'Feels.tscn' within the same folder.

<img alt="image" src="https://github.com/user-attachments/assets/bb03989f-5b43-49aa-8e34-3f79be42c112" />

2. Open your duplicated scene (Graphics/PlayerAnimations/Feels.tscn). Assuming the character has similar proportions to Sonic, your first step after duplicating the scene will be to start editing the graphics resources used for the character's sprite and perhaps adjust animations in the AnimationPlayer object to create new animations, cull animations not relevant to the character, edit existing animations, as well as just clean up the animations that were already there. If you want to use included gimmicks in your project, you should make sure your AnimationPlayer keeps any animations related to those gimmicks. If your sprite sheet doesn't have the needed frames you will either need to use proxy animations in the interim or create your own. If you delete animations simply because you don't have sprite animation for them, you will break anything that relies on those animations. Animations are complicated and will very likely represent the majority of your time spent on character work in this project, so you need to build a solid understanding of sprite2D (especially what Animation->hFrames and vFrames mean as well as how to expand your sprite sheet if needed) and AnimationPlayer to get the most out of making your characters.

<img alt="image" src="https://github.com/user-attachments/assets/78def924-43b5-4472-a107-9ada828ec8fa" />

3. Once you have your player scene created and in a state that you like, open Scripts/Global/Global.gd and add your character's name to the `CHARACTERS` enum.

<img  alt="image" src="https://github.com/user-attachments/assets/2f93430f-b33c-4e0f-9c80-d6fa0eaf882d" />


4. Open Scripts/Player/Player.gd - Find the section where character scenes are populated in the playerskins array. Add your character here. Optionally you may go above and create a hitboxes entry for your character, but for this tutorial we are assuming Feels proportions are identical to Sonic's and are just reusing his hitboxes array.

<img  alt="image" src="https://github.com/user-attachments/assets/92b70ec6-9595-4513-8b0a-9a113cf9d524" />

<img alt="image" src="https://github.com/user-attachments/assets/a15c3b6b-40b4-48bd-8913-1fb8898b801c" />

5. Open Scene/Presentation/CharacterSelect.tscn - Here you will add a new Sprite2D node for your character. You may repurpose your sprite sheet here (which will make things easier to animate) or you can just cheat like we did for this tutorial and add a standalone sprite sheet just for the purpose of displaying here on the character select screen. The contents here aren't important, just that you have something that will tell the player that they have selected your new character. Position this character accordingly. Of course all of this step only applies if you want to keep the default character/level select screen. You may also use CharacterAnimations to animate your selected character sprites for this scene.

<img alt="image" src="https://github.com/user-attachments/assets/65bc9d8e-6717-420f-893d-38fb068e4844" />

<img alt="image" src="https://github.com/user-attachments/assets/94104a1b-1d97-46d8-afba-e11448027ba6" />

NOTE: Order of the nodes is important and is used to decide which element to show in CharacterSelect.gd -- if you need multiples things for one character on the screen, mimic what is going on with SonicAndTails -- create a separate Node2D to act as a parent for your Feels-specific visual elements. Now the script will control the appearance of that parent instead of the specific Feels sprite object. Always make sure the root node for your character selection matches the order in the CharacterSelect.gd characterLabels array (which we will set in the step below).

6. Open Scripts/Level/CharacterSelect.gd and add your character to the `characters` dictionary. Be sure to also include a label in characterLabels that represents your new character selection. You *may* also make additional entries for any partner character setups you want to include similar to how Sonic And Tails works.

<img alt="image" src="https://github.com/user-attachments/assets/5bbf7443-6c34-4561-ab41-1632cec7e884" />

Now add your character selections to the match-case block responsible for relating character selections here to the global character objects from Globals.gd.

<img width="834" height="660" alt="image" src="https://github.com/user-attachments/assets/9daa582a-22cf-4e24-9d4d-c6170c7675ca" />

7. Open Scripts/Player/States/Normal.gd (yes, this is messy - stay tuned for how PlayerRefactor will change this) - find the part of the script
that defines arrays of idle animations per character and add a set for your new character. Be sure to add a comma after what was previously the
last entry in this array.

<img alt="image" src="https://github.com/user-attachments/assets/0446860b-cd61-4899-bf54-b0e25b7840b0" />

8. Open Scripts/Misc/HUD.gd and add a label for your new character here as well.

<img alt="image" src="https://github.com/user-attachments/assets/ed0fa364-efd6-4eea-960b-8b47f3874d7c" />

9. Test it out!

<img alt="image" src="https://github.com/user-attachments/assets/9496eff3-a820-47b2-8c1f-31ab6fb468c8" />

Oh, Feels is just light blue Sonic without instashield or drop dash. Well that's natural since in 4.3, abilities are set per character in the individual state scripts. You didn't expect us to make a full-blown Feels sprite sheet for this tutorial did you? You might also notice the life icon at the bottom left is showing Shadow. This is because Shadow has been part of our UI graphics for a long enough period of time that he has already basically been designated as our fifth character. The easiest way to fix that in this version will be to go to Graphics/HUD/hud_lives.png and manually edit Shadow's position to show your character instead. This may be improved in the future so that characters are standalone enough to provide their own HUD graphics.

<img alt="image" src="https://github.com/user-attachments/assets/00eb459b-6d7b-4e02-af50-4ce9cbc93a4a" />

(No, I don't know why Sonic and tails have multiple entries)

And here we go.

<img alt="image" src="https://github.com/user-attachments/assets/41c7e6f5-b6a2-4645-9160-c3920a8ebafc" />

<FULL TUTORIAL COMING LATER TO PLAYER-REFACTOR BRANCH> you can go to Normal.gd to add ground abilities, and/or go to Air.gd to add double-jump abilities. Character abilities can be as simple as a double jump or as complex as you can conceive. The upcoming Player Refactor work will do more to make it so that you don't have to touch pre-coded state objects (which makes it harder to maintain your code as well as to take new changes from the engine as they become available) and instead keep all of your per-character action code with your character.