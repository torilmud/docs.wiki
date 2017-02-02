# Powers

Powers are special abilities that characters can use to do interesting things. A power can be a spell, a special melee ability, or an NPC's innate ability. Many of the game's powers are "core powers" that are available for players to use, and you can also create custom powers for NPCs that are bundled with zones.

## The basics

Powers are defined in the [JSON data format](http://www.json.org) and are composed of data only. That is, you don't have to write any code to create a power, you just have to define its attributes.

A power consists of two basic pieces:

1) **Settings**: These include the type of power (spell, melee, etc), the casting time, the restrictions on when and who can use it, etc.

2) **Effects**: Effects describe what a power does. There are many types of effects, and a power can consist of many effects chained together. Examples of effect types included _damage_, _lag_, _add condition_, _teleport_, and much more.

## Getting started

To add powers to your zone you need to include a `<zonename>.pow` file. That file should contain a top-level `powers` array that contains all of the powers for your zone.

Here's an example of a simple .pow file with a single power named `Electricity Torrent`.

    {
      "powers" : [
        {
          "name": "Electricity Torrent",
          "type": "Melee",
          "attack": "Auto",
          "activate": 0,
          "recharge": 16,
          "restricts": [
            "Standing"
          ],
          "targets": [
            "Offense",
            "Character in room"
          ],
          "effects": [
            {
              "type": "Damage",
              "damageType": "electricity",
              "diceNumber": 10,
              "diceSize": 10,
              "targets": [
                "Character in room"
              ],
              "messages": {
                "death": {
                  "actor": "&f147You blast $N into a &f238smoldering corpse&f147 with a torrent of &f129crackling electricity&f147!",
                  "target": "$n &f147blasts you into a &f238smoldering corpse&f147 with a torrent of &f129crackling electricity&f147!",
                  "room": "$n &f147blasts $N into a &f238smoldering corpse&f147 with a torrent of &f129crackling electricity&f147!"
                },
                "hit": {
                  "actor": "&f147You unleash a torrent of crack&f129ling elect&f147ricity into $N!",
                  "target": "&f147$n unleashes a torrent of crack&f129ling elect&f147ricity into you! ",
                  "room": "$n &f147unleashes a torrent of crack&f129ling elect&f147ricity into $N! "
                }
              }
            }
          ]
        }
      ]
    }

Let's break each piece of the power down.

#### Header

    {
      "powers" : [


This is the definition of an array (or list) of powers, named "powers". Every zone power file contains this at the top.

#### Settings

    "name": "Electricity Torrent",
    "type": "Melee",
    "attack": "Auto",
    "activate": 0,
    "recharge": 16,
    "restricts": [
      "Standing"
    ],
    "targets": [
      "Offense",
      "Character in room"
    ],

These top-level attributes define what type of power this is, how it is invoked, who it targets, and how you can use it. In this case, We can see that this is a offensive melee power named `Electricity Torrent` that auto-hits a character, has a recharge of 1 round and can only be used while standing. We'll go over all of these fields in more detail.

#### Effects

    "effects": [
      {
        "type": "Damage",
        "damageType": "electricity",
        "diceNumber": 10,
        "diceSize": 10,
        "targets": [
          "Character in room"
        ],
        "messages": {
          "death": {
            "actor": "&f147You blast $N into a &f238smoldering corpse&f147 with a torrent of &f129crackling electricity&f147!",
            "target": "$n &f147blasts you into a &f238smoldering corpse&f147 with a torrent of &f129crackling electricity&f147!",
            "room": "$n &f147blasts $N into a &f238smoldering corpse&f147 with a torrent of &f129crackling electricity&f147!"
          },
          "hit": {
            "actor": "&f147You unleash a torrent of crack&f129ling elect&f147ricity into $N!",
            "target": "&f147$n unleashes a torrent of crack&f129ling elect&f147ricity into you! ",
            "room": "$n &f147unleashes a torrent of crack&f129ling elect&f147ricity into $N! "
          }
        }
      }
    ]

Powers can contain up to 50 effects, though most have much fewer than that. Each effect defines something that this power does and the fields it must contain vary depending on what type of effect it is. In this case, we have one _damage_ effect defined. We can see that this power does 10d10 electricity damage to a single target and has accompanying damage and death messages. When a power is invoked, **each effect will be executed in the order they are defined**.


## Power settings

Let's breakdown all of the power settings and their possible values.

* `name` : This is the unique name for this power. Make sure not to re-use an existing power name here.
* `type`: Valid power types are: `Spell` and `Melee`. More types will be added in the future, but for now if it's not cast as a spell, just use melee.
* `attack`: This defines what target stat the power is trying to overcome to hit the target. Valid attack types are: `Armor`, `Strength`, `Dexterity`, `Constitution`, `Agility`, `Wisdom`, `Intelligence`, `Charisma`, `Auto`.  Use `Auto` for powers that you want to hit automatically.
* `activate`: Cast time for spells only, zero for everything else. The time is in _pulses_, which are 1/4 of a second.
* `recharge`: How long this power takes to recharge. The time is in _pulses_, and you can leave this as zero or omit it altogether for powers that do not have a recharge.
* `restricts`: Restrictions that determine how the power can be used. This is an _array_ that takes as many values as needed. [Add link to full list]
* `targets`: Determines the valid targets for this power. This tells the game whether this power is targetted at characters, objects, rooms, etc, as well as where they have to be in relation to the user. [Link to full list]
* `stack`: Can this power be stacked? This is also evaluated at the effect level. Defaults to _0_ (or false.)
* `component`: The object vnum of a component required to use this power. The component will be consumed upon use.
* `implement`: An array that specifies what weapons, shields, etc need to be present in order to use this power. For instance, the bash power requires a shield implement. [Link to full list]
* `conflicts`: An array of power names that this power conflicts with. If any of those powers are present on the target, the power will not work.
* `hitMods`: Modifiers to the hit chances for this power. [Link to full list]
* `inherit`: If a power name is specified here, this power will inheret all effects and settings from that power. Anything set in the current power will override the inherited values.
* `replace`: If a power name is specified here, this power will **replace** that users power. This can be used to create custom spells or melee attacks, such as an `icy bash`.


