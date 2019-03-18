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
1. Find which materials should be removed.
2. Replace the removed materials.


### Removing Ores
Deciding which ores should be removed is one of the easiest things to do when configuring Regional Ores.
The config is automatically set to remove Coal, Iron, Gold, Lapis and Redstone Ores and automatically doesn't remove anything else. You should see that Diamonds and Emeralds are marked as `false` meaning that they are **not** removed. You can set any of the values as being either `true` or `false` and they will be either included or excluded from Regional Ores for removal. This is good in the instance that you determine Minecraft's default generation to be suitable enough for that specific ore. For instance, I assumed that Diamonds and Emeralds shouldn't be affected by this generation.

**Note: This does not add ores to the ore pool to be redistributed! It simply removed that ore from the generation _to be replaced_ by Regional Ores.**

While I wouldn't recommend it, you \*can\* set more materials to be removed if you desire. See [Gen.Ores.ToRemove](https://github.com/Mr-Rockers/RegionalOres/wiki/Configuration#genorestoremove) in the configuration page for more details.

Just as an example, here is what happens when you add `OAK_LEAVES: true` to `Gen.Ores.ToRemove`:

![Oak Leaves Game Screenshot](https://raw.githubusercontent.com/Mr-Rockers/RegionalOres/master/wiki_content/Screenshot_3.png)
> And they say money doesn't grow on trees...