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
senses: Darkvision 60 ft., Passive Perception 19, Passive Insight 15, Passive Stealth 14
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
  - name: Control Flames
    desc: |-
      _Transmutation Cantrip_

      **Casting Time:** [[Action]]
      **Range:** 60 Feet
      **Components:** S
      **Duration:** Instantaneous or 1 hour (see below)

      You choose nonmagical flame that you can see within range and that fits within a 5-foot [[Cube]]. You affect it in one of the following ways:

      - You instantaneously expand the flame 5 feet in one direction, provided that wood or other fuel is present in the new location.
      - You instantaneously extinguish the flames within the [[Cube]].
      - You double or halve the area of [[Bright Light]] and [[dim light]] cast by the flame, change its color, or both. The change lasts for 1 hour.
      - You cause simple shapes—such as the vague form of a creature, an inanimate object, or a location—to appear within the flames and animate as you like. The shapes last for 1 hour.

      If you cast this spell multiple times, you can have up to three non-instantaneous effects [[created]] by it active at a time, and you can dismiss such an effect as an [[action]].

      **Subclasses:** [[Arcana Domain Cleric]], [[Arcane Trickster Rogue]], [[Circle of the Land Druid]], [[College of Lore Bard]], [[College of the Moon Bard]], [[Eldritch Knight Fighter]], [[Nature Domain Cleric]], [[Strength Domain Cleric]]
      **Optional/Variant Classes:** [[Druid]], [[Sorcerer]], [[Wizard]]
      **Species:** [[Elf (LFL)]], [[Elf (PHB24)]], [[Elf (WoW)]], [[Elf (High)]], [[Elf (Kaladesh Vahadar)]], [[Half-Elf (Moon Or Sun Elf Descent)]], [[Khoravar]], [[Kobold]], [[Merfolk (Ixalan Blue)]], [[Merfolk (Ixalan Green)]], [[Merfolk (Zendikar Emeria Creed)]], [[Merfolk (Zendikar Ula Creed)]]
      **Feats:** [[Aberrant Dragonmark]], [[Aberrant Dragonmark]], [[Cold Caster]], [[Druidic Warrior]], [[Initiate of High Sorcery]], [[Magic Initiate]], [[Magic Initiate]], [[Wood Elf Magic]]
      **Other Options/Features:** [[Druidic Warrior]], [[Pact of the Tome]], [[Pact of the Tome]]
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
tab_3:
  - name: Aganazzar's Scorcher
    spell_save_dc: Dex 15
    damage: 3d8 Fire
    range: 30 ft. 30 ft. line
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: a red dragon's scale
    duration: Instantaneous
    school: Evocation
    desc: |-
      A line of roaring flame 30 feet long and 5 feet wide emanates from you in a direction you choose. Each creature in the line must make a Dexterity saving throw. A creature takes 3d8 fire damage on a failed save, or half as much damage on a successful one.

      At Higher Levels. When you cast this spell using a spell slot of 3rd level or higher, the damage increases by 1d8 for each slot level above 2nd.
  - name: Arcane Lock
    effects: Utilty
    range: Touch
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: gold dust worth 25+ GP, which the spell consumes
    duration: Until Dispelled
    school: Abjuration
    desc: You touch a closed door, window, gate, container, or hatch and magically lock it for the duration. This lock can’t be unlocked by any nonmagical means. You and any creatures you designate when you cast the spell can open and close the object despite the lock. You can also set a password that, when spoken within 5 feet of the object, unlocks it for 1 minute.
  - name: Misty Step
    effects: Teleportation
    range: Self
    casting_time: Bonus Action
    componenets: Vocal
    duration: Instantaneous
    school: Conjuration
    desc: Briefly surrounded by silvery mist, you teleport up to 30 feet to an unoccupied space that you can see.
  - name: Scorching Ray
    spell_atk_bonus: "+7"
    damage: 2d6 Fire
    range: 120 ft.
    casting_time: Action
    componenets: Vocal, Semantic
    duration: Instantaneous
    school: Evocation
    desc: |-
      You hurl three fiery rays. You can hurl them at one target within range or at several. Make a ranged spell attack for each ray. On a hit, the target takes 2d6 Fire damage.

      Using a Higher-Level Spell Slot. You create one additional ray for each spell slot level above 2.
  - name: Snilloc's Snowball Swarm
    spell_save_dc: Dex 15
    damage: 3d6 Cold
    range: 90 ft. 5 ft. Sphere
    casting_time: Action
    componenets: Vocal, Semantic, Material
    material_com: piece of ice or a small white rock chip
    duration: Instantaneous
    school: Evocation
    desc: |-
      A flurry of magic snowballs erupts from a point you choose within range. Each creature in a 5-foot-radius sphere centered on that point must make a Dexterity saving throw. A creature takes 3d6 cold damage on a failed save, or half as much damage on a successful one.

      At Higher Levels. When you cast this spell using a spell slot of 3rd level or higher, the damage increases by 1d6 for each slot level above 2nd.
  - name: Warding Wind
    effects: Deafened
    range: Self 10 ft. Sphere
    casting_time: Action
    componenets: Vocal
    duration: Concentration, up to 10 minutes
    school: Evocation
    desc: |-
      A strong wind (20 miles per hour) blows around you in a 10-foot radius and moves with you, remaining centered on you. The wind lasts for the spell’s duration.

      The wind has the following effects:

      It deafens you and other creatures in its area.
      It extinguishes unprotected flames in its area that are torch-sized or smaller.
      It hedges out vapor, gas, and fog that can be dispersed by strong wind.
      The area is difficult terrain for creatures other than you.
      The attack rolls of ranged weapon attacks have disadvantage if the attacks pass in or out of the wind.
