# Evolving Legacy Gear System — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/Evolving Legacy Gear System_6a6138df-9a38-83e8-9176-82fcd3efdf4a.md` blob `362e96dcab024d192ea0fe95bb6ece0611af1336`; raw blob `d1a1f770c8cd25faa9571416d4b575bccf54f181`.
- Original Markdown `exported_chats/Evolving Legacy Gear System_6a6138df-9a38-83e8-9176-82fcd3efdf4a.md` blob `84a92e4ee6128374640ba29f303c572820a4bf00`; raw blob `b41e070e421d94e10af444694d940094e94683b1` in original repo.
- 12/12 new and 15/15 old Markdown entries matched raw node text; raw active/total nodes 36/36 new, 26/26 old; 26 shared IDs. Older tool/progress details retained in source.
- 0 new / 0 old fenced blocks; 0 distinct new / 0 distinct old. 0 older-exclusive distinct fenced blocks; 0 blocks withheld conservatively from public derivative. Screenshot binaries not recovered; no visual revalidation.

## Findings

User-led original heirloom concept: each slot, basic initial appearance, dungeon-earned appearance collection, acquired/changeable perks, charge-limited bonus XP, recharge via ordinary logout/sleeping before logout, partial recharge through quests and dungeons. Explicit user constraint: only designated pieces grant XP; every piece approximate blue-equivalent power. Assistant proposals: hybrid account unlock and evolving character equipment, charge pool, perk sockets/ranks, bounded bonuses, acquisition quest/guild options, completion requirements and anti-farm controls. Preserve all six user requirements and assistant concept design in narrative; exact amounts/slots and implementation choices unapproved. No SQL/C++ implementation in this chat.

## Original repository comparison

No dedicated Legacy Gear implementation in inventoried original repositories; compare Ultimate original feature-package direction and earlier CompAInion discussion deferring custom heirlooms. Keep concept optional and separate from companion implementation; no proprietary appearance assets distributed.

## Recovered concept contracts and review — conversation order

### Message 1: User (raw node `bbb21cab-f91e-4ec4-b554-53b3abd475cf`)

In one of these azerothcore chats, I talked about wanting to create my own heirloom gear id like to go deeper with my ideas

### Message 2: Assistant (raw node `c4936138-ba2e-4787-9707-197f970865a7`)

I found the earlier boundary: the **custom heirloom and glow system was intentionally kept separate from `mod-compainion` v0.1**. No item SQL, progression tables, enchantment logic, quests, or client files were supposed to enter that milestone. The detailed heirloom design itself was not preserved, so we should develop it here as its own system.

The strongest direction is not merely “better heirlooms.” It is a **personal equipment progression system** that remains meaningful from a new character through endgame.

## Recommended core concept: Evolving Legacy Gear

Each character receives or earns a set of named legacy equipment. The pieces scale with level like ordinary heirlooms, but they also **evolve according to what the character accomplishes**.

That separates three kinds of progression:

- **Level scaling:** keeps the base stats appropriate for the character’s level.
- **Legacy ranks:** unlock permanent features through achievements, quests, bosses, professions, exploration, or other milestones.
- **Visual evolution:** changes the item’s glow, enchantment appearance, name, icon, or model as it develops.

The item should feel like something the character is building, not disposable gear that merely grants bonus experience.

## The major design decision

There are three possible interpretations of “heirloom.”

### Traditional heirloom

The item automatically scales and can be reused by alts.

Advantages: simple and recognizable.

Problem: it often eliminates normal gearing and becomes uninteresting after acquisition.

### Character-evolving artifact

The item belongs to one character and develops through that character’s actions.

Advantages: stronger identity and meaningful progression.

Problem: it is not truly an heirloom unless some progress carries to other characters.

### Account legacy system

One character develops the family legacy, and other characters inherit portions of its power.

Advantages: genuinely supports alts and makes accomplishments feel persistent.

Problem: account-wide progression requires more deliberate server-side tracking.

### Best solution: a hybrid

Use **account-level unlocks** for availability and cosmetics, but keep **character-level advancement** for combat power.

For example:

- Defeating a raid boss unlocks a new heirloom appearance for the entire account.
- Each character must still complete an appropriate challenge to activate the associated combat effect.
- Alts inherit convenience, identity, and options—not unrestricted endgame power.

## Suggested equipment structure

I would avoid creating a complete heirloom replacement for every slot immediately. Start with a smaller, more identifiable arsenal:

- One weapon or weapon family
- Chest
- Shoulders
- Ring or trinket
- Optional cloak

Weapons should be the centerpiece because they provide the strongest visual identity. Armor pieces can support the progression system without making every normal drop irrelevant.

A character might receive a **Dormant Legacy Weapon** at level 1. It then evolves through several named stages:

1. **Dormant**
2. **Awakened**
3. **Tempered**
4. **Exalted**
5. **Mythic**
6. **Ascendant**

Those names are placeholders, but the concept is that each rank should represent a meaningful transformation rather than a small numerical upgrade.

## Progression should require varied accomplishments

Experience points alone would make the system shallow. Legacy advancement could require combinations of:

- Character level
- Dungeon completions
- Specific boss kills
- Quest-chain completion
- Exploration milestones
- Profession achievements
- Reputation thresholds
- Battleground or arena accomplishments
- Gold or crafting materials
- Class-specific trials
- Solo challenge encounters

A rank could use multiple possible paths rather than forcing every character through identical content.

For example, the Tempered rank might require any three of the following:

- Complete five level-appropriate dungeons.
- Reach Artisan rank in a profession.
- Complete a class trial.
- Discover every zone on one continent.
- Defeat a designated elite without assistance.

