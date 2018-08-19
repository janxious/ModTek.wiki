**tl;dr:** *Use this base `mod.json` template to start off with. Every field except `Name` is optional.*

```json
{
    "Name": "MyAwesomeMod",
    "Enabled": true,

    "Version": "0.1.0",
    "Description": "An awesome mod to do awesome things",
    "Author": "mpstark",
    "Website": "www.github.com/mpstark/ModTek",
    "Contact": "fakeemail@fakeemail.com",

    "DLL": "MyAwesomeMod.dll",
    "DLLEntryPoint": "MyAwesomeNamespace.MyCoolClass.MySweetMethod",
    "Settings": {
        "DoCoolStuff": true,
        "BadStuffToAvoid": 1000
    },

    "Manifest": [
        { "Type": "MechDef", "Path": "MyMechDefs" },
        { "Type": "ChassisDef", "Path": "MyChassisDefs\\chassisdef_specific_chassis.json" }
    ]
}
```

# The ModTek `mod.json` format

Every ModTek mod needs a `mod.json` folder in the root of its directory i.e. `\BATTLETECH\Mods\MyAwesomeMod\mod.json`. This file contains information about your mod, serves as a table of contents, and tells ModTek how your mod should be loaded.

The only field in this file that is *explicitly* required is the `Name`, which serves as a ***unique identifier*** for your mod for each given user's install. If two mods have the same name and the games tries to launch, the first mod that loads wins and the second mod simply isn't loaded.

The simplest possible `mod.json`:

```json
{
    "Name": "MyAwesomeMod"
}
```

## Enabled Status

Next, is the `Enabled` field, which will tell ModTek to either load your mod or to ignore it. If the `Enabled` field is missing, the mod is loaded, but you should always include this if you plan on giving this mod out so that, in the event that they'd like to toggle your mod off for a bit, the field is already there.

```json
{
    "Name": "MyAwesomeMod",
    "Enabled": true
}
```

## Information

```json
{
    "Name": "MyAwesomeMod",
    "Enabled": true,

    "Description": "An awesome mod to do awesome things",
    "Author": "mpstark",
    "Website": "www.github.com/mpstark/ModTek",
    "Contact": "fakeemail@fakeemail.com"
}
```

These are optional informational fields that ModTek doesn't do anything with. In the future, they might be displayed in a UI somewhere and they are useful to users for informations sake.

## Versioning

While currently ModTek ignores versioning, it is user-friendly to include one. These fields will be used later for dependancies.

```json
{
    "Name": "MyAwesomeMod",
    "Enabled": true,

    "Version": "0.1.0",
    "PackagedOn": "2018-06-15T00:00:00Z"
}
```

## Dependancies

A dependancy (field `DependsOn`, it's a JArray) implies that you want to load *after* that mod has been, while an explicit conflict (field `ConflictsWith`, it's a JArray) means that you never want to load if the other mod has been loaded. Currently all load order is handled automatically by a fairly simple dependancy calculator -- the results are always correct but are always the same. You cannot currently specify a specific load order. You will probably want to avoid `ConflictsWith` unless loading the other mod will break yours. A better load order algorithm will be developed, as well as being able to specify what load order you'd like.

```json
{
    "Name": "MyAwesomeMod",
    "Enabled": true,

    "DependsOn": [ "CoolDep", "CoolDep2" ],
    "ConflictsWith": [ "EvilMod" ],
}
```

## Manifest

The real meat and butter. This is where you store information about you'd like to be added/updated to the VersionManifest at load. The `Manifest` field is a JArray that contains entries on what you'd like to load. Each entry requires a type and a relative path in your mod folder. If you specify a folder as the path, all files in that folder are recurisively searched for and added. The ID is implied either from the JSON itself or simply the filename without the extension.

```json
{
    "Name": "MyAwesomeMod",
    "Enabled": true,

    "Manifest": [
        { "Type": "MechDef", "Path": "MyMechDefs" },
        { "Type": "ChassisDef", "Path": "MyChassisDefs\\chassisdef_specific_chassis.json" }
    ]
}
```

There is a special Manifest entry that is almost always implicitly included, that being the `StreamingAssets` directory in your mod folder, which mirrors that of the games `BATTLETECH\BattleTech_Data\StreamingAssets\`. Any file that mirrors a matching file, will either merge with (in the case of JSON) or replace (in the case of everything else) that file on load for the game. You can toggle off this behavior by adding the field `LoadImplicitManifest` and giving it a value of false in the base `mod.json` file.

## DLL

If you're mod includes a DLL that you'd like ModTek to load through BTML, you should fill in the `DLL` field. The `DLLEntryPoint` is optional and ModTek defaults to any classes `public static Init()` or `public static Init(string myModDirectory, string settingsJson)`.

```json
{
    "Name": "MyAwesomeMod",
    "Enabled": true,

    "DLL": "MyAwesomeMod.dll",
    "DLLEntryPoint": "MyAwesomeNamespace.MyCoolClass.MySweetMethod"
}
```

As you saw from the default, if your entry point has only void parameters, it will call that, otherwise it will call your entry point with two strings, the first is the path to your mod's directory, and the second is the settings json from `mod.json`.

## Settings

If your mod includes a DLL, then it can be passed a string containing settings from the `mod.json` file. 

```json
{
    "Name": "MyAwesomeMod",
    "Enabled": true,

    "Description": "An awesome mod to do awesome things",
    "Author": "mpstark",
    "Website": "www.github.com/mpstark/ModTek",
    "Contact": "fakeemail@fakeemail.com",

    "DLL": "MyAwesomeMod.dll",
    "DLLEntryPoint": "MyAwesomeNamespace.MyCoolClass.MySweetMethod",

    "Settings": {
        "DoCoolStuff": true,
        "BadStuffToAvoid": 1000
    }
}
```

You should generally deserialize this using `Newtonsoft.Json.JsonConvert.DeserializeObject`. This library is provided by the game at version 10, here's a simple version of doing so.

```csharp
using Newtonsoft.Json;

class Settings
{
    public bool DoCoolStuff = false;
    public int BadStuffToAvoid = 500;
}

public static class MyAwesomeMod
{
    private Settings _settings;
    public static void Init(string modDirectory, string settingsJson)
    {
        try
        {
            // deserialize settings json onto our settings object
            _settings = JsonConvert.DeserializeObject<Settings>(settingsJson);
        }
        catch (Exception)
        {
            // use default settings
            _settings = new Settings();
        }

        //...
    }
}
```

### Special JSON Handling

JSON that is in the same `StreamingAssets` path as an existing manifest entry will not *replace* the file, it will **merge** on-top of it. You can also specify that a manifest entry should be merged if an existing entry is found, by adding the `ShouldMergeJSON` field to a manifest entry like so:

```json
"Manifest": [
    { "Type": "MechDef", "Path": "MyMechDefs", "ShouldMergeJSON": true }
]
```

Merging follows mod load order.

Merging JSON is described more in detail in the [JSON mod example article](https://github.com/janxious/ModTek/wiki/Writing-ModTek-JSON-mods).

Note: ***IF YOU NEED TO CHANGE SOMETHING IN AN ARRAY, YOU WILL HAVE TO COMPLETELY REPLACE THE ARRAY, INCLUDING CONTENT THAT YOU ARE NOT MODIFYING!*** This behavior is because BattleTech uses arrays in specific places where the behavior of other `MergeArrayHandling` options do not make sense.
