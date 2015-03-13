This page covers how to add support for weapon and army mods.

# 1.2.0 System
## Allowing Players to Spawn With Modded Weapons and Equipment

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

#  Allowing Enemies to Spawn as Modded Units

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
	texts[]  = {"NATO", "CSAT", "AAF", "FIA", "Latverian Army (Requires Doctor Doom's Latverian Army mod"};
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

# 1.3.0 System

The Faction Templates system is significantly modified in 1.3.0. Templates now list equipment and vehicle classnames. This makes it easier to add a faction to both the player and enemy sides.

Templates are located in the `a3tangohunt.altis/factions` directory. The naming convention is `author_faction.sqf`, e.g. `doom_latveria.sqf`. The contents of the template are an associate array (an array of arrays where each sub-array consists of a key and a value. The keys and their appropriate values are:

key|purpose|example value|applies to
---|-----|-------|----------
`uniform`|uniform|`U_B_CombatUniform_mcam`|all players
`vest`|vest or plate carrier|`V_PlateCarrier2_rgr`|all players except grenadiers
`vest_gl`|grenadier's vest or plate carrier|`V_PlateCarrierGL_rgr`|layers who select Grenadier loadout
`backpack`|backpack|`B_AssaultPack_mcamo`|all players
`headgear`|helmet or headgear. (may be set to empty string for no headgear)|`H_HelmetB`|all players
`goggles`|night vision goggles (may be set to empty string for no goggles)|`NVGoggles`|all players
`rifle`|primary weapon for Light Anti-Tank loadout|`arifle_MX_Black_F`|players who select Light-Anti Tank loadout
`rifle_gl`|primary weapon for Grenadier loadout|`arifle_MX_GL_Black_F`|players who select Light-Anti Tank loadout
`rifle_carbine`|primary weapon for Medic loadout|`arifle_MXC_Black_F`|players who select Medic loadout
`rifle_dmr`|primary weapon for Designated Marksman loadout|`arifle_MXM_Black_F`|players who select Designated Marksman loadout
`automatic_rifle`|primary weapon for Automatic Rifleman loadout|`LMG_Mk200_F`|players who select Automatic Rifleman loadout
`sniper_rifle`|primary weapon for Scout Sniper loadout|`srifle_LRR_F`|players who select Scout Sniper loadout
`pistol`|secondary weapon (pistol)|`hgun_P07_F`|all players
`light_at`|light anti-tank weapon|`launch_NLAW_F`|players who select Light Anti-Tank loadout
`rifle_ammo`|ammo for `rifle`, `rifle_gl` and `rifle_carbine`|`30Rnd_65x39_caseless_mag`|players who select Grenadier, Medic or Light Anti-Tank loadouts
`rifle_dmr_ammo`|ammo for `rifle_dmr`|`30Rnd_65x39_caseless_mag`|players who select Designated Marksman loadout
`automatic_rifle_ammo`|ammo for `automatic_rifle`|`200Rnd_65x39_cased_Box`|players who select Automatic Rifleman loadout
`sniper_rifle_ammo`|ammo for `sniper_rifle`|`7Rnd_408_Mag`|players who select Scout Sniper loadout
`pistol_ammo`|ammo for `pistol`|`16Rnd_9x21_Mag`|all players
`light_at_ammo`|ammo for `light_at`|`NLAW_F`|players Who select Automatic Rifleman loadout
`rifle_optic`|optic attachment for `rifle`, `rifle_gl` and `rifle_carbine` (may be set to empty string for iron sights)|`optic_Aco`|players who select Grenadier, Medic or Light Anti-Tank loadouts
`rifle_dmr_optic`|optic attachment for `rifle_dmr` (may be set to empty string for iron sights)|`optic_Hamr`|players who select Designated Marksman loadout
`sniper_rifle_optic`|optic attachment for `sniper_rifle` (may be set to empty string for iron sights)|`optic_SOS`|players who select Scout Sniper loadout
`rifle_accessory`|accessory attachment for all primary weapons (may be set to empty string for no accessory)|`acc_pointer_IR`|all players
`frag_grenade`|frag grenade|`HandGrenade`|all players
`smoke_grenade`|smoke grenade|`SmokeShell`|all players
`chemlight`|chemical light|`Chemlight_green`|all players
`ir_grenade`|IR beacon|`B_IR_Grenade`|all players
`gl_he`|explosive ammo for `rifle_gl` grenade launcher|`1Rnd_HE_Grenade_shell`|players who select Grenadier loadout
`gl_flare_red`|red flare ammo for `rifle_gl` grenade launcher|`UGL_FlareRed_F`|players who select Grenadier loadout
`gl_flare_green`|green flare ammo for `rifle_gl` grenade launcher|`UGL_FlareGreen_F`|players who select Grenadier loadout
`gl_smoke_red`|red smoke ammo for `rifle_gl` grenade launcher|`1Rnd_SmokeRed_Grenade_shell`|players who select Grenadier loadout
`gl_smoke_green`|green smoke ammo for `rifle_gl` grenade launcher|`1Rnd_SmokeGreen_Grenade_shell`|players who select Grenadier loadout
`team_leader`|team leader soldier|`B_Soldier_TL_F`|enemies that spawn as team leaders
`rifleman`|basic rifleman soldier|`B_Soldier_F`|enemies that spawn as riflemen
`machine_gunner`|machine gunner soldier|`B_Soldier_AR_F`|enemies that spawn as automatic riflemen/machine gunners
`designated_marksman`|marksman soldier|`B_Soldier_M_F`|enemies that spawn as marksman
`antiarmor_specialist`|light anti-tank soldier|`B_Soldier_LAT_F`|enemies that spawn as light anti-tank
`car`|light vehicle|`B_MRAP_01_hmg_F`|player and enemy light vehicles
`apc`|APC or IFV|`B_APC_Wheeled_01_cannon_F`|player and enemy APCs
`tank`|tank|`B_MBT_01_cannon_F`|player and enemy tanks

Once the template is created, it needs to be added to the template list. Edit `fn_getFactions.sqf` and add the new faction to the list. The name must be the same as the one used above.

Finally, add appropriate entries in `description.ext`.