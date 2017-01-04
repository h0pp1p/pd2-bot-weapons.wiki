Here you can find additional information about the mod and certain features that aren't available or explained via the ingame menu.

## Weapon differences
Overkill hasn't intended the bots to use different weapons and therefore the presets defined for weapons other than rifles are mostly not well suited for the bots. Provided you have ticked the option to adjust the bots weapon damage, there's a few things about the AI weapons that get adjusted besides falloff removal and difficulty scaling. 
#### Pistols
Pistols have increased damage and accuracy to compensate for the lack of autofire and mag size so they can be as efficient as Vanilla rifles. Noteable differences are the Bronco and Deagle which have greatly increased damage but a mag size of 6, slower reload and default accuracy.
#### Rifles
Rifles remain mostly unchanged from Vanilla. They have the Vanilla mag size of 20, accuracy and power. The only exceptions are the M308 which has a mag size of 10 and more power but also slower reload and the Bootleg which acts like an LMG (see below).
#### Shotguns
Shotguns didn't change much, apart from having their damage increased, they behave exactly like the Vanilla presets defined for them. They all have a mag size of 6, except for the Mosconi, Joceline and IZHMA, which have 2 and 20 respectively.
#### SMGs
SMGs have slightly lower damage than rifles to compensate for their higher mag size of 30 and general faster ROF. Otherwise they remain unchanged and behave like Rifles. Additionally the Kobus 90 and Typewriter have reduced accuracy and slower reload but a mag size of 50.
#### LMGs
LMGs have their accuracy and reload time greatly reduced in exchange for their high mag size of 200. They deal the same damage as SMGs and have their presets changed to enable the bot to make more use of autofire.
#### Akimbo Pistols
Akimbo Pistols deal the same damage as Rifles. They have a mag size of 30 but slightly reduced accuracy and slower reload time.
#### Akimbo SMGs
You could classify those as small LMGs. They have a mag size of 60, high ROF but greatly reduced reload time and accuracy (Though not as much reduced as LMGs).
#### Snipers
Snipers have highly increased damage in exchange for a low mag size of 5, very slow reload and slow firing speed.

## Keeping custom weapon blueprints and online replacements saved between updates
To use custom weapon blueprints, create the file "bot_weapons_overrides.json" in the mod saves directory. Use the tweak_data name from the "weapons.json" file as a key for the weapon you want to override and then override the "blueprint" and/or "online_name" fields to your likings. You can find out the weapon mod names by using the [string_id Revealer](http://downloads.lastbullet.net/14801) mod ingame or looking at the code for [weaponfactorytweakdata.lua](https://bitbucket.org/YaPh1l/payday-2-lua/src/168444dd58a3db566b41ff4ee9514f9e067b82db/lib/tweak_data/weaponfactorytweakdata.lua?at=master&fileviewer=file-view-default).  
Example:  
>`{`  
&nbsp;&nbsp;`"mp5_npc": {`  
&nbsp;&nbsp;&nbsp;&nbsp;`"online_name": "units/payday2/weapons/wpn_npc_mp5/wpn_npc_mp5",`  
&nbsp;&nbsp;&nbsp;&nbsp;`"blueprint": [`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"wpn_fps_smg_mp5_body_mp5",`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"wpn_fps_smg_mp5_fg_mp5a4",`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"wpn_fps_smg_mp5_m_std",`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"wpn_fps_smg_mp5_s_solid"`  
&nbsp;&nbsp;&nbsp;&nbsp;`]`  
&nbsp;&nbsp;`},`  
&nbsp;&nbsp;`"fal_npc": {`  
&nbsp;&nbsp;&nbsp;&nbsp;`"online_name": "units/payday2/weapons/wpn_npc_m4/wpn_npc_m4"`  
&nbsp;&nbsp;`}`  
`}`