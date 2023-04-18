# Affect Flags

## Special Affect 1

The 1st set of special affects for mobs and objects.

The Special Affect 1, 2, and 3 flags apply to both objects AND mobs.

Since you can also use them in [[powers|Pow-File]] and procs with SET_CBIT() a full list of these flags can be found [below](#full-affect-flag-list).

| Flag Name | Bit Value | Description |
| :--- | :--- | :--- |
| BLIND | 1 | it's blind |
| INVISIBLE | 2 | is invisible |
| FARSEE | 4 | can see into adjacent rooms |
| DETECT_INVISIBLE | 8 | can detect invisible creatures/objects |
| HASTE | 16 | gets extra attacks (set for ALL high level mobs) |
| SENSE_LIFE | 32 | can detect hidden/sneaking/invisible creatures |
| MINOR_GLOBE | 64 | protected against low circle spells |
| STONE_SKIN | 128 | stone skin _**(Probably unstable)**_ |
| WATERBREATH | 2048 | can breath underwater |
| PROTECT_EVIL | 8192 | evil opponents have a harder time hitting |
| BOUND | 16384 | can't move, worse than major para, bad! |
| SLOW_POISON | 32768 | reduces venom damage rate |
| PROTECT_GOOD | 65536 | good opponents have a harder time hitting |
| SLEEP | 131072 | magically slept |
| SNEAK | 524288 | perm sneak |
| HIDE | 1048576 | perm hide _**(do not use)**_ |
| BARKSKIN | 16777216 | not sure if it works |
| INFRAVISION | 33554432 | only use this if the race doesn't have it |
| LEVITATE | 67108864 | perm levitate |
| FLY | 134217728 | perm fly |
| AWARE | 268435456 | not vulnerable to backstabs, bodyslam, etc |
| PROT_FIRE | 536870912 | perm pff |

* The stone_skin flag when set on a mob will not give the mob any visible stone_skin, but will block the mob from casting it on itself until hit by pcs.. it _**might**_ lead to crashes so avoid it.

## Special Affect 2

The 2nd set of special affects for mobs and objects.

The Special Affect 1, 2, and 3 flags apply to both objects AND mobs.

Since you can also use them in [powers](Pow-File.md) and procs with SET_CBIT() a full list of these flags can be found [below](#full-affect-flag-list).

| Flag Name | Bit Value | Description |
| :--- | :--- | :--- |
| FIRESHIELD | 1 | perm fireshield (perm coldshield not possible) |
| ULTRAVISION | 2 | only use this if the race doesn't have it |
| DETECT_EVIL | 4 | can detect evil - for efficient protector mobs use |
| DETECT_GOOD | 8 | can detect good - these flags on them when needed|
| DETECT_MAGIC | 16 | can detect magic |
| PROT_COLD | 64 | perm PFC|
| PROT_LIGHTNING | 128 | perm PFL|
| MINOR_PARALYSIS | 256 | bad! but legal |
| MAJOR_PARALYSIS | 512 | bad! but legal |
| SLOW | 1024 | bad! but legal |
| GLOBE | 2048 | only vulnerable to high circle spells |
| PROT_GAS | 4096 | perm PFG |
| PROT_ACID | 8192 | perm PFA |
| UNUSED | 262144 | unused |
| PASS_WITHOUT_TRACE | 134217728 | mob can't be tracked |
| DOCILE | 268435456 | mob won't fight unless attacked (even if grouped) |
| VAMPIRIC_TOUCH | 2147483648 | mob is vamp touchy |

## Special Affect 3

The 3rd set of special affects for mobs and objects.

The Special Affect 1, 2, and 3 flags apply to both objects AND mobs.

Since you can also use them in [powers](Pow-File.md) and procs with SET_CBIT() a full list of these flags can be found [below](#full-affect-flag-list).

| Flag Name  | Bit Value | Description |
| :--- | :--- | :--- |
| NOBASH | 1 | DO NOT USE (Doesn't do anything anyway.) |
| NOCHARM | 2 | Make the wearer immune to charm effects |
| NOSLEEP | 4 | Make the wearer immune to sleep effects |
| NOSUMMON | 8 | Make the wearer immune to summon spells |

## Full Affect Flag List

In some instances you will be setting these flags via the code (using the SET_CBIT() function) or via power effects. Here is a full list of the flags.

Will try to explain those that are not obvious. For some of them, your guess is as good as mine.

| Number | Name in structs.h | Value in constant.c | Description, if any |
| :--- | :--- | :--- | :--- |
| 1 | AFF_BLIND | BLIND |  |
| 2 | AFF_INVISIBLE | INVISIBLE |  |
| 3 | AFF_FARSEE | FARSEE |  |
| 4 | AFF_DETECT_INVISIBLE | DET-INVIS |  |
| 5 | AFF_HASTE | HASTE |  |
| 6 | AFF_SENSE_LIFE | SENSE-LIFE |  |
| 7 | AFF_MINOR_GLOBE | MIN-GLOBE |  |
| 8 | AFF_STONE_SKIN | STONESKIN |  |
| 9 | AFF_CHARGING | CHARGING |  |
| 10 | AFF_SHADOW | SHADOW |  |
| 11 | AFF_WRAITHFORM | WRAITHFORM | _**from the wraithform spell**_ |
| 12 | AFF_WATERBREATH | WATERBREATH |  |
| 13 | AFF_KNOCKED_OUT | KO-ED |  |
| 14 | AFF_PROTECT_EVIL | PR-EVIL |  |
| 15 | AFF_BOUND | BOUND |  |
| 16 | AFF_SLOW_POISON | SLOW-POISON |  |
| 17 | AFF_PROTECT_GOOD | PR-GOOD |  |
| 18 | AFF_SLEEP | SLEEP |  |
| 19 | AFF_SKILL_AWARE | SKILL-AWARE |    _**for awareness skill**_ |
| 20 | AFF_SNEAK | SNEAK |  |
| 21 | AFF_HIDE | HIDE |  |
| 22 | AFF_PARTIAL_IMMATERIAL | PARTIAL-IMMATERIAL | _**from the elemental embodies**_ |
| 23 | AFF_CHARM | CHARM |  |
| 24 | AFF_MEDITATE | MEDITATE |  |
| 25 | AFF_BARKSKIN | BARKSKIN |  |
| 26 | AFF_INFRAVISION | INFRA |  |
| 27 | AFF_LEVITATE | LEVITATE |  |
| 28 | AFF_FLY | FLY |  |
| 29 | AFF_AWARE | AWARE |  |
| 30 | AFF_PROT_FIRE | PR-FIRE |  |
| 31 | AFF_CAMPING | CAMPING |  |
| 32 | AFF_SINGING | SINGING |    _**bards**_ |
| 33 | AFF_FIRESHIELD | FIRESHIELD |  |
| 34 | AFF_ULTRAVISION | ULTRA |  |
| 35 | AFF_DETECT_EVIL | DET-EVIL |  |
| 36 | AFF_DETECT_GOOD | DET-GOOD |  |
| 37 | AFF_DETECT_MAGIC | DET-MAGIC |  |
| 38 | AFF_FOLLOW_PAUSE | FOLLOW-PAUSE |  |
| 39 | AFF_PROT_COLD | PR-COLD |  |
| 40 | AFF_PROT_LIGHTNING | PR-LIGHT |  |
| 41 | AFF_MINOR_PARALYSIS | MIN-PARA |  |
| 42 | AFF_MAJOR_PARALYSIS | MAJ-PARA |  |
| 43 | AFF_SLOW | SLOW |  |
| 44 | AFF_GLOBE | GLOBE |  |
| 45 | AFF_PROT_GAS | PR-GAS |  |
| 46 | AFF_PROT_ACID | PR-ACID |  |
| 47 | AFF_AUTO_FIRING | AUTO_FIRE |    _**Affects for missile code**_ |
| 48 | AFF_HUNTER | HUNTER |    _**"**_ |
| 49 | AFF_MISSILE_AWARE | MSL-AWARE |    _**"**_ |
| 50 | "AFF_NOFLEE    50" | NOFLEE | _**"**_ |
| 51 | AFF_MISSILE_SHIELD | MSL-SHLD |    _**"**_ |
| 52 | AFF_STUNNED | STUNNED |  |
| 53 | AFF_DROPPED_PRIM | DROP-PRIM |  |
| 54 | AFF_DROPPED_SECOND | DROP-SEC |  |
| 55 | AFF_FUMBLING_PRIM | FUMBLE-PRIM |  |
| 56 | AFF_FUMBLING_SECOND | FUMBLE-SEC |  |
| 57 | AFF_RES_PENALTY | RESU-PENALTY |  |
| 58 | AFF_MEMORIZING | MEMORIZING |  |
| 59 | AFF_BRAINDRAIN | BRAIN_DRAINING |  |
| 60 | AFF_PASS_WITHOUT_TRACE | PASS_WITHOUT_TRACE |  |
| 61 | AFF_DOCILE | DOCILE |  |
| 62 | AFF_CASTING | CASTING |  |
| 63 | AFF_SCRIBING | SCRIBING |  |
| 64 | AFF_VAMPIRIC_TOUCH | VAMP_TOUCH |  |
| 65 | AFF_CATFALL | CATFALL |  |
| 66 | AFF_BODY_CONTROL | BODY_CONTROL |  |
| 67 | AFF_STASIS_FIELD | STASIS_FIELD |  |
| 68 | AFF_GLOBE_OF_DARKNESS | GLOBE_OF_DARKNESS |  |
| 69 | AFF_MAGI_STAFF_ABSORB | MAGI_STAFF_ABSORB |  |
| 70 | AFF_ICE_TOMB | ICE TOMB |  |
| 71 | AFF_BLUR | BLUR |  |
| 72 | AFF_BURNING | BURNING | _**For generic char 'burn' events**_ |
| 73 | AFF_REPULSION | REPULSION |  |
| 74 | AFF_MIND_BLANK | MIND_BLANK |  |
| 75 | AFF_DRAGONSCALES | DRAGONSCALES |  |
| 76 | AFF_MIRROR_IMAGE | MIRROR_IMAGE |  |
| 77 | AFF_SEQUESTER | SEQUESTER |  |
| 78 | AFF_NONDETECTION | NONDETECTION |  |
| 79 | AFF_DISPLACEMENT | DISPLACEMENT |  |
| 80 | AFF_GROUP_CACHED | GROUP_CACHED | _**specified that an obj has been added to a group cache**_ |
| 81 | AFF_MORPH | MORPH |  |
| 82 | AFF_MAGE_FLAME | MAGE-FLAME | _**For mage flame spell**_ |
| 83 | AFF_TOWER_OF_IRON_WILL | TOWER |  |
| 84 | AFF_FIRE_FOG | MULTI_PLAYING |  |
| 85 | AFF_EXITING_QUEST | LEAVING_QUEST | _**For exiting quest pkill areas**_ |
| 86 | AFF_NOBURN_FIRE | NOBURN_FIRE |  |
| 87 | AFF_ENGAGEDINPK | ENGAGEDINPK | _**PC was engaged in PK**_ |
| 88 | AFF_NOBURN_COLD | NOBURN_COLD |  |
| 89 | AFF_GARROTING | GARROTING | _**Assassin doing the choke thing**_ |
| 90 | AFF_GARROTE_VICT | GARROTE_VICT | _**The chokee**_ |
| 91 | AFF_TRACKING | TRACKING | _**We're on the trail**_ |
| 92 | AFF_EXITING_ACHERON | LEAVING_ACHERON | _**like camp, but for acheron**_ |
| 93 | AFF_BLACKMANTLE | BLACKMANTLE | _**Person can't heal**_ |
| 94 | AFF_NOBURN_ACID | NOBURN_ACID |  |
| 95 | AFF_HEX | HEX |  |
| 96 | AFF_ANCESTRAL_SHIELD | ANCESTRAL_SHIELD |  |
| 97 | AFF_PROTECTION_FROM_ANIMALS | PROTECT_ANIMALS |  |
| 98 | AFF_SILENCE_PERSON | SILENCE_PERSON |  |
| 99 | AFF_EARTH_FOG | EARTH_FOG |  |
| 100 | AFF_ENTANGLE | ENTANGLE |  |
| 101 | AFF_TRUE_SIGHT | TRUE_SIGHT |  |
| 102 | AFF_DOPPLEGANGER | DOPPLEGANGER |  |
| 103 | AFF_PLANT_ANCHOR | PLANT_ANCHOR |  |
| 104 | AFF_WARCHANTING | WARCHANT |  |
| 105 | AFF_ELEMENTAL_WATER | ELEMENTAL_WATER |  |
| 106 | AFF_ELEMENTAL_FIRE | ELEMENTAL_FIRE |  |
| 107 | AFF_ELEMENTAL_EARTH | ELEMENTAL_EARTH |  |
| 108 | AFF_ELEMENTAL_AIR | ELEMENTAL_AIR |  |
| 109 | AFF_ELEMENTAL_MAINTAIN | ELEMENTAL_MAINTAIN |  |
| 110 | AFF_ELEMENTAL_WARD | ELEMENTAL_WARD |  |
| 111 | AFF_ORDERED | ORDERED |  |
| 112 | AFF_CASTER_STONE_SKIN | CASTER_STONE_SKIN |  |
| 113 | AFF_BANSHEE_WAIL | BANSHEE_WAIL |  |
| 114 | AFF_UNDEAD_MELEE_PROC | UNDEAD_MELEE_PROC |  |
| 115 | AFF_UNDEAD_SPELL_PROC | UNDEAD_SPELL_PROC |  |
| 116 | AFF_DEATH_PACT | DEATH_PACT |  |
| 117 | AFF_SOUL_BIND | SOUL_BIND |  |
| 118 | AFF_CASTER_DRAGONSCALES | CASTER_DRGNSCALES |  |
| 119 | AFF_TIME_STOP | TIME_STOP |  |
| 120 | AFF_NATURES_BLESSING | NATURES_BLESSING |  |
| 121 | AFF_PATH | PATH |  |
| 122 | AFF_REVELATION | SONG_REVELATION |  |
| 123 | AFF_PROTECTION | SONG_PROTECTION |  |
| 124 | AFF_TRAVEL | SONG_TRAVEL |  |
| 125 | AFF_HOWL | HOWL |  |
| 126 | AFF_MULTI_ROUND_SPELL | TENDRILS |  _**For multi-round spells**_ |
| 127 | AFF_CAMO | CAMO |  _**Camouflage spell**_ |
| 128 | AFF_NOBLIND  | NOBASH | _**Doesn't do anything. Don't use!**_ |
