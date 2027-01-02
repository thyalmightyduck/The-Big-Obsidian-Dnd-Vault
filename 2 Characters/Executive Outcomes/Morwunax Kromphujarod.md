---
statblock: true
atlas-template: 5e-2024-rules-fixed-j4zhwk
name: Morwunax Kromphujarod
image: atlas-vtt/assets/Morwunax_Kromphujarod_1792266771707_wlmgz4.webp
cr: Level 9
type: Brass Dragonborn
hp: 68
size: Medium
ac: 19
initiative: 4
speed: "40"
stats:
  - 12
  - 18
  - 14
  - 12
  - 14
  - 12
skillsaves:
  - Athletics: 1
  - Acrobatic: 4
  - Sleight of Hand: 4
  - Stealth: 4
  - Arcana: 1
  - History: 1
  - Investigation: 7
  - Nature: 1
  - Religion: 4
  - Animal Handling: 2
  - Insight: 2
  - Medicine: 5
  - Perception: 8
  - Survival: 5
  - Deception: 3
  - Intimidation: 3
  - Performance: 3
  - Persuasion: 6
actions:
  - name: Longbow +1
    atk_bonus_dc: "+8"
    damage: 1d8 Piercieng
    range: 150/600ft
    desc: Slow
  - name: Breath Weapon
    save_dc: 13 Dex
    damage: 2d10 Fire
    range: 15ft Line/Cone
traits: []
tab_2_2:
  - name: Hunter's Mark
    damage: 1d6
    effects: Marked
    range: 90ft
    casting_time: Bonus Action
    componenets: Vocal
    duration: Concentration, up to 1 hour
    school: Divination
    desc: |-
      You magically mark one creature you can see within range as your quarry. Until the spell ends, you deal an extra 1d6 Force damage to the target whenever you hit it with an attack roll. You also have Advantage on any Wisdom (Perception or Survival) check you make to find it.

      If the target drops to 0 Hit Points before this spell ends, you can take a Bonus Action to move the mark to a new creature you can see within range.

      Using a Higher-Level Spell Slot. Your Concentration can last longer with a spell slot of level 3-4 (up to 8 hours) or 5+ (up to 24 hours).
  - name: "Charm Person"
    desc: |-
      One Humanoid you can see within range makes a Wisdom saving throw. It does so with Advantage if you or your allies are fighting it. On a failed save, the target has the Charmed condition until the spell ends or until you or your allies damage it. The Charmed creature is Friendly to you. When the spell ends, the target knows it was Charmed by you.

      Using a Higher-Level Spell Slot. You can target one additional creature for each spell slot level above 1.
    spell_save_dc: "14"
    range: 30 ft
    casting_time: Action
    componenets:
      - Vocal
      - Semantic
    duration: 1 Hour
    school: Enchantment
  - name: Cure Wounds
    damage: 2D8 + 2
    effects: Regain Hitpoints
    range: Touch
    casting_time: Action
    componenets:
      - Vocal
      - Semantic
    duration: Instantanious
    school: Abjuration
    desc: |-
      A creature you touch regains a number of Hit Points equal to 2d8 plus your spellcasting ability modifier.

      Using a Higher-Level Spell Slot. The healing increases by 2d8 for each spell slot level above 1.
  - name: Ensnaring Strike
    spell_save_dc: "14"
    casting_time: Bonus Action
    componenets:
      - Vocal
    duration: Concentration, up to 1 Minute
    school: Conjuration
    desc: |-
      As you hit the target, grasping vines appear on it, and it makes a Strength saving throw. A Large or larger creature has Advantage on this save. On a failed save, the target has the Restrained condition until the spell ends. On a successful save, the vines shrivel away, and the spell ends.

      While Restrained, the target takes 1d6 Piercing damage at the start of each of its turns. The target or a creature within reach of it can take an action to make a Strength (Athletics) check against your spell save DC. On a success, the spell ends.

      Using a Higher-Level Spell Slot. The damage increases by 1d6 for each spell slot level above 1.
    range: Self
  - name: Hail of Thorns
    spell_save_dc: "14"
    damage: 1D10
    range: Self
    casting_time: Bonus Action
    componenets:
      - Vocal
    duration: Instantatious
    school: Conjuration
    desc: |-
      As you hit the creature, this spell creates a rain of thorns that sprouts from your Ranged weapon or ammunition. The target of the attack and each creature within 5 feet of it make a Dexterity saving throw, taking 1d10 Piercing damage on a failed save or half as much damage on a successful one.

      Using a Higher-Level Spell Slot. The damage increases by 1d10 for each spell slot level above 1.
  - name: Speak with Animals
    range: Self
    casting_time: Action
    ritual: "Yes"
    componenets:
      - Vocal
      - Semantic
    duration: 10 Minutes
    school: Divination
    desc: |-
      For the duration, you can comprehend and verbally communicate with Beasts, and you can use any of the Influence action's skill options with them.

      Most Beasts have little to say about topics that don't pertain to survival or companionship, but at minimum, a Beast can give you information about nearby locations and monsters, including whatever it has perceived within the past day.
