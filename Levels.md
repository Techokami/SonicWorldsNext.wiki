Levels in Godot are just scenes. And a scene is just a collection of objects. Sonic Worlds Next levels can be as simple or as complex as you want in terms of structure, so this article is mostly just to provide some helpful tips.

## Making a new level
If you want to make things easy on yourself, duplicate BaseZone.tscn, go to the scene you duplicated and delete all the of the nodes below 'Player'. You now have an empty level with nothing but the necessary hud elements, your player start position, and a skeleton of a parallax background.

## Setting the properties of your level
Select the level object at the very top of your scene tree. You'll see that it uses the 'Level.gd' script which conveniently sets up important aspects of your level in the Inspector tab for you:

<img width="281" height="601" alt="image" src="https://github.com/user-attachments/assets/c55708d2-379b-49da-bcd2-2f27f63a0b3b" />


Here, you can change the music that plays in the level, along with the file path to the next scene you wanna change to after finishing the level. You can also set the types of the two animals that spawn in the level when destroying badniks. You can also set the boundaries by adjusting the default boundary for each side. (If you don't want it to be set, then toggle the checkbox above the corresponding default boundary property)

## Setting your level's title card
Select the 'HUD' object in the scene tree and you will see some script variables in the Inspector tab:

<img width="270" height="624" alt="image" src="https://github.com/user-attachments/assets/c249ff33-cb24-49bf-941e-9b76f8c2cc3f" />


'Zone Name' is the phrase on Top, 'Zone' is the bottom word (usually 'Zone' going from the context of the main trilogy of Genesis Sonic games). You can set whatever you want for both of them of course. Lastly you can give your stage an act number by tweaking the 'Act' property, which can take up to 3 acts. You can even set it to 0 to just not have an act number. Adjust the three properties and you'll have the name of your level with the act number in the title card of your level. It can be something like:

<img width="640" height="439" alt="image" src="https://github.com/user-attachments/assets/a0fc792f-b8a9-44d7-add3-90c113cf10b8" />


Additionally, if you don't want to play the level title card at all when starting the level, you can toggle 'Play Level Card'.

Note: The 'Focus Player' property is used to track the ring count of the player with the specified index. Usually you'd wanna keep it 0 to track the ring count of the first player, that is unless you implement a two-screen multiplayer mode where you track the ring count of the second player in the hud of the second screen.

## Next Steps
From here, it's on you to decide what is going to go into your stage. It is recommended that you start with a tilemap layer similar to what you see in the 'Default' node of BaseZone.tscn -- the tilemap is generally going to form the majority of the terrain in most levels.

## Making your level playable
In order to make your level playable, you need to first load into the scene. You can of course play the scene from Godot using the 'Play Scene' button at the top right of the editor or by pressing F6 on your keyboard, but you probably want to be able to get there from either the level select tool or by completing another level.
### Level Select Tool
Chances are, while you are starting out, you'll just want to use the UI functionality that Worlds includes out of the box.
For the sake of this example, we'll assume your level is named "Overused Hill Zone Act 1" and it lives in 'Scene/Zones/OverHillZone.tscn'

In order to add your level to the character select tool:
1. Open res://Scene/Presentation/CharacterSelect.tscn
2. Navigate to the 'Level Labels' array property in the Inspector tab. Add your level's name to the list. If you aren't simply appending it to the end of the array, make a mental note of what position in the list your level's name occupies.
3. Navigate to the 'Level Paths' array property below 'Level Labels'. Add the file path of your level to the list. Make sure its position matches the position of its label in the 'Level Labels' array above it. (If the positions are wrong, you might select the name of your level only to go to a completely different level, lol)

After that, you're gonna have something that looks like this:

<img width="437" height="578" alt="image" src="https://github.com/user-attachments/assets/a714d584-dae0-4623-aea5-d2e553d2ab4b" />


Now if you load into the game normally, Overused Hill Zone will be selectable from the list and picking it will take you to your new level.

### Setting it as the follow up to another level

For the sake of this example, let's assume you like BaseZone.tscn enough to want to keep it in the game as your first level. Simply right click your level scene in the FileSystem tab and click 'Copy Path', just like here:

<img width="600" height="419" alt="image" src="https://github.com/user-attachments/assets/0a9c1612-8cba-4cec-bcb8-bf490fe85a33" />


Note: You can also just select your level scene and simply click 'Ctrl+Shift+C' as a shortcut.

Now open BaseZone.tscn, select your primary node 'BaseZone' the very top of the scene tree, then look to the Inspector tab and in 'Next Zone', clear the field and paste the file path of your level scene in the empty field, and you're probably gonna have something like this:

<img width="377" height="91" alt="image" src="https://github.com/user-attachments/assets/9ceb6131-c9f2-4435-8e83-52197e46c345" />


Now when you either reach a level-ending signpost or pop a capsule that you dropped into the stage, you will automatically transition to your new Overused Hill Zone.

Of course, you can use whatever conditions you want to load into your new zone and can totally ignore the built-in stuff that queues up levels if you want. After all, changing the scene is as simple as figuring out a condition and calling...

```GDScript
# As you know, the 'my_next_scene_file_path' variable should contain the file path of your scene in a string,
# something like "res://Scene/Zones/OverHillZone.tscn"
Main.change_scene(my_next_scene_file_path)
```

Note: You might also want to check that function in Main.gd to see what else you can put into it.