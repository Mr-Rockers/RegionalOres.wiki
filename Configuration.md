<table style="width:100%">
<tr>
<th>
<h1>Regional Ores Wiki</h1>
</th>
<th>A CraftBukkit plugin that encourages players to travel, trade, and utilise economies to obtain resources! </th>
<th><img src=https://raw.githubusercontent.com/Mr-Rockers/RegionalOres/master/wiki_content/Logo.png width=300px></img></th>
</tr>
</table>

While most every aspect of this plugin can be altered or changed through the configuration file. The default values were written with low-population faction economy / towny servers in mind, so balancing may need to be adjusted depending on your situation. Despite this, please do not feel as if you need to completely overhaul the configuration if it is not necessary to do so.

***

## Index

**[Utility](#utility)**
* [Util.ShutdownOnStartup](#utilshutdownonstartup)
* [Util.GenerateRegionalOresWorld](#utilgenerateregionaloresworld)
* [Util.UsePermissions](#utilusepermissions)

**[Generation](#generation)**
* [Gen.Seed](#genseed)
* [Gen.Scale](#genscale)
* [Gen.Ores.ToRemove](#genorestoremove)
* [Gen.Ores.ToRemove.MATERIAL](#genorestoremovematerial)
* [Gen.Ores.ToReplace](#genorestoreplace)
* [Gen.Ores.ToReplace.MATERIAL](#genorestoreplacematerial)

**[Oremap](#oremap)**
* [Map.Scale](#mapscale)
* [Map.Color](#mapcolor)
* [Map.Color.Infobox](#mapcolorinfobox)
* [Map.Color.Outline](#mapcoloroutline)
* [Map.Color.Ores](#mapcolorores)
* [Map.Color.Ores.MATERIAL](#mapcolororesmaterial)
* [Map.Language.CurrentRegion](#maplanguagecurrentregion)
* [Map.Language.Ores](#maplanguageores)
* [Map.Language.Ores.MATERIAL](#maplanguageoresmaterial)

**Miscellenous**
* [About This Page](#about-this-page)
* [Calculating Ore Precedence](#calculating-ore-precedence)

***

## About this page

Configuration points will be referred to from this point forward in their "flat" form. For example, the `config.yml` may refer to the map scale as:
```yaml
Map:
  Scale: --
```
This will now simply be referred to as `Map.Scale`

**All `Generation` and certain `Utility` values should *not* be edited *after* the specified Regional Ore world has been generated. Values that shouldn't be edited after world generation will be noted in this wiki with the following:**
```diff
- Do not change after initial world generation!
```
In order to change these values without having the ore generation mismatch and change, the specified Regional Ore world would need to be deleted and regenerated for the plugin to function correctly.

***

## Utility
### Util.ShutdownOnStartup
**Value:** Boolean (true / false)

**Description:** Simply shuts the server down before the worlds are fully loaded. This option is here to allow the config.yml to generate and to give the server owner a chance to set the Regional Ores world generation settings before the server generates the worlds.

### Util.GenerateRegionalOresWorld
```diff
- Do not change after initial world generation!
```
**Value:** String

**Description:** Sets the world the Regional Ores generation will effect. _(If, for some odd reason, your world name is composed of multiple words seperated with a space, you will need to encapsulate the world name with speech marks. For instance, "a world". To my knowledge, it shouldn't normally be possible for worlds to be created like this. Just a heads-up for compatibility's sake.)_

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
**Name:** The material to remove from the specified Regional Ores world to replace with values under Gen.Ores.ToReplace. See [Bukkit Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for reference. (Selecting a blacklisted material will cause the material to be ignored.)

**Name Blacklist:**
* Any item material.
* Any air material.
_Please note that this list is hardcoded and cannot be changed without recompiling the plugin._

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
+ Must add a corresponding Map.Color.Ores.MATERIAL color to show correctly in the Oremap.
+ Failure to do so will result in a horrendous pink colour being shown in the map.
```
See [Map.Color.Ores](#mapcolorores).

**Name:** The material to add to the specified Regional Ores world, replacing those under Gen.Ores.ToRemove. See [Bukkit Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for reference. (Selecting a blacklisted material will cause the material to be ignored.)

**Name Blacklist:**
* Any item material.
* Any block material which isn't solid. (This is to stop things like chests from spawning in mass droves. I know someone out there's gonna do it. Don't come crying to me when you quite literally brick your world.)
* Any rail material.
* REDSTONE_WIRE

_Please note that this list is hardcoded and cannot be changed without recompiling the plugin._

**Value:** Integer (Within -2,147,483,648 and 2,147,483,647. Setting a value lower than zero will result it in being set to zero, subsequently removing the ore from the ores to be replaced.)

**Description:** The data value here is the "Ore Precedence" and is incredibly important in determining how often ores distributed by Regional Ores appear in the world. See [Calculating Ore Precedence](#calculating-ore-precedence).

***

## Oremap
### Map.Scale

**Value:** Integer (Within -2,147,483,648 and 2,147,483,647.)

**Description:** Sets the oremap scale. A scale of 1 would mean that each pixel on the oremap represents 1 block in the world. For reference, Minecraft maps are 128x128 pixels in size, so a scale of 1 would represent 64 blocks *around* the player. For larger `Gen.Scale` values, you might want to increase the `Map.Scale` value.

### Map.Color

**Value:** List.

**Description:** Used to customise the colors of the Oremap. Please note that these values are _completely different_ to chat colour values and make reference to Minecraft's map colours. See [MinecraftWiki's 1.12 Map Color Table](https://minecraft.gamepedia.com/Map_item_format#1.12_Color_Table) for reference.

### Map.Color.Infobox

![MapColor Infobar Example](https://github.com/Mr-Rockers/RegionalOres/raw/master/wiki_content/mapColorInfobar.gif)

**Value:** Integer, _represented internally as a Byte._ (Refer to [MinecraftWiki's 1.12 Map Color Table](https://minecraft.gamepedia.com/Map_item_format#1.12_Color_Table).)

### Map.Color.Outline

![MapColor Outline Example](https://github.com/Mr-Rockers/RegionalOres/raw/master/wiki_content/mapColorOutline.gif)

**Value:** Integer, _represented internally as a Byte._ (Refer to [MinecraftWiki's 1.12 Map Color Table](https://minecraft.gamepedia.com/Map_item_format#1.12_Color_Table).)

### Map.Color.Ores
**Value:** List. See Map.Color.Ores.MATERIAL.

**Description:** Container for Map.Color.Ores.MATERIAL. A list of colour values to represent ores distributed throughout the specified Regional Ores world. You can add as many of these as you require, although only ores that are registered with Gen.Ores.ToReplace will be counted. **Each Gen.Ores.ToReplace.MATERIAL should have a corresponding Map.Color.Ores.MATERIAL!**

### Map.Color.Ores.MATERIAL

![MapColor Ores Example](https://github.com/Mr-Rockers/RegionalOres/raw/master/wiki_content/mapColorOreRegion.gif)

**Name:** The material to represent the ore distributed in the specified Regional Ores world in the Oremap. See [Bukkit Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for reference. (Should correspond to a value in Gen.Ores.ToReplace.)

**Value:** Integer, _represented internally as a Byte._ (Refer to [MinecraftWiki's 1.12 Map Color Table](https://minecraft.gamepedia.com/Map_item_format#1.12_Color_Table).)

### Map.Language.CurrentRegion

![MapLanguage Current Region Example](https://raw.githubusercontent.com/Mr-Rockers/RegionalOres/master/wiki_content/mapLanguageCurrentRegion.png)

**Value:** String

**Description:** The text for the top info bar of the OreMap.

This text can be colored! To change the color of the text, add `§X;` (where `X` is the color code) prior to the text you wish to change. For instance, the current region text is read internally as `"§33;Current Region:"`

Due to CraftBukkit's map code, the color code is not determined using Minecraft's Chat Colors. Instead, the color is determined using Minecraft's Map Color system. (Refer to [MinecraftWiki's 1.12 Map Color Table](https://minecraft.gamepedia.com/Map_item_format#1.12_Color_Table))

### Map.Language.Ores
**Value:** List. See Map.Language.Ores.MATERIAL.

**Description:** Container for Map.Language.Ores.MATERIAL. A list of names to represent ores distributed throughout the specified Regional Ores world. You can add as many of these as you require, although only ores that are registered with Gen.Ores.ToReplace will be counted. By default, Regional Ores obtains ore names using the underlying ore material names, essentially converting material names such as `REDSTONE_ORE` to `Redstone Ore`. **Setting custom names is _entirely_ optional.**

### Map.Language.Ores.MATERIAL

![MapLanguage Ore Name Example](https://raw.githubusercontent.com/Mr-Rockers/RegionalOres/master/wiki_content/mapLanguageOreName.png)

**Name:** The material to represent the ore distributed in the specified Regional Ores world in the Oremap. See [Bukkit Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for reference. (Should correspond to a value in Gen.Ores.ToReplace.)

**Value:** String

**Description:** The text for the current ore in the top info bar of the OreMap.

This text can be colored! To change the color of the text, add `§X;` (where `X` is the color code) prior to the text you wish to change. For instance, ore material text is read internally as `"§34;Ore Material:"`

Due to CraftBukkit's map code, the color code is not determined using Minecraft's Chat Colors. Instead, the color is determined using Minecraft's Map Color system. (Refer to [MinecraftWiki's 1.12 Map Color Table](https://minecraft.gamepedia.com/Map_item_format#1.12_Color_Table))

***

## Calculating Ore Precedence

This section does seem complicated at first glance, but it truly isn't. Just some basic percentage math.

Ore Precedence is, _for the sake of simplifying things_, the percentage frequency that an ore will appear.

The bigger the number, the more it will appear (when compared to the rest of the numbers.)

On the flip side, the smaller the number, the less it will appear (when compared to the rest of the numbers.) Any number equal to or below zero will discount that ore from being added to the ore pool.

For instance:
```yaml
  ToReplace:
    REDSTONE_ORE: 2
    IRON_ORE: 5
    COAL_ORE: 50
    GOLD_ORE: 1
```

As the material COAL_ORE is _significantly_ greater than the other materials, it will spawn in _significantly_ greater quantities.

To _accurately_ calculate the Ore Precedence, a little bit information is required about how these frequencies are calculated.

### Understanding Ore Precedence

Just how percentages work from "a value out of 100", Ore Precedence works from "a value out of the total ore precedence."

Consider this example.

```yaml
  ToReplace:
    REDSTONE_ORE: 25
    IRON_ORE: 25
    COAL_ORE: 50
```

First, the **total** ore precedence is calculated. So, that's 25+25+50 = 100.

Next, the chance of an ore spawning is calculated by dividing an ore's precedence by the total precedence. Therefore, REDSTONE_ORE's _frequency_ of spawning is calculated as such. 25 / 100 = 0.25: Redstone Ore will spawn 25% of the time.

Here's another example.
```yaml
  ToReplace:
    REDSTONE_ORE: 25
    IRON_ORE: 25
    COAL_ORE: 50
    EMERALD_ORE: 3
```

Total ore precedence = 25+25+50+3 = 103.

EMERALD_ORE = 3 / 103 = 0.0291, a frequency of 2.91%.

COAL_ORE = 50 / 103 = 0.4854, a frequency 48.54%.

While you may not always want to accurately calculate each ore to determine how often it will spawn, knowing how these values are calculated will help you make more informed decisions when it comes to balancing the ores. Even still, due to how the values are sorted internally and the nature of Simplex noise, our percentage calculations will never be the most accurate.

### Understanding Regional Ores Generation
**Please note that you most definitely do not need to know this to calculate the precedence. It is only for those who are interested in how the generation system works.**

The noise generation system produces a value between 0 and 1 for each block location. Each "To Replace" ore is first sorted internally by name and is selected based on a number range that fits within this 0 to 1 - our ore precedence "accurate percentage; current precedence / total precedence". If you're confused, don't worry: you're not the first. 

Let's consider the simple ore precedence set up from the _Understanding Ore Precedence_ section.

```yaml
  ToReplace:
    REDSTONE_ORE: 25
    IRON_ORE: 25
    COAL_ORE: 50
```

First, each precedence would be calculated.

|Material|Precedence|
|--------|----------|
|Redstone Ore|0.25|
|Iron Ore|0.25|
|Coal Ore|0.5|

Along side this, the ore material names are sorted alphabetically. (I do this so that there's some kind of standard for this system. It's rather arbitrary, but it does the job and gives the generation a little bit of spicy flavour. _Sriracha and such like._)

|Material|Precedence|
|--------|----------|
|Coal Ore|0.5|
|Iron Ore|0.25|
|Redstone Ore|0.25|

Ranges for each ore are calculated based on their order.

|Material|Precedence Range|
|--------|----------|
|Coal Ore|0.0, 0.5|
|Iron Ore|0.5, 0.75|
|Redstone Ore|0.75, 1.0|

When the Simplex noise generator generates a value, the value will always output a number between 0 and 1.

If the noise generator generates 0.3444512. With reference to the table above, we know that Coal Ore would be selected for that point in the world, as its precedence range is between 0.0 and 0.5.

Again, if the noise generator generates 0.67792325, Iron Ore would be selected; 0.67792325 is between 0.5 and 0.75.

In essence, this is how Regional Ores' generation works behind the scenes. All of my code is, technically speaking, piggybacking off of Minecraft's internal noise generation code.

[Here's a little Wikipedia article](https://en.wikipedia.org/wiki/Simplex_noise) if you're still curious about how Minecraft's Simplex noise generation works. For reference, I'm making use of two-dimensional Simplex noise generation.