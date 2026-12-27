---
statblock: true
atlas-template: 5e-2024-rules-fixed-j4zhwk
name: Goobus Scion of Brainrot
image: atlas-vtt/assets/Screenshot_2026_12_20_144029_1797806471197_6gs2bj.webp
cr: Lvl 9
type: Goblin Sorcerer
hp: 65
size: Medium
ac: 14
initiative: 1
speed: 30 ft.
stats:
  - 11
  - 12
  - 15
  - 14
  - 12
  - 16
skillsaves:
  - Acrobatic: 1
  - Animal Handling: 1
  - Arcana: 1
  - Athletics: 4
  - Deception: 7
  - History: 2
  - Insght: 5
  - Intimidtion: 3
  - Investigation: 2
  - Medicine: 1
  - Nature: 2
  - Perception: 5
  - Performance: 3
  - Persuasion: 3
  - Religion: 2
  - Sleight of Hand: 1
  - Stealth: 1
  - Survival: 1
damage_resistances: Acid
senses: Passive Perception 15, Passive Insight 15, Passive Stealth 11
languages: Common, Goblin
spellcasting_6:
  - [Charisma, 3, 15, 7]
  - []
spellcasting:
  - name: Druidcraft
    effects: Utility
    range: 30 ft.
    casting_time: Action
    duration: Instantaneous
    school: Transmutation
    desc: |-
      Whispering to the spirits of nature, you create one of the following effects within range.

      Weather Sensor. You create a Tiny, harmless sensory effect that predicts what the weather will be at your location for the next 24 hours. The effect might manifest as a golden orb for clear skies, a cloud for rain, falling snowflakes for snow, and so on. This effect persists for 1 round.

      Bloom. You instantly make a flower blossom, a seed pod open, or a leaf bud bloom.

      Sensory Effect. You create a harmless sensory effect, such as falling leaves, spectral dancing fairies, a gentle breeze, the sound of an animal, or the faint odor of skunk. The effect must fit in a 5-foot Cube.

      Fire Play. You light or snuff out a candle, a torch, or a campfire.
  - name: Fire Bolt
    spell_atk_bonus: "+7"
    damage: 2d10 Fire
    range: 120 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Instantaneous
    school: Evocation
    desc: |-
      You hurl a mote of fire at a creature or an object within range. Make a ranged spell attack against the target. On a hit, the target takes 1d10 Fire damage. A flammable object hit by this spell starts burning if it isn’t being worn or carried.

      Cantrip Upgrade. The damage increases by 1d10 when you reach levels 5 (2d10), 11 (3d10), and 17 (4d10).
  - name: Frostbite
    spell_save_dc: CON 15
    damage: 2d6 Cold
    range: 60 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Instantaneous
    school: Evocation
    desc: |-
      You cause numbing frost to form on one creature that you can see within range. The target must make a Constitution saving throw. On a failed save, the target takes 1d6 cold damage, and it has disadvantage on the next weapon attack roll it makes before the end of its next turn.

      The spell’s damage increases by 1d6 when you reach 5th level (2d6), 11th level (3d6), and 17th level (4d6).
  - name: Light
    effects: Creation
    range: Touch
    casting_time: Action
    componenets: Vocal, Material
    material_com: a firefly of phosphorescent moss
    duration: 1 hour
    school: Evocation
    desc: |-
      You touch one Large or smaller object that isn’t being worn or carried by someone else. Until the spell ends, the object sheds Bright Light in a 20-foot radius and Dim Light for an additional 20 feet. The light can be colored as you like.

      Covering the object with something opaque blocks the light. The spell ends if you cast it again.
  - name: Mage Hand
    effects: Utility
    range: 30 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: 1 Minute
    school: Conjuration
    desc: |-
      A spectral, floating hand appears at a point you choose within range. The hand lasts for the duration. The hand vanishes if it is ever more than 30 feet away from you or if you cast this spell again.

      When you cast the spell, you can use the hand to manipulate an object, open an unlocked door or container, stow or retrieve an item from an open container, or pour the contents out of a vial.

      As a Magic action on your later turns, you can control the hand thus again. As part of that action, you can move the hand up to 30 feet.

      The hand can’t attack, activate magic items, or carry more than 10 pounds.
  - name: Mending
    effects: Utility
    range: Touch
    casting_time: 1 minute
    componenets: Vocal, Semantic, Material
    material_com: two lodestones
    duration: Instantaneous
    school: Transmutation
    desc: |-
      This spell repairs a single break or tear in an object you touch, such as a broken chain link, two halves of a broken key, a torn cloak, or a leaking wineskin. As long as the break or tear is no larger than 1 foot in any dimension, you mend it, leaving no trace of the former damage.

      This spell can physically repair a magic item, but it can’t restore magic to such an object.
  - name: Sacred Flame
    spell_save_dc: DEX 15
    damage: 2d8 Radiant
    range: 60 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Instantaneous
    school: Evocation
    desc: |-
      Flame-like radiance descends on a creature that you can see within range. The target must succeed on a Dexterity saving throw or take 1d8 Radiant damage. The target gains no benefit from Half Cover or Three-Quarters Cover for this save.

      Cantrip Upgrade. The damage increases by 1d8 when you reach levels 5 (2d8), 11 (3d8), and 17 (4d8).
  - name: Spare the Dying
    effects: Healing
    range: 15 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Instantaneous
    school: Necromancy
    desc: |-
      Choose a creature within range that has 0 Hit Points and isn’t dead. The creature becomes Stable.

      Cantrip Upgrade. The range doubles when you reach levels 5 (30 feet), 11 (60 feet), and 17 (120 feet).
  - name: True Strike
    damage: 1d6+3 Radiant
    range: Self
    casting_time: Aciton
    componenets: Semantic, Material
    material_com: a weapon with which you have proficiency and that is worth 1+ CP
    duration: Instantaneous
    school: Divination
    desc: |-
      Guided by a flash of magical insight, you make one attack with the weapon used in the spell’s casting. The attack uses your spellcasting ability for the attack and damage rolls instead of using Strength or Dexterity. If the attack deals damage, it can be Radiant damage or the weapon’s normal damage type (your choice).

      Cantrip Upgrade. Whether you deal Radiant damage or the weapon’s normal damage type, the attack deals extra Radiant damage when you reach levels 5 (1d6), 11 (2d6), and 17 (3d6).
