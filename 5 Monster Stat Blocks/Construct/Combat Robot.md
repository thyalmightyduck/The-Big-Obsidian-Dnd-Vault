---
In Progress:
  - Game Ready
tags:
  - Monster
  - Construct
  - CR6
  - QftIS
picture: Combat Robot BGR PNG.png
---
# Quests from the Infinite Staircase (QftIS):
___
## Combat Robot
*Medium Construct, typically Lawful Neutral*
___
- **[[Armor Class]]** 15 (natural armor)
- **[[Hit Point|Hit Points]]** 112 (15d8 + 45)
- **[[Speed]]** 40 ft.
- **[[Initiative]]** +2 (12)
___

|STR|DEX|CON|INT|WIS|CHA|
|:---:|:---:|:---:|:---:|:---:|:---:|
|20 (+5)|14 (+2)|17 (+3)|10 (+0)|15 (+2)|10 (+0)|
___
- **[[Saving Throw|Saving Throws]]** Con +6, Cha +3
- **[[Skill|Skills]]** [[Athletics]] +8, [[Intimidation]] +6, [[Perception]] +5
- **Damage Resistances** Acid, Fire
- **Immunities** Cold, Poison; [[Exhaustion]], [[Poisoned]]
- **Senses** [[Darkvision]] 120 ft., [[Passive Perception]] 15, Passive Insight 12, Passive Stealth 12
- **Languages** [[Common]] plus the languages spoken by its creator
- **Challenge** 6 (XP 2,300; PB +3)
- **[[Proficiency Bonus]]** +3
___
### Traits
***Lightning Overload.*** When the robot takes lightning damage, it must succeed on a DC 10 Constitution [[saving throw]] or have the [[Stunned|stunned condition]] until the start of its next turn.  

### Actions
***Multiattack.*** The robot makes two Tentacle attacks or three Laser Beam attacks.  

***Tentacle.*** *Melee Weapon Attack:*  +8 to hit, reach 10 ft., one target. *Hit:* 10 (1d10 + 5) bludgeoning damage. If the target is a Medium or smaller creature, it has the [[Grappled|grappled condition]] (escape DC 16). While [[grappled]], the target also has the [[Restrained|restrained condition]]. The robot has two tentacles, each of which can [[Grapple Action|grapple]] one target.  

***Laser Beam.*** *Ranged Weapon Attack:*  +5 to hit, range 120 ft., one target. *Hit:* 16 (4d6 + 2) radiant damage.  

***Grenade Launcher (Recharge 5–6).*** The robot fires a grenade at a point it can see within 120 feet of itself. The grenade explodes in a 20-foot-radius [[sphere]] centered on that point, creating one of the following effects (robot's choice):  
- **Concussion Grenade.** Each creature in the [[sphere]] must make a DC 15 Dexterity [[saving throw]], taking 21 (6d6) force damage on a failed save or half as much damage on a successful one.
- **Sleep Grenade.** Each creature in the [[sphere]] must succeed on a DC 15 Constitution [[saving throw]] or have the [[Unconscious|unconscious condition]] for 1 hour. The condition ends on a creature early if the creature takes damage or if another creature uses an [[action]] to shake it awake.

### [[Bonus Action|Bonus Actions]]
***Emergency Speed (2/Day).*** The robot takes the [[Dash Action|Dash]] or [[Disengage action]].

- - - 
### Info
Combat robots are designed for security or military action. They make able sentries and are usually programmed to take intruders prisoner before resorting to lethal force. Combat robots signal their pursuit with built-in sirens and flashing lights, warning nearby creatures of their imminent arrival with an intimidating display. Combat robots display a wide range of voices. Some units are clearly designed to intimidate, while others offer canned, upbeat platitudes in pleasant tones even while subduing opponents.

#### Robots
Robots are Constructs created for heavy labor, menial tasks, or routine security. Despite robots' hardy construction, their circuitry is prone to overload if exposed to strong electrical currents. A robot has a pair of small appendages for fine motor control and object manipulation, as well as two larger appendages specialized for its role. Robots are programmed with intelligence, understanding, and usually loyalty to their creators. Despite that, long-operating robots sometimes develop their own personalities and ideas. Robots that endure long stretches of isolation, mistreatment, or neglect are prone to malfunctions. Some robots become despondent or cruel, while others obsessively repeat their last directive or adopt new, peculiar purposes of their own.

```statblock
layout: Basic 5e Layout
image: [[Combat Robot BGR PNG.png]]
name: Combat Robot
size: Medium
type: Construct
alignment: typically Lawful Neutral
ac: 15 (natural armor)
hp: 112
hit_dice: 15d8 + 45
speed: 40 ft.
stats: [20, 14, 17, 10, 15, 10]
saves: 
  - Con: +6
  - Cha: +3  
skillsaves:
  - Athletics: +8
  - Intimidation: +6
  - Perception: +5    
damage_resistances: Acid, Fire
damage_immunities: Cold, Poison
condition_immunities: [[Exhaustion]], [[Poisoned]]
senses: [[Darkvision]] 120 ft., [[Passive Perception]] 15, Passive Insight 12, Passive Stealth 12
languages: [[Common]] plus the languages spoken by its creator
cr: 6
traits:
  - name: "Lightning Overload:"
    desc: "When the robot takes lightning damage, it must succeed on a DC 10 Constitution [[saving throw]] or have the [[Stunned|stunned condition]] until the start of its next turn."  
actions:
  - name: "Multiattack:"
    desc: "The robot makes two Tentacle attacks or three Laser Beam attacks."
  - name: "Tentacle:"
    desc: "*Melee Weapon Attack:*  +8 to hit, reach 10 ft., one target. *Hit:* 10 (1d10 + 5) bludgeoning damage. If the target is a Medium or smaller creature, it has the [[Grappled|grappled condition]] (escape DC 16). While [[grappled]], the target also has the [[Restrained|restrained condition]]. The robot has two tentacles, each of which can [[Grapple Action|grapple]] one target."
  - name: "Laser Beam:"
    desc: "*Ranged Weapon Attack:*  +5 to hit, range 120 ft., one target. *Hit:* 16 (4d6 + 2) radiant damage."
  - name: "Grenade Launcher (Recharge 5–6):"
    desc: "The robot fires a grenade at a point it can see within 120 feet of itself. The grenade explodes in a 20-foot-radius [[sphere]] centered on that point, creating one of the following effects (robot's choice): <P>- **Concussion Grenade.** Each creature in the [[sphere]] must make a DC 15 Dexterity [[saving throw]], taking 21 (6d6) force damage on a failed save or half as much damage on a successful one. <P>- **Sleep Grenade.** Each creature in the [[sphere]] must succeed on a DC 15 Constitution [[saving throw]] or have the [[Unconscious|unconscious condition]] for 1 hour. The condition ends on a creature early if the creature takes damage or if another creature uses an [[action]] to shake it awake."         
bonus_actions:
  - name: "Emergency Speed (2/Day):"
    desc: "The robot takes the [[Dash Action|Dash]] or [[Disengage action]]."
info: "Combat robots are designed for security or military action. They make able sentries and are usually programmed to take intruders prisoner before resorting to lethal force. Combat robots signal their pursuit with built-in sirens and flashing lights, warning nearby creatures of their imminent arrival with an intimidating display. Combat robots display a wide range of voices. Some units are clearly designed to intimidate, while others offer canned, upbeat platitudes in pleasant tones even while subduing opponents."
```