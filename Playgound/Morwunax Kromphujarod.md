---
statblock: true
atlas-template: 5e-2024-rules-fixed-j4zhwk
name: Morwunax Kromphujarod
image: atlas-vtt/assets/Morwunax_Kromphujarod_1792266771707_wlmgz4.webp
cr: Level 8
type: Brass Dragonborn
hp: 64
size: Medium
ac: 16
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
spellcasting: []
spell_slots:
  - name: 1st Level
    max: 4
    used: 0
  - name: 2nd Level
    max: 3
    used: 0
  - name: 3rd Level
    max: 1
    used: 1
    templateMax: 1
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
  - name: +3 Longbow Attack Hunter's Mark
    atk_bonus_dc: 1D20 + 4 + 4 + 2 + 3
    damage: 1D8 + 1D6 + 3 + 4
    range: 150 / 600 ft
  - name: +3 Longbow Attack Dreadful Strike
    atk_bonus_dc: 1D20 + 4 + 4 + 2 + 3
    damage: 1D8 + 1D4 + 3 + 4
  - name: +3 Longbow Attack Hunter's Mark + Dreadful Strike
    atk_bonus_dc: 1D20 + 4 + 4 + 2 + 3
    damage: 1D8 + 1D6 + 1D4 + 3 + 4
    range: 150 / 600 ft
---
