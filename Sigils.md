# Sigils

This page documents all of the sigils in the mod and how they work. It also documents how the various sigil templates work if you want to implement your own sigil that extends one of those templates.

All sigils in the main mod use the same guid: **zorro.inscryption.infiniscryption.p03kayceerun**

## Complete Sigil List

**Note**: If an image link is broken, this means that the sigil is not yet available in the most recently published version of the mod

|Icon|Name|Power Level|Description|
|---|---|---|---|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_conduit_gain_flying.png]]|Airborne Conduit|1|Cards within a circuit completed by [creature] have Airborne.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_latch_flying.png]]|Airborne Latch|1|When [creature] perishes, its owner chooses a creature to gain the Airborne sigil.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_alarmup.png]]|Alarm Clock|1|The creature that this sigil is pointing to will gain +1 attack. The clock will turn at the beginning of the player's turn.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_greengembuffenemy.png]]|Annoying Without Green|1|The creature opposing [creature] gains 1 power unless the owner of [creature] also controls a Green Mox.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_enemygainshield.png]]|Armor Giver|-1|When [creature] enters, all opposing cards gain Nano Armor.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_blast_all.png]]|Arsonist|1|When [creature] is played, it sets all spaces on the board on fire for four turns.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_artist.png]]|Artist|3|Adds a random ability to a Code Snippet every turn.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_conduit_gemify.png]]|Bedazzling Conduit|2|Cards within a circuit completed by [creature] are Gemified.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_tricard_strike.png]]|Big Strike|3|[creature] attacks all cards in all lanes opposing it, or attacks just the center opposing lane if there are no cards opposite it.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_sapphire_charge.png]]|Blue Mox Charger|1|When [creature] is played, it creates a Charge in your hand for each Blue Mox its owner controls. Charge is a command that refills 1 Energy when played.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_bluegemgift.png]]|Blue Mox Gift|1|When [creature] perishes, if you control an Blue Mox, gain a random card.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_bluegemloot.png]]|Blue Mox Looter|1|When [creature] deals damage directly, if you control a Blue Mox, draw a card for each damage dealt.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/NewConduitEnergy.png]]|Bonus Energy Conduit|3|If [creature] is part of a completed circuit, it provides three additional energy.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_bounty_hunter.png]]|Bounty Hunter|3|When drawn, [creature] will turn into a random bounty hunter|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_brittle_gains_deathless.png]]|Brittle Lord|1|As long as [creature] is alive, cards with Brittle have Unkillable.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_drawbrittle.png]]|Brittle Summoner|3|When [creature] is played, a random brittle card is created in your hand.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_orangegembrittle.png]]|Brittle Without Orange|1|After attacking, [creature] will perish if its owner does not control an Orange Mox|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_buckwild.png]]|Buck Wild|1|Upon taking damage, this card will charge into the opposing slot, killing anything in its way.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_shovepowered.png]]|Bulldoze|2|Pay 1 Energy to cause this card to move in the direction inscribed in the sigil. Creatures that are in the way will be pushed in the same direction..|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_burnt_out.png]]|Burnt Out|-1|When [creature] dies, it sets the land on fire for three turns.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_draw_upgrade.png]]|Combat Research|1|When [creature] deals damage, create a Forced Upgrade card in hand. Forced Upgrade is defined as a command that costs 2 energy and caused any target to upgrade to a new version.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_latch_nullconduit.png]]|Conduit Latch|1|When [creature] perishes, its owner chooses a creature to gain the Null Conduit sigil.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_conduitprotector.png]]|Conduit Protector|1|When [creature] is within a completed circuit, damage that would be dealt to the conduits is dealt to this creature instead.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_filesizedamage.png]]|Dead Byte|-1|When a card bearing this sigil perishes, take 1 damage.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_latch_death.png]]|Death Latch|-1|[creature] will die at the end of the turn. When [creature] perishes, its owner chooses a creature to gain this sigil. This will repeat.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_turbosprinter.png]]|Double Sprinter|0|At the end of the owner's turn, a card bearing this sigil will move in the direction inscribed in the sigil twice.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/void_Electric.png]]|Electric|3|When [creature] declares an attack, it will deal half the damage to cards adjacent to the target.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_emerald_power.png]]|Emerald Blessing|5|[creature] provides +2 Health to all creatures you control.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_draw_charge.png]]|Energy Siphon|1|Whenever another card you own dies in combat, [creature] creates a Charge in your hand. Charge is a command that refills 1 Energy when played.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_explodewhenpowered.png]]|Explodonate When Powered|1|If [creature] is within a circuit, it detonates itself and all five adjacent spaces.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_fire_bomb.png]]|Fire Strike|3|When [creature] attacks, it sets the target space on fire for three turns.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_flame_stoker.png]]|Flame Stoker|1|While [creature] is on board, all fires you start will be stronger, causing them to last one turn longer.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_molotov.png]]|Flammable|0|When [creature] dies, it detonates and sets adjacent spaces on fire for three turns|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_full_of_oil.png]]|Full of Oil|2|When [creature] dies, it adds 3 health to the creature on either side and across from it.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_fully_loaded.png]]|Fully Loaded|2|When [creature] dies, it leaves a permanent +1 attack bonus in the lane it occupied.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_conduitgas.png]]|Gas Conduit|1|Cards within a circuit completed by [creature] have Fire Strike and Burnt Out.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_gemstrike.png]]|Gem Strike|2|[creature] attacks once for each gem provider its owner controls, but can only attack the opponent directly once.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_emerald_extraction.png]]|Green Mox Buff|1|When [creature] is played, it gains one health for each Green Mox its owner controls.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_greengemgift.png]]|Green Mox Gift|1|When [creature] perishes, if you control a Green Mox, gain a random card.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_steeltrap.png]]|Holo Trap|5|When a card bearing this sigil perishes, the creature opposing it perishes as well. A Vessel is created in your hand.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_hopper.png]]|Hopper|2|At the end of each turn, [creature] moves to an empty space of its owner's choosing.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_missile_strike.png]]|Launch Missile|2|Skip your attack this turn to launch a missile that lands on the next turn, splashing damage to adjacent spaces. Use carefully - ammo is limited.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_missile_strike_self.png]]|Launch Self|2|[creature] can sacrifice itself to launch a missile that lands on the next turn, splashing damage to adjacent spaces.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_magic_dust.png]]|Magic Dust|1|When [creature] dies, it leaves one of its gems behind on the board. Any future cards in that space will provide those gems.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_minecrypto.png]]|Mine Cryptocurrency|3|When part of a conduit, [creature] will generate cryptocurrency.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_miner.png]]|Miner|2|[creature] buries itself during its opponent's turn. While buried, opposing creatures attack its owner directly. When it comes back up, it creates a card in its owner's hand.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_nerf.png]]|Nerf This!|-1|When [creature] is draw, it gains a randomly selected negative ability|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_orangegemflying.png]]|Orange Mox Airborne|1|If you control an Orange Mox, this card will ignore opposing cards and strike an opponent directly.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_ruby_warrior.png]]|Orange Mox Warrior|1|When [creature] is played, it attacks all enemy cards opposite Orange Mox providers its owner controls.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_activatedexpensivepowerup.png]]|Overcharge|1|Pay 6 Energy to increase the Power of this card by 1|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_overheat.png]]|Overheat|0|When the scales are in your favor, [creature] loses 1 power. When the scales aren't in your favor, [creature] gains 1 power.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_stomp.png]]|Overwhelming Entrance|2|When [creature] is played, all opposing creatures are tossed into new slots|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_phasing.png]]|Phase Through|2|At the end of its controller's turn, [creature] moves one space in the direction indicated, moving through other cards if necessary until it finds an empty space.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_drawtwozap.png]]|Phasers Ready|1|When [creature] is played, create two Zap! cards in hand. Zap! is defined as a command that costs 2 energy and deals 1 damage to any target.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ActivatedRandomPowerEnergy-3Energy.png]]|Power Dice|4|Pay 3 Energy to set the power of [creature] randomly between 1 and 6.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_powersink.png]]|Power Drain|-3|[creature] consumes all of its owner's available energy each turn.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_coder.png]]|Programmer|3|Unused|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_latch_rampage.png]]|Rampage Latch|1|When [creature] perishes, its owner chooses a creature to gain the Rampager sigil. The target will immediately rampage once when the latch is applied.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_lifecycle.png]]|Rapid Recycle|3|Pay 1 Energy to choose another card you control to die and immediately respawn. You may only activate this ability once per turn.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_refill_battery.png]]|Recharge|1|When [creature] is played, one energy will be refilled (up to the player's maximum energy)|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_store_charge.png]]|Recharge Reserves|1|Pay 2 Energy to create a Charge in your hand. Charge is defined as a spell that refills 1 Energy when played.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_copy.png]]|Rubber Stamp|2|Whenever you play [creature], it becomes a copy of another creature of your choosing. If this creature has other abilities, those abilities will be transferred (up to the maximum of 4).|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_ruby_power.png]]|Ruby Blessing|5|[creature] provides +1 Attack to all creatures you control.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_sapphire_power.png]]|Sapphire Blessing|5|[creature] reduces the cost of all cards in your hand by 1.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_scrapdumper.png]]|Scrap Dumper|3|When a card bearing this sigil is played, a broken bot is played on the opposing space.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_necromancer.png]]|Second Chance|2|Whenever a friendly non-Brittle creature dies, if [creature] is on the battlefield, a 1/1 skeleton will be created in its place.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_treestrafe.png]]|Seed Sprinter|3|At the end of its controller's turn, [creature] moves one space in the direction indicated (if it can) and plants a seed in its previous space.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_shield_vampire.png]]|Shield Absorption|1|When [creature] is played, all creatures lose their shields. This creature gains 1 attack for each shield lost this way.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_celldrawzap.png]]|Short Circuit|1|If [creature] is within a circuit at the beginning of the turn, create a Zap! in your hand. Zap! is defined as a command that costs 2 energy and deals 1 damage to any target.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_shred.png]]|Shred|2|Shred a card from your hand to get +1 Attack (until end of turn). The shredded card counts as having died.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_newpermadeath.png]]|Skeleclocked|-1|When [creature] dies, it permanently becomes an Exeskeleton with the same abilities. If [creature] has Unkillable, it will be unaffected.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_solar_heart.png]]|Solar Heart|1|When [creature] dies, its heart stays behind and provides conduit power to the slot.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_conduitsplice.png]]|Splice Conduit|1|If [creature] completes a circuit, all cards within that circuit are moved towards it, splicing with it if possible.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_staticelectricity.png]]|Static Electricity|2|[creature] will cause adjacent cards to behave as if they are part of a completed conduit.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_conduitdebuffenemy.png]]|Stinky Conduit|1|Cards within a circuit completed by [creature] have Stinky.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_familiar.png]]|Summon Familiar|3|When [creature] is played, it plays a techbeast in an empty adjacent slot.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_latch_swapper.png]]|Swapper Latch|2|When [creature] perishes, its owner chooses a creature to gain the Swapper sigil. The target will immediately swap stats once when the latch is applied.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_loseondeath.png]]|Synchronized Fate|-5|When [creature] dies, you lose the game.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_cellevolve.png]]|Transforms When Powered|1|If [creature] is within a circuit at the beginning of the turn, it will transform into a stronger form.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_celldevolve.png]]|Transforms When Unpowered|0|If [creature] is NOT within a circuit at the beginning of the turn, it will transform back its original form.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_cellsteeltrap.png]]|Trap When Powered|1|When a card bearing this sigil perishes while in a circuit, the creature opposing it perishes as well. A Vessel is created in your hand.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_cellundying.png]]|Unkillable When Powered|3|If [creature] is within a circuit when it perishes, a copy of it is created in your hand.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_upgrade_now.png]]|Upgrade|1|When [creature] targets a slot, the target is immediately upgraded to a stronger version of itself.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_vessel_heart.png]]|Vessel Heart|1|When a card bearing this sigil perishes, a vessel is created in its place.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_celldesubmerge.png]]|Waterborne When Unpowered|0|If [creature] is NOT within a circuit it submerges itself during its opponent's turn. While submerged, opposing creatures attack its owner directly.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_zap.png]]|Zap|1|Deals damage directly to the target.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/assets/ability_activatedzipbomb.png]]|Zip of Death|1|Take 2 damage.|