traits:
  - name: Great Weapon Fighting
    desc: When you roll damage for an attack you make with a Melee weapon that you are holding with two hands, you can treat any 1 or 2 on a damage die as a 3. The weapon must have the Two-Handed or Versatile property to gain this benefit.
  - name: Weapon Mastery
    desc: |-
      Your training with weapons allows you to use the mastery properties of three kinds of Simple or Martial weapons of your choice. Whenever you finish a Long Rest, you can practice weapon drills and change one of those weapon choices.

      When you reach certain Fighter levels, you gain the ability to use the mastery properties of more kinds of weapons, as shown in the Weapon Mastery column of the Fighter Features table.

      Maul (Topple)
      Your training with weapons allows you to use the mastery property of Mauls:

      Topple. If you hit a creature with a Maul, you can force the creature to make a Constitution saving throw (DC 8 plus the ability modifier used to make the attack roll and your Proficiency Bonus). On a failed save, the creature has the Prone condition.

      Warhammer (Push)
      Your training with weapons allows you to use the mastery property of Warhammers:

      Push. If you hit a creature with Warhammer, you can push the creature up to 10 feet straight away from yourself if it is Large or smaller.

      Glaive (Graze)
      Your training with weapons allows you to use the mastery property of Glaives:

      Graze. If your attack roll with a Glaive misses a creature, you can deal damage to that creature equal to the ability modifier you used to make the attack roll. This damage is the same type dealt by the Glaive, and the damage can be increased only by increasing the ability modifier.

      Topple (Maul): 1 Action
      Push (Warhammer): 1 Action
      Graze (Glaive): 1 Action
  - name: Action Surge
    desc: |-
      You can push yourself beyond your normal limits for a moment. On your turn, you can take one additional action, except the Magic action.

      Once you use this feature, you can’t do so again until you finish a Short or Long Rest. Starting at level 17, you can use it twice before a rest but only once on a turn.
  - name: Tactical Mind
    desc: You have a mind for tactics on and off the battlefield. When you fail an ability check, you can expend a use of your Second Wind to push yourself toward success. Rather than regaining Hit Points, you roll 1d10 and add the number rolled to the ability check, potentially turning it into a success. If the check still fails, this use of Second Wind isn’t expended.
  - name: Improved Critical
    desc: Your attack rolls with weapons and Unarmed Strikes can score a Critical Hit on a roll of 19 or 20 on the d20.
  - name: Remarkable Athlete
    desc: |-
      Thanks to your athleticism, you have Advantage on Initiative rolls and Strength (Athletics) checks.

      In addition, immediately after you score a Critical Hit, you can move up to half your Speed without provoking Opportunity Attacks.
  - name: Iron Hero
    desc: |-
      You gain the following benefits.

      Ability Score Increase. Increase your Strength or Dexterity score by 1, to a maximum of 20.

      Underdog’s Resolve. When you are attacked by a creature that has a CR higher than your level, you gain a +2 bonus to your Armor Class for that attack.

      Vengeful Strike. You have Advantage on attack rolls against any creature that has reduced one of your allies to 0 Hit Points since the end of your last turn.

      Heroic Intervention. When an enemy you can see takes a Legendary Action, you can take a Reaction to intercede, preventing the Legendary Action from happening. You can take this Reaction a number of times equal to your Proficiency Bonus and regain all expended uses when you finish a Long Rest.
  - name: Spellcasting
    desc: |-
      As a student of arcane magic, you have learned to cast spells.

      Cantrips. You know three Wizard cantrips of your choice. Whenever you finish a Long Rest, you can replace one of your cantrips from this feature with another Wizard cantrip of your choice.

      When you reach Wizard levels 4 and 10, you learn another Wizard cantrip of your choice, as shown in the Cantrips column of the Wizard Features table.

      Spellbook. Your wizardly apprenticeship culminated in the creation of a unique book: your spellbook. It is a Tiny object that weighs 3 pounds, contains 100 pages, and can be read only by you or someone casting Identify. You determine the book’s appearance and materials, such as a gilt-edged tome or a collection of vellum bound with twine.

      The book contains the level 1+ spells you know. It starts with six level 1 Wizard spells of your choice.

      Whenever you gain a Wizard level after 1, add two Wizard spells of your choice to your spellbook. Each of these spells must be of a level for which you have spell slots, as shown in the Wizard Features table. The spells are the culmination of arcane research you do regularly.

      Spell Slots. The Wizard Features table shows how many spell slots you have to cast your level 1+ spells. You regain all expended slots when you finish a Long Rest.

      Prepared Spells of Level 1+. You prepare the list of level 1+ spells that are available for you to cast with this feature. To do so, choose four spells from your spellbook. The chosen spells must be of a level for which you have spell slots.

      The number of spells on your list increases as you gain Wizard levels, as shown in the Prepared Spells column of the Wizard Features table. Whenever that number increases, choose additional Wizard spells until the number of spells on your list matches the number in the table. The chosen spells must be of a level for which you have spell slots. For example, if you’re a level 3 Wizard, your list of prepared spells can include six spells of levels 1 and 2 in any combination, chosen from your spellbook.

      If another Wizard feature gives you spells that you always have prepared, those spells don’t count against the number of spells you can prepare with this feature, but those spells otherwise count as Wizard spells for you.

      Changing Your Prepared Spells. Whenever you finish a Long Rest, you can change your list of prepared spells, replacing any of the spells there with spells from your spellbook.

      Spellcasting Ability. Intelligence is your spellcasting ability for your Wizard spells.

      Spellcasting Focus. You can use an Arcane Focus or your spellbook as a Spellcasting Focus for your Wizard spells.
  - name: Ritual Adept
    desc: You can cast any spell as a Ritual if that spell has the Ritual tag and the spell is in your spellbook. You needn’t have the spell prepared, but you must read from the book to cast a spell in this way.
  - name: Arcane Recovery
    desc: |-
      You can regain some of your magical energy by studying your spellbook. When you finish a Short Rest, you can choose expended spell slots to recover. The spell slots can have a combined level equal to no more than half your Wizard level (round up), and none of the slots can be level 6 or higher. For example, if you’re a level 4 Wizard, you can recover up to two levels’ worth of spell slots, regaining either one level 2 spell slot or two level 1 spell slots.

      Once you use this feature, you can’t do so again until you finish a Long Rest.
  - name: Potent Cantrip
    desc: Your damaging cantrips affect even creatures that avoid the brunt of the effect. When you cast a cantrip at a creature and you miss with the attack roll or the target succeeds on a saving throw against the cantrip, the target takes half the cantrip’s damage (if any) but suffers no additional effect from the cantrip.
  - name: Trance
    desc: Elves don’t need to sleep. Instead, they meditate deeply, remaining semiconscious, for 4 hours a day. (The Common word for such meditation is “trance.”) While meditating, you can dream after a fashion; such dreams are actually mental exercises that have become reflexive through years of practice. After resting in this way, you gain the same benefit that a human does from 8 hours of sleep.
bonus_actions:
  - name: Second Wind
    desc: |-
      You have a limited well of physical and mental stamina that you can draw on. As a Bonus Action, you can use it to regain Hit Points equal to 1d10 plus your Fighter level.

      You can use this feature twice. You regain one expended use when you finish a Short Rest, and you regain all expended uses when you finish a Long Rest.

      When you reach certain Fighter levels, you gain more uses of this feature, as shown in the Second Wind column of the Fighter Features table. (3 Slots)
actions:
  - name: Extra Attack
    desc: You can attack twice instead of once whenever you take the Attack action on your turn.
  - name: Fey Step
    desc: You can cast the misty step spell once using this trait. You regain the ability to do so when you finish a short or long rest.
---