tab_2_2:
  - name: Chromatic Orb
    spell_atk_bonus: "+7"
    damage: 3d8
    range: 90 ft.
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a diamond worth 50+ GP
    duration: Instantaneous
    school: Evocation
    desc: |-
      You hurl an orb of energy at a target within range. Choose Acid, Cold, Fire, Lightning, Poison, or Thunder for the type of orb you create, and then make a ranged spell attack against the target. On a hit, the target takes 3d8 damage of the chosen type.

      If you roll the same number on two or more of the d8s, the orb leaps to a different target of your choice within 30 feet of the target. Make an attack roll against the new target, and make a new damage roll. The orb can’t leap again unless you cast the spell with a level 2+ spell slot.

      Using a Higher-Level Spell Slot. The damage increases by 1d8 for each spell slot level above 1. The orb can leap a maximum number of times equal to the level of the slot expended, and a creature can be targeted only once by each casting of this spell.
  - name: Command
    spell_save_dc: WIS 15
    effects: Prone
    range: 60 ft.
    casting_time: Action
    componenets: Vocal
    duration: Instantaneous
    school: Enchantment
    desc: |-
      You speak a one-word command to a creature you can see within range. The target must succeed on a Wisdom saving throw or follow the command on its next turn. Choose the command from these options:

      Approach. The target moves toward you by the shortest and most direct route, ending its turn if it moves within 5 feet of you.

      Drop. The target drops whatever it is holding and then ends its turn.

      Flee. The target spends its turn moving away from you by the fastest available means.

      Grovel. The target has the Prone condition and then ends its turn.

      Halt. On its turn, the target doesn’t move and takes no action or Bonus Action.

      Using a Higher-Level Spell Slot. You can affect one additional creature for each spell slot level above 1.
  - name: Comprehend Languages
    effects: Social
    range: Self
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a pinch of soot and salt
    duration: 1 hour
    school: Divination
    desc: For the duration, you understand the literal meaning of any language that you hear or see signed. You also understand any written language that you see, but you must be touching the surface on which the words are written. It takes about 1 minute to read one page of text. This spell doesn’t decode symbols or secret messages.
  - name: Cure Wounds
    damage: 1d8+3 Healing
    effects: Healing
    range: Touch
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Instantaneous
    school: Abjuration
    desc: |-
      A creature you touch regains a number of Hit Points equal to 2d8 plus your spellcasting ability modifier.

      Using a Higher-Level Spell Slot. The healing increases by 2d8 for each spell slot level above 1.
  - name: Feather Fall
    effects: Utility
    range: 60 ft.
    casting_time: Reaction, which you take when you or a creature you can see within 60 feet of you falls
    componenets: Vocal, Material
    material_com: a small feather or piece of down
    duration: 1 minute
    school: Transmutation
    desc: Choose up to five falling creatures within range. A falling creature’s rate of descent slows to 60 feet per round until the spell ends. If a creature lands before the spell ends, the creature takes no damage from the fall, and the spell ends for that creature.
  - name: Healing Word
    damage: 2d4+3 Healing
    effects: Healing
    range: 60 ft.
    casting_time: Bonus Action
    componenets: Vocal
    duration: Instantaneous
    school: Abjuration
    desc: |-
      A creature of your choice that you can see within range regains Hit Points equal to 2d4 plus your spellcasting ability modifier.

      Using a Higher-Level Spell Slot. The healing increases by 2d4 for each spell slot level above 1.
  - name: Sleep
    spell_save_dc: WIS 15
    effects: Incapacitated
    range: 60 ft. 5 ft. Sphere
    casting_time: Action
    duration: Concentration, up to 1 minute
    school: Enchantment
    desc: |-
      Each creature of your choice in a 5-foot-radius Sphere centered on a point within range must succeed on a Wisdom saving throw or have the Incapacitated condition until the end of its next turn, at which point it must repeat the save. If the target fails the second save, the target has the Unconscious condition for the duration. The spell ends on a target if it takes damage or someone within 5 feet of it takes an action to shake it out of the spell’s effect.

      Creatures that don’t sleep, such as elves, or that have Immunity to the Exhaustion condition automatically succeed on saves against this spell.
