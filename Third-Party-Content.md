This page covers how to add support for weapon and army mods.

# Allowing Players to Spawn With Modded Weapons and Equipment

The Faction Templates system is a modular, data-oriented system by which third-party content can be added as playable content in Tango Hunt. In other words, it's how you change the loadouts you pick at spawn with your favorite weapon pack or army mod.

A Faction Template is a file that lists the classnames of a faction's equipment- weapons, ammo, uniforms, backpacks, etc. Adding support for a new mod is as single as modifying an existing faction template. Faction templates are stored in `a3tangohunt.altis/loadouts/factions/`. You can view the most up-to-date list of templates [here](https://github.com/dharmab/a3tangohunt/tree/master/a3tangohunt.altis/loadouts/factions). The [NATO template](https://github.com/dharmab/a3tangohunt/blob/master/a3tangohunt.altis/loadouts/factions/a3_nato.sqf) is a good starting point.

Say you want to add support for Doctor Doom's Latverian Army mod. First, create a new template file in `a3tangohunt.altis/loadouts/factions/`. The naming scheme for faction templates is `<short mod or mod author name>_<army name>.sqf` in all lowercase letters. In this case, `doom_latveria.sqf` would be a good name. Copy the content of `a3_nato.sqf` into the new template to use as a starting point.

You'll need to know the item classnames to fill in. If you don't know the classnames, an easy way to find them is through the Virtual Arsenal. Launch Arma 3 with the mods loaded and click LEARN>VIRTUAL ARSENAL. Use the Virtual Arsenal interface to add the uniform, vest, weapon, pistol, and so on you'd like this faction to use. When you're done, click EXPORT. This will copy an SQF script to your clipboard. Open a text editor and paste to read the script. By examining the script, you can figure out the item classnames and fill them into the template. Repeat this with the various items you want until the template is filled out.

Note that some mods and content ported from Arma 2 won't show up in the arsenal. This means that content can't be used in Tango Hunt. However, you can mix and match Arma 2 and Arma 3 content in the same template- e.g. use weapons from Arma 2 with uniforms and vests from Arma 3.

Once your template is made, save it and edit the following files:

`description.ext` - Add the name of the faction you added to to texts[] array in the PlayerFaction class and extend the values[] array by one.

Before:
````C++
class PlayerFaction
{
	title    = "Player Faction";
	values[] = {0, 1, 2, 3};
	texts[]  = {"NATO", "CSAT", "AAF", "FIA"};
	default  = 0;
};
````

After:
````C++
class PlayerFaction
{
	title    = "Player Faction";
	values[] = {0, 1, 2, 3, 4};
	texts[]  = {"NATO", "CSAT", "AAF", "FIA", "Latverian Army (Requires Doctor Doom's Latverian Army mod"};
	default  = 0;
};
````

`th/eventHandlers/fn_onLoadoutSelected.sqf` - Find the line where `_FACTION_TABLE` is defined and add the name of the faction template to the array. The name here must match the name of the SQF file you created (without the '.sqf' on the end). The order in description.ext and here must be the same.

Before:
````SQF
_FACTION_TABLE = ["a3_nato", "a3_csat", "a3_aaf", "a3_fia"];
````

After:
````SQF
_FACTION_TABLE = ["a3_nato", "a3_csat", "a3_aaf", "a3_fia", "doom_latveria"];
````

That's it! Open the mission in the mission editor and export it to multiplayer missions. You should now be able to select the new faction as a playable faction.

#  Allowing Enemies to Spawn With Modded Weapons and Equipment

What about adding the faction as an enemy option? That's even easier. Open `fn_spawnEnemies.sqf` and add a new block to the switch statement. Fill in the enemy type variables with the class names of the appropriate enemy for that faction. (You can find a list in the Config Viewer in the Arma 3 mission editor, in CfgVehicles). The naming convention for the case string is `"<SHORT MOD OR AUTHOR NAME> <FACTION ACRONYM>"`. For the Latveria example, a good case name would be `"DOOM LA"`.

Once the script is modified, edit the following files:

`description.ext` - Add the name of the faction you added to to texts[] array in the Faction class and extend the values[] array by one.

Before:
````C++
class Faction
{
	title    = "Enemy Faction";
	values[] = {0, 1, 2, 3};
	texts[]  = {"NATO", "CSAT", "AAF", "FIA"};
	default  = 1;
};
````

After:
````C++
class Faction
{
	title    = "Enemy Faction";
	values[] = {0, 1, 2, 3, 4};
	texts[]  = {"NATO", "CSAT", "AAF", "FIA", , "Latverian Army (Requires Doctor Doom's Latverian Army mod"};
	default  = 1;
};
````

`mission_init.sqf` = Find the `_FACTION_TABLE` definition and add the faction string from `fn_spawnEnemies.sqf` to the end. The order in description.ext and here must be the same.

Before:
````SQF
FACTION_TABLE = ["NATO", "CSAT", "AAF", "FIA"];
````

After:
````SQF
FACTION_TABLE = ["NATO", "CSAT", "AAF", "FIA", "DOOM LA"];
````

Now (re)open the mission in the Arma 3 mission editor and export it to multiplayer missions. You should now be able to select the new faction as an enemy faction.

# Getting Your Favorite Mod Added to The Official Steam Workshop Version

If you've added support for a popular mod, I'd like to include it in the Steam Workshop version! If you're using GitHub, send me a pull request. If not, send me an email with the subject line "Tango Hunt Mod Support for (name of mod)" and the code attached in a ZIP. You can find my contact info at http://www.dharmab.com.

Bear in mind that I reserve the right to accept or deny inclusion of your template. As a general rule, I want each template in the official version to require only one modpack- i.e., no mix-and-matched mods. Also, if templates I didn't create break in the future due to mod updates, I'll probably just disable them rather than try to maintain lots of templates for various mods.