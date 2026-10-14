# Player State Machine
<img width="266" height="265" alt="image" src="https://github.com/user-attachments/assets/910f69e4-7e03-49ad-bf7a-75a066efd158" />

Player.tscn contains a child node 'States' which contains each player action state as a child of the master States node. Each state corresponds to an element in the `STATES` enumerator in the Player.gd script, which inherits from `PlayerChar`, where the length and order of the child nodes of the 'States' node must match the length and order of the elements in the `STATES` enumerator.

For switching to another state, the player's `PlayerChar` class has a `set_state` function, which allows for two parameters:
- `newState`: This is the new state to switch to. When you supply the state, the function sets the current state for the new one, enables the processing for the new state and disables it for the old state. This ensures the player is only in one state at a time.
- `forceMask`: An optional Vector2 parameter that changes the player's hitbox.

For example, you can call it like this:
```GDScript
# Assuming that the player you wanna switch their state is referenced in a variable called 'player',
# you can mention the state like this: PlayerChar.STATES, which will access the STATES enumerator from the player's PlayerChar class.
player.set_state(PlayerChar.STATES.JUMP, player.currentHitbox.HORIZONTAL)

# For the second parameter, you can use one of the player's predefined hitboxes as shown above, or you can just give it any size you want as a Vector2 just like here.
player.set_state(PlayerChar.STATES.ANIMATION, Vector2(8, 16))

# You can also say player.STATES, which will access the enumerator from the player instance itself. (using the PlayerChar class to access STATES is recommended)
# Note that the second parameter is optional and you can leave it empty like this:
player.set_state(player.STATES.NORMAL)
```

Note: There are certain states where switching to them is not recommended, as the player already has functions that switches the player to these states along with relevant functionality, like Jump or Hit. Other states are also not recommended to switch to as they're not intended for general use, as they're either used for abilities or specific gimmicks. For more details, see the Player.gd script.

# States

