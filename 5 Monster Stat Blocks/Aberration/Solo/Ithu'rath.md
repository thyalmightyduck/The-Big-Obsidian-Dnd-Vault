---
tags:
  - Monster
  - Aberration
  - CR16
  - Solo
  - FM
In Progress: Game Ready
---
# Fear Mortals! (FM)
___
## Ithu'rath
*Large Aberration (Solo), Chaotic Evil*
___
- **[[Armor Class]]** 19 (natural armor)
- **[[Hit Point|Hit Points]]** 255 (30d10 + 90)
- **[[Speed]]** 30 ft., Fly 60 ft. (hover), Swim 60 ft.
- **[[Initiative]]** -1 (9)
___

|   STR   |  DEX   |   CON   |   INT   |   WIS   |   CHA   |
| :-----: | :----: | :-----: | :-----: | :-----: | :-----: |
| 23 (+6) | 9 (-1) | 16 (+3) | 23 (+6) | 14 (+2) | 18 (+4) |
___
- **[[Saving Throw|Saving Throws]]** Con +8, Int +11, Wis +7, Cha +9
- **Skills** [[History]] +11, [[Insight]] +12, [[Intimidation]] +9, [[Perception]] +12
- **Immunities** [[Charmed]], [[Flanked]], [[Frightened]], [[Prone]]
- **Senses** [[Blindsight]] 60 ft., [[Darkvision]] 120 ft., [[Passive Perception]] 22, Passive Insight 22, Passive Stealth 9
- **Languages** Common, Deep Speech, Undercommon, telepathy 120 ft.
- **Challenge** 16 (XP 15,000; PB +5)
- **[[Proficiency Bonus]]** +5
___
### Traits
***Amphibious.*** Ithu'rath can breathe air and water.  

***Immutable Form.*** Ithu'rath is immune to any power, spell, or effect that would alter their form.  

***Slimy Resistance (3/Day).*** When Ithu'rath fails a [[saving throw]], they can succeed on the save by channeling the power of their protective slime. Until the end of Ithu'rath's next turn, creatures have [[advantage]] on the [[saving throw]] for Ithu'rath's Devolving Tentacle attack.  

***Supernatural Resistance.*** Ithu'rath has [[advantage]] on [[Saving Throw|saving throws]] against powers, spells, and other supernatural effects.  

### Actions
***Multiattack.*** Ithu'rath makes six Devolving Tentacle attacks and uses Piscine Transformation.  

***Devolving Tentacle.*** *Melee Weapon Attack:*  +11 to hit, reach 20 ft., one target. *Hit:* 16 (3d6 + 6) piercing damage. The first time a creature is hit with this attack on a turn, they must succeed on a DC 19 Constitution [[saving throw]] or be injected with a degenerative psionic slime (save ends at end of turn). While slimed, each time the creature makes an attack roll or an [[ability check]], they must roll a d4 and subtract the number rolled from the d20 roll. At the end of a slimed creature's turn, the size of the subtracted die increases by one: the d4 becomes a d6, the d6 becomes a d8, and so on, to a maximum of d12. The *cure ailment* power or *[[Lesser Restoration]]* spell also ends this effect.  

***Piscine Transformation (3rd-Order Power).*** Ithu'rath targets a creature with a head, legs, or torso they can see within 60 feet of them, blasting them with a pulse of transformational energy. The target must succeed on a DC 19 Wisdom [[saving throw]] or undergo one of the following transformations of the Ithu'rath's choice:  
- **Head.** The target's head transforms into the head of a fish, proportionately sized for their body. They can't speak.
- **Legs.** The target's legs become fins. Their walking [[speed]] is reduced to 10 feet (unless their walking [[speed]] is slower), and they gain a swimming [[speed]] of 30 feet.
- **Torso.** The target's torso becomes the body of a fish with gills. They can only breathe water and can hold their breath for 1 hour. If the target isn't underwater when this transformation takes effect, they begin suffocating.

