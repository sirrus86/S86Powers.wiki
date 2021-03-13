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
* Fyre Arrow - 
* Fyre Aura - Immunity to fire and lava damage. While on fire, will regenerate hunger. Water deals damage at a rate similar to lava, while being rained on makes you lose hunger.
* Gunblade - Attacks with a sword will simultaneously fire an arrow if any are in the user's inventory. Arrows fired this way have a weaker velocity and power than those fired from a bow at full strength, making it more useful for mid-range. If the user's health drops to 2.5 hearts or below, they will launch fire charges instead if they hold any.
* Haste - While at 80% hunger and above, any actions involving the player's arms (digging, mining, using a sword, etc) are sped up.
* Pig Power - Attack power and resistance increase depending on how many pigs are nearby. When attacked while near pigs a PigZombie is summoned to protect you.
* Pyro Blade - Sword strikes have a chance to light their opponent on fire. Stronger swords deal greater fire damage but have a lesser chance of triggering the effect. Can also light opponents by blocking; any melee attacks received while blocking cause no damage and light the opponent on fire.
* Reflexes - Will catch, rather than be damaged by, projectiles, adding them to his inventory. This includes arrows (both from players and skeletons), snowballs, eggs, and fireballs from blazes and ghasts. Player must be bare-handed.
* Vampirism - 

## v1.1
Release date: May 12, 2012

Hidden effects were added to specific players on the server.

### New powers
* Aquatic - Can breath underwater indefinitely.
* Chocolate Rain - When the user is hungry, cookies will rain from the sky until any one of several thresholds are met (regained hunger, holds enough cookies, too many cookies on the ground).
* Snow Miser - Can throw snowballs at water to turn them into ice. Snowballs thrown by the user will also freeze enemies and players for 3 seconds.
* Supercharge - Anytime the user is struck by lightning they're healed by the damage, and gain a 3-minute damage and speed increase, along with a 10-second fire resist in case the lightning causes any fire.
* Thunder Bow - All arrows shot by the user that hit an enemy cause lightning to strike them, dealing lightning damage rather than the arrow damage.
* Vampiric Strike - Absorb 50% of all damage caused to enemies. Damage absorption will restore hunger first if hunger is depleted at all. If hunger is full it will begin restoring health instead.

### Changed powers
* Acrobat - Jump boost effect increased, can now jump about 3 blocks higher than normal. Fall damage reduction dropped from 66% to 50%. Now immune to cacti.
* Fyre Aura - Now takes damage from snowballs, but is healed by fire charges and fireballs. Added smoke effect to simulate sizzling when user is in water or rained on. Now makes snow (not snow blocks) and ice melt when stepped on.
* Pyro Blade - Blocking now causes attackers to burn longer than before.
* Vampirism - Speed effect recoded to reduce the constant on/off effect from before.

## v1.1.1
Release date: May 16, 2012

Fyre Aura was causing error spam under certain conditions, this version was to fix that.

### Changed powers
* Aquatic - Changed name to Aquaphile. Being in water or being hit by a snowball now regenerates health.
* Fyre Arrow - Arrows shot while at or below 2.5 health become incendiary, causing a fiery explosion when they hit an enemy. Explosion causes no structural or entity damage.
* Fyre Aura - Fixed an issue where health was not recovered from fireballs (and caused errors) if user's health is at 9.5.
* Gunblade - Only three arrows can be shot at a time. This is only to prevent the "rapid-fire" bug that can sometimes occur, and shouldn't otherwise handicap the ability.
* Pyro Blade - Blocking now reduces incoming damage by 66% instead of 50%.
* Snow Miser - Snowballs thrown at yourself no longer cause you to freeze yourself.
* Supercharged - Disabled due to server issues.
* Thunder Bow - Disabled due to server issues.

## v1.2
Release date: May 20, 2012

### New powers
* Decoy - Using a blaze rod on an animal or mob disguises it as you. Effect lasts so long as players are present. Decoys automatically equip item in your first item slot.
* Holy Aura - Attack power of all nearby players is constantly augmented, while speed and attack power of all nearby monsters is decreased. Effect level increases when standing in brighter-lit areas.
* Phasewalk - Use lapis to become invisible, can't be damaged, can't cause damage, and can't destroy/place blocks. Mobs ignore you. Health and hunger won't drop or recover. Lasts 1 minute or until lapis is used again, 30 second cooldown.
* Sonar - Having a clock in inventory gives you intermittent updates to which players are near you, and how far away they are. Equipping the clock makes the updates much faster.

### Changed powers
* Acrobat - Jump height can be changed by right-clicking with a feather in your hand. Cycles from 1 - 4, then repeats.

## v1.3
Release date: May 23, 2012

Powers were balanced based on player feedback on the server.

