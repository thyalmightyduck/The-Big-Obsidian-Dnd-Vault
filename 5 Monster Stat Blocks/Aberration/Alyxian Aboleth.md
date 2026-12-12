---
tags:
  - Monster
  - Aberration
  - CR12
  - CRCotN
In Progress:
  - Game Ready
---
# Critical Role: Call of the Netherdeep (CRCotN)
___
## Alyxian Aboleth
*Large Aberration, Lawful Evil*
___
- **[[Armor Class]]** 17 (natural armor)
- **[[Hit Point|Hit Points]]** 135 (18d10 + 36)
- **[[Speed]]** 10 ft., Swim 30 ft.
- **[[Initiative]]** -1 (9)
___

|   STR   |  DEX   |   CON   |   INT   |   WIS   |   CHA   |
| :-----: | :----: | :-----: | :-----: | :-----: | :-----: |
| 21 (+5) | 9 (-1) | 15 (+2) | 18 (+4) | 18 (+4) | 18 (+4) |
___
- **[[Saving Throw|Saving Throws]]** Con +6, Int +8, Wis +8
- **Skills** [[History]] +12, [[Perception]] +12
- **Senses** [[Darkvision]] 120 ft., [[Passive Perception]] 22, Passive Insight 14, Passive Stealth 9
- **Languages** Deep Speech, telepathy 120 ft.
- **Challenge** 12 (XP 8,400; PB +4)
- **[[Proficiency Bonus]]** +4
___
### Traits
***Amphibious.*** The aboleth can breathe air and water.  

***Mucous Cloud.*** While underwater, the aboleth is surrounded by a cloud of sticky mucus. A creature that touches the aboleth or hits it with a melee attack while within 5 feet of it must succeed on a DC 14 Strength [[saving throw]] or be [[restrained]] until the end of the aboleth's next turn.  

***Probing Telepathy.*** If a creature the aboleth can see communicates telepathically with the aboleth, the aboleth learns the creature's greatest desires.  

### [[Action|Actions]]
***Multiattack.*** The aboleth makes two Tentacle attacks.  

***Tentacle.*** *Melee Weapon Attack:*  +9 to hit, reach 10 ft., one target. *Hit:* 12 (2d6 + 5) bludgeoning damage plus 3 (1d6) psychic damage.  

***Tail.*** *Melee Weapon Attack:*  +9 to hit, reach 10 ft., one target. *Hit:* 14 (2d8 + 5) bludgeoning damage.  

### [[Bonus Action|Bonus Actions]]
***Enslave (Recharge 4–6).*** The aboleth targets one creature it can see within 30 feet of itself. The target must succeed on a DC 14 Wisdom [[saving throw]] or be magically [[charmed]] by the aboleth until the aboleth dies or until it is on a different plane of existence from the target. The [[charmed]] target is under the aboleth's control and can't take reactions, and the aboleth and the target can communicate telepathically with each other over any distance.  
The [[charmed]] target can repeat the [[saving throw]] whenever it takes damage, ending the effect on itself on a success. No more than once every 24 hours, the target can repeat the [[saving throw]] when it is at least 1 mile away from the aboleth.  

### Legendary Actions
*Legendary Action Uses: 3. Immediately after another creature's turn, the alyxian aboleth can expend a use to take one of the following actions. The alyxian aboleth regains all expended uses at the start of each of its turns.*

- **Tail Swipe.** The aboleth makes one Tail attack.
- **Psychic Drain (Costs 2 Actions).** One creature [[charmed]] by the aboleth takes 10 (3d6) psychic damage, and the aboleth regains [[Hit Point|hit points]] equal to the damage dealt.

```statblock
layout: Basic 5e Layout
image: [[Alyxian Aboleth BGR PNG.png]]
name: Alyxian Aboleth
size: Large
type: Aberration
alignment: Lawful Evil
ac: 17 (natural armor)
hp: 135
hit_dice: 18d10 + 36
speed: 10 ft., Swim 30 ft.
stats: [21, 9, 15, 18, 18, 18]
saves: 
  - CON: +6
  - INT: +8
  - WIS: +8    
skillsaves:
  - History: +12
  - Perception: +12  
senses: [[Darkvision]] 120 ft., [[Passive Perception]] 22, Passive Insight 14, Passive Stealth 9
languages: Deep Speech, telepathy 120 ft.
cr: 12
legendary_description: "*Legendary Action Uses: 3. Immediately after another creature's turn, the alyxian aboleth can expend a use to take one of the following actions. The alyxian aboleth regains all expended uses at the start of each of its turns.*"
traits:
  - name: "Amphibious:"
    desc: "The aboleth can breathe air and water."
  - name: "Mucous Cloud:"
    desc: "While underwater, the aboleth is surrounded by a cloud of sticky mucus. A creature that touches the aboleth or hits it with a melee attack while within 5 feet of it must succeed on a DC 14 Strength [[saving throw]] or be [[restrained]] until the end of the aboleth's next turn."
  - name: "Probing Telepathy:"  
    desc: "If a creature the aboleth can see communicates telepathically with the aboleth, the aboleth learns the creature's greatest desires."    
actions:
  - name: "Multiattack:"
    desc: "The aboleth makes two Tentacle attacks."
  - name: "Tentacle:"
    desc: "*Melee Weapon Attack:*  +9 to hit, reach 10 ft., one target. *Hit:* 12 (2d6 + 5) bludgeoning damage plus 3 (1d6) psychic damage."
  - name: "Tail:"
    desc: "*Melee Weapon Attack:*  +9 to hit, reach 10 ft., one target. *Hit:* 14 (2d8 + 5) bludgeoning damage."       
bonus_actions:
  - name: "Enslave (Recharge 4–6):"
    desc: "The aboleth targets one creature it can see within 30 feet of itself. The target must succeed on a DC 14 Wisdom [[saving throw]] or be magically [[charmed]] by the aboleth until the aboleth dies or until it is on a different plane of existence from the target. The [[charmed]] target is under the aboleth's control and can't take reactions, and the aboleth and the target can communicate telepathically with each other over any distance. <P>The [[charmed]] target can repeat the [[saving throw]] whenever it takes damage, ending the effect on itself on a success. No more than once every 24 hours, the target can repeat the [[saving throw]] when it is at least 1 mile away from the aboleth. "
legendary_actions:
  - name: "Tail Swipe:"
    desc: "The aboleth makes one Tail attack."
  - name: "Psychic Drain (Costs 2 Actions):"
    desc: "One creature [[charmed]] by the aboleth takes 10 (3d6) psychic damage, and the aboleth regains [[Hit Point|hit points]] equal to the damage dealt."    
```