spellcasting: []
spell_slots:
  - name: 1st Level
    max: 4
    used: 0
  - name: 2nd Level
    max: 3
    used: 0
  - name: 3rd Level
    max: 2
    used: 0
  - name: 4th Level
    max: 1
    used: 1
    templateMax: 1
  - name: 5th Level
    max: 1
    used: 1
    templateMax: 1
  - name: 6th Level
    max: 1
    used: 1
    templateMax: 1
  - name: 7th Level
    max: 1
    used: 1
    templateMax: 1
  - name: 8th Level
    max: 1
    used: 1
    templateMax: 1
  - name: 9th Level
    max: 1
    used: 1
    templateMax: 1
hit_dice: "8d8"
spellcasting_4: []
saving_throw_proficiencies:
  - STR: "2"
tab_2_3:
  - name: +3 Longbow Attack
    atk_bonus_dc: 1D20 + 4 + 4 + 2 + 3
    damage: 1D8 + 3 + 4
    range: 150 / 600 ft
    desc: |-
      Hunter's Mark Target Takes an Additional 1D6 Force Damage.
      1 Attack per turn can be a Dreadful Strike (1D4 Psychic Damage).
  - name: Draconic Breath Weapon
    save_dc: "14"
    damage: 2D10
    range: 15ft cone / 30ft Line
    uses: 4
    desc: |-
      When you take the Attack action on your turn, you can replace one of your attacks with an exhalation of magical energy in either a 15-foot Cone or a 30-foot Line that is 5 feet wide (choose the shape each time). Each creature in that area must make a Dexterity saving throw (DC 8 plus your Constitution modifier and Proficiency Bonus). On a failed save, a creature takes 1d10 damage of the type determined by your Draconic Ancestry trait. On a successful save, a creature takes half as much damage. This damage increases by 1d10 when you reach character levels 5 (2d10), 11 (3d10), and 17 (4d10).

      You can use this Breath Weapon a number of times equal to your Proficiency Bonus, and you regain all expended uses when you finish a Long Rest.
spellcasting_6:
  - [Wisdom, 2]
  - []
damage_resistances: Fire
languages: Common, Draconic, Goblin
saves_4:
  - Str: "+5"
  - Dex: "+8"
tab_3:
  - name: Misty Step
    range: Self
    casting_time: Bonus Action
    componenets:
      - Vocal
    duration: Instantaneous
    school: Conjuration
    desc: Briefly surrounded by silvery mist, you teleport up to 30 feet to an unoccupied space you can see.
  - name: Cordon of Arrows
    spell_save_dc: "14"
    range: Touch
    casting_time: Action
    componenets:
      - Vocal
      - Semantic
      - Material
    material_com: Four or more arrows or bolts
    duration: 8 Hours
    school: Transmutation
    desc: |-
      You touch up to four nonmagical Arrows or Bolts and plant them in the ground in your space. Until the spell ends, the ammunition can't be physically uprooted, and whenever a creature other than you enters a space within 30 feet of the ammunition for the first time on a turn or ends its turn there, one piece of ammunition flies up to strike it. The creature must succeed on a Dexterity saving throw or take 2d4 Piercing damage. The piece of ammunition is then destroyed. The spell ends when none of the ammunition remains planted in the ground.

      When you cast this spell, you can designate any creatures you choose, and the spell ignores them.

      Using a Higher-Level Spell Slot. The amount of ammunition that can be affected increases by two for each spell slot level above 2.
  - name: Cure Wounds II
    damage: 4D8 + 2
    range: Touch
    casting_time: Action
    duration: Instantaneous
    school: Abjuration
