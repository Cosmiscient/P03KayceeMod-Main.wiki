# Sigils

This page documents all of the sigils in the mod and how they work. It also documents how the various sigil templates work if you want to implement your own sigil that extends one of those templates.

## The Sigil Library

All (most) of the sigils added by this mod are now part of a standalone mod called the P03 Sigil Library. This allows you to use these sigils as a dependency without having to have P03 in Kaycee's Mod as a dependency (i.e., if you want to use some of these sigils in Leshy, Grimora, Magnificus, or Act 2 regions (although, be warned: most sigils do not have Act 2 icons; you might have to add those yourself).

All sigils in the sigil library use the guid: **zorro.inscryption.infiniscryption.p03sigillibrary**

## Complete Sigil List

Some of these sigils may use supplementary mechanics. These mechanics are explained below.

|Icon|Name|JSON Loader Syntax|Rulebook Description|
|---|---|---|---|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_conduit_gain_flying.png]]|Airborne Conduit|zorro.inscryption.infiniscryption.p03sigillibrary.Airborne Conduit|Cards within a circuit completed by [creature] have Airborne.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_latch_flying.png]]|Airborne Latch|zorro.inscryption.infiniscryption.p03sigillibrary.Airborne Latch|When [creature] perishes, its owner chooses a creature to gain the Airborne sigil.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_alarmup.png]]|Alarm Clock|zorro.inscryption.infiniscryption.p03sigillibrary.Alarm Clock|The creature that this sigil is pointing to will gain +1 attack. The clock will turn at the beginning of the player's turn.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_latch_stinky.png]]|Annoying Latch|zorro.inscryption.infiniscryption.p03sigillibrary.Annoying Latch|When [creature] perishes, its owner chooses a creature to gain the Annoying sigil.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_greengembuffenemy.png]]|Annoying Without Green|zorro.inscryption.infiniscryption.p03sigillibrary.Annoying Without Green|The creature opposing [creature] gains 1 power unless the owner of [creature] also controls a Green Mox.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_randomrareability.png]]|Apotheosis|zorro.inscryption.infiniscryption.p03sigillibrary.Apotheosis|When [creature] is drawn, it gains a randomly selected rare ability.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_enemygainshield.png]]|Armor Giver|zorro.inscryption.infiniscryption.p03sigillibrary.Armor Giver|When [creature] enters, all opposing cards gain Nano Armor.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_blast_all.png]]|Arsonist|zorro.inscryption.infiniscryption.p03sigillibrary.Arsonist|When [creature] is played, it sets all spaces on the board on fire for four turns.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_conduit_gemify.png]]|Bedazzling Conduit|zorro.inscryption.infiniscryption.p03sigillibrary.Bedazzling Conduit|Cards within a circuit completed by [creature] are Gemified.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_sapphire_charge.png]]|Blue Mox Charger|zorro.inscryption.infiniscryption.p03sigillibrary.Blue Mox Charger|When [creature] is played, it creates a Charge in your hand for each Blue Mox its owner controls. Charge is a spell that refills 1 Energy when played.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_bluegemgift.png]]|Blue Mox Gift|zorro.inscryption.infiniscryption.p03sigillibrary.Blue Mox Gift|When [creature] perishes, if you control an Blue Mox, gain a random card.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_bluegemloot.png]]|Blue Mox Looter|zorro.inscryption.infiniscryption.p03sigillibrary.Blue Mox Looter|When [creature] deals damage directly, if you control a Blue Mox, draw a card for each damage dealt.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/NewConduitEnergy.png]]|Bonus Energy Conduit|zorro.inscryption.infiniscryption.p03sigillibrary.Bonus Energy Conduit|If [creature] is part of a completed circuit, it provides three additional energy.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_bounty_hunter.png]]|Bounty Hunter|zorro.inscryption.infiniscryption.p03sigillibrary.Bounty Hunter|When drawn, [creature] will turn into a random bounty hunter|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_brittle_gains_deathless.png]]|Brittle Lord|zorro.inscryption.infiniscryption.p03sigillibrary.Brittle Lord|As long as [creature] is alive, cards with Brittle have Unkillable.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_drawbrittle.png]]|Brittle Summoner|zorro.inscryption.infiniscryption.p03sigillibrary.Brittle Summoner|When [creature] is played, a random brittle card is created in your hand.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_orangegembrittle.png]]|Brittle Without Orange|zorro.inscryption.infiniscryption.p03sigillibrary.Brittle Without Orange|After attacking, [creature] will perish if its owner does not control an Orange Mox|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_buckwild.png]]|Buck Wild|zorro.inscryption.infiniscryption.p03sigillibrary.Buck Wild|Upon taking damage, this card will charge into the opposing slot, killing anything in its way.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_shovepowered.png]]|Bulldoze|zorro.inscryption.infiniscryption.p03sigillibrary.Bulldoze|Pay 1 Energy to cause this card to move in the direction inscribed in the sigil. Creatures that are in the way will be pushed in the same direction..|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_burnt_out.png]]|Burnt Out|zorro.inscryption.infiniscryption.p03sigillibrary.Burnt Out|When [creature] dies, it sets the land on fire for three turns.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_sacrifice_explode.png]]|Burst|zorro.inscryption.infiniscryption.p03sigillibrary.Burst|Cards sacrificed to pay for [creature] explode, dealing 10 damage to each adjacent card.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_activate_everything.png]]|Button Pusher|zorro.inscryption.infiniscryption.p03sigillibrary.Button Pusher|When [creature] is played, all activated sigils and sigils that trigger on play or on death are activated.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_activated_draw_blast.png]]|Cannon Fire|zorro.inscryption.infiniscryption.p03sigillibrary.Cannon Fire|Activate: Create a Blast! card in hand. Blast! is defined as a spell that costs 2 energy and sets the target on fire.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_gain_fire.png]]|Catch Fire|zorro.inscryption.infiniscryption.p03sigillibrary.Catch Fire|When [creature] targets a slot, the target gains Nano Armor.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_draw_upgrade.png]]|Combat Research|zorro.inscryption.infiniscryption.p03sigillibrary.Combat Research|When [creature] deals damage, create a Forced Upgrade card in hand. Forced Upgrade is defined as a spell that costs 2 energy and caused any target to upgrade to a new version.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_latch_nullconduit.png]]|Conduit Latch|zorro.inscryption.infiniscryption.p03sigillibrary.Conduit Latch|When [creature] perishes, its owner chooses a creature to gain the Null Conduit sigil.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_conduitprotector.png]]|Conduit Protector|zorro.inscryption.infiniscryption.p03sigillibrary.Conduit Protector|When [creature] is within a completed circuit, damage that would be dealt to the conduits is dealt to this creature instead.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_filesizedamage.png]]|Dead Byte|zorro.inscryption.infiniscryption.p03sigillibrary.Dead Byte|When a card bearing this sigil perishes, take 1 damage.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_latch_death.png]]|Death Latch|zorro.inscryption.infiniscryption.p03sigillibrary.Death Latch|[creature] will die at the end of the turn. When [creature] perishes, its owner chooses a creature to gain this sigil. This will repeat.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_gainshield.png]]|Defend|zorro.inscryption.infiniscryption.p03sigillibrary.Defend|When [creature] targets a slot, the target gains Nano Armor.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_activatedgainconsumable.png]]|Dispenser|zorro.inscryption.infiniscryption.p03sigillibrary.Dispenser|Activate: Gain a random item.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_turbosprinter.png]]|Double Sprinter|zorro.inscryption.infiniscryption.p03sigillibrary.Double Sprinter|At the end of the owner's turn, a card bearing this sigil will move in the direction inscribed in the sigil twice.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_activated_strafe.png]]|D-Pad|zorro.inscryption.infiniscryption.p03sigillibrary.D-Pad|Activate: Move to an adjacent empty lane.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_all_magicdust.png]]|Dust Giver|zorro.inscryption.infiniscryption.p03sigillibrary.Dust Giver|As long as [creature] is alive, all friendly cards have Magic Dust|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/void_Electric.png]]|Electric|zorro.inscryption.infiniscryption.p03sigillibrary.Electric|When [creature] declares an attack, it will deal half the damage to cards adjacent to the target.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_emerald_power.png]]|Emerald Blessing|zorro.inscryption.infiniscryption.p03sigillibrary.Emerald Blessing|[creature] provides +2 Health to all creatures you control.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_latch_sacrifice.png]]|Emergence Latch|zorro.inscryption.infiniscryption.p03sigillibrary.Emergence Latch|When cards sacrificed to pay for [creature] die, their owner chooses a card to gain their first sigil.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_draw_charge.png]]|Energy Siphon|zorro.inscryption.infiniscryption.p03sigillibrary.Energy Siphon|Whenever another card you own dies in combat, [creature] creates a Charge in your hand. Charge is a spell that refills 1 Energy when played.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_explodonate.png]]|Explodonate|zorro.inscryption.infiniscryption.p03sigillibrary.Explodonate|When [creature] dies, it explodes and deals 10 damage to all five adjacent slots.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_explodewhenpowered.png]]|Explodonate When Powered|zorro.inscryption.infiniscryption.p03sigillibrary.Explodonate When Powered|If [creature] is within a circuit, it detonates itself and all five adjacent spaces.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_fire_bomb.png]]|Fire Strike|zorro.inscryption.infiniscryption.p03sigillibrary.Fire Strike|When [creature] attacks, it sets the target space on fire for three turns.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_throw_fire.png]]|Fireball|zorro.inscryption.infiniscryption.p03sigillibrary.Fireball|At the end of its turn, [creature] chooses a card slot to set on fire for three turns.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_latch_hidden.png]]|First Latch|zorro.inscryption.infiniscryption.p03sigillibrary.First Latch|When [creature] perishes, its owner chooses a creature to gain the first sigil this card has.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_flame_stoker.png]]|Flame Stoker|zorro.inscryption.infiniscryption.p03sigillibrary.Flame Stoker|While [creature] is on board, all fires you start will be stronger, causing them to last one turn longer.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_molotov.png]]|Flammable|zorro.inscryption.infiniscryption.p03sigillibrary.Flammable|When [creature] dies, it detonates and sets adjacent spaces on fire for three turns|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_fling.png]]|Fling|zorro.inscryption.infiniscryption.p03sigillibrary.Fling|When [creature] is played, if one or more cards was sacrificed to play it, [creature] deals damage to a card of the player's choice equal to the total attack value of all sacrificed cards.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_activated_gain_battery.png]]|Fossil Fuel|zorro.inscryption.infiniscryption.p03sigillibrary.Fossil Fuel|Activate: Provides an additional energy cell.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_attack_when_fueled.png]]|Fuel Strike|zorro.inscryption.infiniscryption.p03sigillibrary.Fuel Strike|[creature] consumes one fuel to attack and can only attack if it has fuel.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_slime_on_death.png]]|Full of Guts|zorro.inscryption.infiniscryption.p03sigillibrary.Full of Guts|When [creature] dies, it slimes the opposing slot.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_full_of_oil.png]]|Full of Oil|zorro.inscryption.infiniscryption.p03sigillibrary.Full of Oil|When [creature] dies, it adds 3 health to the creature on either side and across from it.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_fully_loaded.png]]|Fully Loaded|zorro.inscryption.infiniscryption.p03sigillibrary.Fully Loaded|When [creature] dies, it leaves a permanent +1 attack bonus in the lane it occupied.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_conduitgas.png]]|Gas Conduit|zorro.inscryption.infiniscryption.p03sigillibrary.Gas Conduit|Cards within a circuit completed by [creature] have Fire Strike and Burnt Out.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_sacrificegems.png]]|Gem Consumer|zorro.inscryption.infiniscryption.p03sigillibrary.Gem Consumer|When [creature] is played, all gem vessels on its owner's side of the board are sacrificed.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_gemstrike.png]]|Gem Strike|zorro.inscryption.infiniscryption.p03sigillibrary.Gem Strike|[creature] attacks once for each gem provider its owner controls.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_emerald_extraction.png]]|Green Mox Buff|zorro.inscryption.infiniscryption.p03sigillibrary.Green Mox Buff|When [creature] is played, it gains two health for each Green Mox its owner controls.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_greengemgift.png]]|Green Mox Gift|zorro.inscryption.infiniscryption.p03sigillibrary.Green Mox Gift|When [creature] perishes, if you control a Green Mox, gain a random card.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_sacrifice_slime.png]]|Guts Sacrifice|zorro.inscryption.infiniscryption.p03sigillibrary.Guts Sacrifice|Cards sacrificed to pay for [creature] slime the opposing slot when they die. Cards in slimed slots have one less power.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_steeltrap.png]]|Holo Trap|zorro.inscryption.infiniscryption.p03sigillibrary.Holo Trap|When a card bearing this sigil perishes, the creature opposing it perishes as well. A Vessel is created in your hand.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_hopper.png]]|Hopper|zorro.inscryption.infiniscryption.p03sigillibrary.Hopper|At the end of each turn, [creature] moves to an empty space of its owner's choosing.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_krakentransformer.png]]|Kraken Transformer|zorro.inscryption.infiniscryption.p03sigillibrary.Kraken Transformer|At the beginning of your turn, [creature] will transform to, or from, Kraken mode.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_missile_strike.png]]|Launch Missile|zorro.inscryption.infiniscryption.p03sigillibrary.Launch Missile|Skip your attack this turn to launch a missile that lands on the next turn, splashing damage to adjacent spaces. Use carefully - ammo is limited.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_missile_strike_self.png]]|Launch Self|zorro.inscryption.infiniscryption.p03sigillibrary.Launch Self|[creature] can sacrifice itself to launch a missile that lands on the next turn, splashing damage to adjacent spaces.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_lootbox.png]]|Lootbox|zorro.inscryption.infiniscryption.p03sigillibrary.Lootbox|Whenever [creature] kills a card, a random card is created in your hand.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_sacrifice_morsel.png]]|Macabre Growth|zorro.inscryption.infiniscryption.p03sigillibrary.Macabre Growth|[creature] gains the attack and health of all cards sacrificed to play it.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_magic_dust.png]]|Magic Dust|zorro.inscryption.infiniscryption.p03sigillibrary.Magic Dust|When [creature] dies, it leaves one of its gems behind on the board. Any future cards in that space will provide those gems.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_cell_gymnastics.png]]|Mental Gymnastics When Powered|zorro.inscryption.infiniscryption.p03sigillibrary.Mental Gymnastics When Powered|When [creature] is played, if it is within a circuit, its owner draw cards equal to the number of Mox Cards on their side of the game board.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_miner.png]]|Miner|zorro.inscryption.infiniscryption.p03sigillibrary.Miner|[creature] buries itself during its opponent's turn. While buried, opposing creatures attack its owner directly. When it comes back up, it creates a card in its owner's hand.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_nerf.png]]|Nerf This!|zorro.inscryption.infiniscryption.p03sigillibrary.Nerf This!|When [creature] is drawn, it gains a randomly selected negative ability|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_orangegemflying.png]]|Orange Mox Airborne|zorro.inscryption.infiniscryption.p03sigillibrary.Orange Mox Airborne|If you control an Orange Mox, [creature] will ignore opposing cards and strike an opponent directly.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_orangegemprinter.png]]|Orange Mox Printer|zorro.inscryption.infiniscryption.p03sigillibrary.Orange Mox Printer|If you control an Orange Mox, [creature] will draw a card from your side deck at the start of every turn.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_ruby_warrior.png]]|Orange Mox Warrior|zorro.inscryption.infiniscryption.p03sigillibrary.Orange Mox Warrior|When [creature] is played, it attacks all enemy cards opposite Orange Mox providers its owner controls.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_activatedexpensivepowerup.png]]|Overcharge|zorro.inscryption.infiniscryption.p03sigillibrary.Overcharge|Pay 4 Energy to increase the Power of this card by 1|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_overheat.png]]|Overheat|zorro.inscryption.infiniscryption.p03sigillibrary.Overheat|When the scales are in your favor, [creature] loses 1 power. When the scales aren't in your favor, [creature] gains 1 power.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_stomp.png]]|Overwhelming Entrance|zorro.inscryption.infiniscryption.p03sigillibrary.Overwhelming Entrance|When [creature] is played, all opposing creatures are tossed into new slots. Non-conduit terrain is not affected.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_phasing.png]]|Phase Through|zorro.inscryption.infiniscryption.p03sigillibrary.Phase Through|At the end of its controller's turn, [creature] moves one space in the direction indicated, moving through other cards if necessary until it finds an empty space.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_drawtwozap.png]]|Phasers Ready|zorro.inscryption.infiniscryption.p03sigillibrary.Phasers Ready|When [creature] is played, create two Zap! cards in hand. Zap! is defined as a spell that costs 2 energy and deals 1 damage to any target.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ActivatedRandomPowerEnergy-2Energy.png]]|Power Dice|zorro.inscryption.infiniscryption.p03sigillibrary.Power Dice|Pay 2 Energy to set the power of [creature] randomly between 1 and 6.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_powersink.png]]|Power Drain|zorro.inscryption.infiniscryption.p03sigillibrary.Power Drain|[creature] consumes all of its owner's available energy each turn.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_purist.png]]|Purist|zorro.inscryption.infiniscryption.p03sigillibrary.Purist|Cards opposing [creature] have their sigils removed.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_bluegempurist.png]]|Purist With Blue|zorro.inscryption.infiniscryption.p03sigillibrary.Purist With Blue|If the owner of [creature] controls a Blue Mox, cards opposing [creature] have their sigils removed|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_purist.png]]|PuristImplementation|zorro.inscryption.infiniscryption.p03sigillibrary.PuristImplementation|This handles actually removing abilities. You should never see this ability on a card!!!|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_latch_rampage.png]]|Rampage Latch|zorro.inscryption.infiniscryption.p03sigillibrary.Rampage Latch|When [creature] perishes, its owner chooses a creature to gain the Rampager sigil. The target will immediately rampage once when the latch is applied.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_lifecycle.png]]|Rapid Recycle|zorro.inscryption.infiniscryption.p03sigillibrary.Rapid Recycle|Pay 1 Energy to choose another card you control to die and immediately respawn. You may only activate this ability once per turn.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_refill_battery.png]]|Recharge|zorro.inscryption.infiniscryption.p03sigillibrary.Recharge|When [creature] is played, one energy will be refilled (up to the player's maximum energy)|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_store_charge.png]]|Recharge Reserves|zorro.inscryption.infiniscryption.p03sigillibrary.Recharge Reserves|Pay 2 Energy to create a Charge in your hand. Charge is defined as a spell that refills 1 Energy when played.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_copy.png]]|Rubber Stamp|zorro.inscryption.infiniscryption.p03sigillibrary.Rubber Stamp|Whenever you play [creature], it becomes a copy of another creature of your choosing. If this creature has other abilities, those abilities will be transferred (up to the maximum of 4).|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_ruby_power.png]]|Ruby Blessing|zorro.inscryption.infiniscryption.p03sigillibrary.Ruby Blessing|[creature] provides +1 Attack to all creatures you control.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_sapphire_power.png]]|Sapphire Blessing|zorro.inscryption.infiniscryption.p03sigillibrary.Sapphire Blessing|[creature] reduces the cost of all cards in your hand by 1.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_scrapdumper.png]]|Scrap Dumper|zorro.inscryption.infiniscryption.p03sigillibrary.Scrap Dumper|When a card bearing this sigil is played, a broken bot is played on the opposing space.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_scrap_salvage.png]]|Scrap Salvage|zorro.inscryption.infiniscryption.p03sigillibrary.Scrap Salvage|When [creature] is played, create a Charge! for each energy cost sacrificed, create a Zap! for each gem cost sacrificed, create an Upgrade! for each blood cost sacrificed, and create a Defend! for each bone cost sacrificed.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_necromancer.png]]|Second Chance|zorro.inscryption.infiniscryption.p03sigillibrary.Second Chance|Whenever a friendly non-Brittle creature dies, if [creature] is on the battlefield, a 1/1 skeleton will be created in its place.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_treestrafe.png]]|Seed Sprinter|zorro.inscryption.infiniscryption.p03sigillibrary.Seed Sprinter|At the end of its controller's turn, [creature] moves one space in the direction indicated (if it can) and plants a seed in its previous space.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_shield_vampire.png]]|Shield Absorption|zorro.inscryption.infiniscryption.p03sigillibrary.Shield Absorption|When [creature] is played, all creatures lose their shields. This creature gains 1 attack for each shield lost this way.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_celldrawzap.png]]|Short Circuit|zorro.inscryption.infiniscryption.p03sigillibrary.Short Circuit|If [creature] is within a circuit at the beginning of the turn, create a Zap! in your hand. Zap! is defined as a spell that costs 2 energy and deals 1 damage to any target.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_shred.png]]|Shred|zorro.inscryption.infiniscryption.p03sigillibrary.Shred|Shred a card from your hand to get +1 Attack (until end of turn). The shredded card behaves as if it died. Unkillable cards and cards Made of Stone cannot be shredded.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_newpermadeath.png]]|Skeleclocked|zorro.inscryption.infiniscryption.p03sigillibrary.Skeleclocked|When [creature] dies, it permanently becomes an Exeskeleton with the same abilities. If [creature] has Unkillable, it will be unaffected.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_slime_all.png]]|Slime Vandal|zorro.inscryption.infiniscryption.p03sigillibrary.Slime Vandal|When [creature] is played, it slimes all slots on the board. Cards in slimed slots lose one power.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_throw_slime.png]]|Slimeball|zorro.inscryption.infiniscryption.p03sigillibrary.Slimeball|At the end of its turn, [creature] chooses a card slot become slimed. Cards in a slimed slot lose one power.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_solar_heart.png]]|Solar Heart|zorro.inscryption.infiniscryption.p03sigillibrary.Solar Heart|When [creature] dies, its heart stays behind and provides conduit power to the slot.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_conduitsplice.png]]|Splice Conduit|zorro.inscryption.infiniscryption.p03sigillibrary.Splice Conduit|If [creature] completes a circuit, all cards within that circuit are moved towards it, splicing with it if possible.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_staticelectricity.png]]|Static Electricity|zorro.inscryption.infiniscryption.p03sigillibrary.Static Electricity|[creature] will cause adjacent cards to behave as if they are part of a completed conduit.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_conduitdebuffenemy.png]]|Stinky Conduit|zorro.inscryption.infiniscryption.p03sigillibrary.Stinky Conduit|Cards within a circuit completed by [creature] have Stinky.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_latch_stinky.png]]|Stinky Latch|zorro.inscryption.infiniscryption.p03sigillibrary.Stinky Latch|When [creature] perishes, its owner chooses a creature to gain the Stinky sigil.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_all_madeofstone.png]]|Stone Giver|zorro.inscryption.infiniscryption.p03sigillibrary.Stone Giver|As long as [creature] is alive, all friendly cards are Made of Stone|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_activated_submerge.png]]|Submerge|zorro.inscryption.infiniscryption.p03sigillibrary.Submerge|Activate: Submerge during the opponent's turn. While submerged, opposing creatures attack its owner directly.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_familiar.png]]|Summon Familiar|zorro.inscryption.infiniscryption.p03sigillibrary.Summon Familiar|When [creature] is played, it plays a techbeast in an empty adjacent slot.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_activated_gain_power.png]]|Supercharge|zorro.inscryption.infiniscryption.p03sigillibrary.Supercharge|Activate: Friendly cards gain 1 power until the end of the turn. This ability can only be activated once per turn.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_latch_swapper.png]]|Swapper Latch|zorro.inscryption.infiniscryption.p03sigillibrary.Swapper Latch|When [creature] perishes, its owner chooses a creature to gain the Swapper sigil. The target will immediately swap stats once when the latch is applied.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_loseondeath.png]]|Synchronized Fate|zorro.inscryption.infiniscryption.p03sigillibrary.Synchronized Fate|When [creature] dies, you lose the game.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_target_requiredpng.png]]|Target Required|zorro.inscryption.infiniscryption.p03sigillibrary.Target Required|[creature] can only attack lanes that have cards in them.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_drawthreecommands.png]]|Tinkerer|zorro.inscryption.infiniscryption.p03sigillibrary.Tinkerer|When [creature] is played, create three spell cards selected at random.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_cellevolve.png]]|Transforms When Powered|zorro.inscryption.infiniscryption.p03sigillibrary.Transforms When Powered|If [creature] is within a circuit at the beginning of the turn, it will transform into a stronger form.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_celldevolve.png]]|Transforms When Unpowered|zorro.inscryption.infiniscryption.p03sigillibrary.Transforms When Unpowered|If [creature] is NOT within a circuit at the beginning of the turn, it will transform back its original form.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_cellsteeltrap.png]]|Trap When Powered|zorro.inscryption.infiniscryption.p03sigillibrary.Trap When Powered|When a card bearing this sigil perishes while in a circuit, the creature opposing it perishes as well. A Vessel is created in your hand.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_cellundying.png]]|Unkillable When Powered|zorro.inscryption.infiniscryption.p03sigillibrary.Unkillable When Powered|If [creature] is within a circuit when it perishes, a copy of it is created in your hand.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_upgrade_now.png]]|Upgrade|zorro.inscryption.infiniscryption.p03sigillibrary.Upgrade|When [creature] targets a slot, the target is immediately upgraded to a stronger version of itself.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_conduit_urchin.png]]|Urchin Spawn Conduit|zorro.inscryption.infiniscryption.p03sigillibrary.Urchin Spawn Conduit|Empty spaces within a circuit completed by [creature] spawn Urchin Cells at the end of the owner's turn.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_vessel_heart.png]]|Vessel Heart|zorro.inscryption.infiniscryption.p03sigillibrary.Vessel Heart|When a card bearing this sigil perishes, a vessel is created in its place.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_celldesubmerge.png]]|Waterborne When Unpowered|zorro.inscryption.infiniscryption.p03sigillibrary.Waterborne When Unpowered|If [creature] is NOT within a circuit it submerges itself during its opponent's turn. While submerged, opposing creatures attack its owner directly.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_zap.png]]|Zap|zorro.inscryption.infiniscryption.p03sigillibrary.Zap|Deals damage directly to the target.|
|[[https://github.com/Cosmiscient/P03KayceeMod-Main/blob/main/P03SigilLibrary/assets/ability_activatedzipbomb.png]]|Zip of Death|zorro.inscryption.infiniscryption.p03sigillibrary.Zip of Death|Take 2 damage.|

## Dependency note

**Everything below this line requires you to make the PO3 Sigilarium a dependency of your mod, and to have the P03 Sigilarium DLL as a referenced assembly for your C# project**

## Supplementary Mechanics

### Fuel (Beta Release)

Fuel is a secondary resource that can be attached to specific cards. If a card has fuel, a fuel gauge will appear showing the card's current fuel level. Sigils can then spend that fuel (either through an activated ability or automatically) as part of their trigger resolution. Activated sigils that spend fuel can only be activated once each turn.

Card cannot have more than 4 fuel at any time.

Fuel is in beta right now; the visualization and fuel gauge used by fuel is subject to change at any time.

Fuel activated abilities should inherit from the abstract `FuelActivatedAbilityBehaviour` base class. Implement your activated code in the `ActivateAfterSpendFuel` abstract method.

To give a card fuel, use the `SetStartingFuel` extension method (C#):

```c#
CardManager.New("Prefix", "CardName", "Card Name", 1, 1)
  .SetCost(bonesCost: 3)
  .SetStartingFuel(3)
  ...
```

If you are using the JSON loader, you can set the `FuelManager.StartingFuel` extension property to set the card's starting fuel.

To spend fuel in a coroutine, use the `TrySpendFuel` extension method of `PlayableCard`. If this method returns true, the card had enough fuel to activate and that fuel will be automatically deducted from the card's current fuel:

```c#
public override IEnumerator OnUpkeep(bool playerUpkeep)
{
  if (this.Card.TrySpendFuel(1))
  {
    // Do something
  }
}
```

### Sacrifice Triggers

You can now write sigils that respond to when cards are sacrificed to pay their cost by implementing the `IAbsorbSacrifices` interface. The sacrifice trigger provided by this interface fires when the card is about to be sacrificed, but before it actually dies. This example ability causes cards that are sacrificed to pay for this card to explode when they die:

```c#
public class SacrificeExplode : AbilityBehaviour, IAbsorbSacrifices
{
  public bool RespondsToCardSacrificedAsCost(PlayableCard sacrifice) => !sacrifice.HasAbility(Ability.ExplodeOnDeath);

  public IEnumerator OnCardSacrificedAsCost(PlayableCard sacrifice)
  {
    sacrifice.Status.hiddenAbilities.Add(Ability.ExplodeOnDeath);
    sacrifice.AddTemporaryMod(new(Ability.ExplodeOnDeath));
    yield break;
  }
}
```

## C# Sigil Templates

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

If `RequiredAbility` is set to `Ability.None`, this is interpreted as "no restriction," which causes all cards to gain the ability.

### Ability When Unpowered

The base game has plenty of examples of how to have abilities ("cell" abilities) that apply when the card is powered. Internally, there isn't anything particular special about the trigger handlers to make these work; the `RespondsTo` overrides simply check to see if the card is within a completed circuit. Visually, however, the color of the ability icon on the card changes when the card is powered, and this color changing behavior is implemented by setting `conduitCell = true` on the `AbilityInfo` associated with the ability.

This mod has a number of abilities that work the other way; the card has the ability unless it's powered. Here, the color-changing needs to work in the opposite direction; the default color needs to be on normally, and then switch to the alternate color when the card is powered on. The logic to make this is all implemented for you; you simply need to set the following extension property on the `AbilityInfo` object:

```c#
info.hasColorOverride = true;
info.conduitCell = true;
info.SetExtendedProperty("InverseCell", true);
```

### Ability With/Without Mox

Analogous to "ability when powered," this mod also supports "ability with or without mox." The idea is that the ability turns on (or off) when you control a particular mox. Once again, there are two parts to making this work. First, you need to check to see if the card is eligible for the gem bonus, and there is an extension method to help you out here. Remember that the resources manager does not track the opponent's gems, so if you want this particular sigil to work for both the player and the opponent, checking to see if the gem bonus is active is a little bit complicated. Use the extension method `EligibleForGemBonus` to make your life easier:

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

