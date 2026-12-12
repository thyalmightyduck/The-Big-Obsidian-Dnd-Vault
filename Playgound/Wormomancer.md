---
statblock: true
atlas-template: builtin:5e-2024-monster
name: Wormomancer
image: atlas-vtt/assets/Wormomancer_1792266772116_spy44u.webp
type: Worm
cr: Lvl 8
hp: 86
size: Small
ac: 20
initiative: 2
speed: "25"
stats:
  - 8
  - 14
  - 18
  - 17
  - 13
  - 8
skillsaves:
  - Athletics: -1
  - Acrobatics: 5
  - Sleight of Hand: 2
  - Stealth: 2
  - Acrana: 6
  - History: 3
  - Investigation: 3
  - Nature: 6
  - Religion: 3
  - Animal Handling: 4
  - Insight: 1
  - Medicine: 1
  - Perception: 4
  - Survival: 1
  - Deception: -1
  - Intimidation: -1
  - Performance: -1
  - Persuasion: -1
damage_resistances: Poison
actions:
  - name: Action
    desc: Description
spellsNotes: "***Spellcasting.*** Wormomancer uses Charisma as the spellcasting ability (spell save DC 13):"
spells:
  - Cantrips: "[[Fire Bolt]], [[Ray of Frost]], [[Shocking Grasp]]"
  - 1st level: "[[Alarm]], [[Armor of Agathys]], [[Burning Hands]], [[Mage Armor]], [[Shield Spell|Shield]]"
  - 2nd Level: "[[Arcane Lock]], [[Phantasmal Force]]"
  - 3rd Level: "[[Fireball]], [[Haste]], [[Leomund's Tiny Hut]], [[Stinking Cloud]]"
  - 4th Level: "[[Fire Shield]], [[Phantasmal Killer]], [[Polymorph]], [[Vitriolic Sphere]]"
traits:
  - name: Abjuration Savant
    desc: |-
      Choose two Wizard spells from the Abjuration school, each of which must be no higher than level 2, and add them to your spellbook for free.
      In addition, whenever you gain access to a new level of spell slots in this class, you can add one Wizard spell from the Abjuration school to your spellbook for free. The chosen spell must be of a level for which you have spell slots.
  - name: Arcane Ward
    desc: |-
      You can weave magic around yourself for protection. When you cast an Abjuration spell with a spell slot, you can simultaneously use a strand of the spell’s magic to create a magical ward on yourself that lasts until you finish a Long Rest. The ward has a Hit Point maximum equal to twice your Wizard level plus your Intelligence modifier. Whenever you take damage, the ward takes the damage instead, and if you have any Resistances or Vulnerabilities, apply them before reducing the ward’s Hit Points. If the damage reduces the ward to 0 Hit Points, you take any remaining damage. While the ward has 0 Hit Points, it can’t absorb damage, but its magic remains.
      Whenever you cast an Abjuration spell with a spell slot, the ward regains a number of Hit Points equal to twice the level of the spell slot. Alternatively, as a Bonus Action, you can expend a spell slot, and the ward regains a number of Hit Points equal to twice the level of the spell slot expended.  
      Once you create the ward, you can’t create it again until you finish a Long Rest.
  - name: Concentration
    desc: |-
      You have Advantage on Constitution saving throws that you make to maintain Concentration.
      Somatic Components. You can perform the Somatic components of spells even when you have weapons or a Shield in one or both hands.
      Memorize Spell. Whenever you finish a Short Rest, you can study your spellbook and replace one of the level 1+ Wizard spells you have prepared for your Spellcasting feature with another level 1+ spell from the book.
  - name: Weapon Mastery
    desc: |-
      Your training with weapons allows you to use the mastery properties of three kinds of Simple or Martial weapons of your choice. Whenever you finish a Long Rest, you can practice weapon drills and change one of those weapon choices.
      When you reach certain Fighter levels, you gain the ability to use the mastery properties of more kinds of weapons, as shown in the Weapon Mastery column of the Fighter Features table.
  - name: Poison Resist
    desc: You have advantage on saving throws against poison, and you have resistance against poison damage.
  - name: Stonecunning
    desc: Whenever you make an Intelligence (History) check related to the origin of stonework, you are considered proficient in the History skill and add double your proficiency bonus to the check, instead of your normal proficiency bonus.
  - name: Darkvision
    desc: You have darkvision out to a range of 60ft and can see in dim light up to 90ft
---