That makes the system accommodate different playstyles.

## Class and specialization behavior

A single item should not automatically contain every possible stat. That produces confusing and overly powerful gear.

A better approach is to let the player choose a **legacy aspect**:

- Strength melee
- Agility melee
- Hunter/ranged physical
- Spell damage
- Healing
- Tanking

The item’s base scaling remains controlled, while its aspect determines the secondary-stat package and certain effects.

Changing specialization could work in one of three ways:

- Visit a Legacy Forge NPC.
- Use a limited-use reforging item.
- Unlock additional aspects and switch outside combat.

I would avoid automatic specialization detection at first. Explicit selection is easier to understand, test, and balance.

## Powers should emphasize identity rather than raw damage

The system becomes dangerous if every rank merely adds more stats. Most progression should provide utility, customization, or situational bonuses.

Possible powers include:

- Reduced hearthstone cooldown
- Increased movement speed while dead
- Additional rested experience accumulation
- Small profession skill bonuses
- Reduced durability loss
- Increased reputation gain with selected factions
- A short out-of-combat travel ability
- A class-themed cosmetic proc
- A chance to create an extra crafting material
- A controllable visual aura
- A teleport to the Legacy Forge
- Additional storage specifically for legacy materials

Combat bonuses should be limited and tightly budgeted:

- Small proc effects
- Modest resistance bonuses
- Conditional bonuses against certain creature types
- Minor resource restoration
- Set bonuses that require several legacy pieces

The equipment should remain useful without invalidating dungeon and raid loot.

## Relationship with ordinary loot

This is the most important balance question.

There are several models:

### Heirlooms are always best

Easy to understand, but destroys most gearing progression.

### Heirlooms are baseline equipment

They are reliable and competitive, but good dungeon and raid drops outperform them.

This is the strongest model.

### Heirlooms absorb ordinary items

A player sacrifices a dropped item to teach its appearance, stat profile, or trait to the heirloom.

This is the most ambitious model and could become a major long-term feature.

My recommendation:

- Legacy gear should be approximately equivalent to a good quest or normal-dungeon item.
- Rare, heroic, and raid items should remain stronger.
- Legacy gear provides convenience, customization, and long-term identity.
- At maximum level, the player can unlock a separate endgame advancement track rather than receiving automatic raid-quality scaling.

## Visual evolution and glow system

The visual layer should be controlled by the player. Constant oversized glows would become irritating and visually noisy.

Each rank could unlock a visual tier:

- No glow
- Subtle color pulse
- Standard enchantment glow
- Class-colored glow
- Animated particles
- Full Ascendant appearance

Players could choose among previously unlocked visual effects through an NPC or command interface.

Visual unlocks could also be tied to accomplishments:

- Fire appearance from defeating fire-themed bosses
- Frost appearance from Northrend progression
- Fel or shadow appearance from demonic encounters
- Holy appearance from reputation or healing achievements
- Nature appearance from exploration and druidic questlines

This would make appearance communicate history.

## Naming system

The items could change names as they evolve.

Example:

- **Dormant Blade of the Legacy**
- **Awakened Blade of the Legacy**
- **Tempered Blade of the Legacy**
- **Blaine’s Ascendant Legacy Blade**

Another approach is to let the player name the item after reaching a certain rank. Internally, the server would still track a controlled item identity while presenting a custom display name through whatever mechanism the client and core can reliably support.

## Account and realm boundaries

Given your multi-realm architecture, the system needs an explicit scope.

I recommend:

- Unlocks are **realm-local by default**.
- Each realm can have its own progression rules and balance.
- No automatic transfer of legacy progress between Vanilla, Faction Free, Worgoblin, ARAC, and Ultimate.
- Ultimate can eventually contain the most extensive version.
- Character cloning must translate or remove unsupported legacy data through an explicit compatibility process.

That follows the same principle you already established for characters: shared accounts do not imply shared character progression.

## Possible module architecture

This should eventually become an independent module, not part of `mod-compainion`.

A clean conceptual structure would include:

- **Legacy account table:** account-wide unlocks and cosmetic availability
- **Legacy character table:** rank, experience, selected aspect, and active options
- **Legacy item definitions:** supported item families and scaling profiles
- **Legacy milestone table:** requirements and rewards
- **Legacy visual table:** unlocked glow and appearance options
- **Legacy audit log:** upgrades, respecs, grants, and administrative corrections

The system should store progression separately from the physical item whenever possible. That prevents progress from being lost if an item is accidentally deleted or replaced.

The item becomes a representation of the persistent legacy record, rather than the only place where the information exists.

## Administrative control

Because you want an Ark Commander-style server-management interface, the legacy system should eventually expose controlled administrative actions:

- Grant the introductory legacy quest
- Restore a deleted legacy item
- Inspect a character’s legacy state
- Set or correct a legacy rank
- Unlock or revoke a visual
- Reset a selected aspect
- Validate character/item synchronization
- Report invalid or duplicated legacy items

These should be logged. Powerful administrative commands should never silently modify progression.

## A strong first version

A realistic initial release could contain:

- One evolving weapon family
- Six combat-role aspects
- Five legacy ranks
- One Legacy Forge NPC
- Five milestone quest chains
- Three selectable glow tiers
- Character-level progression
- Account-wide cosmetic unlocks
- Item restoration
- Inspection and administration commands
- No cross-realm synchronization
- No companion integration

That is enough to prove the full concept without trying to build an entire artifact system immediately.

The first design question to settle is this: **Should the heirloom primarily represent the account’s family legacy, the individual character’s personal history, or an actual named weapon that exists across generations of characters?**