tab_3:
  - name: Alter Self
    effects: Shapechanging
    range: Self
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Concentration, up to 1 hour
    school: Transmutation
    desc: |-
      You alter your physical form. Choose one of the following options. Its effects last for the duration, during which you can take a Magic action to replace the option you chose with a different one.

      Aquatic Adaptation. You sprout gills and grow webs between your fingers. You can breathe underwater and gain a Swim Speed equal to your Speed.

      Change Appearance. You alter your appearance. You decide what you look like, including your height, weight, facial features, sound of your voice, hair length, coloration, and other distinguishing characteristics. You can make yourself appear as a member of another species, though none of your statistics change. You can’t appear as a creature of a different size, and your basic shape stays the same; if you’re bipedal, you can’t use this spell to become quadrupedal, for instance. For the duration, you can take a Magic action to change your appearance in this way again.

      Natural Weapons. You grow claws (Slashing), fangs (Piercing), horns (Piercing), or hooves (Bludgeoning). When you use your Unarmed Strike to deal damage with that new growth, it deals 1d6 damage of the type in parentheses instead of dealing the normal damage for your Unarmed Strike, and you use your spellcasting ability modifier for the attack and damage rolls rather than using Strength.
  - name: Dragon's Breath
    spell_save_dc: DEX 15
    damage: 3d6
    range: Touch 15 ft. Cone
    casting_time: Bonus Action
    componenets: Vocal, Semantic, Material
    material_com: a hot pepper
    duration: Concentration, up to 1 minute
    school: Transmutation
    desc: |-
      You touch one willing creature, and choose Acid, Cold, Fire, Lightning, or Poison. Until the spell ends, the target can take a Magic action to exhale a 15-foot Cone. Each creature in that area makes a Dexterity saving throw, taking 3d6 damage of the chosen type on a failed save or half as much damage on a successful one.

      Using a Higher-Level Spell Slot. The damage increases by 1d6 for each spell slot level above 2.
  - name: Invisibility
    effects: Invisible
    range: Touch
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: an eyelash in gum arabic
    duration: Concentration, up to 1 hour
    school: Illusion
    desc: |-
      A creature you touch has the Invisible condition until the spell ends. The spell ends early immediately after the target makes an attack roll, deals damage, or casts a spell.

      Using a Higher-Level Spell Slot. You can target one additional creature for each spell slot level above 2.
