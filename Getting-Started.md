<table style="width:100%">
<tr>
<th>
<h1>Regional Ores Wiki</h1>
</th>
<th>A CraftBukkit plugin that encourages players to travel, trade, and utilise economies to obtain resources! </th>
<th><img src=https://raw.githubusercontent.com/Mr-Rockers/RegionalOres/master/wiki_content/Logo.png width=300px></img></th>
</tr>
</table>

### Note: Regional Ores will *not* generate in preloaded chunks. If you are loading into a pre-existing world, Regional Ores will continue to generate in only *new* chunks, but the ore map will not display which chunks are and are not affected as it is operated seperately to the chunk system. Feel free to report this [as a bug](https://github.com/Mr-Rockers/RegionalOres/issues) if this proves to be a poignant issue.

***

## Introduction

This guide will show you how to set-up and utilise Regional Ores on your server. I will *not* be showing you how to install or set-up Bukkit or Spigot. To "install" Regional Ores, first make sure that you have an aligning version of Bukkit or Spigot installed and simply place the selected Regional Ores .jar file into your plugins folder. (For Spigot 1.13.2, you'll want to download a stable version of Regional Ores for 1.13.2.)

If you are not using a dedicated server on a specialised website _(Nitrous Networks, CreeperHost, etc.)_ and are running / setting up the server from a desktop environment, you'll probably want to get a text editor that supports YAML to edit the `config.yml` file; Windows' Notepad is going to get annoying fast. I recommend [Notepad++](https://notepad-plus-plus.org/), a free and simple open source text editor with YAML highlighting.

> Note, [you will need to change some settings](https://community.home-assistant.io/t/tips-for-editing-yaml-with-notepad/4295) in order for the file to be read correctly if using Notepad++.

Regional Ores does not add or replace ores in pre-loaded chunks at this time. To generate ores affected by Regional Ores' balancing, new chunks have to be generated.

***

## First Time Setup
Assuming you have placed the plugin in the `server/plugins/` folder and everything else has been set up correctly, you are going to want to run the server. It should immediately shut down. Your server base folder should now have serveral world folders. These are more or less empty, as no world data has been generated yet.

In the same location where the plugin was placed, a new folder should appear as `RegionalOres/`. Inside of this directory, a file by the name of `config.yml` should be present.

**Please do not feel intimidated by the configuration. In many scenarios, specifically on medium-sized servers, the default settings will be absolutely fine!** If you are just using default settings, there is no need to continue reading from this point onwards. However, I would suggest saving a copy of `config.yml` just in-case. (It contains the generation seed. If it gets deleted, the settings will remain the same but the seed will change, causing the `/oremap` to fall out of sync with pre-existing chunks.)

I can think of a lightweight resolution to this, but I won't implement it as I feel it shouldn't be necessary. However, if you find that it is an issue, [report it as a bug](https://github.com/Mr-Rockers/RegionalOres/issues). I'll be more than happy to sort it! 

***

## Basic config.yml Configuration

Once you have `config.yml` open in a text editor of your preference, you will be presented with all of the configuration settings available for Regional Ores, as well as the version number and a link to the configuration section of this wiki.

> Now you should assess what you want Regional Ores to do with your server. This takes a little experimentation, and you might find that the default values work for you. However, deciding what you want _before hand_ is essential, as it allows you to think clearly about what you need to do.

For most, the default settings will be fine. However, you might find that you want to replace more ores that what are currently being removed at the moment, such as Diamond and Emerald ores. You might find that there is too much Gold generating, so you might want to alter the _ore precedence_ of that ore.

Here, I will give a basic rundown of what I believe to be the most commonly altered values. For more detailed information, please visit the [configuration section of this wiki](https://github.com/Mr-Rockers/RegionalOres/wiki/Configuration).

Regional Ores generation works in three stages.
1. [Find which materials should be removed.](#removing-ores)
2. [Replace the removed materials.](#replacing-ores)
3. [Set the ore scales.](#scaling-ores)

> I recommend saving a copy of `config.yml` once you have finished making your changes, especially if you make drastic changes from the default values.

***

### Removing Ores
Deciding which ores should be removed is one of the easiest things to do when configuring Regional Ores.
The config is set to automatically remove _Coal, Iron, Gold, Lapis and Redstone Ores_ and doesn't remove anything else. You should see that Diamonds and Emeralds are marked as `false` meaning that they are **not** removed. You can set any of the values as being either `true` or `false` and they will be either included or excluded from Regional Ores for removal. This is good in the instance that you determine Minecraft's default generation to be suitable enough for that specific ore; I presumed that most server owners would not want Diamonds and Emeralds to be affected by Regional Ores' generation.

**Note: This does not add ores to the ore pool to be redistributed! It simply marks that ore from the vanilla generation _to be replaced_ by Regional Ores.**

While I wouldn't recommend it, you \*can\* set more materials to be removed if you desire. See [Gen.Ores.ToRemove](https://github.com/Mr-Rockers/RegionalOres/wiki/Configuration#genorestoremove) in the configuration page for more details. On the configuration page, it contains a blacklist of materials that can be removed.

Just for a bit of a fun example, here is what happens when you add `OAK_LEAVES: true` to `Gen.Ores.ToRemove`:

![Oak Leaves Game Screenshot](https://raw.githubusercontent.com/Mr-Rockers/RegionalOres/master/wiki_content/Screenshot_3.png)
> And they say money doesn't grow on trees...

***

### Replacing Ores
In order to replace ores, or add ores to the ore pool, a few steps must be carried out. You must:

1. [Add ores to the generator.](#adding-ores-to-the-generator)
2. [Set the ore's color for the oremap.](#setting-ore-colors)
3. (_Optional_) [Set the ore's name for the oremap.](#setting-ore-names)

#### Adding ores to the generator
Just like removing ores to be replaced by the ore pool, materials can be added or removed  under `Gen.Ores.ToReplace`.

The config is set to automatically add _Coal, Iron, Gold, Lapis, Redstone, and Nether Quartz Ores_ to the ore pool. You might notice that each ore has a number associated with it, such as `COAL_ORE: 30`. This numerical value represents the ore's precedence and essentially means how frequently it appears. With that in mind, notice how both Diamond Ore and Emerald Ore have been set to `0`. This means that it will never show up in Regional Ore's generation, won't replace any ores _marked to be removed in `Gen.Ores.ToRemove`_, and won't even get registered into the ore pool. I wrote [a little article about it](https://github.com/Mr-Rockers/RegionalOres/wiki/Configuration#calculating-ore-precedence) on the configuration page. This article is split into various stages, becoming more complex as it progresses. If you can't be bothered to read it (I don't blame you) here's a quick exerpt:

> Ore Precedence is, _for the sake of simplifying things_, the percentage frequency that an ore will appear.
>
> The bigger the number, the more it will appear (when compared to the rest of the numbers.)
>
> On the flip side, the smaller the number, the less it will appear (when compared to the rest of the numbers.)
> Any number equal to or below zero will discount that ore from being added to the ore pool.
>
> For instance:
> ```yaml
>   ToReplace:
>     REDSTONE_ORE: 2
>     IRON_ORE: 5
>     COAL_ORE: 50
>     GOLD_ORE: 1
> ```
>
> As the material COAL_ORE is _significantly_ greater than the other materials, it will spawn in _significantly_ greater quantities.

Another ridiculous example, I added `DIAMOND_BLOCK: 30` to the default generated `Gen.Ores.ToReplace` values:

![Diamond Block Game Screenshot](https://raw.githubusercontent.com/Mr-Rockers/RegionalOres/master/wiki_content/Screenshot_4.png)

Again, more information can be found [on the configuration page](https://github.com/Mr-Rockers/RegionalOres/wiki/Configuration#genorestoreplace).

#### Setting Ore Colors
Setting the colors of ores for the ore map is incredibly easy. First of all, you'll need a reference for the colors. For any color involving the oremaps (including text), Minecraft _Map Colors_ need to be referenced, as opposed to the common Minecraft Chat Color codes. A color table for 1.12 onwards can be found [here](https://minecraft.gamepedia.com/Map_item_format#1.12_Color_Table).

You can alter any of the pre-existing ore colors or add your own for any custom ore materials you add. These values are listed under `Map.Color.Ores`. It's a fairly similar process as the previous point of adding / altering values from `Gen.Ores.ToReplace` except the numerical value you enter is _not_ the ore precedence, but the referenced _Map Color_ from the aforementioned color table.

_If you fail to add or set a suitable map color, a horrifically-out-of-place pink color will be set in its place._

#### Setting Ore Names
> Setting ore names is entirely optional.

Lastly, you are able to set custom ore names in a similar way that you can set custom ore colors. These changes _do not_ affect the block's name in the world in anyway whatsoever. However, it _does_ change the name that appears at the top of the map. This is great for servers operating in a language other than English, as you can add custom translations in as you see fit.

For more information, see [Map.Language.Ores](https://github.com/Mr-Rockers/RegionalOres/wiki/Configuration#maplanguageores).

***

### Scaling Ores
In Regional Ores, there are two scales that you should keep an eye on. They determine how big / spread out the ores appear in the map and the world.

1. [Generator Scale](#generator-scaling)
2. [Map Scale](#map-scaling)

#### Generator Scaling
This scale is slightly arbitrary in nature but it essentially alters how widely the ores are dispersed in the world. Regional Ores determines what ore should be emplaced in the world by **dividing** a potential ore's `x` and `z` positional values by this scale and pushing it through Minecraft's terrain _Simplex_ noise generator.

It's quite confusing, but essentially: the larger the scale, the closer together the ores will be placed in the world. I recommend that you alter the _Map Scale_ to accomodate it, otherwise your `/oremap` may _appear_ to be functioning incorrectly.

> A good rule to follow is that whenever you half your generator scale, you half your map scale. That way, the map will remain the same visually, but will represent a more condensed space. Likewise for whenever you double your map scale, or apply any multiplication/division for that matter.

#### Map Scaling
This scale simply represents how many blocks each pixel on the `/oremap` represents in the world. The default value is `20`, meaning that each pixel on the `/oremap` represents _around_ 20 blocks or so in the real world. Now, this might not sound very accurate, and this is because it isn't. This is why I implemented the infobar at the top of the `/oremap` telling you which ore region you are currently in.

Basically, the larger the scale, the more "zoomed out" the `/oremap` will appear. This works ***in reverse*** to the generator's scale.

> Little tidbit: Assuming the player has the permission `regionalores.oremap.advanced` enabled - and it is by default - the scale will appear \*on\* the map itself.

***

That's the basics of the `config.yml` for Regional Ores! For more configuration options, visit the [configuration page](https://github.com/Mr-Rockers/RegionalOres/wiki/Configuration). If you any questions, feel free to [contact me](https://github.com/Mr-Rockers/RegionalOres/wiki/Contact-Information).