### Message 3: User (raw node `bbb21d07-23e9-4aeb-924f-82071da097e8`)

I was thinking the heirloom gear should start out basic in appearance, then as you acquire drops in dungeons, it acts like a transmog and you can apply the look of the gear from the completed dungeon. I was also thinking I like how the current heirloom has exp perks, but I was thinking the gear should have a "useage" meter that runs out as you gain the extra experience. Then once its used up it either breaks, or becomes "normal-ish" till the elapsed time, then it gains the experience perk again. Or it could be a usable enhancement that only lasts for a period of time, and you have to decide the best timw to use it. I dont want the downtime to be too long, but I think 100% unlocked is a little too easy. I was thinking I wanted to create a quest chain to acquire the heirloom, or make them guild acquired items but I was thinking I want to create Heirloom gear for each slot.

### Message 4: Assistant (raw node `693ddc26-251c-45bb-af81-8d4751b9bb58`)

That is a substantially stronger concept than conventional heirlooms. It combines four systems:

1. **Scaling equipment**
2. **A dungeon-earned appearance collection**
3. **A limited experience-boost resource**
4. **A long acquisition chain covering every equipment slot**

The central design should be a **Legacy Armory**, where the player owns persistent heirloom “shells” and earns appearances, powers, and recharge opportunities through gameplay.

# 1. Basic heirloom appearance progression

Every heirloom should initially look deliberately plain: functional, recognizable, but not prestigious.

A starter plate chest might resemble unadorned forged steel. The cloth version could be a simple apprentice robe. Weapons could begin as ordinary iron or wooden equipment.

As the player completes dungeons and acquires drops, those appearances are recorded in a **Legacy Wardrobe**.

## Recommended unlock rule

An appearance is learned when all three conditions are met:

- The player personally receives the item.
- The item is compatible with one of their heirloom slots.
- The dungeon is successfully completed.

This creates an actual dungeon-collection loop. Receiving a boss drop matters, but the group still has to finish the dungeon before the appearance is permanently stabilized.

An alternative would be unlocking appearances immediately when looted, but requiring completion gives the system more structure and prevents partial dungeon farming from becoming the dominant strategy.

## Appearance compatibility

The wardrobe should enforce sensible categories:

- Plate appearances apply to plate heirlooms.
- Mail applies to mail.
- Leather applies to leather.
- Cloth applies to cloth.
- One-handed weapons apply to compatible one-handed weapon types.
- Two-handed appearances remain two-handed.
- Shields remain shields.
- Bows, guns, and crossbows should remain within compatible ranged categories.

The system could eventually allow broader weapon transformations, but the first version should preserve animation and equipment compatibility.

## Applying appearances

Players visit a **Legacy Forge** or **Legacy Curator** to:

- View unlocked appearances
- Preview an appearance
- Apply it to an heirloom
- Restore the original heirloom appearance
- Select unlocked enchantment glows
- Restore deleted heirloom pieces

Once an appearance has been learned, changing between unlocked appearances should either be free or cost a very small cosmetic reagent. The challenge should be earning appearances, not repeatedly paying to use them.

## Dungeon collection rewards

Completing an entire dungeon’s appearance collection could unlock an additional reward:

- A unique glow
- A dungeon-themed tint
- A cosmetic aura
- A Legacy title
- A special tabard appearance
- A matching weapon enchantment effect

These rewards should primarily be cosmetic. That keeps appearance collecting meaningful without turning it into mandatory character power.

# 2. The experience-usage meter

I would not make the items physically break. A complete heirloom set breaking during a dungeon would be disruptive rather than strategic.

The better model is:

> The equipment continues functioning, but its experience-enhancing power becomes dormant when its shared charge is exhausted.

The equipment remains wearable and retains its scaling stats. Only the experience bonus and perhaps a few optional legacy effects deactivate.

## Recommended hybrid system

Combine your usage-meter and timed-activation concepts.

The player has a shared resource called something like:

- Legacy Charge
- Ancestral Energy
- Legacy Resonance
- Inheritance Power
- Ancestral Favor

All equipped heirloom pieces draw from the same meter.

The player can manually turn the experience effect on or off outside combat. While active:

- Normal XP is awarded.
- The heirloom system adds its bonus XP.
- Only the bonus XP drains the meter.
- Traveling, standing idle, crafting, or waiting for a group does not waste charge.

This provides the strategic decision you want without punishing players because they spent fifteen minutes traveling to a dungeon.

## Example configuration

A reasonable initial balance target would be:

- Maximum charge: 100
- Maximum heirloom XP bonus: 25%
- Charge drains according to bonus XP actually awarded
- A full meter provides approximately two to four levels of enhanced experience
- The meter can be manually disabled outside combat
- Re-enabling it has a short cooldown, such as five minutes

The exact capacity should scale with character level. A fixed number of bonus experience points would become either worthless or excessive depending on the character’s level.

The meter therefore should represent a proportion of level progression rather than a fixed amount of XP.

## Recharge methods

Recharge should come from both elapsed time and active gameplay.

A balanced model might include:

- Approximately 8–10% recharge per real hour while logged out
- A smaller recharge rate while resting in an inn or capital
- 10–15% for completing a level-appropriate dungeon
- Additional charge from certain Legacy quests
- Guild-funded recharge services
- Rare recharge consumables made by professions

This prevents excessive downtime. A depleted meter would partially recover after a normal break, while players who continue playing could restore it through dungeons.

Dungeon recharge should only work for appropriately leveled content. Repeatedly clearing trivial low-level dungeons should not produce charge.

## What happens at zero charge

At zero:

- The XP bonus turns off.
- The heirloom tooltip reports **Dormant**.
- The item’s glow dims or disappears.
- Scaling combat stats continue working.
- Unlocked appearances remain active.
- The player can continue using the equipment normally.

I would not reduce the item’s stats when the meter empties. A sudden mid-fight loss of armor, stamina, spell power, or weapon damage would be difficult to communicate and balance. The XP bonus is the consumable resource; the item itself remains dependable.

# 3. Preventing excessive experience bonuses

Creating heirlooms for every slot introduces a major problem: the XP bonus cannot simply stack on every item.

A character could eventually have more than fifteen heirloom pieces equipped. Even a small bonus on each piece could become excessive.

The solution is a **shared set-resonance bonus**.

For example:

| Heirloom pieces equipped | Active XP bonus |
|---:|---:|
| 1–3 | 5% |
| 4–7 | 10% |
| 8–11 | 15% |
| 12 or more | 25% |

A complete set could grant a cosmetic effect rather than additional XP.

This makes every slot contribute while keeping the total bonus controlled. It also gives players meaningful choices. Someone who wants maximum combat performance can replace some heirlooms with stronger dungeon drops, accepting a smaller XP bonus.

The bonus should be additive rather than multiplicative with rested XP.

For example:

- Base XP: 100
- Rested XP: +100
- Legacy bonus at 25%: +25
- Total: 225
- Legacy charge consumed: 25 bonus XP

That behavior is easier to understand and balance.

# 4. Heirlooms should not invalidate dungeon gear

Because the appearance system is based on dungeon drops, those drops must remain useful beyond their appearance.

I would place heirloom combat strength around:

> Better than average quest equipment, but generally weaker than a good level-appropriate dungeon drop.

That produces a real choice:

- Heirloom: scaling, XP bonus, no replacement effort, custom appearance
- Dungeon item: stronger combat performance, but does not scale
- Rare boss item: clearly superior until the character outlevels it

When the dungeon item becomes obsolete, its appearance remains valuable in the Legacy Wardrobe.

This prevents the heirloom system from erasing the normal gearing game.

# 5. Creating heirlooms for every slot

You can support essentially every equipment slot, but the slots should not all behave identically.

## Visible armor

These form the primary wardrobe:

- Head
- Shoulders
- Back
- Chest
- Shirt
- Tabard
- Hands
- Waist
- Legs
- Feet

Wrists can still have an heirloom item, although bracer appearances are generally not visually prominent.

## Accessories

These contribute to the set and provide stat customization:

- Neck
- Wrist
- Ring 1
- Ring 2
- Trinket 1
- Trinket 2

Because these slots do not provide meaningful visible appearances, their progression could unlock:

- Utility effects
- Recharge bonuses
- Legacy meter capacity
- Alternate stat profiles
- Dungeon or profession bonuses

## Weapons

Weapons should be the most prestigious pieces:

- Main hand
- Off hand
- Two-handed
- Shield
- Ranged weapon
- Wand
- Relic slot where applicable

Each weapon family would need its own compatible heirloom shell. A two-handed sword appearance should not be forced onto a staff or ranged weapon.

# 6. Stat profiles

The heirloom should have a permanent identity but selectable role profiles.

Possible profiles include:

- Strength damage
- Agility damage
- Ranged physical
- Spell damage
- Healing
- Tanking

A player could change profiles at the Legacy Forge. Changing profiles should replace or regenerate the physical item version while preserving:

- Legacy ownership
- Appearance unlocks
- Current appearance
- Charge
- Acquisition progress
- Personal naming or rank

This is cleaner than attempting to put every class stat on one item.

Profile changes should occur outside combat and perhaps have a modest cost or cooldown. They should not require reacquiring the heirloom.

# 7. Quest-chain acquisition

The complete set should not be handed to the player immediately. Acquiring the armory should be a progression system of its own.

## Introductory chain

A starting chain could establish that the character is recovering, forging, or awakening a lost legacy.

The introductory chain awards:

- Access to the Legacy Forge
- The character’s Legacy Core
- One weapon
- One chest piece
- The charge meter
- The basic appearance collection interface

## Slot-unlock progression

Additional slots could be unlocked through different activities:

- Dungeon quests unlock shoulders, head, hands, legs, and feet.
- Crafting quests unlock wrists, waist, rings, and neck.
- Class trials unlock weapons, shields, relics, and off-hands.
- Exploration chains unlock cloak and cosmetic options.
- Guild objectives unlock tabards, trinkets, recharge improvements, and additional appearance features.

This makes the complete heirloom set a long-term achievement instead of a starting entitlement.

# 8. Guild acquisition without guild ownership problems

Guild participation could fit the system well, but the guild should unlock **patterns or privileges**, not retain ownership of a character’s equipment.

A guild might earn:

- Legacy Forge access
- Additional heirloom slot blueprints
- Reduced appearance-change costs
- Faster recharge while grouped with guild members
- Guild-themed tabards and glows
- Recharge consumable recipes
- Special dungeon collection objectives

Individual players would still complete a binding quest to create their personal heirlooms.

This avoids several problems:

- A player does not lose their gear when leaving a guild.
- Guild officers cannot repossess personal progression.
- Small guilds can participate without controlling members’ equipment.
- The same system can provide a slower solo acquisition route.

Guild progression can accelerate or expand the system without being the only way to access it.

# 9. Recommended gameplay loop

The completed loop would operate like this:

1. Complete the introductory Legacy quest.
2. Receive basic heirloom shells.
3. Activate the XP bonus when desired.
4. Spend charge only when bonus XP is awarded.
5. Enter a dungeon and acquire equipment drops.
6. Complete the dungeon to record eligible appearances.
7. Return to the Legacy Forge and apply new looks.
8. Recharge through elapsed time, dungeon completions, quests, crafting, or guild activity.
9. Unlock more heirloom slots through the larger quest chain.
10. Complete dungeon collections to earn prestige cosmetics.

