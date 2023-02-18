Each rule has an **assign** section that specifies the data to assign to the objects corresponding to the rule's [[match|Matching]] specification.

Rules are evaluated in 2 passes. The first pass is for assigning [informational data](#informational-data). Because SkyUI already has built-in logic for associating data with icons, its icon processing functions are re-run when data is changed. Then, the second pass is run for assigning [icon data](#icon-data). This makes it possible to override SkyUI's icon selections.

# Informational Data

## subType

### Armor
* Head
* Hair
* LongHair
* Body
* Forearms
* Hands
* Shield
* Calves
* Feet
* Circlet
* Amulet
* Ears
* Ring
* Tail

### Ammo
* Arrow
* Bolt

### Weapon
* Melee
* Sword
* Dagger
* WarAxe
* Mace
* Greatsword
* Battleaxe
* Warhammer
* Bow
* Crossbow
* Staff
* Pickaxe
* WoodAxe

### Soul Gem
* None
* Petty
* Lesser
* Common
* Greater
* Grand
* Azura

### Potion
* Health
* HealRate
* HealRateMult
* Magicka
* MagickaRate
* MagickaRateMult
* Stamina
* StaminaRate
* StaminaRateMult
* FireResist
* ElectricResist
* FrostResist
* Potion
* Drink
* Food
* Poison

### Book
* SpellTome
* Note
* Recipe

### Misc Item
* Gem
* DragonClaw
* Artifact
* Leather
* LeatherStrips
* Hide
* Remains
* Ingot
* Tool
* ChildrensClothes
* Toy
* Firewood
* Fastener
* WeaponRack
* Shelf
* Furniture
* Exterior
* Container
* HousePart
* Clutter
* Lockpick
* Gold

## subTypeDisplay

# Icon Data
The supported fields for icons are:
* **iconSource**
* **iconLabel**
* **iconColor**

Example:
```jsonc
"customData": {
  "iconSource": "skyui/icons_item_psychosteve",
  "iconLabel": "weapon_pickaxe",
  "iconColor": "#A4A5BF"
}
```