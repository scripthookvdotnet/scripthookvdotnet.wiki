Here you can find a collection of "How-To" guides on doing various things in C# (explained with v3 API).

## Quick Jump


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
* [Spawn Multiple Entities Simultaniously](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#spawn-multiple-entities-simultaniously)
* [Calling native functions](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#calling-native-functions)

Development
* [Visual Studio Automatic DLL Copy](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#visual-studio-automatic-dll-copy)

***

## Setting Vehicle Modifications

Quite a common thing to want to do is change the modifications _(bumpers, spoilers, engine upgrades, etc)_ on a vehicle.

This can be achieved easily by changing `vehicle.Mods[VehicleModType].Index` property, however, there are a few things you need to do before you can use it.

#### 1. Call `Vehicle.Mods.InstallModKit()`

If you do not do this, calling `Vehicle.Mods[VehicleModType] Index` setter on a vehicle will do nothing.

#### 2. Find out the modIndex of the mod you want to apply

To do this, you'll need to go to an LS Customs in-game, open the menu section for the mod you want to apply (eg. Bumpers) and count down the list to the mod you want **starting at zero**.

ie. The second mod on the list will be number `1` when you call it in your code.

#### 3. Apply the mods you want

```cs
vehicle.Mods[VehicleModType.FrontBumper].Index = 3;
vehicle.Mods[VehicleModType.RearBumper].Index = 1;
```

#### Full code example:

```cs
// 5 meters in front of the player
var position = Game.Player.Character.GetOffsetPosition(new Vector3(0, 5f, 0));

// At 90 degrees to the players heading
var heading = Game.Player.Character.Heading - 90;

var vehicle = World.CreateVehicle(VehicleHash.Dubsta, position, heading);

vehicle.DirtLevel = 15f;
vehicle.Mods.CustomPrimaryColor = Color.White;
vehicle.Mods.CustomSecondaryColor = Color.Black;
vehicle.Mods.LicensePlate = "GTA V";

vehicle.PlaceOnGround();

// Set the vehicle mods
Vehicle.Mods.InstallModKit();
vehicle.Mods[VehicleModType.FrontBumper].Index = 3;
vehicle.Mods[VehicleModType.RearBumper].Index = 1;
vehicle.Mods[VehicleModType.Hood].Index = 2;
```

***

[Back to top](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#quick-jump)

## Spawn Props

**Getting Started**

Before you can spawn a prop, you will first need to know the entity hash code for the prop you wish to spawn.

[ObjectList.ini of DurtyFree's Data Dumps](https://github.com/DurtyFree/gta-v-data-dumps/blob/master/ObjectList.ini) lists most object names (or props in other words) in the game. You can view images of objects at some websites, such as [GTA-OBJECTS.XYZ](https://gta-objects.xyz/) or [gtahash.ru](https://gtahash.ru/).

You can search these lists by pressing `Ctrl + F` in your browser and typing something, like "fire" to find the Fire Extinguisher.

**Spawning the prop**

To spawn the prop, you should load its model first. By explicitly loading models and waiting, you can handle the code on your own. You _can_ call `World.CreateProp` (or other `World.Create*` methods) without explicitly loading models, but that will cause the script to wait for up to 1 second if the model is not loaded at the time.

If you create some physical entities (peds, vehicles, objects) by directly calling native functions, you should load models you are planning to use before you call natives like `CREATE_PED`, or the game may fail to create a physical entity and return 0.

```cs
// Declare a campfire model struct and wait for up to 250 milliseconds
var model = new Model("prop_beach_fire");
model.Request(250);

// Check the model is valid
if (model.IsInCdImage && model.IsValid)
{
    // Ensure the model is loaded before we try to create it in the world
    while (!model.IsLoaded) Script.Wait(50);

    // Create the prop in the world
    World.CreateProp(model, Game.Player.Character.GetOffsetPosition(new Vector3(0, 5f, 0)), true, true);
}

// Let the game release the model as no longer needed to remove it from memory.
model.MarkAsNoLongerNeeded();
```

***

[Back to top](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#quick-jump)

## Spawn Pickups

Spawning pickups is slightly different to spawning props.

_Todo_

***

[Back to top](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#quick-jump)

## Spawn Peds

To spawn a ped you'll use the `World.CreatePed()` method like so:

```cs
// Create a hooker 5 meters in front of the player
World.CreatePed(PedHash.Hooker02SFY, Game.Player.Character.GetOffsetPosition(new Vector3(0, 5f, 0)));
```

To change the properties of the ped, create a variable and set this method to it:

```cs
var ped = World.CreatePed(PedHash.Hooker02SFY, Game.Player.Character.GetOffsetPosition(new Vector3(0, 5f, 0)));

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

[Back to top](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#quick-jump)

## Spawn Multiple Entities Simultaniously

Methods such as `World.CreatePeds` automatically block further code execution until the specified models are loaded and then create within 1 second or failed to do so within the timeout. Therefore, you need to load all the models before you can create entities simultaniously without failure (some entities appear earlier than others or being absent).

To make sure load all the models at the same time, wait for all the models to get loaded like so:
```cs
var modelsYouAreUsing = new HashSet<Model>(){ PedHash.AmandaTownley, PedHash.JimmyDisanto, PedHash.TracyDisanto, VehicleHash.Sentinel, "prop_mp3_dock" };
foreach (var model in modelsYouAreUsing)
{
    model.Request();
}
while (!modelsYouAreUsing.All(x => x.IsLoaded))
{
    Wait(0);
}
```

Then you can create entities at the same time, like this:

```cs
var playerPed = Game.Player.Character;
var playerPos = playerPed.Position;
var createdPeds = new List<Ped>();
var createdProps = new List<Prop>();

foreach (var model in modelsYouAreUsing)
{
    if (model.IsPed)
    {
        // Create peds 1 meters around the player
        var createdPed = World.CreatePed(model, playerPos + Vector3.RandomXY()); // Warning: World.Create* still may return null for there being too many entities in the game
        if (createdPeds != null)
        {
            createdPeds.Add(createdPed);
        }
    }
    // assume the model is for a prop. In practical, you may need to check extra stuff other than Model.IsPed and Model.IsVehicle
    else
    {
        var createdProp = World.CreateProp(model, playerPos + Vector3.WorldUp * 2f, false, false);
        if (createdProp != null)
        {
            createdProps.Add(createdProp);
        }
    }
    model.MarkAsNoLongerNeeded();
}

// immediately mark as no longer needed since this snippet is just a example one
foreach (var createdEntity in createdPeds.Cast<Entity>().Concat(createdProps))
{
    createdEntity.MarkAsNoLongerNeeded();
}
```

***

[Back to top](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#quick-jump)

## Change Player Skin

To change the skin of the player, you first need to load a ped model into memory, then assign it to the player.

```cs
// Request Devin Weston's character model
var characterModel = new Model(PedHash.Devin);
characterModel.Request(500);

// Check the model is valid
if (characterModel.IsInCdImage && characterModel.IsValid)
{
    // If the model isn't loaded, wait until it is
    while (!characterModel.IsLoaded) Script.Wait(100);

    // Set the player's model (a new ped for player will be created)
    Game.Player.ChangeModel(characterModel);

    Game.Player.Character.Style.SetDefaultClothes();
}

// Let the game release the model from memory after we've assigned it.
characterModel.MarkAsNoLongerNeeded();
```

> _**NOTE:** `ped.Model` does not have a setter so you cannot directly set it with `ped.Model = characterModel`_

***

[Back to top](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#quick-jump)

## Teleport Player

To teleport a player to a location, simply change the player's `Position` property like so:

```cs
Game.Player.Character.Position = new Vector3(402.807f, 3175.139f, 53.14062f);
```

> _**NOTE:** This also works for teleporting peds, vehicles, and props._

***

[Back to top](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#quick-jump)

## Set Ped Props

_Todo_

***

[Back to top](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#quick-jump)

## Set Ped Relationships

_Todo_

***

[Back to top](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#quick-jump)

## Calling native functions

Sometimes ScriptHookVDotNet (SHVDN) will not directly support something you want to do. In this circumstance, you'll need to call native functions to do this yourself.

For example, the `Vehicle` class in SHVDN does not currently have a `Radio` property to allow you to change the radio station or enable/disable the radio.

To do this you will need to use the `Function.Call()` method, passing in the hash code and the parameters.

To find out what the hash value is and the parameters that you need, take a look at [GTA V Native DB](https://alloc8or.re/gta5/nativedb/) by [alloc8or](https://github.com/alloc8or/).

If you click the `AUDIO` button and search for `SET_VEHICLE_RADIO_ENABLED` with `Ctrl + F`, you can find the hash info and parameters.

> _**NOTE:** If you do not know the friendly name of a hash, click to expand the category that you think the hash will be in, then press `Ctrl + F` to search for it. For example, click "AUDIO", then press `Ctrl + F` to search for "radio" to find all radio-related functions._

From this box, we can see that `SET_VEHICLE_RADIO_ENABLED` takes two parameters -> a vehicle handle, and a toggle boolean. From this, we can then disable the radio for the player's current vehicle like so:

```cs
// Pass in the Hash name and the parameters listed on Native DB.
Function.Call(Hash.SET_VEHICLE_RADIO_ENABLED, Game.Player.Character.CurrentVehicle, false);
```

### Returning something from a native

If you want to return something when calling a native, you must cast the `Function.Call` to the type you want to return by putting the type inside of angle brackets, like so: `Function.Call<int>()`.
For example:
```cs
var test = Function.Call<int>(GTA.Native.Hash.CREATE_SYNCHRONIZED_SCENE, Game.Player.Character.Position.X, Game.Player.Character.Position.Y, Game.Player.Character.Position.Z - 1, 0, 0, 180, 2);
```

We wanted to return the synchronized scene id, so we cast the `Function.Call` to an `int`. Now we can access the return value.

### Getting values from a native that takes pointer parameters

Some native functions takes pointer parameters like `float*` and writes values at pointer addresses of certain parameters, such as `GET_GROUND_Z_FOR_3D_COORD`. In that case, you can get values with the `OutputArgument` class, as well as raw pointers.
For example (safe code):
```cs
var playerPos = Game.Player.Character.Position; // no need to call the getter of `Ped.Position` 3 times (if do so, the code performs slower)
float groundZ = -200f; // -200f is the lowest limit of Z coord in the stock game
using (var outArg = new OutputArgument()) // with using statements, the Dispose method will be called on OutputArgument instances and this avoids the OutputArgument finalizer getting called (the finalizer of OutputArgument dispose internal resource much slower than disposing OutputArgument with the dispose method)
{              
    if (Function.Call<bool>(Hash.GET_GROUND_Z_FOR_3D_COORD, playerPos.X, playerPos.Y, playerPos.Z, outArg, true, false)) // Get ground (strictly collided CBuilding position below the position passed) height if found
    {
        groundZ = outArg.GetResult<float>();
    }
}
```

with unsafe code, you can achieve the same goal faster than the safe code like this:
```cs
float groundZ = 0;
if (!Function.Call(Hash.GET_GROUND_Z_FOR_3D_COORD, playerPos.X, playerPos.Y, playerPos.Z, &groundZ, true, false))
{
    groundZ = -200f;
}
```
Getting values with pointers can also reduce heap allocations and the garbage collector (GC) will be pressured less than the safe code. It will take less time garbage collecting with the unsafe code (although `InputArgument` is defined as class in v3 and earlier APIs).

### If a hash does not exist under the Hash enum

Although a leak of native headers revealed all the native function names that are present in v1.0.2699.0 along with the parameter names for them, sometimes you may need to call native functions with raw hashes where the `Native.Hash` enum does not contain the plain English hash name. Or, you want to call them with raw hashes for some other reasons.

For example, you can call `SET_ARTIFICIAL_LIGHTS_STATE` by passing the raw hash value of `0x1268615ACE24D504` like so:

```cs
Function.Call((Hash)0x1268615ACE24D504, true);
```

> _**NOTE:** You can call `Hash._0x1268615ACE24D504` in v2 API, but you cannot call like this in v3 API and hashes named like `Hash._0x1268615ACE24D504` will not be available in later API versions._

### If Native DB lists a parameter type as `Any`

If you find a hash on Native DB that takes a parameter of type `Any`, it is highly likely that no-one has figured out what the parameter type is yet.

You'll need to do some experimenting with passing in different values to see if something works.

The hash name will sometimes give you clues as to what the parameters should be. For example, if the hash is called `SET_ARTIFICIAL_LIGHTS_STATE` and takes one `Any` type param, it's highly likely that the parameter is a boolean, to toggle the artificial lights state on or off.

> _**NOTE:** If you figure out what the parameter types are, [create new pull requests on the Native DB’s GitHub repository](https://github.com/alloc8or/gta5-nativedb-data/pulls)! This will help everyone else who uses the Native DB._

***

[Back to top](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#quick-jump)

## Visual Studio Automatic DLL Copy

To speed up development of your GTA V mod, you can set up a post-build event in Visual Studio to automatically copy your compiled mod DLL to your `scripts` folder.

To do this, right-click on your project and click "Properties".

In the screen that appears, click "Build Events" on the left, then in the "Post-build event command line" textbox enter the following:

```
COPY "$(TargetPath)" "C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V\scripts"
```

> _**NOTE:** You will need to enter the correct path to your scripts folder._

***

[Back to top](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#quick-jump)