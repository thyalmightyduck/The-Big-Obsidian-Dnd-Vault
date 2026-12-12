---
tags:
  - Monster
  - Aberration
  - FM
  - CR15
In Progress: Game Ready
---
# Flee Mortals! (FM)
___
## Lord Syuul
*Medium Aberration (Solo), Lawful Evil*
___
- **[[Armor Class]]** 18 (natural armor)
- **[[Hit Point|Hit Points]]** 221 (26d8 + 104)
- **[[Speed]]** 30 ft., Fly 30 ft.
- **[[Initiative]]** +3 (13)
___

|   STR   |   DEX   |   CON   |   INT   |   WIS   |   CHA   |
| :-----: | :-----: | :-----: | :-----: | :-----: | :-----: |
| 15 (+2) | 16 (+3) | 18 (+4) | 22 (+6) | 20 (+5) | 21 (+5) |
___
- **[[Saving Throw|Saving Throws]]** Con +9, Int +11, Wis +10
- **Skills** [[Arcana]] +16, [[Deception]] +10, [[Insight]] +10, [[Perception]] +10, [[Persuasion]] +10, [[Stealth]] +8
- **Damage Resistances** Bludgeoning
- **Immunities** [[Charmed]], [[Frightened]]
- **Senses** [[Darkvision]] 120 ft., [[Passive Perception]] 20, Passive Insight 20, Passive Stealth 18
- **Languages** Deep Speech, Undercommon, telepathy 120 ft.
- **Challenge** 15 (XP 13,000; PB +5)
- **[[Proficiency Bonus]]** +5
___
### Traits
***Draw In.*** If Lord Syuul fails a [[saving throw]] while grappling at least one [[enemy]], he can choose to release all [[grappled]] creatures and succeed on the [[saving throw]] instead.  

### Actions
***Multiattack.*** Lord Syuul makes two Tentacle or two Psionic Repeater attacks then manifests a power or uses Memory Transfer.  

***Tentacle.*** *Melee Weapon Attack:*  +11 to hit, reach 15 ft., one target. *Hit:* 28 (4d10 + 6) psychic damage, and if the target is Large or smaller, they are [[grappled]] (escape DC 19).  

***Psionic Repeater.*** *Ranged Weapon Attack:*  +11 to hit, range 150/600 ft., one target. *Hit:* 22 (3d10 + 6) force damage.  

***Brain Overload (1/Day; 6th-Order Power).*** Lord Syuul creates a sudden surge of energy in the mind of a creature he can see within 120 feet of him. The target must make a DC 19 Constitution [[saving throw]], taking 77 (14d10) psychic damage on a failed save, or half as much damage on a successful one. If the target has a brain and is reduced to 0 [[Hit Point|hit points]], their brain explodes, and if they can't survive without their brain, they die.  

***Flay (6th-Order Power).*** Lord Syuul shoots a 15-foot [[cone]] of psionic energy from his eyes. Each creature in that area must make a DC 19 Intelligence [[saving throw]], taking 35 (10d6) psychic damage on a failed save, or half as much damage on a successful one.  

***Memory Transfer.*** Lord Syuul psionically plunders the mind of each creature he is grappling. Each target must succeed on a DC 19 Intelligence [[saving throw]] or take 44 (8d10) psychic damage. If a target fails their [[saving throw]] and doesn't escape the [[grapple]] by the end of their next turn, they must choose one of these effects:  
- The target's [[proficiency bonus]] drops to 0, they can't form new thoughts or speak, and they have [[disadvantage]] on all ability checks, [[attack rolls]], and [[Saving Throw|saving throws]]. Only the *cure ailment* power, a *[[Lesser Restoration]]* spell, or a similar supernatural effect can end this effect. Additionally, until Lord Syuul finishes a [[long rest]], he gains a cumulative +5 bonus to damage rolls.
- The target is [[charmed]] by Lord Syuul for 1 hour. While the target is [[charmed]], Lord Syuul can issue the target telepathic commands (no [[action]] required), which the target does their best to obey. Each time the target takes damage, they can make a DC 19 Wisdom [[saving throw]], ending the effect on a success.