tab_4:
  - name: Counter Spell
    desc: You attempt to interrupt a creature in the process of casting a spell. The creature makes a Constitution saving throw. On a failed save, the spell dissipates with no effect, and the action, Bonus Action, or Reaction used to cast it is wasted. If that spell was cast with a spell slot, the slot isn’t expended.
    casting_time: 1 reaction, which you take when you see a creature within 60 feet of yourself casting a spell with Verbal, Somatic, or Material components
    spell_save_dc: CON 15
    effects: Negation
    range: 60 ft.
    componenets: Semantic
    duration: Instantaneous
    school: Abjuration
  - name: Fear
    spell_save_dc: WIS 15
    effects: Frightened
    range: Self
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a white feather
    duration: Concentration, up to 1 hour
    school: Illusion
    desc: |-
      Each creature in a 30-foot Cone must succeed on a Wisdom saving throw or drop whatever it is holding and have the Frightened condition for the duration.

      A Frightened creature takes the Dash action and moves away from you by the safest route on each of its turns unless there is nowhere to move. If the creature ends its turn in a space where it doesn’t have line of sight to you, the creature makes a Wisdom saving throw. On a successful save, the spell ends on that creature.
  - name: You touch a willing creature. For the duration, the target gains a Fly Speed of 60 feet and can hover. When the spell ends, the target falls if it is still aloft unless it can stop the fall.  Using a Higher-Level Spell Slot. You can target one additional creature for each spell slot level above 3.
    effects: Movement
    range: Touch
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a feather
    duration: Concentration, up to 10 minutes
    school: Transmutation
    desc: |-
      You touch a willing creature. For the duration, the target gains a Fly Speed of 60 feet and can hover. When the spell ends, the target falls if it is still aloft unless it can stop the fall.

      Using a Higher-Level Spell Slot. You can target one additional creature for each spell slot level above 3.
  - name: Gaseous Form
    effects: Buff
    range: Touch
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a bit of gauze
    duration: Concentration, up to 1 hour
    school: Transmutation
    desc: |-
      A willing creature you touch shape-shifts, along with everything it’s wearing and carrying, into a misty cloud for the duration. The spell ends on the target if it drops to 0 Hit Points or if it takes a Magic action to end the spell on itself.

      While in this form, the target’s only method of movement is a Fly Speed of 10 feet, and it can hover. The target can enter and occupy the space of another creature. The target has Resistance to Bludgeoning, Piercing, and Slashing damage; it has Immunity to the Prone condition; and it has Advantage on Strength, Dexterity, and Constitution saving throws. The target can pass through narrow openings, but it treats liquids as though they were solid surfaces.

      The target can’t talk or manipulate objects, and any objects it was carrying or holding can’t be dropped, used, or otherwise interacted with. Finally, the target can’t attack or cast spells.

      Using a Higher-Level Spell Slot. You can target one additional creature for each spell slot level above 3.
  - name: Vampiric Touch
    spell_atk_bonus: "+7"
    damage: 3d6 Necrotic
    range: Self
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Concentration, up to 1 minute
    school: Necromancy
    desc: |-
      The touch of your shadow-wreathed hand can siphon life force from others to heal your wounds. Make a melee spell attack against one creature within reach. On a hit, the target takes 3d6 Necrotic damage, and you regain Hit Points equal to half the amount of Necrotic damage dealt.

      Until the spell ends, you can make the attack again on each of your turns as a Magic action, targeting the same creature or a different one.

      Using a Higher-Level Spell Slot. The damage increases by 1d6 for each spell slot level above 3.
  - name: Water Breathing
    effects: Buff
    range: 30 ft.
    casting_time: Action
    ritual: "Yes"
    componenets: Vocal, Semantic, Material
    material_com: a short reed
    duration: 24 hours
    school: Transmutation
    desc: This spell grants up to ten willing creatures of your choice within range the ability to breathe underwater until the spell ends. Affected creatures also retain their normal mode of respiration.
