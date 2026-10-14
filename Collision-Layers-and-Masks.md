This page is for available physics layer bits that are used by the framework.

# Layer Bits

### 1-4 - Terrain Layers (simple)
1. Top Solid - prevents players from entering from above.
2. Left Solid - prevents players from entering from the left.
3. Right Solid - prevents players from entering from the right.
4. Bottom Solid - prevents players from entering from below.

For most tiles on the default layer and for hard platforms and objects that you don't want the player passing through in any way, you should have all
four of these layers turned on in the 'Layer' section of your configuration.

For tiles and other objects that you want players to be able to jump through but still stand on, you want to use only layer 1 for the 'Layer' section.

### 5-12 - Terrain Layers (high) / (low)
![image](https://user-images.githubusercontent.com/7477617/217133923-391cc63a-0270-49b1-8b59-e6d2fc5de6c7.png)

These terrain layers are used with the layering system that the engine uses to enable features like loop-de-loops and pieces of level geometry that wind around each other. When a player passes through a LayerSwitcher (the grey boxes with the red and blue numbers on them) in the picture above, the player will have their collision essentially deactivated for the layer that opposed the one they shifted to. All collision on the normal layer will still be enabled, but for example if a player is put on the Low layer, they will only interact with normal layer and lower layer and not interact with upper layer. If the player is put on the High layer, they will only interact with the upper layer and normal layer and not with the lower layer.

In the picture above, if the player is entering the loop from the left, they will pass through the LayerSwitcher and be put on the Low layer allowing them to pass through the blue rectangle while still walking on top of the red rectangle. There is another LayerSwitcher on the top of the loop-de-loop which moves the player to the upper layer if they pass through from right to left which will enable them to walk on the side of the blue rectangle while pass through the right rectangle. This works in reverse if the player comes from below.

5-8 repeat the four layers from the simple terrain layers on the high.
9-12 repeat the four layers from the simple terrain layers for low.

<img width="270" height="393" alt="image" src="https://github.com/user-attachments/assets/f9de0f41-76f3-41b4-a787-d26ec16a5a22" />

Layer Switchers can be configured in the Inspector tab using exported variables. In the previous example, the red only layer switcher is configured to always put players on the lower layer and has a horizontal orientation. The blue only layer is configured to always put players on the top layer and has a vertical orientation. The layer switcher at the top of the loop-de-loop is configured to put the player in the lower layer if they pass through from left to right while it is configured to put them on the upper layer if they pass through from right to left. It is also configured in horizontal orientation. The orientation of the layer determines whether the directions of effect for the LayerSwitcher are left/right or up/down.

DW's note: Left/Right Layer are a little less than obvious in meaning when the orientation is vertical.

### 13 - Player
Layer 13 is the player layer. Generally, you should not be putting any of your own objects on this layer. Any collision object that you want to have interact with the player on touch that isn't intended to act as a wall or floor of some kind (like an Area2D that can detect the player) should have layer 13 set as a mask.

### 14 - Object
Layer 14 is the object layer. The player collision interacts with it (IE player has 14 as a mask).

DW's note: I'm not entirely sure what it is used for. It's on the bridge's kinematicbody2d object as both mask and layer, but it also has collision layer 1 for both layers as well, so it's going to interact with the player's floor scanner anyway.

Quartz' note: I'm even sure if this layer makes an object fully solid or not, some objects have this layer only and other objects have other layers.

### 15 - Enemy
Layer 15 is the enemies layer. It's currently unused, but you can use it for things like enemy interactions, for example. (An alternative would be using the "Enemy" scene group, but this is off-topic to collision layers.)

### 16 - Solid if not rolling
Layer 16 will block players that aren't rolling. A potential example would be a breakable wall that would either be obliterated when a player rolls into it while moving quickly or forces the player back into a standing position if the player rolls into it while moving slowly. (A script would be needed to handle destruction, otherwise the player will easily pass through the wall.)

### 17 - Block players without changing physics
Basically blocks players without changing their velocity, which means the player won't lose velocity upon collision. This is useful if you want your objects to keep detecting the player to handle things like destruction (like for breakable walls and blocks and monitors) if you set it on another layer that makes it solid only in certain conditions. (ie. Layers [16](https://github.com/Techokami/SonicWorldsNext/wiki/Collision-Layers-and-Masks#16---solid-if-not-rolling), [19](https://github.com/Techokami/SonicWorldsNext/wiki/Collision-Layers-and-Masks#19---solid-if-not-knuckles) or [21](https://github.com/Techokami/SonicWorldsNext/wiki/Collision-Layers-and-Masks#21---solid-if-not-rolling-or-not-knuckles))

### 18 - Solid if not on the floor
This layer goes unused...

### 19 - Solid if not Knuckles
If an object is on layer 19, it will be treated like a solid wall unless the player is Knuckles. This way you can make a wall that blocks most player characters, but will allow Knuckles to pass through without losing speed at which point you'll usually do something like blow it to smithereens.

Quartz' note: This might get eventually replaced by a break power mechanic in the upcoming Player Refactor.

### 20 - Damage Entities
This layer is used by objects (like enemies and monitors) to detect whether the player can cause damage or not, and for other objects that can cause damage and reflect enemy projectiles like the insta-shield and Tails' tails when flying.

### 21 - Solid if not Rolling or not Knuckles
Similar to [16](https://github.com/Techokami/SonicWorldsNext/wiki/Collision-Layers-and-Masks#16---solid-if-not-rolling) and [19](https://github.com/Techokami/SonicWorldsNext/wiki/Collision-Layers-and-Masks#19---solid-if-not-knuckles), but either rolling or being Knuckles will let you pass through it. A hypothetical example would be some rectangular box obstacles in Marble Garden Zone that you can either spin through or walk through if Knuckles and then the obstacle is destroyed (as usual, you need a script or something to actually handle the destruction as previously mentioned).

### 22 - Crusher
Used for objects that are intended to crush the player (like the crushers from Metropolis Zone). Rather than zipping if the player's top sensor and bottom sensor are covered, if two of the objects covering them is on the crush layer then the player gets instantly killed instead.

### 23 - Water Surface
If an object is in this layer, it gets treated like a solid floor unless the player's velocity falls under a certain threshold, it's used for basic objects that can be put above water to simulate running over water surface like in Base Zone 1.

Quartz' note: I think the water surface object in Base Zone 1 should be saved as a scene so that it can be easily reused across other levels.