That ties the visual system, leveling system, dungeon system, guild system, and quest system together rather than treating them as unrelated features.

# Recommended design decisions

The strongest version of your idea would use these rules:

- Every equipment slot eventually receives an heirloom.
- Heirlooms begin visually plain.
- Dungeon drops become appearance unlocks after successful completion.
- Appearance unlocks are realm-account-wide.
- Combat progression remains character-specific.
- All heirlooms share one charge meter.
- The XP effect can be manually activated.
- Charge drains only from bonus XP actually awarded.
- Depleted heirlooms become dormant rather than breaking.
- Dungeon gear remains stronger than heirlooms at equivalent levels.
- XP bonus is based on the number of heirloom pieces equipped and capped around 25%.
- Guilds unlock patterns, services, and enhancements—not ownership over player equipment.
- The complete set is earned gradually through a substantial quest chain.

The next design document should be a **slot-by-slot heirloom matrix** defining each slot’s acquisition method, stat profiles, visual rules, contribution to Legacy Resonance, and special utility.

### Message 5: User (raw node `bbb21055-9be7-43d4-99d1-72a0e0eebae1`)

Maybe even acquired and changeable perks

### Message 6: Assistant (raw node `f9ca5564-a5a1-4bc2-8c1b-9167b433a779`)

Yes. That gives the heirloom system meaningful customization beyond appearance and XP.

The cleanest model is to treat perks as **collectible Legacy Imprints**. Players earn them through gameplay, permanently add them to their collection, then install a limited selection into their heirloom gear at the Legacy Forge.

## Core structure

Each perk has three states:

- **Unacquired:** the player has not earned it.
- **Unlocked:** permanently available in the player’s Legacy collection.
- **Equipped:** currently active on one heirloom piece or in a shared loadout.

Unlocking a perk should not automatically activate it. The player must decide which perks are worth using.

## How perks are acquired

Perks could come from:

- Dungeon completion quests
- Specific boss drops
- Full dungeon appearance collections
- Class quests
- Reputation milestones
- Profession crafting
- Exploration achievements
- Guild progression
- PvP milestones
- Rare world encounters

A boss might drop both a normal item and a chance at a **Legacy Imprint** associated with its mechanics.

Examples:

- A fire boss unlocks minor fire resistance.
- A poison boss unlocks reduced poison duration.
- A necromancer unlocks increased damage against undead.
- A movement-heavy encounter unlocks a short movement-speed effect.
- A healing encounter unlocks improved out-of-combat regeneration.

## Perk categories

Perks should be divided into categories so players cannot stack every strong effect.

### Combat perks

Examples:

- Minor damage against undead
- Small chance to restore mana, rage, or energy
- Reduced duration of certain crowd-control effects
- Minor resistance to one damage school
- Small healing effect after killing an enemy that grants XP
- Increased threat generation
- Reduced threat generation

These need conservative values.

### Leveling perks

Examples:

- Increased quest XP
- Increased dungeon XP
- Increased rested-XP accumulation
- Reduced charge consumption
- Extra Legacy Charge from dungeon completion
- Increased XP from elite enemies

These should share a capped category so they cannot all stack.

### Utility perks

Examples:

- Reduced hearthstone cooldown
- Lower durability loss
- Faster ghost movement
- Increased mount speed in old-world zones
- Reduced repair costs
- Increased swim speed
- Slightly faster gathering

### Profession perks

Examples:

- Chance to receive an additional crafting reagent
- Reduced crafting material cost
- Increased gathering yield
- Faster gathering speed
- Small profession skill bonus
- Increased chance to discover recipes

### Group and guild perks

Examples:

- Increased recharge when completing a dungeon with guild members
- Small reputation bonus while grouped
- Faster resurrection after a wipe
- Reduced durability loss in guild groups
- Increased Legacy Charge awarded for guild objectives

These should encourage cooperation without making guild membership mandatory.

### Cosmetic perks

Examples:

- Alternate weapon glow
- Footstep particles
- Kill effect
- Dungeon-themed aura
- Class-colored visual pulse
- Idle animation effect

Cosmetic perks could use separate slots so they do not compete with gameplay effects.

## Slot affinities

Each equipment slot should accept only certain perk types.

For example:

| Slot | Appropriate perk types |
|---|---|
| Head | experience, reputation, perception |
| Shoulders | dungeon and group bonuses |
| Chest | charge capacity, durability, defensive effects |
| Back | travel and movement |
| Wrists | profession and gathering |
| Hands | crafting and weapon utility |
| Waist | consumable and inventory utility |
| Legs | stamina and travel |
| Feet | movement and exploration |
| Neck | reputation and resource regeneration |
| Rings | flexible minor perks |
| Trinkets | stronger active perks |
| Weapons | combat procs and creature-type bonuses |
| Shield/off-hand | defensive or resource perks |

This makes each slot feel distinct.

## Limited perk capacity

Do not allow one perk on every item immediately. With a full heirloom set, that would create too many simultaneous effects.

Use a shared **Legacy Capacity** system.

Example:

- Every character begins with 3 capacity.
- Major perks cost 2 capacity.
- Minor perks cost 1 capacity.
- Cosmetic perks cost no combat capacity.
- Additional capacity is unlocked through the quest chain.
- Maximum capacity might eventually reach 8 or 10.

A complete set could therefore contain many installed imprints, but only a controlled subset would be active.

Another workable model is:

