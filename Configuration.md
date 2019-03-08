<table style="width:100%">
<tr>
<th>
<h1>Regional Ores Wiki</h1>
</th>
<th>A CraftBukkit plugin that encourages players to travel, trade, and utilise economies to obtain resources! </th>
<th><img src=https://raw.githubusercontent.com/Mr-Rockers/RegionalOres/master/wiki_content/Logo.png width=300px></img></th>
</tr>
</table>

While most every aspect of this plugin can be altered or changed through the configuration file. The default values were written with low-population faction economy / towny servers in mind, so balancing may need to be adjusted depending on your situation. Despite this, please do not feel as if you need to completely overhaul the configuration if it is not necessary.

***

## About this page

Configuration points will be referred to from this point forward in their "flat" form. For example, where the `config.yml` may refer to the map scale as:
```yaml
Map:
  Scale: --
```
This will now simply be referred to as `Map.Scale`

**All `Generation` and certain `Utility` values should *not* be edited *after* the specified Regional Ore world has been generated. Values that shouldn't be edited after world generation will be noted in this wiki with the following:**
```diff
- Do not change after initial world generation!
```
In order to change these values without having the ore generation mismatch and change, the specified Regional Ore world would need to be deleted and regenerated.

***

## Utility
### Util.GenerateRegionalOresWorld
```diff
- Do not change after initial world generation!
```
**Value:** Boolean (true / false)

**Description:** If enabled, the plugin will generate a custom Regional Ores world instead of affecting the default overworld.

### Util.GenerateRegionalOresWorld
**Value:** Boolean (true / false)

**Description:** If enabled, the player will automatically spawn in the custom Regional Ores world instead of the overworld. Only works if `Util.GenerateRegionalOresWorld` is true.


### Util.UsePermissions
**Value:** Boolean (true / false)

**Description:** If enabled, the player calling a Regional Ores function will have the relevant permissions queried. Only works if another permissions plugin in installed.

***

## Generation
### Gen.Seed
```diff
- Do not change after initial world generation!
```
**Value:** Long (64 bit integer number. Within ±9,223,372,036,854,775,807.)

**Description:** Sets the seed for the generator. You can leave this blank for a random seed! *(Don't worry, the seed will only be changed again if the config file is deleted or if `Gen.Seed` can no longer be recognised; once you set a value, it will no longer be reset assuming the file doesn't get corrupted.)*

### Gen.Scale
```diff
- Do not change after initial world generation!
```
**Value:** Double (Decimal number.)

**Description:** Sets the scale for the generator. A larger scale will means the ore generation will be "zoomed in" and will take a player longer to obtain different resources. Setting this too large could discourage players searching for resources.

### Gen.Ores.ToRemove
```diff
- Do not change after initial world generation!
```
**Value:** List. See Gen.Ores.ToRemove.MATERIAL.

**Description:** Container for Gen.Ores.ToRemove.MATERIAL. A list of values to be _removed_ from the specified Regional Ores world. You can add as many of these as you require.


### Gen.Ores.ToRemove.MATERIAL
```diff
- Do not change after initial world generation!
```
**Name:** The material to remove from the specified Regional Ores world to replace with values under Gen.Ores.ToReplace. Selecting an item material will cause the server to become unstable or potentially crash. (See [Bukkit Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for reference.)

**Value:** Boolean (true / false)

**Description:** If enabled, material will be checked against and replaced with the relevant Gen.Ores.ToReplace.MATERIAL based on its location in the world. If disabled, these checks are ignored and it will not be replaced.

### Gen.Ores.ToReplace
```diff
- Do not change after initial world generation!
```
**Value:** List. See Gen.Ores.ToReplace.MATERIAL.

**Description:** Container for Gen.Ores.ToReplace.MATERIAL. A list of values to be _added_ to the specified Regional Ores world, replacing those in Gen.Ores.ToRemove. You can add as many of these as you require.


### Gen.Ores.ToReplace.MATERIAL
```diff
- Do not change after initial world generation!
```
**Name:** The material to add to the specified Regional Ores world, replacing those under Gen.Ores.ToRemove. Selecting an item material will cause the server to become unstable or potentially crash. (See [Bukkit Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for reference.)

**Value:** Integer

**Description:** If enabled, material will be checked against and replaced with the relevant Gen.Ores.ToReplace.MATERIAL based on its location in the world. If disabled, these checks are ignored and it will not be replaced.