***Guise (3rd-Order Power).*** Lord Syuul projects a psionic image over his body, transforming his appearance for 1 hour into that of a Medium creature he has seen. When he manifests this power, he can also change the appearance of any equipment he carries.  
The changes wrought by this power fail to hold up to physical inspection. A creature can use an [[action]] to inspect Lord Syuul's appearance and make a DC 19 Intelligence ([[Investigation]]) check, noticing the image is a projection on a success.  

### Bonus Actions
***Grappling Jaunt.*** Lord Syuul and each creature [[grappled]] by him teleport up to 30 feet to an unoccupied space he can see.  

### Reactions
***Brain Drain.*** When a creature [[grappled]] by Lord Syuul makes a [[saving throw]] against Memory Transfer, Lord Syuul momentarily weakens the creature and the creature has [[disadvantage]] on the [[saving throw]].  

### Legendary Actions
Lord Syuul has three villain actions. He can take each [[action]] once during an [[encounter]] after an [[enemy]]'s turn. He can take these actions in any order but can use only one per round.

- **Action 1: Mindblind.** Each [[enemy]] Lord Syuul can see within 60 feet of him must make a DC 19 Wisdom [[saving throw]]. On a failed save, a creature can't see creatures other than Lord Syuul for 1 minute save ends at end of turn).
- **Action 2: Was I Ever Here?.** Lord Syuul becomes [[Invisible Condition|invisible]], teleports 60 feet to an unoccupied space he can see, and can take the [[Hide action]]. At the same time, an illusory psionic image of Lord Syuul appears in the space he left, gesturing, speaking, and behaving as he chooses (no [[action]] required). A creature who touches the image for the first time on a turn or makes a melee attack against it must succeed on a DC 19 Constitution [[saving throw]] or take 21 (6d6) psychic damage because things can pass through it. Lord Syuul's invisibility ends and his image disappears at the end of his next turn.
- **Action 3: Mindshatter.** Each [[enemy]] Lord Syuul can see within 60 feet of him must make a DC 19 Wisdom [[saving throw]]. On a failed save, a target takes 55 (10d10) psychic damage and is [[Dazed (MoDk)]] for 1 minute (save ends at end of turn). On a successful save, a target takes half as much damage and isn't [[Dazed (MoDk)]].