- 2 combat perk slots
- 2 leveling perk slots
- 3 utility perk slots
- 1 active ability slot
- Unlimited cosmetic unlocks, with one selected visual set

This may be easier for players to understand than a numerical capacity budget.

## Active perks

Some perks could function as manually activated abilities.

Examples:

- Activate the XP enhancement for 30 minutes.
- Restore part of the Legacy Charge meter.
- Teleport to the Legacy Forge.
- Gain increased movement speed outside combat.
- Reduce durability loss for one dungeon.
- Increase reputation gain for one hour.
- Mark a dungeon as the current Legacy target.

Only one active heirloom ability should normally be equipped at a time. These abilities should have meaningful cooldowns and should not add extra combat buttons unless the effect is genuinely useful.

## Changeable loadouts

Players should be able to save perk configurations.

Example loadouts:

- **Leveling:** XP efficiency, quest bonuses, charge conservation
- **Dungeon:** boss resistance, group recharge, durability reduction
- **Gathering:** movement, gathering speed, extra materials
- **Reputation:** faction bonuses and travel utility
- **PvP:** controlled defensive and mobility perks

Loadouts should only be changeable:

- At the Legacy Forge
- In rested areas
- Outside combat
- Possibly through a limited portable item

They should not be freely switched during a boss fight.

## Perk ranks

Some perks could have multiple ranks, but rank progression should require more than repeatedly acquiring the same drop.

Example:

**Undead Bane**

- Rank I: 1% increased damage against undead
- Rank II: 2%
- Rank III: 3% and a cosmetic holy or shadow effect

Higher ranks might require:

- The original imprint
- Additional dungeon completions
- A related quest
- A crafting reagent
- A later difficulty version of the dungeon

This creates progression without depending entirely on random drops.

## Duplicate perk drops

Duplicate imprints should never be completely useless.

Duplicates could convert into:

- Legacy Charge
- Legacy Dust
- Forge currency
- Rank-up materials
- Guild contribution points

That gives repeat dungeon runs continued value.

## Character-wide or account-wide

I recommend:

- Appearance unlocks: account-wide within the realm
- Cosmetic perks: account-wide within the realm
- Basic utility perks: account-wide after acquisition
- Combat perk ranks: character-specific
- Equipped loadouts: character-specific
- Guild perks: available only while guild requirements remain satisfied

This allows alts to inherit variety without inheriting all completed power progression.

## Perks and the XP meter

The perk system can directly modify the charge mechanic.

Examples:

- **Conservation:** 10% less Legacy Charge consumed.
- **Dungeon Scholar:** dungeon XP receives a larger bonus, but quest XP receives none.
- **Questbound:** quest XP receives a larger bonus, but creature-kill XP receives none.
- **Burst Inheritance:** doubles the XP bonus but doubles charge consumption.
- **Patient Legacy:** slower recharge, larger maximum capacity.
- **Restored Lineage:** faster recharge while logged out.
- **Shared Legacy:** dungeon completion restores charge to nearby group members using heirlooms.

These create actual strategic choices instead of a universally optimal configuration.

## Important balance rule

Perks should usually modify how the system behaves rather than directly adding large amounts of character power.

Good perk design:

> Gain 15% more Legacy Charge from level-appropriate dungeon completion.

Risky perk design:

> Deal 10% more damage at all times.

The first creates a playstyle. The second simply becomes mandatory.

## Recommended first implementation

A practical first release could include:

- 24 unlockable perks
- 6 perk categories
- 6 active perk slots
- 1 active ability slot
- 3 saved loadouts
- Slot-specific compatibility
- Legacy Forge swapping
- Duplicate-imprint currency conversion
- Account-wide cosmetic unlocks
- Character-specific combat progression

This would give the complete heirloom set depth without requiring hundreds of perks at launch.

The resulting system would have four separate collectible layers:

1. **Heirloom equipment slots**
2. **Dungeon appearances**
3. **Legacy perks**
4. **Experience charge upgrades**

That is enough to make heirlooms a major gameplay system rather than permanent leveling equipment.

### Message 7: User (raw node `bbb21553-cb31-425d-bbcf-900ebf8190e3`)

Recharge methods
I think logging out should provide a specific rate, but sleeping before logging out creates a better recharge rate

### Message 8: Assistant (raw node `2f02d2fa-6818-4c5a-827a-b499133a450d`)

Yes. That creates a meaningful distinction between simply being offline and deliberately preparing the character to rest.

## Legacy Rest states

### Ordinary logout

Logging out anywhere provides the baseline recharge rate.

Proposed rate:

- **6% of maximum Legacy Charge per real-world hour**
- Empty to full in about **16 hours 40 minutes**
- Recharge is prorated continuously rather than awarded only at whole-hour intervals

A normal overnight logout would therefore restore a substantial amount, but not necessarily refill an empty meter completely.

### Sleeping logout

Sleeping in a valid bed before logging out activates **Deep Rest**.

Proposed rate:

- **12% per real-world hour**
- Empty to full in about **8 hours 20 minutes**
- Intended to refill the system during a typical overnight break

That gives the player a practical reason to return to an inn, guild hall, home, or camp before ending a session.

## Activating Deep Rest

The player should not receive the bonus merely by typing `/sleep` anywhere. They should need to interact with a location recognized by the system.

Possible valid locations:

- Inn beds
- Guild hall beds
- Player housing beds, should housing exist later
- Certain quest hubs
- Crafted camping bedrolls
- Special Legacy sanctuaries

The interaction could work like this:

1. Approach a valid bed.
2. Use the bed or select **Prepare for Rest**.
3. The character lies down or performs the sleep animation.
4. Remain undisturbed for approximately 10 seconds.
5. Receive the **Deep Rest Prepared** status.
6. Log out while that status remains active.

