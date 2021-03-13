Note: This page is a work in progress and is not yet complete.

# Introduction

## v1.0
Release date: May 10, 2012

Powers came in two flavors: perks and abilities. Perks were usually passive and didn't have any obvious advantage in combat. Abilities usually had to be triggered by the player and have offensive or defensive advantages.

Powers were programmed to work specifically for the players they were designed for.

The permission node `s86powers.enable` determined whether the plugin could work in a given world. Powers were assigned using permissions based on the user's name, e.g. `s86powers.sirrus86`.

### New powers
* Acrobat - User is always able to jump higher. Damage caused by falling reduced by 66%.
* Dark Regen - Slowly regenerates health while in darker areas. Emits enderman particle effects while in the dark.
* Endervention - Creates a cosmetic explosion, spawning an enderman at his location before teleporting himself a few meters away in a random direction. Trigger: Left-click ender pearl at enderman's spawn location. Consumes ender pearl.
* Explosive Personality - Player explodes upon death, hurting entities but doing no structural damage. Grants a resistance effect that increases as damage is taken.
* Fyre Aura - Immunity to fire and lava damage. While on fire, will regenerate hunger. Water deals damage at a rate similar to lava, while being rained on makes you lose hunger.
* Fire Bow - 
* Gunblade - Attacks with a sword will simultaneously fire an arrow if any are in the user's inventory. Arrows fired this way have a weaker velocity and power than those fired from a bow at full strength, making it more useful for mid-range. If the user's health drops to 2.5 hearts or below, they will launch fire charges instead if they hold any.
* Haste - While at 80% hunger and above, any actions involving the player's arms (digging, mining, using a sword, etc) are sped up.
* Pig Power - Attack power and resistance increase depending on how many pigs are nearby. When attacked while near pigs a PigZombie is summoned to protect you.
* Pyro Blade - Sword strikes have a chance to light their opponent on fire. Stronger swords deal greater fire damage but have a lesser chance of triggering the effect. Can also light opponents by blocking; any melee attacks received while blocking cause no damage and light the opponent on fire.
* Reflexes - Will catch, rather than be damaged by, projectiles, adding them to his inventory. This includes arrows (both from players and skeletons), snowballs, eggs, and fireballs from blazes and ghasts. Player must be bare-handed.
* Vampirism - 

## v1.1
Release date: May 12, 2012

Hidden effects were added to specific players on the server.

### Changed powers
* Acrobat - Jump boost effect increased, can now jump about 3 blocks higher than normal. Fall damage reduction dropped from 66% to 50%. Now immune to cacti.
* Fyre Aura - Now takes damage from snowballs, but is healed by fire charges and fireballs. Added smoke effect to simulate sizzling when user is in water or rained on. Now makes snow (not snow blocks) and ice melt when stepped on.
* Pyro Blade - Blocking now causes attackers to burn longer than before.
* Vampirism - Speed effect recoded to reduce the constant on/off effect from before.

### New powers
* Aquatic - Can breath underwater indefinitely.
* Chocolate Rain - When the user is hungry, cookies will rain from the sky until any one of several thresholds are met (regained hunger, holds enough cookies, too many cookies on the ground).
* Snow Miser - Can throw snowballs at water to turn them into ice. Snowballs thrown by the user will also freeze enemies and players for 3 seconds.
* Vampiric Strike - Absorb 50% of all damage caused to enemies.