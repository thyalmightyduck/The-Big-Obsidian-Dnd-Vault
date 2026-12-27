---
statblock: true
atlas-template: 5e-2024-rules-fixed-j4zhwk
name: Wormomancer
image: atlas-vtt/assets/Wormomancer_1792266772116_spy44u.webp
type: Worm
cr: Wizard/Fighter Lvl 8
hp: 86
size: Small
ac: 20
initiative: 2
speed: "25"
stats:
  - 8
  - 14
  - 19
  - 19
  - 13
  - 8
skillsaves:
  - Athletics: -1
  - Acrobatics: 6
  - Sleight of Hand: 2
  - Stealth: 2
  - Acrana: 8
  - History: 4
  - Investigation: 4
  - Nature: 8
  - Religion: 4
  - Animal Handling: 5
  - Insight: 1
  - Medicine: 1
  - Perception: 5
  - Survival: 1
  - Deception: -1
  - Intimidation: -1
  - Performance: -1
  - Persuasion: -1
damage_resistances: Poison
actions: []
spellsNotes: "***Spellcasting.*** Wormomancer uses Charisma as the spellcasting ability (spell save DC 14, spell attack bonus +6):"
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
    uses: 1
    max_uses: 1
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
  - name: "Fighting Style: Defense"
    desc: While you're wearing Light, Medium, or Heavy armor, you gain a +1 bonus to Armor Class.
spellcasting_6:
  - [Intelligence, 3, 14, 6]
  - []
spellcasting:
  - name: Fire Bolt
    spell_atk_bonus: "+6"
    damage: 2d10 Fire
    effects: Burn stuff not being held
    range: 120 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Instantaneous
    school: Evocation
    desc: |-
      You hurl a mote of fire at a creature or an object within range. Make a ranged spell attack against the target. On a hit, the target takes 1d10 Fire damage. A flammable object hit by this spell starts burning if it isn't being worn or carried.

      Cantrip Upgrade. The damage increases by 1d10 when you reach levels 5 (2d10), 11 (3d10), and 17 (4d10).
  - name: Ray of Frost
    spell_atk_bonus: "+6"
    damage: 2d8 Cold
    effects: Speed reduced by 10 till start of my next turn
    range: 60 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Instantaneous
    school: Evocation
    desc: |-
      A frigid beam of blue-white light streaks toward a creature within range. Make a ranged spell attack against the target. On a hit, it takes 1d8 Cold damage, and its Speed is reduced by 10 feet until the start of your next turn.

      Cantrip Upgrade. The damage increases by 1d8 when you reach levels 5 (2d8), 11 (3d8), and 17 (4d8).
  - name: Shocking Grasp
    spell_atk_bonus: "+6"
    damage: 2d8 Lightning
    effects: cant make opportunity attacks
    range: Touch
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Instantaneous
    school: Evocation
    desc: |-
      Lightning springs from you to a creature that you try to touch. Make a melee spell attack against the target. On a hit, the target takes 1d8 Lightning damage, and it can't make Opportunity Attacks until the start of its next turn.

      Cantrip Upgrade. The damage increases by 1d8 when you reach levels 5 (2d8), 11 (3d8), and 17 (4d8).
  - name: Friends
    spell_save_dc: WIS +8
    effects: Charm
    range: 10 ft.
    casting_time: Action
    componenets: Semantic, Material
    material_com: some makeup
    duration: Concentration, up to 1 minute
    school: Enchantment
    desc: |-
      You magically emanate a sense of friendship toward one creature you can see within range. The target must succeed on a Wisdom saving throw or have the [[Charmed]] condition for the duration. The target succeeds automatically if it isn't a [[Humanoid]], if you're fighting it, or if you have cast this spell on it within the past 24 hours.

      The spell ends early if the target takes damage or if you make an [[Attack Rolls]], deal damage, or force anyone to make a saving throw. When the spell ends, the target knows it was [[Charmed]] by you.
  - name: Mage Hand
    range: 30 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: 1 minute
    school: Conjuration
    desc: |-
      A spectral, floating hand appears at a point you choose within range. The hand lasts for the duration. The hand vanishes if it is ever more than 30 feet away from you or if you cast this spell again.

      When you cast the spell, you can use the hand to manipulate an object, open an unlocked door or container, stow or retrieve an item from an open container, or pour the contents out of a vial.

      As a Magic action on your later turns, you can control the hand thus again. As part of that action, you can move the hand up to 30 feet.

      The hand can't attack, activate magic items, or carry more than 10 pounds.
  - name: Prestidigitation
    range: 10 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: 1 hour
    school: Transmutation
    desc: |-
      You create a magical effect within range. Choose the effect from the options below. If you cast this spell multiple times, you can have up to three of its non-instantaneous effects active at a time.

      **Sensory Effect:** You create an instantaneous, harmless sensory effect, such as a shower of sparks, a puff of wind, faint musical notes, or an odd odor.

      **Fire Play:** You instantaneously light or snuff out a candle, a torch, or a small campfire.

      **Clean or Soil:** You instantaneously clean or soil an object no larger than 1 cubic foot.

      **Minor Sensation:** You chill, warm, or flavor up to 1 cubic foot of nonliving material for 1 hour.

      **Magic Mark:** You make a color, a small mark, or a symbol appear on an object or a surface for 1 hour.

      **Minor Creation:** You create a nonmagical trinket or an illusory image that can fit in your hand. It lasts until the end of your next turn. A trinket can deal no damage and has no monetary worth.
