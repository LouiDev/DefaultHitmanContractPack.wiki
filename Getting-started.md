This guide will walk you through setting up a Visual Studio project for developing HitmanMod contract packs with ScriptHookVDotNet and the HitmanMod API.

# 1. Prerequisites

- Grand Theft Auto V installed
- ScriptHookV and ScriptHookVDotNet nightly v41 (or higher) installed
- All requirements for The Hitman Mod installed
- Visual Studio 2019/2022 (Community Edition works fine)
- .NET Framework 4.8 Developer Pack installed

Download the developer resources from this repo which includes:
``HitmanMod.dll`` ``HitmanMod.xml`` and ``ContractPrefab.cs``

# 2. Create a New Project

- Open Visual Studio.
- Select ``Create new project``…
- Select Class Library (.NET Framework).
- Name it (e.g., MyContractPack).
- Set the Framework to .NET Framework 4.8.
- Click Create.

This will create a project that compiles into a ``.dll`` file

# 3. Add References

Right click ``References`` and add both ``ScriptHookVDotNet3.dll`` and ``HitmanMod.dll``.

# 4. The Main class

Create and set up a Main class like this:
```csharp
[ContractPackAttributes("Your contract pack name", "author", "version")]
class Main : IHitmanContractPack
{
    public static IHitmanEngine HitmanEngine;

    public List<IHitmanContract> Initialize(IHitmanEngine engine)
    {
        HitmanEngine = engine;

        return new List<IHitmanContract>
        {
            // Contracts added to this list will be added to the game
        };
    }
}
```
The ``Initialize`` method will be called once the pack is loaded by the mod, passing it an instance of ``IHitmanEngine`` which will be used to access the API's functionality which is the reason why it is put in a ``public static`` field to be able to access it all over the project.

# 5. Creating a contract

The ``developer resources`` include a ``ContractPrefab.cs`` class. Add this class to your project. Check out [Contract Prefab](https://github.com/LouiDev/DefaultHitmanContractPack/wiki/Contract-Prefab) for further details.
Make sure to add the contract to the returned list in the ``Initialize`` method in your ``Main class``.

# 6. Build the project

- Click **Build** at the top
- Select build project
- Copy the created .dll file into **GTA V/scripts/HitmanMod/ContractPacks**