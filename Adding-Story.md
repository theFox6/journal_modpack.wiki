[< wiki home](Home.md)
# adding story
## creating a new minetest mod
To create a new mod for minetest you have to locate
the folder, your minetest uses for mods, games, worlds, etc.  
Within your minetest folder there should be a mods folder.
Within that the mods folder there are all of mods you installed and probably a mods_here.txt  
To create a new mod you have to create a folder named by whatever technical name you want to give to your mod.  
The technical name should only contain the characters a-z and _ (underscore).  
Once you've added the folder it needs the following files as contents:
* init.lua (your code and thereby your story will be added into this)
* mod.conf (the information about your mod)
## setting up the mod conf
Your mod.conf should look similar to this example:
```
name = my_epic_mod
description = an epic story about minetest
depends = journal
```
Meanings of these lines:
* name
  * defines the technical name of your mod
  * in case the mod's folder is renamed the name will stay as stated here
  * should only contain the characters a-z and _ (underscore)
* description
  * a description of this mod
  * will be shown in the mod menus in minetest
* depends
  * a comma seperated list
  * other mods which must be loaded before this one
  * states that this mod cannot be loaded unless all listed mods are avalible
  * if you mod with journal you probably want to add "journal" to the list
* optional_depends
  * a comma seperated list
  * other mods which must be loaded before this one if they are present
  * loads this mod even if not all within this list are avalible
  * you should be able to detect the avalibility of the mods in this list when using it
## modding with journal
### adding a dependency
If you want to use journal in your mod you will need the functions provided by the journal mod.  
Because of that you have to add a dependency on journal into your mod.  
You have to put "journal" behind the `depends = ` in your mod conf.  
If you use a depends.txt you have to add a new line containing "journal" to it.
### what are modules
Generaly modules are packages containing functionality.  
The modules in journal are loaded on demand and only once.  
If a mod is required the require function will check whether the module was already loaded.
If it is loaded already the module will be returned.
If it is not loaded yet the module will be loaded.
It's return value (the module itself) will be stored and returned.  
Modules help to keep the global environment clean and to remove dangers of loading a file twice.  
To use the functions of a module the module returned from the require function
can be assigned to a local variable.
### loading journal modules
To use one of journals modules you have to call journal's require function.  
Various examples for doing that:
```lua
local entries = journal.require "entries"
local triggers = journal.require("triggers")
local pd = journal.require("playerdata")

-- within this file you can use "entries","triggers" and "pd" to access the modules
-- for example
pd.setKey("singleplayer","is_singleplayer",true)
```
## sections and entries
### sections
There can be multiple sections within a players journal.
Each section is a collection of entries.
Every entry must be written into a registered section.  
This will help to keep the story seperated from others.
Especially when using multiple mods or multiple storylines within one mod.  
To register a section in your mod you have to call `entries.register_page` from the "entries" module.  
The sections won't be saved, so you have to register them everytime your mod is loaded.  
Example:
```lua
-- load the entries module somwhere along the first line of your lua file
local entries = journal.require "entries"

-- let's register a new section
entries.register_page("my_epic_mod:epic_story","epic story","This story will start"
  .." as soon as you mine the first ore.")
-- here a section without first message
entries.register_page("my_epic_mod:iron_story","a shortage of iron")
```
Usage of `entries.register_page(pageId,pageName,firstMessage)`:
* pageId #string
  * an identifier for the page
  * has to follow the same conventions as itemstrings for example: "my_mod:test"
* pageName #string
  * a title for your section
  * will be shown in the section list
* firstMessage #string
  * a first message
  * examples:
    * "this story will start when you have found your first iron"
    * "captains log:"
  * can be "" for no first message
  * can be nil (not present) for no first message
### entries
In each section entries can be written to the journal.
For this you also need the "entries" module.  
Entries will be saved. If you add an entry it will stay in the players journal.  
You probably want to add entries within trigger callbacks so also read the triggers section if you are new.  
Example:
```lua
--entry when digging up some treasure
triggers.register_on_dig({
  -- blocks that are treasure
  target = {"default:stone_with_gold", "default:stone_with_diamond"},
  -- this callback's identifier
  id = "pirate_story:foundTreasure",
  -- only run the callback once per player
  call_once = true,
  -- what to when a player digs a treasure
  call = function(data)
    -- add the entry with a timestamp
    journal.add_entry(data.playerName,"pirate_story:log","Today I found some shiny treasure!",true)
  end,
})
```

Usage of `entries.add_entry(player,pageId,text,entryId)`:
* player #string
  * the name of the player this entry is for
  * the entry will be added to this player's journal
* pageId #string
  * the id of the section/category/chapter
  * the entry will be added to this section
* text #string
  * the entries text
  * examples:
    * "today I found an apple"
    * "now I schould cut some trees to get wood"
* entryId
  * can be number or string
  * the id used for edit_entry to edit this entry
  * 1 is reserved to the first entry
  * true if you want a timestamp added to the text
  * if set to true the entry will not be editable
  * the timestamp will look like this: "day 15, 5:24 "

Usage of `entries.edit_entry(player,pageId,entryId,text)`:  
Edit an entry if it can be found.
* player #string
  * the name of the player this entry is from
  * the entry will be modified in this player's journal
* pageId #string
  * the id of the section
* entryId
  * the id used when creating this entry
  * can be a string or a number
* text #string
  * the new text the entry should contain

other functions from the entries module you are less likely to need:

`entries.make_page(player,page)`:  
ensure the entry table of the player contains the section

`entries.get_page_Id(pageIndex)`:  
get the id of the section at the given index within the entry table

## triggers
(coming soon)
usage of callbacks
## playerdata
(coming soon)
storing playerdata
