Each rule has a **properties** section that determines which objects should be manipulated by the rule.

SKSE provides many data fields which can be matched. They fit broadly into these types:
* **Enumeration** - A predetermined set of values, which are specific to each field.
* **FormID** - The numerical ID assigned to each form. See the [formId](#formId) section below for details on how to match this type.
* **String** - A text value.
* **Number** - A numerical value.
* **Boolean** - A true or false value.
* **Array** - A list of multiple sub-values. For these properties, configurations can provide a single value or array of values that the array must contain. See the [keywords](#keywords) section for an example.

Data can be matched in the following ways:
* **Exact value** - The field must match (or contain) the exact value(s) provided.
* **Multiple values** - The field can match any of multiple values, specified by an object with the "anyOf" property. (See [formId](#formId) for an example).

# Common Data
The following fields are available on every object type.

## formType
Specifies the type of form this rule applies to. It is recommended to always supply this value, as it can dictate how other data is handled, like the [[subType custom data|Custom Data#subType]].

Type: Enumeration

Values:
* Ammo
* Armor
* Book
* Enchantment
* Ingredient
* Key
* Light
* MiscItem
* Potion
* Scroll
* Spell
* SoulGem
* Weapon

Example:
```jsonc
"formType": "MiscItem"
```

## formId
The FormID of the object.

Type: FormID

FormIDs are specified by the filename of the plugin and the relative FormID, separated by a vertical bar (|).

Example:
```jsonc
"formID": "Dragonborn.esm|247F9"
```

You may also want to specify multiple FormIDs, in which case you can create an object with the "anyOf" property to specify them in an array.

Example:
```jsonc
"formID": {
  "anyOf": [
    "Skyrim.esm|DDEFB",
    "Skyrim.esm|EF07A",
    "Skyrim.esm|F33CD",
    "Skyrim.esm|F33CE",
    "Skyrim.esm|F33CF",
    "Skyrim.esm|F33D0",
    "Skyrim.esm|F33D1",
    "Skyrim.esm|F33D2",
    "Skyrim.esm|F33D3",
    "Skyrim.esm|F33D4",
    "Skyrim.esm|F33D5",
    "Skyrim.esm|F33E0"
  ]
}
```

## keywords
Keywords assigned to an object.

Type: Array of String

Example:
```jsonc
"keywords": "WeapTypeSpear"
```

# Armor Data
The following fields are available for Armor forms.

## mainPart
The main slot used by the armor.

Type: Number

Each armor slot is a number between 30 and 61. When an armor has multiple slots, the main part is determined by earliest slot that it occupies from the following precedence list:
* 32 - Body
* 31 - Hair
* 33 - Hands
* 34 - Forearms
* 37 - Feet
* 38 - Calves
* 39 - Shield
* 35 - Amulet
* 36 - Ring
* 41 - Long Hair
* 43 - Ears
* 30 - Head
* 42 - Circlet
* 40 - Tail
* 44 - Unnamed
* 45 - Unnamed
* 46 - Unnamed
* 47 - Unnamed
* 48 - Unnamed
* 49 - Unnamed
* 50 - Decapitate Head
* 51 - Decapitate
* 52 - Unnamed
* 53 - Unnamed
* 54 - Unnamed
* 55 - Unnamed
* 56 - Unnamed
* 57 - Unnamed
* 58 - Unnamed
* 59 - Unnamed
* 60 - Unnamed
* 61 - FX01

Example:
```jsonc
"mainPart": 46
```

## weightClass

# Weapon Data
The following fields are available for Weapon forms.
## weaponType

# Soul Gem Data
The following fields are available for Soul Gem forms.

## gemSize
## soulSize

# Book Data
The following fields are available for Book forms.

## bookType
## teachesSkill
## teachesSpell

# Common Magic Data
The following fields are available for Spell, Scroll, Ingredient, Potion, and Enchantment forms.

## spellName
## school
## skillLevel
## archetype
## deliveryType
## actorValue
## castType
## magicType

# Spell Data
The following fields are available for Spell and Scroll forms.

## spellType
## trueCost
## equipSlot

# Potion Data
The following fields are available for Potion forms.
## useSound

# Enchantment Data
The following fields are available for Enchantment forms.
## baseEnchant
## restrictions