Moving, entering combat, casting, taking damage, or leaving the bed area cancels the preparation.

## Clear logout feedback

The system should explicitly tell the player which rate they will receive.

For example:

> **Legacy Rest: Standard**  
> Your Legacy Charge will recover at 6% per hour while offline.

Or:

> **Legacy Rest: Deep**  
> You are sleeping comfortably. Legacy Charge will recover at 12% per hour while offline.

That avoids hidden mechanics and allows the player to correct the situation before logging out.

## Why this rate structure works

A player who exhausts the meter has several options:

- Log out normally and regain part of it.
- Sleep overnight and usually regain all of it.
- Continue playing and recharge through level-appropriate dungeons or quests.
- Use an earned consumable or perk to improve recovery.

This prevents permanent access to bonus XP without imposing a multi-day lockout.

## Additional rest tiers

The system could eventually support a small number of comfort tiers:

| Rest state | Recharge rate | Empty-to-full time |
|---|---:|---:|
| Ordinary logout | 6% per hour | 16h 40m |
| Rested-area logout | 8% per hour | 12h 30m |
| Sleeping in a valid bed | 12% per hour | 8h 20m |
| Enhanced guild or personal bed | 14% per hour | 7h 10m |

I would cap the best possible offline rate around **14–15% per hour**. Anything substantially faster would make the meter irrelevant between ordinary play sessions.

The rested-area tier is optional. A simpler system could use only two states: **offline** and **sleeping**.

## Sleeping perks

Acquired perks could alter this system without replacing the decision to sleep.

Examples:

- **Well Rested:** Deep Rest recovery increased by 15%.
- **Traveler’s Rest:** Bedrolls provide the same recharge as inn beds.
- **Light Sleeper:** Ordinary offline recovery increased from 6% to 7%.
- **Long Slumber:** Deep Rest has a larger maximum offline recovery bonus.
- **Dream of Adventure:** Sleeping restores a small amount of rested XP in addition to Legacy Charge.
- **Guild Comfort:** Sleeping in a guild facility adds a modest recharge bonus.

These should be percentage modifiers applied to the base rates, with a hard overall cap.

## Bedrolls

A crafted bedroll would be particularly useful. It could allow sleep preparation outside an inn, but with restrictions:

- Must be outside combat
- Cannot be used inside dungeons or battlegrounds
- Requires a safe outdoor area
- Takes 20–30 seconds to deploy
- Provides a slightly weaker rate than a real bed
- May have limited durability or charges

For example, a bedroll might provide **10% per hour**, between a rested-area logout and a proper bed.

That creates opportunities for Tailoring, Leatherworking, or a custom survival profession system.

## Recommended final rule

Use this as the initial implementation:

- Normal offline recharge: **6% per hour**
- Sleeping recharge: **12% per hour**
- Sleep requires a valid bed interaction and a short preparation period
- Recharge is calculated from the logout timestamp when the character next logs in
- Charge cannot exceed its current maximum
- The logout screen or chat message clearly displays the active recharge rate
- Dungeons and quests remain available as active recharge methods
- Later perks can improve recovery, subject to a hard cap

This turns sleeping into an actual preparation decision instead of another passive rested-zone bonus.

### Message 9: User (raw node `bbb21c1d-0f1b-4317-82fb-139bcaaddc49`)

Maybe the completion of dungeons and quests could give a partial recharge

### Message 10: Assistant (raw node `8d4350ee-ba11-47a9-b9e5-e4157212e30c`)

Yes. That gives the player an **active recovery path** instead of making logout the only practical answer.

The key is that quest and dungeon recharge should extend the heirloom’s active period, not make the meter permanently self-sustaining.

## Recommended recharge values

### Quests

- Standard level-appropriate quest: **1%**
- Elite or group quest: **2%**
- Major quest-chain finale: **3%**
- Dungeon quest: **3–4%**

A regular quest should restore only a small amount because players complete many of them while leveling.

### Dungeons

- Level-appropriate dungeon completion: **8%**
- First-ever completion of that dungeon: additional **4%**
- Heroic dungeon completion: **10%**
- Optional full-clear bonus: additional **2%**

A first complete run could therefore restore approximately **12%**, while repeat runs restore around **8%**.

## Completion requirements

Dungeon recharge should require more than killing the final boss after skipping most of the instance.

A completion should require:

- The final boss defeated
- A minimum percentage of required bosses defeated
- The player present for a meaningful portion of the run
- The dungeon being appropriate for the character’s level

This prevents players from entering immediately before the last boss purely for charge.

## Quest restrictions

Recharge should only be awarded when:

- The quest is green difficulty or higher
- The quest has not already awarded Legacy Charge
- The quest is not a trivial repeatable
- The player receives normal quest credit

Ordinary repeatable quests should either provide no recharge or provide it only once per day.

Unique quest IDs make this relatively easy to track. Each quest should only grant its Legacy recharge reward once per character.

## Net-charge behavior

The recharge should occur **after** the XP reward and its charge consumption are calculated.

For example:

- Quest awards 10,000 normal XP
- Heirloom grants 2,500 bonus XP
- Meter consumes the equivalent of 2,500 bonus XP
- Quest completion then restores 1% charge

This ensures the recharge is a reward for completing content rather than a way to avoid paying the charge cost.

A dungeon might consume 10–15% of the meter from kills and quests during the run, then restore 8% when completed. The player still loses some charge overall, but the dungeon substantially extends the meter’s lifespan.

That feels better than either extreme:

- The system does not run out immediately during active play.
- The player cannot maintain the XP bonus forever by repeating content.

## First-completion rewards

The initial completion of each dungeon should matter more.

A first completion could grant:

- Additional Legacy Charge
- Access to that dungeon’s appearance collection
- A chance at a dungeon-themed perk
- Progress toward a full collection reward
- A new Legacy Forge cosmetic

That makes exploring every dungeon more valuable than repeatedly farming the shortest one.

## Diminishing returns for repeated dungeons

Repeated runs should still recharge the meter, but farming the same instance continuously should gradually become less efficient.

Example:

| Completion that day | Recharge |
|---|---:|
| First run | 8% |
| Second run | 6% |
| Third run | 4% |
| Additional runs | 2% |

The reduction could apply per dungeon rather than across all dungeons. Running a different dungeon would restore the normal amount.

This encourages variety without imposing a hard daily limit.

## Perks that modify active recharge

The acquired perk system could offer specialized recharge options:

- **Questbound:** quests restore 50% more charge, but dungeons restore less.
- **Dungeon Delver:** dungeon completion restores an additional 3%.
- **Thorough Explorer:** full dungeon clears provide increased recharge.
- **Unfinished Business:** completing a quest-chain finale restores an additional 2%.
- **Shared Momentum:** completing a dungeon with guild members provides a small group recharge bonus.
- **Conservation:** reduces charge consumption rather than increasing recharge.

These should create different leveling strategies rather than one universally superior setup.

## Recommended initial model

Use these starting values:

- Normal offline recovery: **6% per hour**
- Sleeping recovery: **12% per hour**
- Standard quest: **1%**
- Elite or major quest: **2–3%**
- Dungeon quest: **3%**
- Dungeon completion: **8%**
- First-ever dungeon completion bonus: **4%**
- Repeat-run diminishing returns
- No charge from grey quests or trivial dungeons

This creates three complementary recovery methods:

- **Time:** ordinary offline recharge
- **Preparation:** improved sleeping recharge
- **Activity:** partial recharge through meaningful progression

The result is not simply an XP boost with a cooldown. It becomes a resource the player can preserve, replenish, and build a playstyle around.

### Message 11: User (raw node `bbb217d1-d3a6-4ab4-b5f0-2c73c376e44f`)

Not every peice should give exp, but every piece should be about a blue equivalent

### Message 12: Assistant (raw node `0ba7a84a-774e-47dc-8646-8251e90793b8`)

That is the cleaner balance model.

## Equipment power

Every heirloom piece should scale to approximately a **level-appropriate rare-quality blue item**. The item should remain dependable while leveling, but it should not automatically become epic, heroic, or raid-quality equipment.

“Blue equivalent” should include the item’s entire power budget:

- Base armor or weapon damage
- Primary attributes
- Stamina
- Secondary stats
- Combat perks or procs

A piece with a strong combat perk should have slightly fewer raw stats so its total value still remains near blue quality. Cosmetic and convenience perks would not need to consume much of the combat-stat budget.

At maximum level, the default heirlooms should probably stop around **pre-raid blue quality**. A separate endgame quest line could upgrade them further without granting automatic raid gear.

## Experience-bearing pieces

Only selected pieces should interact with the XP charge system. A reasonable initial structure would be:

| Slot | XP bonus |
|---|---:|
| Head | 5% |
| Shoulders | 5% |
| Chest | 5% |
| Back | 5% |
| One designated ring or trinket | 5% |
| **Maximum** | **25%** |

All five would draw from the same shared Legacy Charge meter.

The exact slots can change, but keeping XP on four or five designated pieces prevents a sixteen-slot set from creating absurd stacking.

## Non-XP heirloom pieces

The remaining slots would still be worthwhile because they provide:

- Blue-equivalent scaling stats
- Appearance collection access
- Changeable perk sockets
- Charge-capacity increases
- Recharge-efficiency perks
- Profession or travel utilities
- Role-specific stat profiles
- Set-completion progression

For example:

| Slot | Primary heirloom purpose |
|---|---|
| Neck | Reputation or resource perks |
| Wrists | Gathering or profession perks |
| Hands | Crafting and weapon-utility perks |
| Waist | Consumable or inventory effects |
| Legs | Defensive or travel perks |
| Feet | Movement and exploration |
| Rings | Flexible minor perks |
| Trinkets | Strong active abilities |
| Weapons | Combat procs and dungeon-earned appearances |
| Off-hand/shield | Defensive and resource effects |

## Full-set reward

A complete heirloom set should not increase the XP bonus beyond its established cap.

Instead, completing the set could unlock:

- An additional perk loadout
- One extra utility-perk slot
- A unique appearance or aura
- Faster appearance switching
- Increased maximum Legacy Charge
- Access to the final acquisition quest
- A title or account-wide cosmetic reward

This makes collecting every slot worthwhile without turning the full set into an XP requirement.

## Relationship to dungeon drops

A blue-quality heirloom and a blue dungeon drop can coexist if they differ in purpose.

The heirloom offers:

- Reliable scaling
- Custom appearances
- Changeable perks
- XP functionality on selected slots

The dungeon item may offer:

- Better stat distribution
- A specialized proc
- A socket
- Higher armor or weapon damage
- Immediate superiority for a particular build

The player can equip the dungeon item for better performance while still permanently learning its appearance for the corresponding heirloom.

The design rule should be:

> **Every heirloom is approximately blue-quality equipment, but only designated Heritage pieces provide bonus experience. The remaining Legacy pieces derive their value from customization, perks, appearances, and utility.**
## Recovered fenced artifacts, ordered

No fenced blocks; narrative artifacts above and source archive are the evidence.