tab_5:
  - name: Arcane Eye
    effects: Detection
    range: 30 ft.
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a bit of bat fur
    duration: Concentration, up to 1 hour
    school: Divination
    desc: |-
      You create an Invisible, invulnerable eye within range that hovers for the duration. You mentally receive visual information from the eye, which can see in every direction. It also has Darkvision with a range of 30 feet.

      As a Bonus Action, you can move the eye up to 30 feet in any direction. A solid barrier blocks the eye’s movement, but the eye can pass through an opening as small as 1 inch in diameter.
  - name: Banishment
    spell_save_dc: CHA 5
    effects: Control
    range: 30 ft.
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a pentacle
    duration: Concentration, up to 1 minute
    school: Abjuration
    desc: |-
      One creature that you can see within range must succeed on a Charisma saving throw or be transported to a harmless demiplane for the duration. While there, the target has the Incapacitated condition. When the spell ends, the target reappears in the space it left or in the nearest unoccupied space if that space is occupied.

      If the target is an Aberration, a Celestial, an Elemental, a Fey, or a Fiend, the target doesn’t return if the spell lasts for 1 minute. The target is instead transported to a random location on a plane (DM’s choice) associated with its creature type.

      Using a Higher-Level Spell Slot. You can target one additional creature for each spell slot level above 4.
  - name: Charm Monster
    spell_atk_bonus: WIS 15
    effects: Charmed
    range: 30 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: 1 hour
    school: Enchantment
    desc: |-
      One creature you can see within range makes a Wisdom saving throw. It does so with Advantage if you or your allies are fighting it. On a failed save, the target has the Charmed condition until the spell ends or until you or your allies damage it. The Charmed creature is Friendly to you. When the spell ends, the target knows it was Charmed by you.

      Using a Higher-Level Spell Slot. You can target one additional creature for each spell slot level above 4.
  - name: Dominate Beast
    spell_save_dc: WIS 15
    effects: Charmed
    range: 60 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Concentration, up to 1 minute
    school: Enchantment
    desc: |-
      One Beast you can see within range must succeed on a Wisdom saving throw or have the Charmed condition for the duration. The target has Advantage on the save if you or your allies are fighting it. Whenever the target takes damage, it repeats the save, ending the spell on itself on a success.

      You have a telepathic link with the Charmed target while the two of you are on the same plane of existence. On your turn, you can use this link to issue commands to the target (no action required), such as “Attack that creature,” “Move over there,” or “Fetch that object.” The target does its best to obey on its turn. If it completes an order and doesn’t receive further direction from you, it acts and moves as it likes, focusing on protecting itself.

      You can command the target to take a Reaction but must take your own Reaction to do so.

      Using a Higher-Level Spell Slot. Your Concentration can last longer with a spell slot of level 5 (up to 10 minutes), 6 (up to 1 hour), or 7+ (up to 8 hours).
  - name: Greater Invisibility
    effects: Invisible
    range: Touch
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Concentration, up to 1 minute
    school: Illusion
    desc: A creature you touch has the Invisible condition until the spell ends.
  - name: Wall of Fire
    spell_atk_bonus: DEX 15
    damage: 5d8 Fire
    range: 120 ft.
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a piece of charcoal
    duration: Concentration, up to 1 minute
    school: Evocation
    desc: |-
      You create a wall of fire on a solid surface within range. You can make the wall up to 60 feet long, 20 feet high, and 1 foot thick, or a ringed wall up to 20 feet in diameter, 20 feet high, and 1 foot thick. The wall is opaque and lasts for the duration.

      When the wall appears, each creature in its area makes a Dexterity saving throw, taking 5d8 Fire damage on a failed save or half as much damage on a successful one.

      One side of the wall, selected by you when you cast this spell, deals 5d8 Fire damage to each creature that ends its turn within 10 feet of that side or inside the wall. A creature takes the same damage when it enters the wall for the first time on a turn or ends its turn there. The other side of the wall deals no damage.

      Using a Higher-Level Spell Slot. The damage increases by 1d8 for each spell slot level above 4.
