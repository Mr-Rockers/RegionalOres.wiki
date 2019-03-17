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

This guide will show you how to set-up and utilise Regional Ores on your server. I will *not* be showing you how to install or set-up Bukkit or Spigot. To "install" Regional Ores, first make sure that you have an alignning version of Bukkit or Spigot installed and simply place the selected Regional Ores .jar file into your plugins folder. (For Spigot 1.13.2, you'll want to download a stable version of Regional Ores for 1.13.2.)

If you are not using a dedicated server on a specialised website _(Nitrous Networks, CreeperHost, etc.)_ and are running / setting up the server from a desktop environment, you'll probably want to get some kind of text editor to edit the `config.yml` file; Windows' Notepad is going to get annoying fast. I recommend [Notepad++](https://notepad-plus-plus.org/), a free and simple open source text editor.

***

## First Time Setup
Assuming you have placed the plugin in the `server/plugins/` folder and everything else has been set up correctly, you are going to want to run the server once and close it again as soon as everything has loaded in.

Your server base folder should now have a new folder called `world_regionalores/`. Delete this. The only reason this autogenerates at the start in the event that you happen to have a pre-existing config.yml that you would like to use. (In this case, place your pre-existing `config.yml` in the `server/plugins/RegionalOres/` directory *before* launching the server for the first time. I would still recommend tweaking it by, for instance, removing the `seed` attribute.)

In the same location where the plugin was placed, a new folder should appear as `RegionalOres/`. Inside of this directory, a file by the name of `config.yml` should be present.

***

## Basic config.yml Configuration

Once you have `config.yml` open in a text editor of your preference, 