The transformation lasts until a *cure ailment* power of 4th order or higher or the *[[Greater Restoration]]* spell affects the target. A target who suffers all three transformations at once is permanently transformed into a hybrid fishlike creature and can only be returned to their original form by a *[[Wish]]* spell or similar supernatural effects.  

### [[Bonus Action|Bonus Actions]]
***Jaunt (3rd-Order Power).*** Ithu'rath teleports 30 feet to an unoccupied space they can see.  

### Reactions
***Liquefy (3rd-Order Power).*** When a creature within 30 feet of Ithu'rath hits them with an attack, Ithu'rath can psionically barrage that creature. That creature must succeed on a DC 19 Constitution [[saving throw]] or be pushed 5 feet away from Ithu'rath and be [[restrained]] until the end of the creature's next turn, as their lower body temporarily melts into an immovable goo.  

### Legendary Actions
Ithu'rath has three villain actions. They can take each [[action]] once during an [[encounter]] after an [[enemy]]'s turn. They can take these actions in any order but can use only one per round.

- **Action 1: Skeletal Collapse.** Ithu'rath targets one or more creatures with a skeleton within 60 feet of them, attempting to temporarily melt their ligaments. Each target must succeed on a DC 19 Constitution [[saving throw]] or take 18 (4d8) necrotic damage and have [[disadvantage]] on Strength- and Dexterity-based ability checks, [[attack rolls]], and [[Saving Throw|saving throws]] for 1 minute (save ends at end of turn).
- **Action 2: Psychic Pulse.** Ithu'rath channels a pulse of telekinetic energy to scour and harry their foes. Each [[enemy]] within 60 feet of Ithu'rath must succeed on a DC 19 Strength [[saving throw]] or take 18 (4d8) force damage and be moved up to 30 feet in any direction.
- **Action 3: Slime Storm.** Ithu'rath unleashes a cloud of transformative slime. Each creature within 60 feet of Ithu'rath who isn't an [[olothec]] or a slime servant must make a DC 19 Constitution [[saving throw]]. On a failed save, a target takes 45 (10d8) piercing damage and is [[blinded]] until the end of their next turn as their eyes temporarily turn into insectoid feelers. On a successful save, a target takes half as much damage and isn't [[blinded]].

