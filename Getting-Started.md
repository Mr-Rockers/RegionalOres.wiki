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

> Now you should assess what you want Regional Ores to do with your server. This takes a little experimentation, and you might find that the default values work for you. However, deciding what you want _before hand_ is essential, as it allows you to think clearly about what you need to do.

***

## Basic config.yml Configuration

Once you have `config.yml` open in a text editor of your preference, you will be presented with all of the configuration settings available for Regional Ores, as well as the version number and a link to the configuration section of this wiki.

For most, the default settings will be fine. However, you might find that you want to replace more ores that what are currently being removed at the moment, such as Diamond and Emerald ores. You might find that there is too much Gold generating, so you might want to alter the _ore precedence_ of that ore.

Here, I will give a basic rundown of what I believe to be the most commonly altered values. For more detailed information, please visit the [configuration section of this wiki](https://github.com/Mr-Rockers/RegionalOres/wiki/Configuration).

Regional Ores generation works in two stages.
1. [Find which materials should be removed.](#removing-ores)
2. [Replace the removed materials.](#replacing-ores)

***

### Removing Ores
Deciding which ores should be removed is one of the easiest things to do when configuring Regional Ores.
The config is set to automatically remove _Coal, Iron, Gold, Lapis and Redstone Ores_ and doesn't remove anything else. You should see that Diamonds and Emeralds are marked as `false` meaning that they are **not** removed. You can set any of the values as being either `true` or `false` and they will be either included or excluded from Regional Ores for removal. This is good in the instance that you determine Minecraft's default generation to be suitable enough for that specific ore; I presumed that most server owners would not want Diamonds and Emeralds to be affected by this generation.

**Note: This does not add ores to the ore pool to be redistributed! It simply marks that ore from the vanilla generation _to be replaced_ by Regional Ores.**

While I wouldn't recommend it, you \*can\* set more materials to be removed if you desire. See [Gen.Ores.ToRemove](https://github.com/Mr-Rockers/RegionalOres/wiki/Configuration#genorestoremove) in the configuration page for more details. On the configuration page, it contains a blacklist of materials that can be removed.

Just for a bit of a fun example, here is what happens when you add `OAK_LEAVES: true` to `Gen.Ores.ToRemove`:

![Oak Leaves Game Screenshot](https://raw.githubusercontent.com/Mr-Rockers/RegionalOres/master/wiki_content/Screenshot_3.png)
> And they say money doesn't grow on trees...

***

### Replacing Ores
In order to replace ores, or add ores to the ore pool, a few steps must be carried out. You must:

1. [Add ores to the generator.](#adding-ores-to-the-generator)
2. Set the ore's color for the oremap.
3. (_Optional_) Set the ore's name for the oremap.

#### Adding ores to the generator
Just like removing ores to be replaced by the ore pool, materials can be added or removed  under `Gen.Ores.ToReplace`.

The config is set to automatically add _Coal, Iron, Gold, Lapis, Redstone, and Nether Quartz Ores_ to the ore pool. You might notice that each ore has a number associated with it, such as `COAL_ORE: 30`. This numerical value represents that ore's precedence and essentially means how frequently it appears. With that in mind, notice how both Diamond Ore and Emerald Ore have been set to `0`. This means that it will never show up in the world, and it won't even get registered into the ore pool. I wrote [a little article about it](https://github.com/Mr-Rockers/RegionalOres/wiki/Configuration#calculating-ore-precedence) on the configuration page. This article is split into various stages, becoming more complex as it progresses. If you can't be bothered to read it (I don't blame you) here's a quick exerpt:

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