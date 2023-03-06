# Overview
The `Decoration System` allows the player to decorate the tree, as well as remove trash to gain resources used to create new decorations.
Types of interactable objects:
Furniture Object - Objects that the player can create and move.

Enviroment Object - Objects in the world that the player can change visually, but not move or destroy.

Trash Object - Objects that the player can destroy to gain resources. May regrow overtime.

Trash Block Object - A trash object that has a player collider. Once destroyed the collision is disabled.

# Decoration system in editor
## Setting up furniture objects
Furniture objects are created by the player and so decoration objects pre-placed in the world should be kept at a minimum.

New Furniture object prefabs should be created by navigating to `Prefabs > Decoration > Objects > Furniture`. Right Clicking on the Furniture Object prefab, then selecting: `Create > Prefab Varient`

On the new Varient name it: FurnitureObject-`name here`. Such as FurnitureObject-TwigDesk.

The set the furniture's sprite in the sprite renderer.

`WILL ADD REST ONCE SYSTEM IS DEVELOPED`

## Setting up enviroment objects
`WILL ADD REST ONCE SYSTEM IS DEVELOPED`

## Setting up trash objects
Trash objects are part of the enviroment and should be placed in the hierachy within the partition they are located under the Decoration group `NEED TO ADD THIS`

To create a new trash object navigate to `Prefabs > Decoration > Objects > Trash`. Right click on either TrashObject or TrashBlockObject and select: `Create > Prefab Varient`

On the new Varient name it: TrashObject-`NameHere` or TrashBlockObject-`NameHere`. Such as `TrashObject-TwigBush` or `TrashBlockObject-Bramble`.

### Variables:
**Sprite** - The sprite to be displayed when at full health. `ADD THIS`

**Trash break items** - The items that will be added to the inventory after breaking the trash. Use the +/- to add or remove items. Key - The item type to be added. Value - The number of items to be added, the first number is the minimum and the second is the maximum, if the maximum is 0 the the minimum will just be added.

**Pull break distance** - How far the object must move before taking damage. If pull move resistance is high or move speed is low then this should be low to prevent issues.

**Pull move resistance** - Increaces how far the player must move their mouse to impact the objects movement `Need to describe this better`

**Vibration Max** - How much the object will vibrate when close to breaking. Should be set low for resistant objects.

**Vibration Speed** - How fast the object will vibrate. Should be set low for heavy objects.

**Health Max** - How many pulls until the object breaks.

**Damage displayed sprites** - Which sprites will be displayed as the trash is damaged, only use this for trash with more than 1 health. Use the +/- to add or remove sprites. Key - Health at which the sprite will be displayed. Value - The sprite to be displayed. Don't add a sprite for max health as that 

**Respawn cooldown** - How many minutes until the object respawns. If set to 0 then cannot respawn. Won't respawn if the player or a furniture object is infront of it.

**Respawn block layer mask** - Dont touch this. Lets the trash know that the player and furniture block it from respawning.

**Drag move speed** - How fast the furniture moves towards the selector. The lower this is the heavier the object looks.

#Decoration system in game
## Edit mode
While in-game press tab to enter edit mode, while in edit mode a selector follows the mouse.

## Decoration Objects

## Enviroment Objects

## Trash Objects
Hover over the trash with the selector then hold down the left mouse button and drag away from the trash. Once far enough away for enough time the trash will break and add its items to the player's inventory.

