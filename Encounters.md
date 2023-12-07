# How to add new encounters to the mod

You can now add custom encounters to this mod! We've added a *ton* of extension methods to try to make this as simple as possible, so you'll want to import this mod's encounter namespace in addition to the API's encounter namespace:

```c#
using InscryptionAPI.Encounters;
using Infiniscryption.P03KayceeRun.Encounters;
```

## How Difficulty Works

You need to understand how difficulty works in this mod before you start building encounters. 

All encounters have a difficulty level from 0 to 6. Difficulty level is calculated based on the number of maps you have completed and how many difficulty modifiers (challenges) you have activated. The formula is "number of maps completed" + "number of difficulty challenges" + "1 more if you've completed at least one map" - or you can use this lookup table

|                 | **0 Extra Difficulty** | **1 Extra Difficulty** | **2 Extra Difficulty** |
|:----------------|:----------------------:|:----------------------:|:----------------------:|
| **First Map**   |          0             |            1           |             2          |
| **Second Map**  |          2             |            3           |             4          |
| **Third Map**   |          3             |            4           |             5          |
| **Fourth Map**  |          4             |            5           |             6          |

## Creating an encounter

You now need to define your new encounter and add it to the encounter pool:

```c#
EncounterBlueprintData natureBearTransformers = EncounterManager.New("P03KCM_Nature_BearTransformers", addToPool: true);
natureBearTransformers.SetDifficulty(0, 6).SetP03Encounter(CardTemple.Nature);
natureBearTransformers.turns = new();
```

This block of code creates a "bear transformers" encounter. Note that I added a prefix for my mod, and I added it to the pool with `addToPool: true`. I also set the difficulty to range from 0 to 6 and declared it as a P03 encounter. The CardTemple flag tells the generator which region the encounter should live in. Most encounters are scoped to a particular region - in this example, since it's all about the Grizzly bear transformer, it's part of the Nature temple.

## Adding turns

We can now start adding turns to the encounter like so:

```c#

// TURN 1
natureBearTransformers.turns.AddTurn(
    Enemy("XformerGrizzlyBot"),
    Enemy(null, replacement: "P03KCMXP1_SeedBot", difficulty: 1, overclock: 2, overclockAbility: Ability.Reach)
);
```

There's a lot going on there; let's take a look at what this is doing.

### The `Enemy` helper

This mod gives you a super helpful method called `Enemy` that does all the hard work of making a new enemy entry for you. **It only works for defining P03 encounters!**

It's full of a lot of optional arguments, so lets look at all of them:

- `cardName` This is the name of the card you want to add to the encounter starting at Difficulty 0. This is the only required argument, but you *can* pass `null` if you want. Passing `null` indicates that you don't want any enemy to appear at Difficulty 0; you only want it to appear later.
  - Note that you have to get the card name **exactly right**. 
- `replacement` This means that you want to replace the original card with another card at a higher difficulty.
- `difficulty` This is the difficulty that you want to set the replacement at
- `random` If set, it means this card has a percentage chance of being replaced with a card from the random replacement pool of the encounter. Full disclosure: I literally never use this setting.
- `overclock` If set to anything greater than 0, it means that the card will be "overclocked" at this difficulty (this means it will gain +1 power)
- `overclockAbility` This changes the effect of overclocking; instead of gaining an additional power, it will gain this ability instead.

Let's look at a few examples. Let's start by just adding an enemy:
```c#
Enemy("Automaton")
```

Okay, now let's make that enemy a little more challenging starting at the third difficulty:
```c#
Enemy("Automaton", overclock: 3)
```

Okay, now let's make it even more scary at the sixth difficulty:
```c#
Enemy("Automaton", overclock: 3, replacement: "CloserBot", difficulty: 6)
```

If you want to see how we defined all of the encounters for this mod to get examples of what this looks like, you can just look in the [`EncounterDefinitions.cs`](https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/encounters/EncounterDefinitions.cs) file.