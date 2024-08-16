Welcome to the ConfigCopier wiki! This will show you step-by-step how you can access the config settings from a different Content Patcher mod and use them within your own mod. 

## Why is this needed?
Content Patcher tokens can do a lot of things, but one thing they _can't_ do is be used across different mods. But sometimes, you really want a user's choice in Mod A to affect what happens in Mod B! And sure, you could just tell them that they need to select this setting if they picked that other one, but that's introducing a lot of room for error. Ideally, we would just pull the config from Mod A and use it in Mod B, but that can't be done in Content Patcher. However, it CAN be done in C#! We can make a SMAPI mod with C# to pull the config settings from Mod A and turn them into custom tokens that we can use in Mod B.

## Getting Started
### What You Need
* An [integrated development environment](https://stardewvalleywiki.com/Modding:IDE_reference) (IDE), aka an app where you can build your SMAPI mod
* Your own Content Patcher mod where you want to use the config settings
* The target Content Patcher mod whose configs you want to use
* **If the target mod isn't your own work, permission from the author to use it in your mod. DO NOT SKIP THIS STEP.**

You also need SMAPI and Stardew Valley. 

### Step 0: Piles of Files
First you need to set things up. Follow the Stardew Valley Wiki instructions on [getting started](https://stardewvalleywiki.com/Modding:Modder_Guide/Get_Started) and [setting up a SMAPI mod project](https://stardewvalleywiki.com/Modding:IDE_reference#create-project). 

Once you've set up your SMAPI project and are at the step 'add the code' you'll want to add TWO new C# files: one called ModEntry.cs like it says in the guide and another one called IContentPatcherAPI.cs. This new file is going to let you access [Content Patcher's API](https://github.com/Pathoschild/StardewMods/blob/stable/ContentPatcher/docs/extensibility.md) in your SMAPI mod so it can make CP tokens. 

Skip actually adding the code for now and set up your manifest.json with the information from the guide, then underneath the line `UpdateKeys[],` add a new line and paste the following code: 
```
"Dependencies": [
   { "UniqueID": "Pathoschild.ContentPatcher", "IsRequired": false }
]
```

So far you have: 
- [x] a file called YourMod.sln which contains the solution (I'm not going to mention this again because you won't need to edit it),
- [x] a file called YourMod.csproj which contains the project (also won't need to be edited),
- [x] a file called ModEntry.cs which is blank, 
- [x] a file called IContentPatcherAPI.cs which is also blank, and
- [x] a manifest.json that includes a dependency for Content Patcher.

## Adding Code
### Step 1: IContentPatcherAPI
Open your blank file IContentPatcherAPI.cs and paste the code from this file into it.

`bool IsConditionsApiReady { get; }` tells SMAPI that if the `Conditions` (aka tokens) API is ready, go get it.
`void RegisterToken(IManifest mod, string name, Func<IEnumerable<string>> getValue);` says to make a new function that will accept three parameters: `mod`, which will be your mod's unique ID as seen in your manifest (like YourName.YourMod); `name`, which will be a string (a sequence of characters); and `getValue`, which will be a function whose result must be the type `IEnumerable<string>`. 

