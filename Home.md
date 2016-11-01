# Bot Weapons and Equipment Wiki
Here you can find additional information about the mod and certain features that aren't available or explained via the ingame menu.

### Keeping custom weapon blueprints and online replacements saved between updates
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