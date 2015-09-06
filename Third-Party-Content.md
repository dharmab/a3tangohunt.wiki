Third-party content is supported via the Faction Templates system. A faction template is a script which contains the classnames from an army/weapon mod. Adding support for your favorite mod is as easy as modifying an existing template and adding it to the list of selectable player/enemy factions.

# Writing a template 

Templates are located in the `a3tangohunt.altis/factions` directory. The naming convention is `author_faction.sqf`. The contents of the template are an associative array (an array of arrays where each sub-array consists of a key and a value). The keys and their appropriate values are:

key|purpose|example value|applies to
---|-----|-------|----------
`uniform`|uniform|`U_B_CombatUniform_mcam`|all players
`vest`|vest or plate carrier|`V_PlateCarrier2_rgr`|all players except grenadiers
`vest_gl`|grenadier's vest or plate carrier|`V_PlateCarrierGL_rgr`|players who select Grenadier loadout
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

Once the template is created, it needs to be added to the template list. Edit `th/function/fn_getFactions.sqf` and add the new faction to the list. The name must be in the same `author_factionname` format use above.

Finally, add appropriate entries in `description.ext`. You will need to modify the `PlayerFaction` and `EnemyFaction` classes. Make sure that the order is the same as in `fn_getFactions.sqf` and that the `values[]` array is the correct length (e.g. if you add two more factions, extend the `values[]` array by two.

# Getting your template included in the official release

If you've added support for a popular mod, I'd like to include it in the Steam Workshop version! If you're using GitHub, send me a pull request. If not, send me an email with the subject line "Tango Hunt Mod Support for (name of mod)" and the code attached in a ZIP. You can find my contact info at http://www.dharmab.com.

Bear in mind that I reserve the right to accept or deny inclusion of your template. As a general rule, I want each template in the official version to require only one modpack- i.e., no mix-and-matched mods. Also, if templates I didn't create break in the future due to mod updates, I'll probably just disable them rather than try to maintain lots of templates for various mods.