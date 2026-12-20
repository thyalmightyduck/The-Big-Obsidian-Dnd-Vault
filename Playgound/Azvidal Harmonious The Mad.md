---
statblock: true
atlas-template: 5e-2024-rules-fixed-j4zhwk
name: Azvidal Harmonious The Mad
image: atlas-vtt/assets/Azvidal_Harmonious_The_Mad_1797807226057_sga3ux.webp
cr: Lvl 9
type: Eladrin (Variant) Wizard/Fighter
hp: 57
size: Medium
ac: 14
initiative: 4
speed: 30 ft.
stats:
  - 8
  - 18
  - 12
  - 16
  - 13
  - 10
skillsaves:
  - Acrobatics: 4
  - Animal Handling: 1
  - Arcana 7 Athletics: -1
  - Deception: 0
  - History: 3
  - Insight: 5
  - Intimidation: 3
  - Investigation: 3
  - Medicine: 1
  - Nature: 3
  - Perception: 9
  - Performance: 0
  - Persuasion: 0
  - Religion: 3
  - Sleight of Hand: 8
  - Stealth: 4
  - Survival: 1
damage_immunities: Magical Sleep
senses: Passive Perception 19, Passive Insight 15, Passive Stealth 14
languages: Common, Deep Speech, Elvish, Primordal
spellcasting_6:
  - [Intelligence, 3, 15, 7]
  - []
spellcasting:
  - name: Control Flames
    effects: Control
    range: 60 ft.
    casting_time: Action
    componenets: Semantic
    duration: Instantaneous
    school: Transmutation
    desc: |-
      You choose nonmagical flame that you can see within range and that fits within a 5-foot cube. You affect it in one of the following ways:

      You instantaneously expand the flame 5 feet in one direction, provided that wood or other fuel is present in the new location.
      You instantaneously extinguish the flames within the cube.
      You double or halve the area of bright light and dim light cast by the flame, change its color, or both. The change lasts for 1 hour.
      You cause simple shapes—such as the vague form of a creature, an inanimate object, or a location—to appear within the flames and animate as you like. The shapes last for 1 hour.
      If you cast this spell multiple times, you can have up to three of its non-instantaneous effects active at a time, and you can dismiss such an effect as an action.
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
  - name: Mending
    effects: Utility
    range: Touch
    casting_time: 1 Minute
    componenets: Vocal, Semantic, Material
    material_com: two lodestones
    duration: Instantaneous
    school: Transmutation
    desc: |-
      This spell repairs a single break or tear in an object you touch, such as a broken chain link, two halves of a broken key, a torn cloak, or a leaking wineskin. As long as the break or tear is no larger than 1 foot in any dimension, you mend it, leaving no trace of the former damage.

      This spell can physically repair a magic item, but it can’t restore magic to such an object.
  - name: Minor Illusion
    effects: Control
    range: 30 ft. 5 ft. Cube
    casting_time: Action
    componenets: Semantic, Material
    material_com: a bit of fleece
    duration: 1 Minute
    school: Illusion
    desc: |-
      You create a sound or an image of an object within range that lasts for the duration. See the descriptions below for the effects of each. The illusion ends if you cast this spell again.

      If a creature takes a Study action to examine the sound or image, the creature can determine that it is an illusion with a successful Intelligence (Investigation) check against your spell save DC. If a creature discerns the illusion for what it is, the illusion becomes faint to the creature.

      Sound. If you create a sound, its volume can range from a whisper to a scream. It can be your voice, someone else’s voice, a lion’s roar, a beating of drums, or any other sound you choose. The sound continues unabated throughout the duration, or you can make discrete sounds at different times before the spell ends.

      Image. If you create an image of an object—such as a chair, muddy footprints, or a small chest—it must be no larger than a 5-foot Cube. The image can’t create sound, light, smell, or any other sensory effect. Physical interaction with the image reveals it to be an illusion, since things can pass through it.
tab_2_2:
  - name: Comprehend Languages
    effects: Social
    range: Self
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a pinch of soot and salt
    duration: 1 hour
    school: Divination
    desc: For the duration, you understand the literal meaning of any language that you hear or see signed. You also understand any written language that you see, but you must be touching the surface on which the words are written. It takes about 1 minute to read one page of text. This spell doesn’t decode symbols or secret messages.
  - name: Feather Fall
    effects: Utility
    range: 60 ft.
    casting_time: 1 reaction, which you take when you or a creature you can see within 60 feet of you falls
    componenets: Vocal, Material
    material_com: a small feather or piece of down
    duration: 1 Minute
    school: Transmutation
    desc: Choose up to five falling creatures within range. A falling creature’s rate of descent slows to 60 feet per round until the spell ends. If a creature lands before the spell ends, the creature takes no damage from the fall, and the spell ends for that creature.
  - name: Ice Knife
    spell_atk_bonus: "+7"
    damage: 1d10
    range: 60 ft. 5 ft. Sphere
    casting_time: Action
    componenets: Semantic, Material
    material_com: a drop of water or a piece of ice
    duration: Instantaneous
    school: Conjuration
    desc: |-
      You create a shard of ice and fling it at one creature within range. Make a ranged spell attack against the target. On a hit, the target takes 1d10 Piercing damage. Hit or miss, the shard then explodes. The target and each creature within 5 feet of it must succeed on a Dexterity saving throw or take 2d6 Cold damage.

      Using a Higher-Level Spell Slot. The Cold damage increases by 1d6 for each spell slot level above 1.
  - name: Identify
    effects: Detection
    range: Touch
    casting_time: 11 Minutes
    ritual: "Yes"
    componenets: Vocal, Semantic, Material
    material_com: a pearl worth 100+ GP
    duration: Instantaneous
    school: Divination
    desc: |-
      You touch an object throughout the spell’s casting. If the object is a magic item or some other magical object, you learn its properties and how to use them, whether it requires Attunement, and how many charges it has, if any. You learn whether any ongoing spells are affecting the item and what they are. If the item was created by a spell, you learn that spell’s name.

      If you instead touch a creature throughout the casting, you learn which ongoing spells, if any, are currently affecting it.
  - name: Magic Missile
    damage: 1d4+1 Force
    range: 120 ft.
    casting_time: Actoin
    componenets: Vocal, Semantic
    duration: Instantaneous
    school: Evocation
    desc: |-
      You create three glowing darts of magical force. Each dart strikes a creature of your choice that you can see within range. A dart deals 1d4 + 1 Force damage to its target. The darts all strike simultaneously, and you can direct them to hit one creature or several.

      Using a Higher-Level Spell Slot. The spell creates one more dart for each spell slot level above 1.
---
