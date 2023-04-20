
[//]: # (Info about saveTypes is found in 9.json under domains. Please do not alphabetize to allow easy updating!)

# Powers: Saving Throws

The savingThrows option consists of an array of up to three options.

**Format:**

```json
"savingThrow": {
  "saveType": "<save type>",
  "saveChance": <save chance #>,
  "saveMod": <save modifier #>
}
```

## Save Types

* `strength`
* `dexterity`
* `constitution`
* `intelligence`
* `wisdom`
* `charisma`
* `agility`
* `spell`
* `paralysis`
* `rod`
* `petrification`
* `breath`
* `opposed agility`
* `opposed level`

## Example

```json
"savingThrow": {
  "saveType": "paralysis",
  "saveChance": -4,
  "saveMod": 100
}
```