```statblock
layout: Basic 5e Layout
image: [[Lthu'rath BGR PNG.png]]
name: Ithu'rath
size: Large
type: Aberration
subtype: (Solo)
alignment: Chaotic Evil
ac: 19 (natural armor)
hp: 255
hit_dice: 30d10 + 90
speed: 30 ft., Fly 60 ft. (hover), Swim 60 ft.
stats: [23, 9, 16, 23, 14, 18]
saves: 
  - CON: +8
  - INT: +11
  - WIS: +7
  - CHA: +9    
skillsaves:
  - History: +11
  - Insight: +12
  - Intimidation: +9
  - Perception: +12      
condition_immunities: [[Charmed]], [[Flanked]], [[Frightened]], [[Prone]]
senses: [[Blindsight]] 60 ft., [[Darkvision]] 120 ft., [[Passive Perception]] 22, Passive Insight 22, Passive Stealth 9
languages: Common, Deep Speech, Undercommon, telepathy 120 ft.
cr: 16
legendary_description: "Ithu'rath has three villain actions. They can take each [[action]] once during an [[encounter]] after an [[enemy]]'s turn. They can take these actions in any order but can use only one per round."
traits:
  - name: "Amphibious."
    desc: "Ithu'rath can breathe air and water."
  - name: "Immutable Form."
    desc: "Ithu'rath is immune to any power, spell, or effect that would alter their form."
  - name: "Slimy Resistance (3/Day)."
    desc: "When Ithu'rath fails a [[saving throw]], they can succeed on the save by channeling the power of their protective slime. Until the end of Ithu'rath's next turn, creatures have [[advantage]] on the [[saving throw]] for Ithu'rath's Devolving Tentacle attack."      
  - name: "Supernatural Resistance."
    desc: "Ithu'rath has [[advantage]] on [[Saving Throw|saving throws]] against powers, spells, and other supernatural effects."  
actions:
  - name: "Multiattack"
    desc: "Ithu'rath makes six Devolving Tentacle attacks and uses Piscine Transformation."
  - name: "Devolving Tentacle."
    desc: "*Melee Weapon Attack:*  +11 to hit, reach 20 ft., one target. *Hit:* 16 (3d6 + 6) piercing damage. The first time a creature is hit with this attack on a turn, they must succeed on a DC 19 Constitution [[saving throw]] or be injected with a degenerative psionic slime (save ends at end of turn). While slimed, each time the creature makes an attack roll or an [[ability check]], they must roll a d4 and subtract the number rolled from the d20 roll. At the end of a slimed creature's turn, the size of the subtracted die increases by one: the d4 becomes a d6, the d6 becomes a d8, and so on, to a maximum of d12. The *cure ailment* power or *[[lesser restoration]]* spell also ends this effect. "
  - name: "Piscine Transformation (3rd-Order Power)."
    desc: "Ithu'rath targets a creature with a head, legs, or torso they can see within 60 feet of them, blasting them with a pulse of transformational energy. The target must succeed on a DC 19 Wisdom [[saving throw]] or undergo one of the following transformations of the Ithu'rath's choice:  <P>- **Head.** The target's head transforms into the head of a fish, proportionately sized for their body. They can't speak. <P>- **Legs.** The target's legs become fins. Their walking [[speed]] is reduced to 10 feet (unless their walking [[speed]] is slower), and they gain a swimming [[speed]] of 30 feet. <P>- **Torso.** The target's torso becomes the body of a fish with gills. They can only breathe water and can hold their breath for 1 hour. If the target isn't underwater when this transformation takes effect, they begin suffocating. <P>The transformation lasts until a *cure ailment* power of 4th order or higher or the *[[greater restoration]]* spell affects the target. A target who suffers all three transformations at once is permanently transformed into a hybrid fishlike creature and can only be returned to their original form by a *[[wish]]* spell or similar supernatural effects.  "   
bonus_actions:
  - name: "Jaunt (3rd-Order Power)."
    desc: "Ithu'rath teleports 30 feet to an unoccupied space they can see."
reactions:
  - name: "Liquefy (3rd-Order Power)."
    desc: "When a creature within 30 feet of Ithu'rath hits them with an attack, Ithu'rath can psionically barrage that creature. That creature must succeed on a DC 19 Constitution [[saving throw]] or be pushed 5 feet away from Ithu'rath and be [[restrained]] until the end of the creature's next turn, as their lower body temporarily melts into an immovable goo."
legendary_actions:
  - name: "Action 1: Skeletal Collapse."
    desc: "Ithu'rath targets one or more creatures with a skeleton within 60 feet of them, attempting to temporarily melt their ligaments. Each target must succeed on a DC 19 Constitution [[saving throw]] or take 18 (4d8) necrotic damage and have [[disadvantage]] on Strength- and Dexterity-based ability checks, [[attack rolls]], and [[Saving Throw|saving throws]] for 1 minute (save ends at end of turn)."  
  - name: "Action 2: Psychic Pulse."
    desc: "Ithu'rath channels a pulse of telekinetic energy to scour and harry their foes. Each [[enemy]] within 60 feet of Ithu'rath must succeed on a DC 19 Strength [[saving throw]] or take 18 (4d8) force damage and be moved up to 30 feet in any direction."
  - name: "Action 3: Slime Storm."
    desc: "Ithu'rath unleashes a cloud of transformative slime. Each creature within 60 feet of Ithu'rath who isn't an [[olothec]] or a slime servant must make a DC 19 Constitution [[saving throw]]. On a failed save, a target takes 45 (10d8) piercing damage and is [[blinded]] until the end of their next turn as their eyes temporarily turn into insectoid feelers. On a successful save, a target takes half as much damage and isn't [[blinded]]."    
```