## Sigil Templates

### Conduit Gain Ability

A number of sigils follow the "cards within this conduit gain an ability" template. All of the scaffolding to build additional sigils in this template has been done for you already; you simply need your ability behavior to inherit from `Infiniscryption.P03KayceeRun.Cards.ConduitGainAbility`:

```c#
using Infiniscryption.P03KayceeRun.Cards;

public class MyConduitAbility : ConduitGainAbility
{
    protected override Ability AbilityToGive => Ability.None; // The first ability to give
    protected override Ability SecondaryAbilityToGive => Ability.None; // The second ability to give
}
```

Note: when registering your ability with the `AbilityManager`, you must set `passive = false` on the `AbilityInfo`. This may look like a passive ability, but it relies on triggers to keep everything in sync.

Currently, you can give at most two abilities. You really should only give one ability at a time; generally the only reason you would have a conduit grant a second ability is if you are giving both a positive and a negative ability. 

### Cards With X Have Y

This sigil template is another ability granting template. These sigils say that cards that have some ability gain some other ability. This is currently only used in one place; the "Brittle Lord" ability which grants Unkillable to all Brittle cards you control. The template ability here is `Infiniscryption.P03KayceeRun.Cards.CardsWithAbilityHaveAbility`, and the relevant sample code looks like this:

```c#
using Infiniscryption.P03KayceeRun.Cards;

public class BrittleGainsUndying : CardsWithAbilityHaveAbility
{
    public override Ability RequiredAbility => Ability.Brittle;
    public override Ability GainedAbility => Ability.DrawCopyOnDeath;
    public override bool AppliesToOpposing => false;
    public override bool AppliesToFriendly => true;
}
```

### Ability When Unpowered

The base game has plenty of examples of how to have abilities ("cell" abilities) that apply when the card is powered. Internally, there isn't anything particular special about the trigger handlers to make these work; the `RespondsTo` overrides simply check to see if the card is within a completed circuit. Visually, however, the color of the ability icon on the card changes when the card is powered, and this color changing behavior is implemented by setting `conduitCell = true` on the `AbilityInfo` associated with the ability.

This mod has a number of abilities that work the other way; the card has the ability unless it's powered. Here, the color-changing needs to work in the opposite direction; the default color needs to be on normally, and then switch to the alternate color when the card is powered on. The logic to make this is all implemented for you; you simply need to set the following extension property on the `AbilityInfo` object:

```c#
info.hasColorOverride = true;
info.conduitCell = true;
info.SetExtendedProperty("InverseCell", true);
```

### Ability With/Without Mox

Analogous to "ability when powered," this mod also supports "ability with or without mox." The idea is that the ability turns on (or off) when you control a particular mox. Once again, there are two parts to making this work. First, you need to check to see if the card is eligible for the gem bonus, and there is an extension method to help you out here. Remember that the resources manager does not track the opponent's gems, so if you want this particular sigil to work for both the player and the opponent, checking to see if the gem bonus is active is a little bit complicated. Use the extension method to make your life easier:

```c#
public override bool RespondsToDie(bool wasSacrifice, PlayableCard killer)
{
    return base.RespondsToDie(wasSacrifice, killer) 
           && Card.EligibleForGemBonus(GemType.Blue);
}
```

Next, you need to mark the ability as changing color based on gems. Once again, this is handled by extension properties:

```c#
info.hasColorOverride = true;
info.colorOverride = GameColors.Instance.purple;
info.SetExtendedProperty("FromBlue", true); // This could be from Blue, Orange, or Green
info.SetExtendedProperty("FromBlueInverse", true); // Or you can have this behave in the inverse; i.e., show the color when you DON'T have the gem.
```