### Normal
The nominal state for when the player is on the ground idling/walking/running/crouching/looking up/skidding/balancing. Basically, it manages most of the animations related to being on the ground (and not [rolling](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#roll)), and also manages the slope factor when going through slopes and inclines.

Note: Since the normal state manages the animations, it's not really a good idea to make the player play an animation while in this state. You may want to use the [Animation](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#animation) state for this, instead.

### Air
The standard air state for when a player is airborne, but not the result of a [jump](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#jump) action.

### Jump
As with the [Air](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#air) state, both share the same script as well, but as the result of the player jumping. While jumping, players can activate a character-dependent double-jump action.

Note: This is one of the states where it isn't recommended to directly switch to, as the player already has an `action_jump` function that makes the player jump. Don't switch to this state unless you wanna make a unique jump behavior for your gimmick or ability (check the script for the [Wallclimb](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#wallclimb) state), especially if you wanna allow the double-jump abilities unlike in the Air state.

### Roll
If a player presses down in the [Normal](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#normal) state, the player will enter the rolling state. While rolling, the roll animation plays, the player gains speed more quickly while going down slopes, but loses much of his directional influence. (holding against the direction of travel decelerates less, holding with the direction of travel accelerates less)

### SpinDash
If the player presses an action button while crouching (note that crouching takes place in the [Normal](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#normal) state and is not a separate state), they will enter the spindash phase and remain in it until they release the down button. Additional presses of the action button 'rev' the spindash, increasing its power. If down continues to be held without revving, the spindash power gradually decreases until it reaches the minimum power value. Upon release, the state will transition to the [Roll](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#roll) state and the player's ground speed will be set based on the amount of power the spindash gained from revving.

### PeelOut
A Sonic-specific ability that is like [spindash](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#spindash), but activated while looking up instead of crouching. Doesn't involve manual revving, instead the power increases of the course of about half a second until it reaches its maximum. The main difference is that the player transitions back to the [Normal](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#normal) state instead of the [Roll](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#roll) state.

### Animation
Animation is a catch-all state that can be used by objects and events that want to put a player into various animation states, but you don't want to assign any complex behavior to the state itself. See the CNZ Barrel gimmick, the Vertical Bar Gimmick, and the Vertical Pylon gimmick for examples.

Note 1: If you see the script for this state, you'll see some code related to the zoom tubes. Leave it as-is. This will be fixed in the upcoming Player-Refactor.

Note 2: Remember to switch out of the this state back to the [Normal](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#normal) or [Air](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#air) state to regain normal controls.

### Hit
When damaged by something and the player won't [die](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#die) from it, they go into a hurt state which involves getting knocked either left or right and after landing they transition back to the [Normal](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#normal) state with some amount of invulnerability time.

### Die
If a player is crushed, falls below the boundary of the playfield/hits a death collider, drowned underwater, or is damaged without rings nor a shield (while not being player 2, who will always be hurt by this instead), the player will be killed. A brief animation will play out, the player will be thrown upwards slightly (unless when drowning), and when the player exits the frame the current level will be reset from the most recently activated checkpoint post.

### CorkScrew
Used by the CorkScrew gimmick. This functions as if you're in the [Normal](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#normal) or [Roll](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#roll) state (depends on which state you entered it from) while playing a unique animation, but with the player always being assumed to be in contact with the ground unless their absolute speed value falls below the value needed to maintain against gravity (which will make them fall off). The gimmick must be entered from the ground state (either normal or roll state) to activate the corkscrew state.

Note: This state might be deprecated in the Player-Refactor.

### JumpCancel
This state just locks the player completely and allows them to [jump](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#jump).

Note: This state is only used by an old deprecated version of the CNZ spinning barrel, so using it ain't recommended, and removing it should be safe. You can instead code your gimmick to switch the player's state to the [Animation](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#animation) state and allow the player to jump when an action button is pressed.

### Super
If a player presses the super button in the [Jump](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#jump) state and has the ability to transform to their super form, they will switch to this state where they play out their transformation sequence before transitioning to the [Air](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#air) state.

### Fly
Tails-specific action activated via [double-jump](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#jump). It's Tails flight, operates similarly to the [Air](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#air) state with some parameters around gravity changed and has the ability to keep pressing jump to push upward until stamina runs out, at which point the animation changes. This state also handles Tails' swimming ability (which is the same as flying but again, with different parameters from the normal water physics). Another player can also be carried by Tails in this state, in which case they will behave similarly to if they were on a hanging bar gimmick.

### Respawn
Player 2 specific state where Tails flies back into frame after being left behind.

Note: Currently it can only be used by Tails. If you want to use it for other characters, you just need to code the animations in the `_process` function of the state. (This might probably be fixed with the Player-Refactor as well)

### Hang
This state is a leftover from previous versions where the player would be hung on a hanging bar gimmick. It's empty and does nothing and you can safely remove it. You can use the [Animation](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#animation) state instead.

### Glide
Knuckles specific [double-jump](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#jump) action. Terminal velocity is dramatically decreased and the player constantly accelerates in the direction they are facing. Leads to [Wallclimb](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#wallclimb) if the player impacts a wall.

### WallClimb
Knuckles specific action that follows from the [Glide](https://github.com/Techokami/SonicWorldsNext/wiki/Player-States#glide) state. Allows the player to move up and down the side of vertical walls. This usually only works on tile walls in the main series and there are some surfaces that tend to prevent climbing.

# Adding a new state
It is very likely that you will need to add new states in the course of developing new abilities, characters, and other features. In order to add a new state:
1. Add a new node with the name of the state as a child to the Player.tscn entity's 'States' node.

[A screenshot of a new state node being added]

2. Then attach a script to it. Your script should inherit from the `PlayerState` class.

[A screenshot for the pop-up where you make a new script that inherits from PlayerState and attach it to the state]

3. And then here you go!

[Screenshot of the skeleton of the new state script after being created]

The `PlayerState` class provides a `parent` variable that references the player, which you can use to directly control the player. From here, you can use `_ready` (for initializing the state itself at the start of a level), `_process` (for animation-related processes) and `_physics_process` (for physics-related processes) like any typical node in Godot does. Additionally, the `PlayerState` class provides two additional functions that you can override in the script of your state if you want:

- `state_activated()`: Invoked when the player enters this state.
- `state_exit()`: Invoked when the player exits this state.

You can use any of the two for doing additional things like resetting a value for the player or the state itself.

The `PlayerState` class also provides an `invulnerability` flag that you can set to true in your state to prevent the player from being crushed when they're in this state.

Note: As mentioned above, the order of the nodes is important here and it must match that of the `STATES` enumerator in Player.gd. Make sure the length of the `STATES` enumerator should also always be consistent with the number of children of the States node in Player.gd. Note that within the enumerator, state names are capitalized. Optionally, the names of the states in the enumerator should correspond to the names of the state nodes in Player.gd to minimise confusion. (The state names could be a potential target for future refactoring, expect some improvements to the state system soon.)