tab_6:
  - name: Control Winds
    spell_save_dc: STR 15
    effects: Prone
    range: 300 ft. 100 ft. Cube
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Concentration, up to 1 hour
    school: Transmutation
    desc: |-
      You take control of the air in a 100-foot cube that you can see within range. Choose one of the following effects when you cast the spell. The effect lasts for the spell’s duration, unless you use your action on a later turn to switch to a different effect. You can also use your action to temporarily halt the effect or to restart one you’ve halted.

      Gusts. A wind picks up within the cube, continually blowing in a horizontal direction you designate. You choose the intensity of the wind: calm, moderate, or strong. If the wind is moderate or strong, ranged weapon attacks that enter or leave the cube or pass through it have disadvantage on their attack rolls. If the wind is strong, any creature moving against the wind must spend 1 extra foot of movement for each foot moved.

      Downdraft. You cause a sustained blast of strong wind to blow downward from the top of the cube. Ranged weapon attacks that pass through the cube or that are made against targets within it have disadvantage on their attack rolls. A creature must make a Strength saving throw if it flies into the cube for the first time on a turn or starts its turn there flying. On a failed save, the creature is knocked prone.

      Updraft. You cause a sustained updraft within the cube, rising upward from the cube’s bottom side. Creatures that end a fall within the cube take only half damage from the fall. When a creature in the cube makes a vertical jump, the creature can jump up to 10 feet higher than normal.
  - name: Legend Lore
    effects: Utility
    range: Self
    casting_time: 10 Minutes
    componenets: Vocal, Semantic, Material
    material_com: incense worth 250+ GP, which the spell consumes, and four ivory strips worth 50+ GP each
    duration: Instantaneous
    school: Divination
    desc: |-
      Name or describe a famous person, place, or object. The spell brings to your mind a brief summary of the significant lore about that famous thing, as described by the DM.

      The lore might consist of important details, amusing revelations, or even secret lore that has never been widely known. The more information you already know about the thing, the more precise and detailed the information you receive is. That information is accurate but might be couched in figurative language or poetry, as determined by the DM.

      If the famous thing you chose isn’t actually famous, you hear sad musical notes played on a trombone, and the spell fails.
  - name: Summon Dragon
    effects: Summon
    range: 60 ft.
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: an object with the image of a dragon engraved on it worth 500+ GP
    duration: Concentration, up to 1 hour
    school: Conjuration
    desc: |-
      You call forth a Dragon spirit. It manifests in an unoccupied space that you can see within range and uses the Draconic Spirit stat block. The creature disappears when it drops to 0 Hit Points or when the spell ends.

      The creature is an ally to you and your allies. In combat, the creature shares your Initiative count, but it takes its turn immediately after yours. It obeys your verbal commands (no action required by you). If you don’t issue any, it takes the Dodge action and uses its movement to avoid danger.

      Using a Higher-Level Spell Slot. Use the spell slot’s level for the spell’s level in the stat block.

      **Draconic Spirit:**
      Large Dragon, Neutral

      AC 14 + the spell’s level

      HP 50 + 10 for each spell level above 5

      Speed 30 ft., Fly 60 ft., Swim 30 ft.

       	 	Mod	Save
      STR	19	+4	+4
      DEX	14	+2	+2
      CON	17	+3	+3
       	 	Mod	Save
      INT	10	+0	+0
      WIS	14	+2	+2
      CHA	14	+2	+2
      Resistances Acid, Cold, Fire, Lightning, Poison

      Immunities Charmed, Frightened, Poisoned

      Senses Blindsight 30 ft., Darkvision 60 ft.; Passive Perception 12

      Languages Draconic, understands the languages you know

      CR None (XP 0; PB equals your Proficiency Bonus)

      Traits

      Shared Resistances. When you summon the spirit, choose one of its Resistances. You have Resistance to the chosen damage type until the spell ends.

      Actions

      Multiattack. The spirit makes a number of Rend attacks equal to half the spell’s level (round down), and it uses Breath Weapon.

      Rend. Melee Attack Roll: Bonus equals your spell attack modifier, reach 10 feet. Hit:1d6 + 4 + the spell’s level Piercing damage.

      Breath Weapon. Dexterity Saving Throw: DC equals your spell save DC, each creature in a 30-foot Cone. Failure: 2d6 damage of a type this spirit has Resistance to (your choice when you cast the spell). Success: Half damage.
  - name: Telekinesis
    effects: Control
    range: 60 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Concentration, up to 10 minutes
    school: Transmutation
    desc: |-
      You gain the ability to move or manipulate creatures or objects by thought. When you cast the spell and as a Magic action on your later turns before the spell ends, you can exert your will on one creature or object that you can see within range, causing the appropriate effect below. You can affect the same target round after round or choose a new one at any time. If you switch targets, the prior target is no longer affected by the spell.

      Creature. You can try to move a Huge or smaller creature. The target must succeed on a Strength saving throw, or you move it up to 30 feet in any direction within the spell’s range. Until the end of your next turn, the creature has the Restrained condition, and if you lift it into the air, it is suspended there. It falls at the end of your next turn unless you use this option on it again and it fails the save.

      Object. You can try to move a Huge or smaller object. If the object isn’t being worn or carried, you automatically move it up to 30 feet in any direction within the spell’s range.

      If the object is worn or carried by a creature, that creature must succeed on a Strength saving throw, or you pull the object away and move it up to 30 feet in any direction within the spell’s range.

      You can exert fine control on objects with your telekinetic grip, such as manipulating a simple tool, opening a door or a container, stowing or retrieving an item from an open container, or pouring the contents from a vial.
