# Overview

The ``ContractPrefab class`` implements the ``IHitmanContract`` interface and is decorated with a ``ContractAttributes`` attribute. This attribute is required for the mod to recognize the class as a valid contract.

```csharp
[ContractAttributes("PREFAB", 0, EContractDifficulty.Easy)]
class ContractPrefab : IHitmanContract
```

- ``"PREFAB"`` → The contract display name.
- ``0`` → The cash reward on completion.
- ``EContractDifficulty.Easy`` → The difficulty setting for this contract.

# Lifecycle Methods

Contracts have a defined lifecycle. Each stage is represented by an interface method you implement.

## OnStart()
Called when the contract begins. Use this to set up instructions, spawn targets, or place blips.

```csharp
public void OnStart()
{
    Main.HitmanEngine.StartPhoneInstructions(new string[]
    {
        // Use this to simulate the client giving instructions to the player
        ""
    }, () =>
    {
        // Here you can spawn your target, blip, etc.
        // This gets called once the instructions have finished playing
    });
}
```

## OnUpdate()
Called every frame while the contract is active.

```csharp
public void OnUpdate()
{
    if (Game.Player.IsDead)
        Fail();
}
```

Example usage: Fail the contract if the player dies.

## OnAborted()
Called if the player cancels or the contract is aborted.

```csharp
public void OnAborted()
{
    Cleanup();
}
```

**Always clean up any entities, blips, or data created during the contract!**

## OnHitmanVision()
Called when the player activates "Hitman Vision" during the contract.

```csharp
public void OnHitmanVision()
{
    Screen.ShowHelpText("You can't sense anything right now");
}
```

Customize this to highlight clues, enemies, or objectives.

# Helper Methods

## Fail()
```csharp
void Fail()
{
    Cleanup();
    Main.HitmanEngine.FailContract();
    Main.HitmanEngine.ShowClientMessage("Ricky", "Contract failed", "You useless prick! We're done.");
}
```

Cleans up, marks the contract as failed, and shows a message from the client.

## Complete()
```csharp
void Complete()
{
    Cleanup();
    Main.HitmanEngine.CompleteContract();
    Main.HitmanEngine.IncreasePlayerStat(EPlayerStats.TargetsAssasinated);
}
```

Cleans up, marks the contract as completed, and updates player stats.

## Cleanup()
```csharp
void Cleanup()
{
    // Use this method to clean up any resources or entities created during the contract.
}
```

Always clean up spawned entities, blips, and other resources to avoid bugs or memory leaks.

# Key Takeaways

**Attributes:** Required for contract registration (ContractAttributes).
**Lifecycle Hooks:** ``OnStart``, ``OnUpdate``, ``OnAborted``, ``OnHitmanVision``.
**Helper Methods:** Provide easy contract completion/failure logic.
**Cleanup:** Essential for finishing the contract.

This class is meant as a prefab/template to base your own contracts on. Replace the placeholder logic with your actual mission design (targets, conditions, rewards).