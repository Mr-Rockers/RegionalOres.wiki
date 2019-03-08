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
**Value:** Long (Big integer number.)

**Description:** Sets the seed for the generator. You can leave this blank for a random seed! *(Don't worry, the seed will only be changed again if the config file is deleted or if `Gen.Seed` can no longer be recognised; once you set a value, it will no longer be reset assuming the file doesn't get corrupted.)*