traits:
  - name: Innate sorcery
    uses: 9
    max_uses: 9
    desc: |-
      An event in your past left an indelible mark on you, infusing you with simmering magic. As a Bonus Action, you can unleash that magic for 1 minute, during which you gain the following benefits:

      The spell save DC of your Sorcerer spells increases by 1.
      You have Advantage on the attack rolls of Sorcerer spells you cast.
      You can use this feature twice, and you regain all expended uses of it when you finish a Long Rest.

      No Choice Made
      Innate Sorcery: 1 Bonus Action
      Uses:
      /
      Long Rest
  - name: Font of Magic
    uses: 9
    max_uses: 9
    desc: |-
      You can tap into the wellspring of magic within yourself. This wellspring is represented by Sorcery Points, which allow you to create a variety of magical effects.

      You have 2 Sorcery Points, and you gain more as you reach higher levels, as shown in the Sorcery Points column of the Sorcerer Features table. You can’t have more Sorcery Points than the number shown in the table for your level. You regain all expended Sorcery Points when you finish a Long Rest.

      You can use your Sorcery Points to fuel the options below, along with other features, such as Metamagic, that use those points.

      Converting Spell Slots to Sorcery Points. You can expend a spell slot to gain a number of Sorcery Points equal to the slot’s level (no action required).

      Creating Spell Slots. As a Bonus Action, you can transform unexpended Sorcery Points into one spell slot. The Creating Spell Slots table shows the cost of creating a spell slot of a given level, and it lists the minimum Sorcerer level you must be to create a slot. You can create a spell slot no higher than level 5.

      Any spell slot you create with this feature vanishes when you finish a Long Rest.

      Creating Spell Slots
      Spell Slot Level Sorcery Point Cost Min. Sorcerer Level
      1 2 2
      2 3 3
      3 5 5
      4 6 7
      5 7 9
  - name: Metamagic
---
