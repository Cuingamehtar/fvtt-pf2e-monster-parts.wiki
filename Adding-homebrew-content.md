In addition to the already included Monster parts, this module supports adding custom materials in several ways: in module, in world, and in settings

## 1. In module
If you want to use and distribute custom materials as part of your module, add the following flag to your module's `flags` property:
```json
{
    "pf2e-monster-parts": {
      "homebrewFiles": [
        "path/to/my/homebrew/json.json"
      ]
    }
```
Note: If the file path includes `@module` or `@world` substrings, those would be replaced with the appropriate paths to the module's and the world's dir, respectively.

## 2. In world
If you intend to keep the homebrew content in your world, add the following flag to your world's `flags` property (same as in module):
```json
{
    "pf2e-monster-parts": {
      "homebrewFiles": [
        "path/to/my/homebrew/json.json"
      ]
    }
```
Note: If the file path includes `@world` substring, it would be replaced with the path to the world's dir. `@module` would not be replaced.
In addition, this is better done with the Foundry server turned off, as it likes to overwrite the manifest's content.

## 3. In settings
You can set the homebrew folder for your custom materials in the settings of PF2e Monster Parts module. This should be a **path to a folder**, not to a file. At the moment, this folder can only contain material data in json files.

# Material data structure
Material data is stored in json format, with the following properties (property is required unless marked as optional):
- type: "refinement" or "imbuement"
- key: unique material key. It is used to keep track of this material in monster parts and refined items
- label: string or Localized Entry (see below) - Material name
- description: optional HTML string or Localized Entry - detailed description of the material and its effects
- itemPredicate: PF2e system predicate to check if the material can be applied to a refined item
- monsterPredicate: PF2e system predicate to check if the monster produces such material. This is checked against both the monster roll options and their items' roll options. Use "[]" as a catch-all predicate.
- header:
  - description: optional string or Localized Entry - short description that is shown in the refined item header
  - labels: array of labels that are shown in the refined item header
    - levelMin: number, minimum level to show this label at
    - levelMax: optional number, maximum level to show this label at. If not set, then no maximum level
    - text: string or Localized Entry
    - predicate: optional predicate when to show this label
    - sort: optional number, used to order lines in header.
- effects: optional array of Material Effects - actual working automation effects (see below).

You can have a single material per file, or an array of materials.

### Localized Entry
Can be used instead of simple string to support localization. Simple string are not localized
- type: "key"
- key: localization file key (ex. "pf2e-monster-parts.data.refinement.bludgeoning")
- parameters: optional object, where keys are strings to be replaced, and values are either replacement strings or Localized Entries

Example:
```json
{
    "type": "key",
    "key": "pf2e-monster-parts.damage.strikes",
    "parameters": {
        "damage": {
            "type": "key",
            "key": "pf2e-monster-parts.damage.type.electricity",
            "parameters": {
                "value": "1"
            }
        }
    }
}
```

### Material Effect
All material effects share the following properties:
- levelMin: number, minimum level to apply this effect (same as header label)
- levelMax: optional number, maximum level to apply this effect. If not set, then no maximum level (same as header label)
- type: material effect type (see below)

#### RuleElement
Creates a rule element on the item update. Only has one additional property
- rule: any valid rule element

#### Alteration
Used for modifying a property value that can't be updated with ItemAlteration rule element. Currently supports setting only numerical value. Prefer ItemAlteration rule element when possible. Has the following properties:
- property: string, item's property you want to change
- value: number, value to set
- editData: optional boolean, defaults to false - set to true to update the item's data instead of changing the value in memory. Set it to true, when the value just doesn't update otherwise. IMPORTANT: works as an item update with no additional safeguards.

# Example homebrew material
This will create a material that can be applied to weapons and is provided by NPCs that have "Sneak Attack" ability
```json
{
  "type": "imbuement",
  "key": "imbue:precision",
  "label": "Precision",
  "itemPredicate": [
    "item:type:weapon"
  ],
  "monsterPredicate": [
    "item:type:action",
    "item:slug:sneak-attack"
  ],
  "header": {
    "description": "This weapon is particularly stabby to off-guard opponents.",
    "labels": [
      {
        "levelMin": 4,
        "levelMax": 5,
        "text": "Strikes with this weapon deal additional 1 precision damage to off-guard targets."
      },
      {
        "levelMin": 6,
        "levelMax": 9,
        "text": "Strikes with this weapon deal additional 1d4 precision damage to off-guard targets."
      },
      {
        "levelMin": 10,
        "levelMax": 13,
        "text": "Strikes with this weapon deal additional 1d6 precision damage to off-guard targets."
      },
      {
        "levelMin": 14,
        "levelMax": 17,
        "text": "Strikes with this weapon deal additional 1d8 precision damage to off-guard targets."
      },
      {
        "levelMin": 18,
        "text": "Strikes with this weapon deal additional 1d10 precision damage to off-guard targets."
      }
    ]
  },
  "effects": [
    {
      "levelMin": 4,
      "levelMax": 5,
      "type": "RuleElement",
      "rule": {
        "category": "precision",
        "value": "1",
        "key": "FlatModifier",
        "predicate": [
          "target:condition:off-guard"
        ],
        "selector": "{item|_id}-damage",
        "label": "Precision"
      }
    },
    {
      "levelMin": 6,
      "levelMax": 9,
      "type": "RuleElement",
      "rule": {
        "category": "precision",
        "diceNumber": 1,
        "dieSize": "d4",
        "key": "DamageDice",
        "predicate": [
          "target:condition:off-guard"
        ],
        "selector": "{item|_id}-damage",
        "label": "Precision"
      }
    },
    {
      "levelMin": 10,
      "levelMax": 13,
      "type": "RuleElement",
      "rule": {
        "category": "precision",
        "diceNumber": 1,
        "dieSize": "d6",
        "key": "DamageDice",
        "predicate": [
          "target:condition:off-guard"
        ],
        "selector": "{item|_id}-damage",
        "label": "Precision"
      }
    },
    {
      "levelMin": 14,
      "levelMax": 17,
      "type": "RuleElement",
      "rule": {
        "category": "precision",
        "diceNumber": 1,
        "dieSize": "d8",
        "key": "DamageDice",
        "predicate": [
          "target:condition:off-guard"
        ],
        "selector": "{item|_id}-damage",
        "label": "Precision"
      }
    },
    {
      "levelMin": 18,
      "type": "RuleElement",
      "rule": {
        "category": "precision",
        "diceNumber": 1,
        "dieSize": "d10",
        "key": "DamageDice",
        "predicate": [
          "target:condition:off-guard"
        ],
        "selector": "{item|_id}-damage",
        "label": "Precision"
      }
    }
  ]
}
```