```statblock
layout: Basic 5e Layout
image: [[Lord Syuul BGR PNG.png]]
name: Lord Syuul
size: Medium
type: Aberration
subtype: (Solo)
alignment: Lawful Evil
ac: 18 (natural armor)
hp: 221
hit_dice: 26d8 + 104
speed: 30 ft., Fly 30 ft.
stats: [15, 16, 18, 22, 20, 21]
saves: 
  - CON: +9
  - INT: +11
  - WIS: +10  
skillsaves:
  - Arcana: +16
  - Deception: +10
  - Insight: +10
  - Perception: +10
  - Persuasion: +10
  - Stealth: +8             
damage_resistances: Bludgeoning
condition_immunities: [[Charmed]], [[Frightened]]
senses: [[Darkvision]] 120 ft., [[Passive Perception]] 20, Passive Insight 20, Passive Stealth 18
languages: Deep Speech, Undercommon, telepathy 120 ft.
cr: 15
legendary_description: Lord Syuul has three villain actions. He can take each [[action]] once during an [[encounter]] after an [[enemy]]'s turn. He can take these actions in any order but can use only one per round.
traits:
  - name: Draw In.
    desc: If Lord Syuul fails a [[saving throw]] while grappling at least one [[enemy]], he can choose to release all [[grappled]] creatures and succeed on the [[saving throw]] instead.    
actions:
  - name: "Multiattack."
    desc: "Lord Syuul makes two Tentacle or two Psionic Repeater attacks then manifests a power or uses Memory Transfer."
  - name: "Tentacle."
    desc: "*Melee Weapon Attack:*  +11 to hit, reach 15 ft., one target. *Hit:* 28 (4d10 + 6) psychic damage, and if the target is Large or smaller, they are [[grappled]] (escape DC 19)."
  - name: "Psionic Repeater."
    desc: "*Ranged Weapon Attack:*  +11 to hit, range 150/600 ft., one target. *Hit:* 22 (3d10 + 6) force damage."
  - name: "Brain Overload (1/Day; 6th-Order Power)."
    desc: "Lord Syuul creates a sudden surge of energy in the mind of a creature he can see within 120 feet of him. The target must make a DC 19 Constitution [[saving throw]], taking 77 (14d10) psychic damage on a failed save, or half as much damage on a successful one. If the target has a brain and is reduced to 0 [[Hit Point|hit points]], their brain explodes, and if they can't survive without their brain, they die."
  - name: "Flay (6th-Order Power)."
    desc: "Lord Syuul shoots a 15-foot [[cone]] of psionic energy from his eyes. Each creature in that area must make a DC 19 Intelligence [[saving throw]], taking 35 (10d6) psychic damage on a failed save, or half as much damage on a successful one."
  - name: "Memory Transfer."
    desc: "Lord Syuul psionically plunders the mind of each creature he is grappling. Each target must succeed on a DC 19 Intelligence [[saving throw]] or take 44 (8d10) psychic damage. If a target fails their [[saving throw]] and doesn't escape the [[grapple]] by the end of their next turn, they must choose one of these effects: <P>- The target's [[proficiency bonus]] drops to 0, they can't form new thoughts or speak, and they have [[disadvantage]] on all ability checks, [[attack rolls]], and [[Saving Throw|saving throws]]. Only the *cure ailment* power, a *[[lesser restoration]]* spell, or a similar supernatural effect can end this effect. Additionally, until Lord Syuul finishes a [[long rest]], he gains a cumulative +5 bonus to damage rolls. <P>- The target is [[charmed]] by Lord Syuul for 1 hour. While the target is [[charmed]], Lord Syuul can issue the target telepathic commands (no [[action]] required), which the target does their best to obey. Each time the target takes damage, they can make a DC 19 Wisdom [[saving throw]], ending the effect on a success."   
  - name: "Guise (3rd-Order Power)."
    desc: "Lord Syuul projects a psionic image over his body, transforming his appearance for 1 hour into that of a Medium creature he has seen. When he manifests this power, he can also change the appearance of any equipment he carries. <P>The changes wrought by this power fail to hold up to physical inspection. A creature can use an [[action]] to inspect Lord Syuul's appearance and make a DC 19 Intelligence ([[Investigation]]) check, noticing the image is a projection on a success.  "            
bonus_actions:
  - name: "Grappling Jaunt."
    desc: "Lord Syuul and each creature [[grappled]] by him teleport up to 30 feet to an unoccupied space he can see."
reactions:
  - name: "Brain Drain."
    desc: "When a creature [[grappled]] by Lord Syuul makes a [[saving throw]] against Memory Transfer, Lord Syuul momentarily weakens the creature and the creature has [[disadvantage]] on the [[saving throw]]."
legendary_actions:
  - name: "Action 1: Mindblind."
    desc: "Each [[enemy]] Lord Syuul can see within 60 feet of him must make a DC 19 Wisdom [[saving throw]]. On a failed save, a creature can't see creatures other than Lord Syuul for 1 minute save ends at end of turn)."
  - name: "Action 2: Was I Ever Here?."
    desc: "Lord Syuul becomes [[Invisible Condition|invisible]], teleports 60 feet to an unoccupied space he can see, and can take the [[Hide action]]. At the same time, an illusory psionic image of Lord Syuul appears in the space he left, gesturing, speaking, and behaving as he chooses (no [[action]] required). A creature who touches the image for the first time on a turn or makes a melee attack against it must succeed on a DC 19 Constitution [[saving throw]] or take 21 (6d6) psychic damage because things can pass through it. Lord Syuul's invisibility ends and his image disappears at the end of his next turn."
  - name: "Action 3: Mindshatter."
    desc: "Each [[enemy]] Lord Syuul can see within 60 feet of him must make a DC 19 Wisdom [[saving throw]]. On a failed save, a target takes 55 (10d10) psychic damage and is [[dazed]] for 1 minute (save ends at end of turn). On a successful save, a target takes half as much damage and isn't [[dazed]]."      
```