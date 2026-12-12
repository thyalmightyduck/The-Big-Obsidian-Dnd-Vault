---
tags:
  - Monster
  - Aberration
  - CR10
  - MM25
In Progress:
  - Game Ready
---
# Monster Manual 2025 (MM25)
___
## Aboleth
*Large Aberration, Lawful Evil*
___
- **[[Armor Class]]** 17
- **[[Hit Point|Hit Points]]** 150 (20d10 + 40)
- **[[Speed]]** 10 ft., Swim 40 ft.
- **[[Initiative]]** +7 (17)
___

|   STR   |  DEX   |   CON   |   INT   |   WIS   |   CHA   |
| :-----: | :----: | :-----: | :-----: | :-----: | :-----: |
| 21 (+5) | 9 (-1) | 15 (+2) | 18 (+4) | 15 (+2) | 18 (+4) |
___
- **[[Saving Throw|Saving Throws]]** Dex +3, Con +6, Int +8, Wis +6
- **Skills** [[History]] +12, [[Perception]] +10
- **Senses** [[Darkvision]] 120 ft., [[Passive Perception]] 20, Passive Insight 12, Passive Stealth 9
- **Languages** Deep Speech; telepathy 120 ft.
- **Challenge** 10 (XP 5,900, or 7,200 in lair; PB +4)
- **[[Proficiency Bonus]]** +4
___
### Traits
***Amphibious.*** The aboleth can breathe air and water.  

***Eldritch Restoration.*** If destroyed, the aboleth gains a new body in 5d10 days, reviving with all its [[Hit Point|Hit Points]] in the Far Realm or another location chosen by the DM.  

***Legendary Resistance (3/Day, or 4/Day in Lair).*** If the aboleth fails a [[saving throw]], it can choose to succeed instead.  

***Mucus Cloud.*** While underwater, the aboleth is surrounded by mucus. *Constitution [[Saving Throw]]:* DC 14, each creature in a 5-foot [[Emanation]] originating from the aboleth at the end of the aboleth's turn. *Failure:* The target is cursed. Until the curse ends, the target's skin becomes slimy, the target can breathe air and water, and it can't regain [[Hit Point|Hit Points]] unless it is underwater.  
While the cursed creature is outside a body of water, the creature takes 6 (1d12) Acid damage at the end of every 10 minutes unless moisture is applied to its skin before those minutes have passed.  

***Probing Telepathy.*** If a creature the aboleth can see communicates telepathically with the aboleth, the aboleth learns the creature's greatest desires.  

### Actions
***Multiattack.*** The aboleth makes two Tentacle attacks and uses either Consume Memories or Dominate Mind if available.  

***Tentacle.*** *Melee Attack Roll:*  +9, reach 15 ft. *Hit:* 12 (2d6 + 5) Bludgeoning damage. If the target is a Large or smaller creature, it has the [[Grappled|Grappled condition]] (escape DC 14) from one of four tentacles.  

***Consume Memories.*** *Intelligence [[Saving Throw]]:* DC 16, one creature within 30 feet that is [[Charmed]] or [[Grappled]] by the aboleth. *Failure:* 10 (3d6) Psychic damage. *Success:* Half damage. *Failure or Success:* The aboleth gains the target's memories if the target is a Humanoid and is reduced to 0 [[Hit Point|Hit Points]] by this [[action]].  

***Dominate Mind (2/Day).*** *Wisdom [[Saving Throw]]:* DC 16, one creature the aboleth can see within 30 feet. *Failure:* The target has the [[Charmed|Charmed condition]] until the aboleth dies or is on a different plane of existence from the target. While [[Charmed]], the target acts as an ally to the aboleth and is under its control while within 60 feet of it. In addition, the aboleth and the target can communicate telepathically with each other over any distance.  
The target repeats the save whenever it takes damage as well as after every 24 hours it spends at least 1 mile away from the aboleth, ending the effect on itself on a success.  

### Legendary Actions
*Legendary Action Uses: 3 (4 in Lair). Immediately after another creature's turn, the aboleth can expend a use to take one of the following actions. The aboleth regains all expended uses at the start of each of its turns.*

- **Lash.** The aboleth makes one Tentacle attack.
- **Psychic Drain.** If the aboleth has at least one creature [[Charmed]] or [[Grappled]], it uses Consume Memories and regains 5 (1d10) [[Hit Point|Hit Points]].

### Regional Effects
The region containing an aboleth's lair is warped by it, creating the following effects:
- **Foul Water.** Water sources within 1 mile of the lair are supernaturally fouled. Creatures other than the aboleth and its allies that drink such water must succeed on a DC 15 Constitution [[saving throw]] or have the [[Poisoned|Poisoned condition]] for 1 hour.
- **Psionic Projection.** While in its lair, the aboleth can cast *[[Project Image]]*, requiring no spell components and using Intelligence as the spellcasting ability (spell save DC 16). When casting the spell this way, the spell's range is 1 mile, and the aboleth can use its telepathy as if it were in the illusion's space.