tab_2_2:
  - name: Alarm
    effects: Audible Alarm or Mental Alarm
    range: 30 ft.
    casting_time: 1 minute
    ritual: "Yes"
    componenets: Vocal, Semantic, Material
    material_com: a bell and silver wire
    duration: 8 hours
    school: Abjuration
    desc: |-
      You set an alarm against intrusion. Choose a door, a window, or an area within range that is no larger than a 20-foot Cube. Until the spell ends, an alarm alerts you whenever a creature touches or enters the warded area. When you cast the spell, you can designate creatures that won't set off the alarm. You also choose whether the alarm is audible or mental:

      Audible Alarm. The alarm produces the sound of a handbell for 10 seconds within 60 feet of the warded area.

      Mental Alarm. You are alerted by a mental ping if you are within 1 mile of the warded area. This ping awakens you if you're asleep.
  - name: Armor of Aathys
    damage: 5 Cold
    effects: 5 Temp HP
    range: Self
    casting_time: Bonus Action
    componenets: Vocal, Semantic, Material
    material_com: A shard of blue glass
    duration: 1 hour
    school: Abjuration
    desc: |-
      Protective magical frost surrounds you. You gain 5 Temporary Hit Points. If a creature hits you with a melee attack roll before the spell ends, the creature takes 5 Cold damage. The spell ends early if you have no Temporary Hit Points.

      Using a Higher-Level Spell Slot. The Temporary Hit Points and the Cold damage both increase by 5 for each spell slot level above 1.
  - name: Burning Hands
    spell_save_dc: Dex 16
    damage: 3d6 Fire
    effects: Non carried item burning
    range: Self
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Instantaneous
    school: Evocation
    desc: |-
      A thin sheet of flames shoots forth from you. Each creature in a 15-foot Cone makes a Dexterity saving throw, taking 3d6 Fire damage on a failed save or half as much damage on a successful one.

      Flammable objects in the Cone that aren't being worn or carried start burning.

      Using a Higher-Level Spell Slot. The damage increases by 1d6 for each spell slot level above 1.
  - name: Mage Armor
    effects: AC 13+Dex
    range: Touch
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a piece of cured leather
    duration: 8 hours
    school: Abjuration
    desc: You touch a willing creature who isn't wearing armor. Until the spell ends, the target's base AC becomes 13 plus its Dexterity modifier. The spell ends early if the target dons armor.
  - name: Shield
    effects: +5 AC
    desc: An imperceptible barrier of magical force protects you. Until the start of your next turn, you have a +5 bonus to AC, including against the triggering attack, and you take no damage from Magic Missile.
    casting_time: Reaction, which you take when you are hit by an attack roll or targeted by the Magic Missile spell
    range: Self
    componenets: Vocal, Semantic
    duration: 1 round
    school: Abjuration
  - name: Witch Bolt
    spell_atk_bonus: "+8"
    damage: 2d12/1d12 Lightning
    range: 60 ft.
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a twig struck by lightning
    duration: 1 minute
    school: Evocation
    desc: |-
      A beam of crackling energy lances toward a creature within range, forming a sustained arc of lightning between you and the target. Make a ranged spell attack against it. On a hit, the target takes 2d12 Lightning damage.

      On each of your subsequent turns, you can take a [[Bonus Action]] to deal 1d12 Lightning damage to the target automatically, even if the first attack missed.

      The spell ends if the target is ever outside the spell's range or if it has Total Cover from you.

      **Using a Higher-Level Spell Slot:** The initial damage increases by 1d12 for each spell slot level above 1.
