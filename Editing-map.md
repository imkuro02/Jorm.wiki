# Loading the current map
We use trizbort.io as our map editing tool.
Open https://www.trizbort.io/app/index.html, you will be greeted by a blank page.

Navigate to the icon in the top left that looks like 3 horizontal lines > Load map > select the map.json.

The map is located under https://github.com/imkuro02/Jorm/blob/main/server/configuration/map/map.json

The map should load in and you will see all rooms and exits.

# Editing
## Creating a new room
![image](https://github.com/user-attachments/assets/7c6da8f1-4d3b-4e44-991e-fee77f66ba7b)

Select the 2nd icon which looks like a square, now click anywhere on the map where there is space to create a room

![image](https://github.com/user-attachments/assets/ce188827-e7db-431d-9e4f-18d4eafbe0ef)

This creates a new empty room.

## Set room name, ID and description
All rooms need these 3 values, and the room ID needs to be unique 

![image](https://github.com/user-attachments/assets/e9dca0d2-284a-48ac-828e-670d2facecb8)

Room name: The name of the room

Room subtitle: The ID of the room (because of trizbort being a third party software, we are using this attribute to store the ID)

Room description: The cyan room description displayed when you use "look" command

## Connecting rooms
Hover your cursor over a room to view blue circles around the entire room, drag one of those circles onto another rooms circles when you hover over it.

Drawing a line from one room to another

![image](https://github.com/user-attachments/assets/0237cfc8-0a4c-439a-ace5-c78f459a3b84)
![image](https://github.com/user-attachments/assets/5c1d6cfc-806d-4623-a857-b84b09520f14)

Make sure the rooms are actually attached, on occassion trizbort might draw a line that looks like its connected from one room to another, but in reality just draws the line over the rooms, not actually connecting them. 

You can check whether two rooms are connected by dragging them around the map to see if the line follows, if it does, then the rooms are connected.

## Labeling the exits
You need to label both ends for the rooms to register there is a connection between them.

Alternatively you can label only one of the ends to make the connection act as a one way route.

You can also label an exit as "secret:EXIT_NAME" to make the room register theres an exit, but not display it with the look command (handy for you guessed it, secret rooms)

![image](https://github.com/user-attachments/assets/283089c9-6cdf-4bca-8d07-fcb64142392c)

In this example, room "Name" has a secret exit "east" than will not display when you use the "look" command.

And room "Name 2" has a normal exit, that goes back to "Name" when you type "go west".

Exits that are rendered in the minimap when you "look" or "go":
* north
* west
* south
* east
* up
* down

Any other exit name will not be displayed on the minimap, but will still be visible (unless its a secret exit) and be usable to go into a different room

## Enemies and items
You can add spawn points for items and enemies in rooms, currently, if a room has no players, and the server reloads the map, the rooms will get removed and re-added into the game, spawning all enemies and items in the room again.

You can add enemies / items by double clicking on a room, and selecting "OBJECTS" > "ADD OBJECT"

A new "card" will come up in the list of objects, replace the name with "enemy:ENEMY_ID" or "item:ITEM_ID" to make enemies / items spawn when the room loads.

![image](https://github.com/user-attachments/assets/d71df137-1afd-42a1-9bfa-dee2cd53ab49)

In this example, I will spawn a rat enemy and the item Old coin.

## Room colors / types
The color code of the room is directly mapped to what kind of room it is:

* green: A safe room / recall site, players may "rest set" here and later "rest now" to return here

* red: A instanced room, the room will make a duplicate of itself whenever a player enters it, and other players will make their own copy of the room if they try to access it.

Any other color currently does nothing, but use white as a default ordinary room.

## Merging of rooms
Its not a bug, its a feature!

You can merge rooms together by assigning the same ID to a room twice, this WILL make it so one of the rooms overrides the enemies, items, description, and name, so make sure whatever room you want to be merged with another has the same values or one might override the other

Merging rooms was originally an oversight with the map loader code, but might prove itself useful.

You can place two rooms at different locations in the map, assign the same ID, connect different exits, and now instead of having a room as a middleman, with a very long line stretching across the map, you just made a room that can connect two areas that are very far from eachother in the trizbort map, but in game act as if the two areas are actually connected.

## Important rooms
Room id: tutorial
Room id: loading

These rooms are required for the game to function, loading is the default room your character gets put in when you log in, or out of the game, this room is required for players to join and leave the game.

tutorial is the default room you get sent to when you are loaded into the game if your spawn point for some reason gets corrupted, reset, or becomes invalid (for example the safe room you last rested at is no longer considered a valid resting spot, its color is no longer green)

So do not touch these rooms unless you know what you are doing.

