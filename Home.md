Welcome to the Inventory Interface Information Injector (I4) wiki!

I4 is a framework that makes it possible to manipulate the information that appears in SkyUI's item menus, as well as inject new icon art.

# Configuration
Configuration files live in `SKSE\Plugins\InventoryInjector`. Each configuration file should correspond to an active mod in the load order. So for example, if your mod is called `MyMod.esp`, you should create your I4 configuration as `SKSE\Plugins\InventoryInjector\MyMod.json`.

The format of the JSON config looks like this:
```jsonc
{
  "rules": [
    {
      "properties": {
        // Properties to match the objects this rule applies to
        // ...
      },
      "customData": {
        // Custom data that will be set for matching objects
        // ...
      }
    },
    // Additional rules follow
    // ...
  ]
}
```

For information about **properties**, see [[Properties]].  
For information about **customData**, see [[Custom Data]].