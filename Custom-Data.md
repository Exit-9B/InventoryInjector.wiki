Each rule has a **customData** section that specifies the data to set in the objects that match the rule's [[properties|Properties]].

Rules are evaluated in 2 passes. The first pass is for setting [informational data](#informational-data). Because SkyUI already has built-in logic for associating data with icons, its icon processing functions are re-run when data is changed. Then, the second pass is run for setting [icon data](#icon-data). This makes it possible to override SkyUI's icon selections.

# Informational Data

## subType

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