If the aboleth dies or moves its lair elsewhere, these effects end immediately.

```statblock
layout: Basic 5e Layout
image: [[Aboleth BGR PNG.png]]
name: Aboleth
size: Large
type: Aberration
alignment: Lawful Evil
ac: 17
hp: 150
hit_dice: 20d10 + 40
speed: 10 ft., Swim 40 ft.
stats: [21, 9, 15, 18, 15, 18]
saves: 
  - DEX: +3
  - CON: +6
  - INT: +8
  - WIS: +6      
skillsaves:
  - History: +12
  - Perception: +10  
senses: [[Darkvision]] 120 ft., [[Passive Perception]] 20, Passive Insight 12, Passive Stealth 9
languages: Deep Speech; telepathy 120 ft
cr: 10
legendary_description: "*Legendary Action Uses: 3 (4 in Lair). Immediately after another creature's turn, the aboleth can expend a use to take one of the following actions. The aboleth regains all expended uses at the start of each of its turns.*"
traits:
  - name: "Amphibious:"
    desc: "The aboleth can breathe air and water."
  - name: "Eldritch Restoration:"
    desc: "If destroyed, the aboleth gains a new body in 5d10 days, reviving with all its [[Hit Point|Hit Points]] in the Far Realm or another location chosen by the DM."
  - name: "Legendary Resistance (3/Day, or 4/Day in Lair):"
    desc: "If the aboleth fails a [[saving throw]], it can choose to succeed instead."
  - name: "Mucus Cloud:"
    desc: "While underwater, the aboleth is surrounded by mucus. *Constitution [[Saving Throw]]:* DC 14, each creature in a 5-foot [[Emanation]] originating from the aboleth at the end of the aboleth's turn. *Failure:* The target is cursed. Until the curse ends, the target's skin becomes slimy, the target can breathe air and water, and it can't regain [[Hit Point|Hit Points]] unless it is underwater. <P>While the cursed creature is outside a body of water, the creature takes 6 (1d12) Acid damage at the end of every 10 minutes unless moisture is applied to its skin before those minutes have passed."  
  - name: "Probing Telepathy:"
    desc: "If a creature the aboleth can see communicates telepathically with the aboleth, the aboleth learns the creature's greatest desires." 
actions:
  - name: "Multiattack:"
    desc: "The aboleth makes two Tentacle attacks and uses either Consume Memories or Dominate Mind if available."
  - name: "Tentacle:"
    desc: "*Melee Attack Roll:*  +9, reach 15 ft. *Hit:* 12 (2d6 + 5) Bludgeoning damage. If the target is a Large or smaller creature, it has the [[Grappled|Grappled condition]] (escape DC 14) from one of four tentacles."
  - name: "Consume Memories:"
    desc: "*Intelligence [[Saving Throw]]:* DC 16, one creature within 30 feet that is [[Charmed]] or [[Grappled]] by the aboleth. *Failure:* 10 (3d6) Psychic damage. *Success:* Half damage. *Failure or Success:* The aboleth gains the target's memories if the target is a Humanoid and is reduced to 0 [[Hit Point|Hit Points]] by this [[action]]."
  - name: "Dominate Mind (2/Day):"
    desc: "*Wisdom [[Saving Throw]]:* DC 16, one creature the aboleth can see within 30 feet. *Failure:* The target has the [[Charmed|Charmed condition]] until the aboleth dies or is on a different plane of existence from the target. While [[Charmed]], the target acts as an ally to the aboleth and is under its control while within 60 feet of it. In addition, the aboleth and the target can communicate telepathically with each other over any distance. <P>The target repeats the save whenever it takes damage as well as after every 24 hours it spends at least 1 mile away from the aboleth, ending the effect on itself on a success."         
legendary_actions:
  - name: "Lash:"
    desc: "The aboleth makes one Tentacle attack."
  - name: "Psychic Drain:"
    desc: "If the aboleth has at least one creature [[Charmed]] or [[Grappled]], it uses Consume Memories and regains 5 (1d10) [[Hit Point|Hit Points]]."    
regional_effects:
  - name: "Foul Water:"
    desc: "Water sources within 1 mile of the lair are supernaturally fouled. Creatures other than the aboleth and its allies that drink such water must succeed on a DC 15 Constitution [[saving throw]] or have the [[Poisoned|Poisoned condition]] for 1 hour."
  - name: "Psionic Projection:"
    desc: "While in its lair, the aboleth can cast *[[Project Image]]*, requiring no spell components and using Intelligence as the spellcasting ability (spell save DC 16). When casting the spell this way, the spell's range is 1 mile, and the aboleth can use its telepathy as if it were in the illusion's space."  
```