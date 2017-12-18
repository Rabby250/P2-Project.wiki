[ＧＢ版ポケモン裏側の世界](https://www4.hp-ez.com/hp/gbpokemonurawzasit/top)

[nakayoshibaddi’s blog](http://nakayoshibaddi.hatenadiary.jp/)

[Pokémon Crystal](https://github.com/pret/pokecrystal)

[きんのいれば](http://gold.hatenadiary.jp/)

[RGBDS](https://github.com/rednex/rgbds)

[pokemontools](https://github.com/pret/pokemon-reverse-engineering-tools)








https://www26.atwiki.jp/gcmatome/pages/4244.html

https://forums.glitchcity.info/index.php?topic=7509.30

http://www2u.biglobe.ne.jp/~kakeru/pokemon2/mobile/news/02_06.htm

https://pastebin.com/igq4SuVd

https://assemblergames.com/threads/gameboy-color-mobile-phone-net-link.23293/

https://www.math.miami.edu/~jam/azure/forum/buzz/ultimatebb.cgi?ubb=get_topic;f=4;t=000740;p=

https://projectpokemon.org/home/forums/topic/37952-gen-2-celebi-and-mew-dv/





https://twitter.com/wwwwwwzx

https://github.com/wwwwwwzx/3DSRNGTool

https://www.reddit.com/r/pokemonrng/comments/6fhnb8/gen_6_rng_megathread/

http://forums.pokemonspeedruns.com/viewtopic.php?t=314

http://tasvideos.org/LuaScripting.html

http://tasvideos.org/EmulatorResources/VBA/LuaScriptingFunctions.html

https://github.com/wwwwwwzx/gsclua

https://github.com/zep715/rbylua

https://github.com/TASVideos/vba-rerecording/releases

http://www.speedfly.cn/9892.html

https://github.com/mailwl/IDA_plugin_3ds

https://books.google.co.jp/books?id=m3NyO6t8nbwC&pg=PA303&lpg=PA303&dq=IDB+reverse+engineering&source=bl&ots=JqjnRReXOo&sig=kYbJS_qAM0lSYCb-GWC1jY_gV-E&hl=zh-TW&sa=X&ved=0ahUKEwjvh8_5wc3XAhWLWbwKHQOhCswQ6AEIVjAG#v=onepage&q=IDB%20reverse%20engineering&f=false













engine/events.asm

CheckTileEvent -> .connections_disabled -> .coord_events_disabled -> .step_count_disabled -> RandomEncounter

CheckWildEncounterCooldown -> 

engine/events_2.asm

RandomEncounter -> CheckWildEncounterCooldown -> CanUseSweetScent -> .bug_contest -> TryWildEncounter

CanUseSweetScent:: ; 97cfd; sets carry flag if yes
; Check if wild mon encounters were turned off through scripts
	ld hl, StatusFlags
	bit 5, [hl]
	jr nz, .no
; Proceed if we're running into cave, dungeon or grass tiles
	ld a, [wPermission]
	cp CAVE
	jr z, .ice_check
	cp DUNGEON
	jr z, .ice_check
	callba CheckGrassCollision
	jr nc, .no
; No wild encounters on ice tiles
.ice_check
	ld a, [PlayerStandingTile]
	call CheckIceTile
	jr z, .no
; Sweet scent allowed
	scf
	ret
; Sweet scent not allowed
.no
	and a
	ret
; 97d23


engine/wildmons.asm

TryWildEncounter