### Changed powers
* Fyre Arrow - Arrows shot by the user will not include the flaming or incendiary effect if the user was in water, rained upon, or hit by a snowball within the last ten seconds.
* Fyre Aura - Standing in lava causes durability damage to all items in inventory except diamond armor/tools. Items will not break from this effect alone, but can break if used (or if hit while wearing armor with 0 durability).
* Holy Aura - Aura will only be active while the user is holding a torch. While active, players under the effect are immune to direct damage from other players.
* Phasewalk - Fixed an issue where while phased if health regenerated the player would be damaged to regulate the health. This was because the player's health was reset every 0.25 seconds. Fixed so that all health regain effects are now cancelled instead. Can no longer interact with doors, levers, etc. while phased. Also added a timer to the "still in cooldown" message.
* Pig Power - Being hit while in the presence of pigs no longer summons a pig zombie.

## v1.4
Release date: May 31, 2012

Many of the below changes were released in various builds which were undocumented.

### New powers
* Creeper Blood - Immune to damage caused by explosions. Creepers will ignore you unless provoked. Right-clicking creepers while bare-handed charges them like lightning would.
* El'druin - When wielding a gold sword, fires a beam of light in the direction user is facing, damaging anything in its path and instantly killing undead mobs (skeletons, zombies, and pig zombies). Beams will go as far as ten blocks away or until they hit a wall. Non-solid items such as torches are broken off but can be collected again as drops. Beams can only be shot in eight different directions, and can't ascend or descend. Requires that the gold sword has durability, uses up durability when used.
* Volatility - Attacking while holding gunpowder consumes the gunpowder, creating an explosion. When used against an entity (player, mob, etc) the explosion deals 25% damage and affects only nearby entities (no structural damage). When used against a block the explosion deals structural damage but doesn't harm nearby entities.

### Changed powers
* Endervention - Reduce range of endermen drawn to my aide from 100 blocks to 25 blocks.
* Fyre Aura - Hunger will only drop as low as 5 "nuggets" from rain. Likewise, hunger will regenerate no higher than 5 "nuggets" when on fire. This prevents the power from both reducing health from zero hunger, and regenerating health from full hunger.

## v2.0
Release date: June 3, 2012

Introduced the concept of superpowers. Superpowers were essentially stronger powers which could only be used by players at level 30+.

Also introduced the passive/offense/defense structure used in later versions.

### New powers
* Adaptability - Taking damage from a given source increases your defense to that source. If you take damage from a different source, you'll lose your defense to the previous one, then gain for the new one. Sources you have no defense to will cause double damage however. For example: The first time you get hurt by fire, you'll take double damage, but will begin defending against fire. If your next damage cause is poison, you'll drop your fire defense and gain poison defense. Damage types: Cacti, explosions, fire, lightning, physical attacks, poison, potions (potion of harming, etc), projectiles. User is unable to equip armor. Superpower: Consecutive exposures to the same damage type will further increase your defense to it, allowing you to eventually become immune to it until you take damage from a different source.
* Brawler - Damage done while barehanded is tripled. Superpower: Damage done while barehanded is multiplied by six.
* Ender Blade - If attacked by an entity while blocking, the user will teleport directly behind the attacker. Superpower: Just prior to teleporting, an enderman will spawn in the user's place and begin attacking the enemy.
* Jackpot - Mining ore has a small chance to drop a diamond. Percent to drop: Coal: 1%. Iron: 2%. Redstone: 5%. Lapis: 10%. Gold: 15%.
* Ocelot Unit - Left-clicking while holding cooked fish summons up to three tamed ocelots near the user. For each ocelot active, the user gains a resistance effect. Ocelots summoned with this skill are always on fire, and immune to fire and lava damage. Each ocelot summoned requires a cooked fish. Cats who wander into water will also take damage, and during this time will be unable to ignite themselves or anything near them. Superpower: Summoned ocelots will ignite nearby monsters and the user.
* Pig Fever - Eating raw or cooked porkchop transforms the user into a pig.

### Changed powers
* Acrobat - No longer takes ANY fall damage.
* El'druin - Implemented a new algorithm that increases the accuracy of beams, removing the 8-direction restriction, allowing shots to be fired in any direction. Increased range from 10 to 12. Superpower: The range of the beams increase from 12 to 25, and damage increases by 50%.
* Endervention - Endermen summoned using ender pearls no longer die once their target is killed, but will still die if another enderman is summoned. Superpower: Ender pearls used on enemies summon 3 endermen instead of 1.
* Fyre Arrow - Incendiary effect changed from desperation attack to Superpower.
* Fyre Aura - Increased damage taken by water.
* Gunblade - Fire charge effect changed from desperation attack to Superpower. Multiple fire charges can now be fired at a time. If a fire charge hits nothing after 15 seconds, it automatically despawns. The fire charge occasionally explodes immediately after being fired, but this does minimal damage to the player.
* Phasewalk - Superpower: Health and hunger will now regenerate while phased, rather than remain static.
* Pyro Blade - Superpower: Strikes create a line of fire in front of the user, igniting all entities in its path. Depending on the sword, the line of fire can be between 5 and 25 blocks in length. The fire exists but an instant, preventing structural damage but still igniting enemies.