tab_4:
  - name: Dispel Magic
    range: 120 ft
    casting_time: Action
    componenets:
      - Vocal
      - Semantic
    duration: Instantaneous
    desc: |-
      Choose one creature, object, or magical effect within range. Any ongoing spell of level 3 or lower on the target ends. For each ongoing spell of level 4 or higher on the target, make an ability check using your spellcasting ability (DC 10 plus that spell's level). On a successful check, the spell ends.

      Using a Higher-Level Spell Slot. You automatically end a spell on the target if the spell's level is equal to or less than the level of the spell slot you use.
  - name: Lightning Arrow
    spell_save_dc: "14"
    damage: 4D8
    range: Self
    componenets:
      - Vocal
      - Semantic
    duration: Instantaneous
    school: Transmutation
    desc: |-
      As your attack hits or misses the target, the weapon or ammunition you're using transforms into a lightning bolt. Instead of taking any damage or other effects from the attack, the target takes 4d8 Lightning damage on a hit or half as much damage on a miss. Each creature within 10 feet of the target then makes a Dexterity saving throw, taking 2d8 Lightning damage on a failed save or half as much damage on a successful one.

      The weapon or ammunition then returns to its normal form.

      Using a Higher-Level Spell Slot. The damage for both effects of the spell increases by 1d8 for each spell slot level above 3.
  - name: Revifify
    range: Touch
    casting_time: Action
    componenets:
      - Vocal
      - Semantic
    material_com: A diamond worth 300+ GP, which the spell consumes
    duration: Instantaneous
    school: Necromancy
    desc: You touch a creature that has died within the last minute. That creature revives with 1 Hit Point. This spell can't revive a creature that has died of old age, nor does it restore any missing body parts.
  - name: Summon Fey
    range: 90 Ft
    componenets:
      - Vocal
      - Semantic
      - Material
    material_com: A gilded flower worth 300+ GP
    duration: Concentration, up to 1 hour
    school: Conjuration
    desc: |-
      You call forth a Fey spirit. It manifests in an unoccupied space that you can see within range and uses the Fey Spirit stat block. When you cast the spell, choose a mood: Fuming, Mirthful, or Tricksy. The creature resembles a Fey creature of your choice marked by the chosen mood, which determines certain details in its stat block. The creature disappears when it drops to 0 Hit Points or when the spell ends.

      The creature is an ally to you and your allies. In combat, the creature shares your Initiative count, but it takes its turn immediately after yours. It obeys your verbal commands (no action required by you). If you don't issue any, it takes the Dodge action and uses its movement to avoid danger.

      Using a Higher-Level Spell Slot. Use the spell slot's level for the spell's level in the stat block.
  - name: Water Breathing
    range: 30 Ft
    casting_time: Action
    ritual: "Yes"
    componenets:
      - Vocal
      - Semantic
      - Material
    material_com: A short reed
    duration: 24 Hours
    school: Transmutation
    desc: This spell grants up to ten willing creatures of your choice within range the ability to breathe underwater until the spell ends. Affected creatures also retain their normal mode of respiration.
bonus_actions:
  - name: Draconic Flight
    max_uses: 1
    desc: When you reach character level 5, you can channel draconic magic to give yourself temporary flight. As a Bonus Action, you sprout spectral wings on your back that last for 10 minutes or until you retract the wings (no action required) or have the Incapacitated condition. During that time, you have a Fly Speed equal to your Speed. Your wings appear to be made of the same energy as your Breath Weapon. Once you use this trait, you can't use it again until you finish a Long Rest.
senses: Darkvision (60 Ft)
---
