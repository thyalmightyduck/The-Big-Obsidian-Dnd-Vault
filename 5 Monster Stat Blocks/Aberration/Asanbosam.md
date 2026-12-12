---
tags:
  - Monster
  - Aberration
  - CR5
  - TOB123
In Progress:
  - Game Ready
---
# Tome of Beasts 1 2023 Edition (ToB123)
___
## Asanbosam
*Large Aberration, Chaotic Evil*
___
- **[[Armor Class]]** 14 (natural armor)
- **[[Hit Point|Hit Points]]** 102 (12d10 + 36)
- **[[Speed]]** 40 ft., Climb 15 ft.
- **[[Initiative]]** +1 (11)
___

|STR|DEX|CON|INT|WIS|CHA|
|:---:|:---:|:---:|:---:|:---:|:---:|
|18 (+4)|13 (+1)|17 (+3)|11 (+0)|10 (+0)|5 (-3)|
___
- **Skills** [[Acrobatics]] +4, [[Perception]] +3, [[Stealth]] +4
- **Senses** [[Darkvision]] 60 ft., [[Passive Perception]] 13, Passive Insight 10, Passive Stealth 14
- **Languages** Giant
- **Challenge** 5 (XP 1,800; PB +3)
- **[[Proficiency Bonus]]** +3
___
### Traits
***Spider Climb.*** The asanbosam can climb difficult surfaces, including upside down on ceilings, without needing to make an [[ability check]].  

### [[Action|Actions]]
***Multiattack.*** The asanbosam makes one Bite attack and one Claws attack.  

***Bite.*** *Melee Weapon Attack:*  +7 to hit, reach 5 ft., one target. *Hit:* 15 (2d10 + 4) piercing damage. If the target is a creature, it must succeed on a DC 14 Constitution [[saving throw]] or take 11 (2d10) poison damage and contract a disease. Until the disease ends, the creature is [[poisoned]]. Every 24 hours that elapse, the infected creature must repeat the [[saving throw]]. On a success, the disease ends. On a failure, the creature's hp maximum is reduced by 5 (1d10). This reduction lasts until the disease ends. The target dies if its hp maximum is reduced to 0.  

***Claws.*** *Melee Weapon Attack:*  +7 to hit, reach 10 ft., one target. *Hit:* 20 (3d10 + 4) piercing damage, and the target is [[grappled]] (escape DC 14). Until this [[Grapple Action|grapple]] ends, the target is [[restrained]], and the asanbosam can't use its Claws on another target. If the target is a creature, it must succeed on a DC 14 Constitution [[saving throw]] or contract the disease described in the Bite attack.  

### [[Bonus Action|Bonus Actions]]
***Arboreal Escape.*** While in a tree, the asanbosam takes the [[Disengage Action|Disengage]] or [[Hide action]].

```statblock
layout: Basic 5e Layout
image: [[Asanbosam BGR PNG.png]]
name: Asanbosam
size: Large
type: Aberration
alignment: Chaotic Evil
ac: 14 (natural armor)
hp: 102
hit_dice: 12d10 + 36
speed: 40 ft., Climb 15 ft.
stats: [18, 13, 17, 11, 10, 5]
skillsaves:
  - Acrobatics: +4
  - Perception: +3
  - Stealth: +4    
senses: [[Darkvision]] 60 ft., [[Passive Perception]] 13, Passive Insight 10, Passive Stealth 14
languages: Giant
cr: 5
traits:
  - name: "Spider Climb:"
    desc: "The asanbosam can climb difficult surfaces, including upside down on ceilings, without needing to make an [[ability check]]."  
actions:
  - name: "Multiattack:"
    desc: "The asanbosam makes one Bite attack and one Claws attack."
  - name: "Bite:"
    desc: "*Melee Weapon Attack:*  +7 to hit, reach 5 ft., one target. *Hit:* 15 (2d10 + 4) piercing damage. If the target is a creature, it must succeed on a DC 14 Constitution [[saving throw]] or take 11 (2d10) poison damage and contract a disease. Until the disease ends, the creature is [[poisoned]]. Every 24 hours that elapse, the infected creature must repeat the [[saving throw]]. On a success, the disease ends. On a failure, the creature's hp maximum is reduced by 5 (1d10). This reduction lasts until the disease ends. The target dies if its hp maximum is reduced to 0."
  - name: "Claws:"
    desc: "*Melee Weapon Attack:*  +7 to hit, reach 10 ft., one target. *Hit:* 20 (3d10 + 4) piercing damage, and the target is [[grappled]] (escape DC 14). Until this [[Grapple Action|grapple]] ends, the target is [[restrained]], and the asanbosam can't use its Claws on another target. If the target is a creature, it must succeed on a DC 14 Constitution [[saving throw]] or contract the disease described in the Bite attack."       
bonus_actions:
  - name: "Arboreal Escape:"
    desc: "While in a tree, the asanbosam takes the [[Disengage Action|Disengage]] or [[Hide action]]."
```