tab_3:
  - name: Arcane Lock
    effects: its a lock but magic
    range: Touch
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: old dust worth 25+ GP, which the spell consumes
    duration: Until Dispelled
    school: Abjuration
    desc: You touch a closed door, window, gate, container, or hatch and magically lock it for the duration. This lock can't be unlocked by any nonmagical means. You and any creatures you designate when you cast the spell can open and close the object despite the lock. You can also set a password that, when spoken within 5 feet of the object, unlocks it for 1 minute.
  - name: Phantasmal Force
    spell_save_dc: Int 16
    damage: 2d8
    effects: Mind Fuck
    range: 60 ft.
    casting_time: Concentration, up to 1 minute
    componenets: Vocal, Semantic, Material
    material_com: a bit of fleece
    duration: Concentration, up to 1 minute
    school: Illusion
    desc: |-
      You attempt to craft an illusion in the mind of a creature you can see within range. The target makes an Intelligence saving throw. On a failed save, you create a phantasmal object, creature, or other phenomenon that is no larger than a 10-foot Cube and that is perceivable only to the target for the duration. The phantasm includes sound, temperature, and other stimuli.

      The target can take a Study action to examine the phantasm with an Intelligence (Investigation) check against your spell save DC. If the check succeeds, the target realizes that the phantasm is an illusion, and the spell ends.

      While affected by the spell, the target treats the phantasm as if it were real and rationalizes any illogical outcomes from interacting with it. For example, if the target steps through a phantasmal bridge and survives the fall, it believes the bridge exists and something else caused it to fall.

      An affected target can even take damage from the illusion if the phantasm represents a dangerous creature or hazard. On each of your turns, such a phantasm can deal 2d8 Psychic damage to the target if it is in the phantasm's area or within 5 feet of the phantasm. The target perceives the damage as a type appropriate to the illusion.
tab_4:
  - name: Fireball
    spell_save_dc: Dex 16
    damage: 8d6 Fire
    effects: flammable objects burn
    range: 150 ft.
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a ball of bat guano and sulfur
    duration: Instantaneous
    school: Evocation
    desc: |-
      A bright streak flashes from you to a point you choose within range and then blossoms with a low roar into a fiery explosion. Each creature in a 20-foot-radius Sphere centered on that point makes a Dexterity saving throw, taking 8d6 Fire damage on a failed save or half as much damage on a successful one.

      Flammable objects in the area that aren't being worn or carried start burning.

      Using a Higher-Level Spell Slot. The damage increases by 1d6 for each spell slot level above 3.
  - name: Haste
    effects: Buff
    range: 30 ft.
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a shaving of licorice root
    duration: Concentration, up to 1 minute
    school: Transmutation
    desc: |-
      Choose a willing creature that you can see within range. Until the spell ends, the target's Speed is doubled, it gains a +2 bonus to Armor Class, it has Advantage on Dexterity saving throws, and it gains an additional action on each of its turns. That action can be used to take only the Attack (one attack only), Dash, Disengage, Hide, or Utilize action.

      When the spell ends, the target is Incapacitated and has a Speed of 0 until the end of its next turn, as a wave of lethargy washes over it.
  - name: Leomund’s Tiny Hut
    effects: Dirt
    range: Self
    casting_time: 1 Minute
    ritual: "Yes"
    componenets: Vocal, Semantic, Material
    material_com: a crystal bead
    duration: 8 hours
    school: Evocation
    desc: |-
      A 10-foot Emanation springs into existence around you and remains stationary for the duration. The spell fails when you cast it if the Emanation isn't big enough to fully encapsulate all creatures in its area.

      Creatures and objects within the Emanation when you cast the spell can move through it freely. All other creatures and objects are barred from passing through it. Spells of level 3 or lower can't be cast through it, and the effects of such spells can't extend into it.

      The atmosphere inside the Emanation is comfortable and dry, regardless of the weather outside. Until the spell ends, you can command the interior to have Dim Light or Darkness (no action required). The Emanation is opaque from the outside and of any color you choose, but it's transparent from the inside.

      The spell ends early if you leave the Emanation or if you cast it again.
  - name: Stinking Cloud
    spell_save_dc: Con 16
    effects: Heavily Obscured & Poisoned
    range: 90 ft.
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a rotten egg
    duration: Concentration, up to 1 minute
    school: Conjuration
    desc: |-
      You create a 20-foot-radius Sphere of yellow, nauseating gas centered on a point within range. The cloud is Heavily Obscured. The cloud lingers in the air for the duration or until a strong wind (such as the one created by Gust of Wind) disperses it.

      Each creature that starts its turn in the Sphere must succeed on a Constitution saving throw or have the Poisoned condition until the end of the current turn. While Poisoned in this way, the creature can't take an action or a Bonus Action.
