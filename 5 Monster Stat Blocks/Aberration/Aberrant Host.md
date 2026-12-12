---
tags:
  - Monster
  - Aberration
  - CR9
  - MoDk
In Progress:
  - Game Ready
---
# Monsters of Drakkenheim (MoDk)
___
## Aberrant Host
*Medium Aberration*
___
- **[[Armor Class]]** 17
- **[[Hit Point|Hit Points]]** 110 (13d8 + 52)
- **[[Speed]]** 30 ft.
- **[[Initiative]]** +6 (16)
___

|   STR   |   DEX   |   CON   |   INT   |   WIS   |   CHA   |
| :-----: | :-----: | :-----: | :-----: | :-----: | :-----: |
| 13 (+1) | 14 (+2) | 18 (+4) | 20 (+5) | 17 (+3) | 16 (+3) |
___
- **[[Saving Throw|Saving Throws]]** Int +9, Wis +7, Cha +7
- **Skills** [[Deception]] +7, [[Insight]] +7, [[Perception]] +7
- **Damage Resistances** Psychic
- **Immunities** [[Charmed]], [[Frightened]]
- **Senses** [[Darkvision]] 120 ft., [[Passive Perception]] 17, Passive Insight 17, Passive Stealth 12
- **Languages** Common; telepathy 120 ft.
- **Challenge** 9 (XP 5,000; PB +4)
- **[[Proficiency Bonus]]** +4
___
### Actions
***Multiattack.*** The host makes two Mind Spike attacks.  

***Mind Spike.*** *Melee Attack Roll:*  +6, reach 5 ft. *Hit:* 11 (2d8 + 2) Psychic damage.  

***Psychic Barrage (Recharge 5–6).*** *Intelligence [[Saving Throw]]:* DC 17, up to three creatures the host can see within 60 feet. *Failure:* 28 (8d6) Psychic damage, and the target has the [[Jinxed]] [[condition]] (1d8; save ends). *Success:* Half damage only.  

***Spellcasting.*** The host casts one of the following spells, requiring no Material components and using Intelligence as the spellcasting ability (spell save DC 17, +9 to spell attacks):  

At will: *[[Detect Thoughts]]*, *[[Mage Hand]]* (the hand is [[Invisible Condition|invisible]])  
3/day: *[[Levitate]]*, *[[Suggestion]]*  
1/day: *[[Dominate Person]]*  

### Reactions
***Thought Shield.*** *Trigger:* The host or a creature it can see fails a [[saving throw]] or is hit by an attack. *Response:* The target rolls 1d6 and adds the result to its AC or [[saving throw]], potentially turning a hit into a miss or a failure into a success.

```statblock
layout: Basic 5e Layout
image: [[Aberrant Host BGR PNG.png]]
name: Aberrant Host
size: Medium
type: Aberration
ac: 17
hp: 110
hit_dice: 13d8 + 52
speed: 30 ft.
stats: [13, 14, 18, 20, 17, 16]
saves: 
  - INT: +9
  - WIS: +7
  - CHA: +7  
skillsaves:
  - Deception: +7
  - Insight: +7
  - Perception: +7    
damage_resistances: Psychic
condition_immunities: [[Charmed]], [[Frightened]]
senses: [[Darkvision]] 120 ft., [[Passive Perception]] 17, Passive Insight 17, Passive Stealth 12
languages: Common; telepathy 120 ft.
cr: 9
spellsNotes: "***Spellcasting.*** The host casts one of the following spells, requiring no Material components and using Intelligence as the spellcasting ability (spell save DC 17, +9 to spell attacks):"
spells:
  - "At will: *[[Detect Thoughts]]*, *[[Mage Hand]]* (the hand is [[Invisible Condition|invisible]]) "
  - "3/day: *[[Levitate]]*, *[[Suggestion]]*"
  - "1/day: *[[Dominate Person]]*"     
actions:
  - name: "Multiattack:"
    desc: "The host makes two Mind Spike attacks."  
  - name: "Mind Spike:"
    desc: "*Melee Attack Roll:*  +6, reach 5 ft. *Hit:* 11 (2d8 + 2) Psychic damage."  
  - name: "Psychic Barrage (Recharge 5–6):"
    desc: "*Intelligence [[Saving Throw]]:* DC 17, up to three creatures the host can see within 60 feet. *Failure:* 28 (8d6) Psychic damage, and the target has the [[Jinxed]] [[condition]] (1d8; save ends). *Success:* Half damage only."  
reactions:
  - name: "Thought Shield:"
    desc: "*Trigger:* The host or a creature it can see fails a [[saving throw]] or is hit by an attack. *Response:* The target rolls 1d6 and adds the result to its AC or [[saving throw]], potentially turning a hit into a miss or a failure into a success."
```