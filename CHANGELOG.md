# Changelog

## 1.1.7

Cursed Edge V is a lot more expensive now. It was priced like any other curse, but it triples your damage in Dregora.

New recipe: glowing gem corners, a full XP Tome in the middle, Curseweave Fabric top and bottom, and a dragonbone sword on each side.

In base RLCraft it's weaker, so it costs glowing ingots instead of gems, and dragonbone swords fill the fabric slots.

---

## 1.1.6

Fixed the Unreasonable recipe not showing up or crafting. The brewing stand and cauldron slots were blank.

High Jump now takes the brewable Potion of Levitation II instead of one you could only get with commands.

---

## 1.1.5

Fixed some recipes giving the wrong enchanted book in older worlds (Vampirism II giving Arrow Recovery, Combo III giving Heaviness, etc).

Books you already crafted wrong won't change, you'll need to craft them again.

---

## 1.1.4

Fixed XP Tome recipes not working with XP Tome 2.0 and newer.

---

## 1.1.3

A correction to the pricing pass in 1.1.1. That release pushed a lot of recipes up to glowing gems, and having lived with it, too many things ended up at the top of the ladder for the top of the ladder to mean much.

The rule now is simpler. Supreme tier costs glowing gems. Advanced tier costs glowing ingots. Everything that is neither sits wherever its ingredients suggest, which for most of the mid-tier combat books means glowing ingots.

Sixteen recipes came back down to glowing ingots: Advanced Protection IV, Advanced Power V, Advanced Feather Falling IV, Advanced Looting III, Multishot, Inner Berserk IV, Lifesteal II, Vampirism II, Adept III, Education III, Viper V, Envenomed III, Subject P.E. V, Purification, Fiery Edge and Mortalitas VIII.

The five Supreme recipes keep their glowing gems, along with Arc Slash III, Swifter Slashes V, Strengthened Vitality V, Ancient Sword Mastery III, Natural Blocking II, Luck Magnification II, Upgraded Potentials and the two Rune books. Fourteen recipes on gems now, down from thirty.

Nothing else changed. If you were partway through gathering gems for one of the fifteen that moved, you need ingots instead, and you will have gems left over.

---

## 1.1.2

You no longer have to set PACK_MODE before you play. The mod works out on its own whether it is running in RLCraft Dregora or base RLCraft, and PACK_MODE now defaults to auto.

It figures this out by reading what is actually installed. The giveaway is SoManyEnchantments, because Dregora ships version 1.0.8 and base RLCraft ships 0.5.5, and a good number of enchantments are registered under completely different names between those two versions. Arc Slash is registered as arcslash in one and Swiper in the other, for instance. The mod checks ten of those name pairs, plus some content that only exists in the versions Dregora ships, and whichever side comes out ahead is the pack you are on. A line goes into the log saying what it picked and what it matched on, so if it ever gets it wrong you can look at the reason instead of guessing. Setting PACK_MODE to dregora or rlcraft by hand still works and skips detection.

If you already had 1.1.1 installed, your config file gets handed back to auto once the first time you launch 1.1.2. This is on purpose. A config file that already exists keeps whatever value was written into it, so changing the default alone would have left everyone upgrading from 1.1.1 stuck on their old setting, never seeing detection at all. It happens the one time only. Set PACK_MODE by hand afterwards and your choice sticks.

Running with the wrong mode was quietly costing 47 recipes on base RLCraft. Advanced Efficiency V, Supreme Flame, Supreme Fire Aspect II, Arc Slash III, Envenomed III, Reinforced Sharpness V, Subject English V, Upgraded Potentials, most of the curses and a couple of dozen others simply never appeared.

---

## 1.1.1

A rebalance pass on recipe costs, plus two fixes to Purification.

Every recipe puts a glowing material in its corners, and that material is what prices it. The ladder runs glowing powder for early recipes, then glowing ingot, then glowing gem at the top. Most of the best-in-slot enchantments were sitting at glowing ingot, so eighteen recipes moved up a rung and the strongest books now sit at the top of the ladder.

Fourteen of them moved to glowing gems: Advanced Protection IV, Advanced Power V, Advanced Feather Falling IV, Multishot, Inner Berserk IV, Lifesteal II, Vampirism II, Adept III, Education III, Viper V, Envenomed III, Purification, Fiery Edge and Mortalitas VIII.

Purification is worth singling out. It rerolls villager trades, which makes it one of the most useful books in the pack, so it belongs up there with the rest of them.

Four more moved from glowing powder up to glowing ingot: Unbreaking III, Light Weight III, Double Jump and Pushing. Pushing is a slightly odd case, because it previously had no glowing material at all. Its corners were diamond arrows, which meant the difficulty setting had nothing to grab hold of and never repriced it either way. It has proper glowing ingot corners now, and the diamond arrows moved to the top middle slot, so you still need the bow and the polarized stone alongside them.

Depth Strider III asks for plain Diamond Boots now instead of Aquaculture's Neptunium Boots. That recipe no longer needs Aquaculture installed at all.

On the Purification fixes, the recipe used to accept any purified iron canteen regardless of how much water was left in it, so a nearly empty one would do. It wants a full one now. Its JEI preview was also showing an empty canteen for a recipe that wants a full one, which was confusing to look at, and that shows the right item now.

Worth remembering that all the tiers above describe DIFFICULTY_MODE on normal. Easy shifts every recipe one rung cheaper and hard shifts everything one rung more expensive, so on easy the gem recipes listed here will be asking for ingots instead.

---

## 1.1.0

Initial public release, with 186 recipes covering RLCraft Dregora v1.1.2b and base RLCraft 2.9.3.