tab_5:
  - name: Fire Shield
    damage: 2d8
    effects: Resistance
    range: Self
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a bit of phosphorus or a firefly
    duration: 10 minutes
    school: Evocation
    desc: |-
      Wispy flames wreathe your body for the duration, shedding Bright Light in a 10-foot radius and Dim Light for an additional 10 feet.

      The flames provide you with a warm shield or a chill shield, as you choose. The warm shield grants you Resistance to Cold damage, and the chill shield grants you Resistance to Fire damage.

      In addition, whenever a creature within 5 feet of you hits you with a melee attack roll, the shield erupts with flame. The attacker takes 2d8 Fire damage from a warm shield or 2d8 Cold damage from a chill shield.
  - name: Phantasmal Killer
    spell_save_dc: Wis 16
    damage: 4d10
    effects: Dis on ability checks & attk
    range: 120 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Concentration, up to 1 minute
    school: illusion
    desc: |-
      You tap into the nightmares of a creature you can see within range and create an illusion of its deepest fears, visible only to that creature. The target makes a Wisdom saving throw. On a failed save, the target takes 4d10 Psychic damage and has Disadvantage on ability checks and attack rolls for the duration. On a successful save, the target takes half as much damage, and the spell ends.

      For the duration, the target makes a Wisdom saving throw at the end of each of its turns. On a failed save, it takes the Psychic damage again. On a successful save, the spell ends.

      Using a Higher-Level Spell Slot. The damage increases by 1d10 for each spell slot level above 4.
  - name: Polymorph
    spell_save_dc: Wis 16
    range: 60 ft.
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a caterpillar cacoon
    duration: Concentration, up to 1 hour
    school: Transmutation
    desc: |-
      You attempt to transform a creature that you can see within range into a Beast. The target must succeed on a Wisdom saving throw or shape-shift into Beast form for the duration. That form can be any Beast you choose that has a Challenge Rating equal to or less than the target's (or the target's level if it doesn't have a Challenge Rating). The target's game statistics are replaced by the stat block of the chosen Beast, but the target retains its alignment, personality, creature type, Hit Points, and Hit Point Dice.

      The target gains a number of Temporary Hit Points equal to the Hit Points of the Beast form. These Temporary Hit Points vanish if any remain when the spell ends. The spell ends early on the target if it has no Temporary Hit Points left.

      The target is limited in the actions it can perform by the anatomy of its new form, and it can't speak or cast spells.

      The target's gear melds into the new form. The creature can't use or otherwise benefit from any of that equipment.
  - name: Vitriolic Sphere
    spell_save_dc: Dex 16
    damage: 10d4 Acid
    range: 150 ft.
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a drop of bile
    duration: Instantaneous
    school: Evocation
    desc: |-
      You point at a location within range, and a glowing, 1-foot-diameter ball of acid streaks there and explodes in a 20-foot-radius Sphere. Each creature in that area makes a Dexterity saving throw. On a failed save, a creature takes 10d4 Acid damage and another 5d4 Acid damage at the end of its next turn. On a successful save, a creature takes half the initial damage only.

      Using a Higher-Level Spell Slot. The initial damage increases by 2d4 for each spell slot level above 4.
spell_slots:
  - name: 1st Level
    max: 1
    used: 0
    templateMax: 1
  - name: 2nd Level
    max: 1
    used: 0
    templateMax: 1
  - name: 3rd Level
    max: 1
    used: 0
    templateMax: 1
  - name: 4th Level
    max: 1
    used: 0
    templateMax: 1
  - name: 5th Level
    max: 1
    used: 0
    templateMax: 1
  - name: 6th Level
    max: 1
    used: 0
    templateMax: 1
  - name: 7th Level
    max: 1
    used: 0
    templateMax: 1
  - name: 8th Level
    max: 1
    used: 0
    templateMax: 1
  - name: 9th Level
    max: 1
    used: 0
    templateMax: 1
saves_4:
  - Strength: 3
  - Constitution: 4
senses: Darkvision 60 ft., Passive Perception 15, Passive Insight 11, Passive Stealth 12
languages: Common, Dwarvish
---
