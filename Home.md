# Welcome to the Botopia Developer Hub!

This is the developer hub for "P03 In Kaycee's Mod."

This is a guide for developers. It is mean to document all of the content in the mod and how you can add more content of your own. It is not meant to be a guide for players.

# Important Information

The BepInEx plugin guid for this mod is: **zorro.inscryption.infiniscryption.p03kayceerun**

The BepInEx plugin guid for the *sigils* in the Sigil Library is: **zorro.inscryption.infiniscryption.p03sigillibrary**

The card prefix for the standard cards in the mod is: **P03KCM**

The card prefix for the cards that exist solely to support Sigil Library sigils is: **P03SIG**

The card prefix for the cards in Expansion Pack 1 is: **P03KCMXP1**

The card prefix for the cards in Expansion Pack 2 is: **P03KCMXP2**

The card prefix for the cards in Expansion Pack 2 is: **P03KCMXP3**

# How to add new cards to the pool

If you want to add more cards to the pool for use in this mod, you need to add one of five new unique metacategories to your cards. These metacategories control which regions the cards can appear in choice nodes. For example, a card that has the `TechRegionCards` can only show up in the draft node at the hub of the map, or in choice nodes in the Tech region ("Resplendent Bastion").

All of these metacategories have this plugin's GUID: `zorro.inscryption.infiniscryption.p03kayceerun`

The five metacategories are:

- **NeutralRegionCards**: For cards that can appear in any region.
- **WizardRegionCards**: For cards that should appear in the Wizard region (these cards should be gem-related)
- **TechRegionCards**: For cards that should appear in the Tech region (these cards should be conduit-related)
- **NatureRegionCards**: For cards that should appear in the Nature region (these cards should be beast/animal related)
- **UndeadRegionCards**: For cards that should appear in the Undead region (these cards should be death-related)

Note that this does not control which battles/encounters the cards appear in.

Here is an example of how to do this in code.

```c#
public static readonly CardMetaCategory WizardRegion = (CardMetaCategory)GuidManager.GetEnumValue<CardMetaCategory>("zorro.inscryption.infiniscryption.p03kayceerun", "WizardRegionCards");

CardInfo myCard = (...);
myCard.AddMetaCategories(WizardRegion);
```

# How to add new starter decks

This is actually really simple. You just need to use the Modding API's standard mechanism for adding starter decks, and then make sure that the starter deck has at least one card in it with the card temple set to `CardTemple.Tech`. That's it. All starter decks with `CardTemple.Tech` will appear in the start screen.

# How to add new challenges

Some challenges simply don't work in this context. Any challenge that doesn't work will be 'locked' and you won't be able to select it.

If you've created a new custom challenge and you want it to be compatible with this mod, you need to set a flag named "P03" on the challenge using the Challenge Manager in API 2.4+. 

You can also set a flag called "noleshy" to prevent your challenge from showing up in a leshy run (i.e., the challenge is meant to only ever apply to P03).


```c#
ChallengeManager.FullChallenge fch = ChallengeManager.AddSpecific(...)
fch.SetFlags("P03"); // Allows the challenge to appear in a P03 run
fch.SetFlags("noleshy"); // Keeps the challenge from appearing in a leshy run
```

If the challenge does not have this flag set, it will always be locked when the player is setting up a P03 run.