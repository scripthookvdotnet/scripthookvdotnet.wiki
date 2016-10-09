Here you can find a collection of "How-To" guides on doing various things in C#.

**Quick Jump**

Vehicles
* [Setting Vehicle Modifications](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#setting-vehicle-modifications)

World
* [Spawn Props](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#spawn-props)
* [Spawn Pickups](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#spawn-pickups)

Peds
* [Spawn Peds](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#spawn-peds)
* [Set Ped Props](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#set-ped-props)
* [Set Ped Relationships](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#set-ped-relationships)

Player
* [Change Player Skin](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#change-player-skin)
* [Teleport Player](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#teleport-player)

Other
* [Calling native C++ Hash functions](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#calling-native-c-hash-functions)

Development
* [Visual Studio Automatic DLL Copy](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#visual-studio-automatic-dll-copy)

***

## Setting Vehicle Modifications

Quite a common thing to want to do is change the modifications _(bumpers, spoilers, engine upgrades, etc)_ on a vehicle.

This can be achieved easily with the `vehicle.SetMod()` method, however, there are a few things you need to do before you can use it.

#### 1. Call the native hash function "SET_VEHICLE_MOD_KIT" like so:

```cs
Function.Call(Hash.SET_VEHICLE_MOD_KIT, vehicle.Handle, 0);
```

If you do not do this, calling `SetMod()` on a vehicle will do nothing.

> _**NOTE:** `vehicle.InstallModKit()` has been added since v2.6 so you can directly call it to install mod kits._

#### 2. Find out the modIndex of the mod you want to apply

To do this, you'll need to go to an LS Customs in-game, open the menu section for the mod you want to apply (eg. Bumpers) and count down the list to the mod you want **starting at zero**.

ie. The second mod on the list will be number `1` when you call it in your code.

#### 3. Apply the mods you want

```cs
vehicle.SetMod(VehicleMod.FrontBumper, 3, true);
vehicle.SetMod(VehicleMod.RearBumper, 1, true);
```

#### Full code example:

```cs
// 5 meters in front of the player
var position = Game.Player.Character.GetOffsetInWorldCoords(new Vector3(0, 5, 0));

// At 90 degrees to the players heading
var heading = Game.Player.Character.Heading - 90;

var vehicle = World.CreateVehicle(VehicleHash.Dubsta, position, heading);

vehicle.DirtLevel = 15f;
vehicle.CustomPrimaryColor = Color.White;
vehicle.CustomSecondaryColor = Color.Black;
vehicle.NumberPlate = "GTA V";

vehicle.PlaceOnGround();

// Set the vehicle mods
Function.Call(Hash.SET_VEHICLE_MOD_KIT, vehicle.Handle, 0);
vehicle.SetMod(VehicleMod.FrontBumper, 3, true);
vehicle.SetMod(VehicleMod.RearBumper, 1, true);
vehicle.SetMod(VehicleMod.Hood, 2, true);
```

***

## Spawn Props

**Getting Started**

Before you can spawn a prop, you will first need to know the entity hash code for the prop you wish to spawn.

[props.txt](http://ecb2.biz/releases/GTAV/lists/props.txt) lists most props in the game, while [objects.txt](http://ecb2.biz/releases/GTAV/lists/objects.txt) lists most objects in the game.

You can search these lists by pressing `Ctrl + F` in your browser and typing something, like "fire" to find the Fire Extinguisher.

**Spawning the prop**

To spawn the prop, you will need to first load its model. You can then call `World.CreateProp` to create the required prop at a specified location and heading.

```cs
// Create a campfire model
var model = new Model("prop_beach_fire");
model.Request(250);

// Check the model is valid
if (model.IsInCdImage && model.IsValid)
{
	// Ensure the model is loaded before we try to create it in the world
    while (!model.IsLoaded) Script.Wait(50);

    // Create the prop in the world
    World.CreateProp(model, Game.Player.Character.GetOffsetInWorldCoords(new Vector3(0, 5, 0)), true, true);
}

// Mark the model as no longer needed to remove it from memory.
model.MarkAsNoLongerNeeded();
```

***

## Spawn Pickups

Spawning pickups is slightly different to spawning props.

_Todo_

***

## Spawn Peds

To spawn a ped you'll use the `World.CreatePed()` method like so:

```cs
// Create a hooker 5 meters in front of the player
World.CreatePed(PedHash.Hooker02SFY, Game.Player.Character.GetOffsetInWorldCoords(new Vector3(0, 5, 0)));
```

To change the properties of the ped, create a variable and set this method to it:

```cs
var ped = World.CreatePed(PedHash.Hooker02SFY, Game.Player.Character.GetOffsetInWorldCoords(new Vector3(0, 5, 0)));

// Set some properties
ped.CanBeDraggedOutOfVehicle = false;
ped.Armor = 75;
ped.Weapons.Give(WeaponHash.APPistol, 500, true, true);
```

To make the ped do things, you'll need to use the `Task` property:

```cs
// Make the ped aim at the player for 5 seconds
ped.Task.AimAt(Game.Player.Character, 5000);

// Make the ped fight against the player
ped.Task.FightAgainst(Game.Player.Character)
```

There are many Tasks that peds can perform. Use IntelliSense to explore the list of `ped.Task.` items.

***

## Change Player Skin

To change the skin of the player, you first need to load the skin model into memory, then assign it to the player.

```cs
// Request Devin Weston's character model
var characterModel = new Model(PedHash.Devin);
characterModel.Request(500);

// Check the model is valid
if (characterModel.IsInCdImage && characterModel.IsValid)
{
	// If the model isn't loaded, wait until it is
    while (!characterModel.IsLoaded) Script.Wait(100);

    // Set the player's model
    Function.Call(Hash.SET_PLAYER_MODEL, Game.Player, characterModel.Hash);
    Function.Call(Hash.SET_PED_DEFAULT_COMPONENT_VARIATION, Game.Player.Character.Handle);
}

// Delete the model from memory after we've assigned it
characterModel.MarkAsNoLongerNeeded();
```

> _**NOTE:** `ped.Model` does not have a setter so you cannot directly set it with `ped.Model = characterModel`_

***

## Teleport Player

To teleport a player to a location, simply change the player's `Position` property like so:

```cs
Game.Player.Character.Position = new Vector3(402.807f, 3175.139f, 53.14062f);
```

> _**NOTE:** This also works for teleporting peds, vehicles, and props._

***

## Set Ped Props

_Todo_

***

## Set Ped Relationships

_Todo_

***

## Calling native C++ Hash functions

Sometimes the C# scripthook will not directly support something you want to do. In this circumstance, you'll need to call the native C++ hash function to do this yourself.

For example, the `Vehicle` object does not currently have a `Radio` property to allow you to change the radio station or enable/disable the radio.

To do this you will need to use the `Function.Call()` method, passing in the hash code and the parameters.

To find out what the hash value is and the parameters that you need, take a look at the [GTA V Native DB](http://www.dev-c.com/nativedb/).

If you use the search box in the top right corner to search for `SET_VEHICLE_RADIO_ENABLED` it should open a box containing the hash info and parameters.

> _**NOTE:** If you do not know the friendly name of a hash, click to expand the category that you think the hash will be in, then press `Ctrl + F` to search for it. For example, click "Audio", then press `Ctrl + F` to search for "radio" to find all radio-related functions._

From this box, we can see that `SET_VEHICLE_RADIO_ENABLED` takes two parameters -> the vehicle object, and a toggle boolean. From this, we can then disable the radio for the player's current vehicle like so:

```cs
// Pass in the Hash name and the parameters listed on NativeDB.
Function.Call(Hash.SET_VEHICLE_RADIO_ENABLED, Game.Player.Character.CurrentVehicle, false);
```

If the C# compiler complains that a parameter you've supplied is not assignable to type `InputArgument`, you'll need to add `.Hash` to the end of it.

For example, this will break because of the `characterModel` parameter:

```cs
Function.Call(Hash.SET_PLAYER_MODEL, Game.Player, characterModel);
```

But if we change `characterModel` to `characterModel.Hash`, it compiles successfully.

### Returning something from a native

If you want to return something when calling a native, you must cast the `Function.Call` to the type you want to return by putting the type inside of angle brackets, like so: `Function.Call<int>()`.
For example:
```cs
var test = Function.Call<int>(GTA.Native.Hash.CREATE_SYNCHRONIZED_SCENE, Game.Player.Character.Position.X, Game.Player.Character.Position.Y, Game.Player.Character.Position.Z - 1, 0, 0, 180, 2);
```

We wanted to return the synchronized scene id, so we cast the `Function.Call` to an `int`. Now we can access the return value.

### If a hash does not exist under the Hash enum

Due to the speed at which both the NativeDB and the .NET Scripthook are being developed, there are often situations where the `Hash` enum does not contain the plain English hash name.

A current example of this situation is the Hash `SET_BLACKOUT`, which can be found on the NativeDB but does not exist under `Hash.SET_BLACKOUT`.

To call this hash, we need to pass in the raw hash value of `0x1268615ACE24D504` like so:

```cs
Function.Call((Hash)0x1268615ACE24D504, true);
```

> _**NOTE:** You could call `Hash._0x1268615ACE24D504`, but this may cause issues with future versions of the .NET scripthook that change the Hashes enum to remove raw values. As a general rule, use the enum if the hash has a name, and cast the raw to a hash if it doesn't._

### If NativeDB lists a parameter type as `Any`

If you find a hash on NativeDB that takes a parameter of type `Any`, it is highly likely that no-one has figured out what the parameter is yet.

You'll need to do some experimenting with passing in different values to see if something works.

The hash name will sometimes give you clues as to what the parameters should be. For example, if the hash is called `SET_BLACKOUT` and takes one `Any` type param, it's highly likely that the parameter is a boolean, to toggle the blackout on or off.

> _**NOTE:** If you figure out what the parameter types are, click the pencil icon next to the name of the hash on NativeDB and update the parameters! This will help everyone else who uses the NativeDB._

***

## Visual Studio Automatic DLL Copy

To speed up development of your GTA V mod, you can set up a post-build event in Visual Studio to automatically copy your compiled mod DLL to your `scripts` folder.

To do this, right-click on your project and click "Properties".

In the screen that appears, click "Build Events" on the left, then in the "Post-build event command line" textbox enter the following:

```
COPY "$(TargetPath)" "C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V\scripts"
```

> _**NOTE:** You will need to enter the correct path to your scripts folder._