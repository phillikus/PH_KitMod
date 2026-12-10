# PH Kit Mod

PH Kit Mod adds new character kits to _Baldur's Gate: Enhanced Edition_, _Baldur's Gate II: Enhanced Edition_, _Icewind Dale: Enhanced Edition_, and _Enhanced Edition Trilogy_ (EET).

The kits are designed around distinct combat styles, abilities, and battlefield roles. Each kit is offered as a separate WeiDU component.

## Requirements

- BG:EE, BG2:EE, IWDEE, or EET
- [WeiDU](https://weidu.org/)
- Chronomancer requires [EEex](https://github.com/Bubb13/EEex)

## Installation

1. Download or clone this repository.
2. Place the `PH_KitMod` folder in your game directory.
3. Run `Setup-PH_KitMod.exe`.
4. Select the kits you want to install.

## Kits

### Riftblade

Riftblade:

The Riftblade is a warrior who has mastered the manipulation of planar energies, drawing upon the forces that flow between worlds. The Riftblade can tear open brief passages through reality to cross distances in an instant, imbue `<PRO_HISHER>` weapons with dimensional power, and unleash rifts that banish enemies beyond the mortal plane.
Their growing attunement to other worlds also grants `<PRO_HIMHER>` supernatural protection against creatures beyond the Material Plane.

Though the Riftblade wields extraordinary powers, `<PRO_HESHE>` remains a warrior first and foremost, relying on martial skill and mastery of dimensional forces rather than spellcasting.

Advantages:
- 1st level: May use Rift Step once per day, gaining an additional use at level 3 and every 3 levels thereafter.

Rift Step:
The Riftblade briefly tears open the fabric of space and steps through the resulting rift, instantly appearing at a selected location.

- 2nd level: May use Rift Strike once per day, gaining an additional use every 4 levels thereafter.

Rift Strike:
The Riftblade channels unstable dimensional energy into `<PRO_HISHER>` weapon, preparing a devastating strike that tears at the target's connection to reality.
The next successful melee attack deals additional magic damage. The target must save vs. Breath or suffer a dimensional disruption, reducing its movement speed for 2 rounds.
The damage and slow effect improve as the Riftblade gains experience:
- 2nd level: 1d8 magic damage, 20% movement speed reduction
- 5th level: 2d8 magic damage, 30% movement speed reduction
- 10th level: 3d8 magic damage, 40% movement speed reduction, save penalty increases to -2
- 15th level: 4d8 magic damage, 50% movement speed reduction
- 20th level: 5d8 magic damage, 60% movement speed reduction, save penalty increases to -4

- 4th level: Gains the Planar Ward passive ability.

Planar Ward:
The Riftblade's growing attunement to the planes grants `<PRO_HIMHER>` supernatural protection against creatures from other planes of existence. The Riftblade gains a +2 bonus to Armor Class and all saving throws when attacked by these creatures.
This protection expands as `<PRO_HESHE>` gains experience:
- Elemental Attunement (4th level): Elementals, Mephits, Salamandars and Genies
- Infernal Attunement (8th level): Imps and Demons
- Celestial Attunement (12th level): Planetars, Solars and Devas
- Astral Attunement (16th level): Githyanki

The protection from previously attained attunements is retained.

- 15th level: Gains the Dimensional Anchor passive ability.

Dimensional Anchor:
The Riftblade binds `<PRO_HISHER>` essence to the material plane, resisting forces that would tear `<PRO_HIMHER>` away. The Riftblade is permanently immune to involuntary teleportation and dimensional displacement, Maze, and Imprisonment.

- High-Level Abilities: May learn the Mass Rift Strike, Rift Rend and Eternal Rift high level abilities.

Mass Rift Strike:
The Riftblade unleashes a surge of dimensional energy, tearing at the fabric of reality around `<PRO_HIMHER>` and disrupting all nearby enemies.
All enemies within 15 feet suffer the current effects of Rift Strike.

This ability may be selected up to 3 times.

Rift Rend:
The Riftblade delivers a devastating melee strike with `<PRO_HISHER>` next successful melee attack. Struck target is trapped in a dimensional labyrinth for several rounds as per the Maze spell.
This effect bypasses weapon protection spells such as Protection From Magical Weapons (requires EEex).

Requires: Mass Rift Strike.
This ability may be selected up to 3 times.

Eternal Rift:
The Riftblade delivers a final strike with `<PRO_HISHER>` next successful melee attack. Struck target is permanetly trapped in an eternal prison beyond the boundaries of the material plane as per the Imprisonment spell.
This effect bypasses weapon protection spells such as Protection From Magical Weapons (requires EEex).

Requires: Rift Rend.

Disadvantages:
- d8 hit dice.
- May not learn the Power Attack, Critical Strike and Smite high level abilities.

<!-- Screenshot: Riftblade abilities and combat -->

---

### Runemaster

Runemaster:

The Runemaster is a fighter who has mastered the ancient art of runecraft, inscribing powerful magical symbols that influence the battlefield and empower those who fight within their presence.
Through five distinct runic inscriptions, the Runemaster can strengthen allies, protect his companions, devastate enemies, reveal hidden threats and disrupt hostile magic.

The Runemaster is a versatile frontline fighter whose strength lies in preparation, positioning and adaptability rather than exceptional raw damage.

Advantages:
- 1st level: May use the Rune Carving ability twice per day, gaining an additional use at level 4 and every 4 levels thereafter.

Rune Carving:
The Runemaster inscribes a magical rune at a selected location, creating a stationary magical field with a 10ft radius that affects creatures within its area.
As the Runemaster gains experience, `<PRO_HISHER>` runes become more powerful and he learns to craft additional runes:

Rune of Warding:
The Runemaster inscribes a protective symbol that surrounds nearby allies with an aura of magical protection, keeping them safe from harm.
Allies within the rune gain the following benefits:
- 1st level: +3 bonus to AC, +1 bonus to all saving throws.
- 9th level: +4 bonus to AC, +2 bonus to all saving throws, +5% physical damage resistance.
- 18th level: +5 bonus to AC, +2 bonus to all saving throws, +10% physical damage resistance.

Rune of Might:
The Runemaster inscribes a symbol of strength and martial prowess, empowering nearby allies and improving their ability to strike their enemies.
Allies within the rune gain the following benefits:
- 1st level: +2 bonus to THAC0 and physical damage.
- 9th level: +3 bonus to THAC0 and physical damage, +5% critical hit chance.
- 18th level: +4 bonus to THAC0 and physical damage, +10% critical hit chance.

Rune of Ruin (available from level 6):
The Runemaster inscribes a destructive symbol that releases repeated pulses of magical energy, damaging and weakening enemies caught within its influence.
Hostile creatures within the rune suffer the following effects:
- 6th level: 2d6 magical damage per round.
- 9th level: 3d6 magical damage per round, -20% movement speed.
- 18th level: 4d6 magical damage per round, -30% movement speed.

Rune of Revelation (available from level 9):
The Runemaster inscribes an ancient symbol of perception, allowing nearby allies to detect hidden threats and protecting them against supernatural ambushes.
This rune affects both allies and hostile creatures:
- 9th level: Hostile creatures are revealed, allies gain increased vision range.
- 18th level: Allies are additionally immune to backstab.

Rune of Nullification (available from level 12):
The Runemaster inscribes a powerful anti-magic symbol that protects nearby allies from hostile magic.
Allies within the rune gain the following benefits:
- 12th level: +3 bonus to saving throws vs spell, +15% magic resistance.
- 18th level: +4 bonus to saving throws vs spell, +30% magic resistance, +20% magic damage resistance.

Each rune stays on the battlefield for 5 rounds.

- 10th level: The Runemaster's growing mastery allows `<PRO_HIMHER>` to inscribe runes of greater potency. Their symbols now radiate power far beyond their carved boundaries, expanding the reach of all runes from 10 to 15 feet.
- 15th level: Gain the Runic Resonance passive ability.

Runic Resonance:
The Runemaster has learned to channel the power of `<PRO_HISHER>` runes directly into `<PRO_HISHER>` body and weapons.
While standing within the area of `<PRO_HISHER>` runes, `<PRO_HESHE>` gains additional personal benefits according to the inscribed rune.

These effects only benefit the Runemaster and do not affect nearby allies:

Rune of Warding:
- +20% bonus to elemental resistances, +2 bonus to Constitution

Rune of Might:
- +1/2 bonus to APR, immunity to fear, +2 bonus to Strength

Rune of Revelation:
- instantly cast True Sight (only once per rune).

Rune of Nullification:
- instantly cast Globe of Invulnerability and Spell Immunity: Abjuration (only once per rune).

Disadvantages:
- May only achieve Mastery (3 points) in weapons.
- Cannot use longbows, shortbows, or crossbows.

<!-- Screenshot: Runemaster runes in combat -->

---

### Doomblade
Doomblade:

The Doomblade is a warrior who embraces ruinous aggression, sacrificing resilience and fortune for devastating melee power. Each strike lands with unnatural force, but the Doomblade’s reckless style leaves `<PRO_HIMHER>` exposed to every misstep.

Advantages:
- Gains increasing bonus to physical melee damage as levels increase:
1st level: +15%
6th level: +30%
11th level: +45%
16th level: +60%

- 2nd level: May use the Mark of Death ability once per day, gaining an additional use every 5 levels thereafter.

Mark of Death:
The Doomblade singles out a victim and condemns it to death. Through a ruthless display of martial precision, `<PRO_HESHE>` weakens the target's defenses, saps its ability to flee, and exposes it to a killing blow. Once marked, the victim can run—but cannot easily escape its executioner.
For the next 3 rounds, the marked target moves 30% slower and suffers a -3 penalty to THAC0 and AC.
Additionally, the marked target can be seen within the fog of war and cannot turn invisible for the duration.

- 6th level: Marked target suffers a -2 penalty to saving throws vs. death.
- 10th level: There is a 15% chance to briefly stun marked targets with each successful melee attack.
- 14th level: There is a 5% chance to extend the Mark of Death by another 3 rounds with each successful melee attack.

- 15th level: May use the Execution Blow ability once per day.

Execution Blow:
The Doomblade delivers a devastating, precisely aimed strike intended to end its prey's life in a single blow. The next successful melee attack becomes an automatic critical hit and knocks the target unconscious for 1 round (no save).
If the target is affected by Mark of Death, it must additionally save vs. death at a -2 penalty or die instantly.

Disadvantages:
- May not use shields.
- d8 hit dice.
- Suffers a -1 penalty to luck.
- Suffers a -2 penalty to saving throws vs. spells.
- Alignment restricted to non-good.

<!-- Screenshot: Doomblade Mark of Death and Execution Blow -->

---

### Skullbreaker
Skullbreaker:

The Skullbreaker is a brutal warrior trained to disable foes with blunt and spiked weapons. Each weapon in their arsenal delivers a distinct crippling effect, allowing the Skullbreaker to adapt to changing battles with crushing precision.

Advantages:
- Each time you hit an opponent with a blunt weapon, there is a 15% chance to apply an additional effect depending on the type of the equipped weapon:
  - Clubs: frighten the target for half a round
  - Maces: apply a -3 penalty to AC for 2 rounds
  - Flails/Morning Stars: cause a bleeding wound that continously deals damage over the next 3 rounds
  - War Hammers: briefly stun the target
  - Slings: briefly slow the target

Each effect may only be applied once per round to a single target and multiple applications of the same effect do not stack.
However, different effects may be applied at the same time.

NOTE: Due to an engine limitation, the mentioned effects will always apply to BOTH main and offhand weapon.
This means there is a chance that the off-hand effect applies to the main-hand and vice versa if two different weapon types are equipped.

- 2nd level: May use the Shockwave ability once per day, gaining an additional use every 4 levels thereafter.

Shockwave:
All enemies within 15 feet are pushed back and stunned for half a round. Huge creatures are immune to the knockback effect.

- 10th level: Become immune to stun and knockback effects.
- 15th level: May use the Crushing Victory ability once per day.

Crushing Victory:
With every ounce of strength committed to a relentless assault, the Skullbreaker strikes with enough force to splinter shields and crush armor.
All crushing damage you deal within the next 5 rounds is doubled.
Become winded after Crushing Victory ends, suffering a -2 penalty to AC and THAC0 as well as becoming fatigued.

Disadvantages:
- May only achieve Mastery (3 pips) in 1-handed blunt weapons and slings, all other weapons can only achieve proficiency (1 point).

<!-- Screenshot: Skullbreaker crowd control -->

---

### Shocktrooper
Shocktrooper:

Shocktroopers are elite assault warriors trained to break enemy lines through sudden, overwhelming violence.
Rather than engaging in prolonged duels, they specialize in delivering devastating opening strikes that leave opponents stunned and vulnerable before moving on to the next target.

Their brutal combat doctrine emphasizes momentum, aggression, and rapid target acquisition. However, such explosive techniques place tremendous strain on the body, and even the most seasoned Shocktrooper must eventually contend with exhaustion.

Advantages:
- 1st level: Gains the Opening Strike and Combat Exhaustion passive abilities.

Opening Strike:
The first successful melee attack at the start of combat has the following cumulative effects:
1st level: +10 bonus damage, target suffers a -2 penalty to AC and THAC0 for 3 rounds.
6th level: +15 bonus damage, the Shocktrooper gains +1/2 attacks per round for the next 3 rounds.
11th level: +20 bonus damage, target must save vs. death or be stunned for 1 round.
16th level: +25 bonus damage, target must save vs. death at a -2 penalty or be stunned for 1 round.
21th level: +40 bonus damage, target suffers a 25% reduction in physical damage resistance for 3 rounds.

Additionally, the Shocktrooper moves 30% faster until `<PRO_HISHER>` Opening Strike lands.
Opening Strike recharges after spending 3 consecutive rounds outside of combat.

Combat Exhaustion:
Prolonged battles strain the Shocktrooper. After 5 rounds of continuous combat, the Shocktrooper suffers a -2 penalty to AC, THAC0, saving throws and damage.
After 10 rounds of continuous combat, these penalties increase to -4.

All penalties are removed after spending 3 consecutive rounds outside of combat.

- 10th level: Gains the Unstoppable Assault passive ability.

Unstoppable Assault:
The Shocktrooper relentlessly pursues `<PRO_HISHER>` target and is immune to fear, stun and confusion for 2 rounds after performing an Opening Strike.

- 12th level: May use the Shock Assault ability once per day, gaining an additional use every 4 levels thereafter.

Shock Assault:
The Shocktrooper unleashes a second, overwhelming opening strike, forcing `<PRO_HISHER>` body beyond its normal limits.
Instantly regain your Opening Strike and lose all penalties of Combat Exhaustion.

Disadvantages:
- May not use shields
- Alignment restricted to any lawful

<!-- Screenshot: Shocktrooper opening a fight -->

---

### Stormlord
Stormlord:

Stormlords are warriors who draw power from the raw force of thunder and lightning. They are bound not to morality, but to the storm itself—unpredictable, relentless, and absolute. Some serve righteous gods of sky and justice, others darker powers of destruction, and some none at all, embracing the storm as a force beyond good and evil. Clad in heavy armor and wielding two-handed weapons, Storm Lords channel lightning through their blows and command storm magic in battle.

Advantages:
- +20% resistance to electrical damage. Gains an additional 10% every four levels, up to 50% at level 17
- May memorize a small selection of storm spells:
Shocking Grasp, Lightning Bolt, Call Lightning, Storm Shell (IWD), Static Charge (IWD), Chain Lightning

- 2nd level: May use the Thunderous Smite ability once per day, gaining an additional use every 4 levels thereafter.

Thunderous Smite:
Stormlords are able to channel the power of lightning into their weapons. Successful melee attacks call down a bolt of lightning onto the target, dealing 2d8 electrical damage (save vs. death for half).
The same target may only be affected once per round. This ability lasts for 2 rounds + 1 round for every 2 additional levels of the caster up to a maximum of 10 rounds at level 18.

- 6th level: Thunderous Smite damage increased to 3d8, target must save vs. death or be slowed for 1 round.
- 8th level: May use the Thunderclap ability once per day, gaining an additional use at level 12 and 16.

Thunderclap:
The Stormlord unleashes a deafening burst of thunder, disorienting nearby enemies and hindering their movement.
All enemies within 15 feet are deafened and move 50% slower for 3 rounds. If they fail a saving throw vs. breath they are also knocked unconscious for 1 round.

- 10th level: Thunderous Smite damage increased to 4d8, target must save vs. death or be stunned for half a round.
- 12th level: Thunderclap save penalty increases to -2.
- 14th level: Targets hit by Thunderous Smite must save vs. death at a -2 penalty or be stunned for half a round.
- 16th level: Thunderclap save penalty increases to -4.
- 18th level: Thunderous Smite damage increased to 5d8.

- gain the Wrath of the Storm High Level Ability, replacing the Summon (Fallen) Deva ability.

Wrath of the Storm:
The Stormlord invokes the Wrath of the Storm, unleashing divine lightning upon all nearby enemies and summoning a torrential downpour. Instantly strike every hostile creature within a 60-foot radius with Thunderous Smite. One additional bolt is called down upon all affected opponents after 1 round.~

Disadvantages:
- d8 HD
- may not use Turn Undead, Lay on Hands, Detect Evil and Protection From Evil
- alignment restricted to Lawful Evil and Lawful Neutral

<!-- Screenshot: Stormlord using storm abilities -->

---

### Astral Vanguard
Astral Vanguard:

Astral Vanguards are warriors attuned to the stars and the currents of the Astral Plane. They bend space, guide their allies by celestial light and hinder their enemies with astral force. Rather than relying on overwhelming offense, they shape the battlefield and create openings for their companions.

Advantages:
- 1st level: May use Astral Mark once per day, gaining an additional use every 4 levels thereafter.

Astral Mark:
The Astral Vanguard traces a sigil of starlight across a foe's fate, laying bare their weaknesses in the cold brilliance of the stars.
Mark an enemy for 3 rounds, giving them a -3 penalty to THAC0 and AC.
Additionally, the marked target can be seen within the fog of war and cannot turn invisible for the duration.

- 3rd level: Gains the Celestial Guidance passive ability.

Celestial Guidance:
The Astral Vanguard reads the constellations and aligns nearby allies with their celestial pattern. Starlight gathers around them, guiding each movement and turning aside dangers before they can take hold.
Allies within 20 feet gain a +1 bonus to all saving throws and +15% magic resistance. These bonuses are doubled at level 15.

- 5th level: May use Celestial Intervention once per day, gaining an additional use every 5 levels thereafter.

Celestial Intervention:
With a gesture, the Astral Vanguard folds the space between two points beneath a veil of starlight.
The Vanguard and an endangered ally instantly swap positions. Additionally, target ally is cloaked in the starless dark and turns invisible for 2 rounds.

- 8th level: May use Gravity Well once per day, gaining an additional use every 6 levels thereafter.

Gravity Well:
The Astral Vanguard bends the Astral Plane around a point, drawing the weight of the stars down upon the battlefield. Foes caught in its pull struggle to move, and the crushing force clings to them briefly even after they escape its reach.
Create a 15-foot radius field of increased gravity that lasts for 5 rounds. Enemies within it have their movement speed halved.

- 14th level: Gravity Well reduces enemy movement speed to 30%.

- May learn to cast the Black Blade of Disaster spell as high level ability, replacing War Cry.

Disadvantages:
- alignment restricted to Lawful Good
- may not use Cure Disease and Turn Undead
- may not use missile weapons (bows, crossbows, slings, darts)

<!-- Screenshot: Astral Vanguard support abilities -->

---

### Voidstalker
Voidstalker:

A supernatural assassin who combines conventional thievery with powers drawn from the void. Voidstalkers channel this energy into their ambushes, striking through magical defenses that stop ordinary assassination techniques.

Advantages:
- 1st level: Gains the Unbound Instinct and Netherstrike passive abilities.

Unbound Instinct:
The Voidstalker's exposure to the void sharpens `<PRO_HISHER>` reflexes and allows `<PRO_HIMHER>` to anticipate attacks before they happen.
The Voidstalker gains a permanent +1 bonus to THAC0 and AC.

Netherstrike:
Rather than striking at their victim's body, Voidstalkers tear open a fleeting rift into the emptiness between planes, allowing tendrils of void energy to surge through their weapon and into the target.

Instead of a traditional backstab multiplier, attacks made while invisible deal additional magical damage, regardless of the target's backstab immunity or the attacker's position.
1st level: +2d6
5th level: +4d6
10th level: +6d8
15th level: +8d8
20th level: +10d8
25th level: +12d10
30th level: +14d10
35th level: +16d10
40th level: +18d10

This damage bypasses weapon protection spells such as Protection From Magical Weapons (requires EEex).

- 5th level: May use the Void Step ability once per day, gaining an additional use every 4 levels thereafter.

Void Step:
The Voidstalker momentarily abandons the material world, disappearing into the void before emerging at a new location, unseen and ready to strike.
The Voidstalker teleports a short distance away and becomes invisible for 1 round. Additionally, `<PRO_HESHE>` is under the effect of Non-Detection.

- 8th level: May use the Void Prison ability once per day, gaining an additional use every 6 levels thereafter.

Void Prison:
The Voidstalker tears open a dimensional rift around a creature, enclosing it within a sphere of condensed void energy.
For 1 turn, the target is enclosed in an invulnerable globe of shimmering force if they fail a saving throw vs. spells at a -2 penalty (allies don't get a save).
Hence, the creature caught inside the globe is completely safe from all attacks, but at the same time completely unable to affect the outside world.

- 10th level: Unbound Instinct Bonus increases to +2 THAC0 and AC.
- 20th level: Unbound Instinct Bonus increases to +3 THAC0 and AC.

- May learn the Void Execution, Mass Void Prison and Netherform HLAs.

Void Execution:
The Voidstalker briefly opens themselves fully to the power of the void, allowing them to channel destructive dimensional energy through every weapon strike.
Every strike within the next round applies the effects of Netherstrike.

Mass Void Prison:
The Voidstalker tears open dimensional rifts around all enemies in the targeted area, enclosing each of them within a sphere of condensed void energy.
Each enemy within a 15 feet area must save vs. spells at a -4 penalty or be enclosed in a Void Prison for 1 turn.

Allies are not affected.

Nether Form:
The Voidstalker abandons their physical form and partially transcends the boundaries of the material plane, becoming a manifestation of the emptiness between worlds. In this ethereal state, `<PRO_HISHER>` body is infused with the energies of the nether, granting them supernatural resilience and freedom from the limitations of mortal flesh.
For the next 5 rounds, all physical attacks directed against the Voidstalker only deal 50% of their normal damage. During this time, `<PRO_HESHE>` is also under the effects of Improved Invisibility and cannot be directly targeted by spells.

Disadvantages:
- Does not gain a backstab multiplier.
- May only distribute 20 skill points per level (40 at level 1) among thieving skills.
- May not learn the Assassination HLA.
- May not use Set Snare ability, may not learn the Set Spike Trap, Set Exploding Trap, Set Time Trap HLAs.
- Alignment restricted to non-good.

<!-- Screenshot: Voidstalker ambush and Void Prison -->

---

### Chronomancer
Chronomancer:

Chronomancers are rare students of temporal magic who study the hidden currents of time rather than the traditional schools of arcane power. Through dangerous experimentation they learn to briefly overlap past, present, and future, allowing them to draw magical effects from moments that have not yet occurred. While feared for their ability to bend the natural order of causality, Chronomancers are often physically and spiritually detached from reality, making them more vulnerable to hostile magic.

Advantages:
- +1 bonus to casting speed.
- May cast the Temporal Slip spell once every 3 rounds.

Temporal Slip:
By briefly synchronizing with an unrealized future, the Chronomancer may cast any memorized spell instantly without casting time. This ignores the 1 spell per round limit, allowing `<PRO_HIMHER>` to chain two spells together.
The spell slot will be consumed normally.

- 5th level: May use the Temporal Displacement ability once per day, gaining an additional use at level 10 and 15.

Temporal Displacement:
The Chronomancer slips beyond the present moment, moving freely while the world around them stands frozen in time. For a brief instant, distance and danger lose their meaning as they reposition beyond the reach of enemies.
While displaced, the Chronomancer cannot attack, cast spells, or use items. When time resumes its natural flow, they emerge at their new position, leaving their foes none the wiser until it is too late.

- 7th level: May use Temporal Slip once every 2 rounds.

- 9th level: May use the Temporal Field ability once per day, gaining an additional use at levels 13 and 17.

Temporal Field:
The Chronomancer bends the flow of time within a localized area, creating a warped field where seconds stretch and compress unevenly. Within this distorted pocket of reality, allies move with unnatural speed and clarity, while enemies struggle through sluggish, delayed motion as if every action must push through thickened time itself.
Though the effect is brief, it is decisive—turning moments of chaos into orchestrated advantage. Blades strike sooner, spells land faster, and hostile reactions arrive too late to matter. When the field collapses, time resumes its natural flow, often leaving only the aftermath of a battle already decided.
For the next 5 rounds, all allies around the caster are hasted, while all enemies are slowed unless they make a save vs. spell at a -4 penalty.

- 13th level: May use Temporal Slip every round.

Disadvantages:
- Cannot specialize in a wizard school and does not gain additional spell slots.
- Repeated manipulation of time has destabilized the Chronomancer's personal timeline, reducing their ability to resist hostile spells. `<PRO_HESHE>` suffers a permanent -2 penalty to saving throws vs. spells.

<!-- Screenshot: Chronomancer using Temporal Field -->

---

## Compatibility

All active kit components support BG:EE, BG2:EE, IWDEE, and EET. Some abilities use optional engine features or EEex for effects not available in every implementation. Chronomancer explicitly requires EEex.

## License

© 2026 Phillikus - All Rights Reserved

This mod and all its contents may not be copied, modified, distributed, or used in any form without explicit permission from the author.

## Credits

Created by [phillikus](https://github.com/phillikus).
