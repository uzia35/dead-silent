# Dead Silent  |  The Seventh Door

A single-player horror story set in Saltmere at Michaelmas, 1386. Rook, Kit, Nell, Abbess Alys, Brother Oswin and the Surgeon are fictional characters.

## Production

Built in Unreal Engine 5.9. The architecture, household scenes, characters, combat equipment and animations were designed for this project using Blender, Blender MCP, Python and C++. Google Gemini wrote the expanded manuscript and revised the dialogue for this edition. Eight fictional voices were designed locally with [Qwen3-TTS VoiceDesign and Base](https://github.com/QwenLM/Qwen3-TTS). [VoxCPM2](https://github.com/OpenBMB/VoxCPM) generated the voices of Nell, Agnes and Bess and synthesized the performances for all eleven characters from local voice references and individual acting directions. The recorded lines play offline. Original music, effects and voices were mixed with the field recordings credited below. Resonance Audio spatializes the world and voices in Unreal. Additional steel recordings by [StarNinjas, 20 Sword Sound Effects](https://opengameart.org/content/20-sword-sound-effects-attacks-and-clashes) under CC0.

## Art and type

- Epic’s MetaHuman Animator and Markerless Motion Capture supplied movement for the cast. The team adapted gestures from [a seated performance](https://mixkit.co/free-stock-video/heartbroken-crying-woman-slowly-sits-on-the-floor-8743/) and [a speaking performance](https://mixkit.co/free-stock-video/man-talking-head-on-on-a-chroma-background-28287/) under the [Mixkit Stock Video Free License](https://mixkit.co/license/). Only the adapted motion curves are part of the game.

- Epic Games’ [MetaHuman Animator](https://dev.epicgames.com/documentation/metahuman/audio-driven-animation?lang=en-US) generated facial performance curves from the dialogue. The Saltmere cast uses standing, emotional, walking and running performances retargeted from MetaHuman Creator Core Data. The game fits the shoulders, arms and fingers to each costume and keeps hands and feet in contact with the scenery and props.

- Locomotion uses selected curves retargeted from the [Universal Animation Library](https://quaternius.com/packs/universalanimationlibrary.html) by Quaternius, converted by KinemIQ. The source pack is [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

- [Poly Haven](https://polyhaven.com/license) provided CC0 physically based surfaces, prop scans and the [Wasteland Clouds sky](https://polyhaven.com/a/wasteland_clouds_puresky). The individual credits follow below.
- Character anatomy was adapted from the [MakeHuman](https://static.makehumancommunity.org/about/license.html) hm08 base mesh. The proportions, clothing, rigs, weapons and creature designs were developed for Saltmere.
- The moon uses [CGI Moon Kit](https://svs.gsfc.nasa.gov/4720/) lunar color data. Visualization by Ernie Wright, NASA's Scientific Visualization Studio. LROC imagery by NASA/GSFC/Arizona State University.
- [Barlow](https://fonts.google.com/specimen/Barlow), [Cormorant SC](https://fonts.google.com/specimen/Cormorant+SC) and [IM Fell English](https://fonts.google.com/specimen/IM+Fell+English) are distributed under the SIL Open Font License. The text files packaged with this game carry the font notices.
- Unreal® Engine is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere. Unreal® Engine, Copyright 1998–2026, Epic Games, Inc. All rights reserved.

## Surface scans

[Poly Haven CC0](https://polyhaven.com/license)

- [Monastery Stone Floor](https://polyhaven.com/a/monastery_stone_floor) by Amal Kumar
- [Medieval Wood](https://polyhaven.com/a/medieval_wood) by Rob Tuytel
- [Castle Brick Broken 06](https://polyhaven.com/a/castle_brick_broken_06) by Rob Tuytel
- [Castle Brick 01](https://polyhaven.com/a/castle_brick_01) by Rob Tuytel
- [Medieval Blocks 03](https://polyhaven.com/a/medieval_blocks_03) by Rob Tuytel
- [Medieval Blocks 05](https://polyhaven.com/a/medieval_blocks_05) by Rob Tuytel
- [Medieval Wall 02](https://polyhaven.com/a/medieval_wall_02) by Rob Tuytel
- [Castle Wall Slates](https://polyhaven.com/a/castle_wall_slates) by Rob Tuytel
- [Mossy Cobblestone](https://polyhaven.com/a/mossy_cobblestone) by Sơn Nguyễn
- [Mossy Rock](https://polyhaven.com/a/mossy_rock) by Rob Tuytel
- [Mossy Stone Wall](https://polyhaven.com/a/mossy_stone_wall) by Amal Kumar
- [Rough Plaster Broken](https://polyhaven.com/a/rough_plaster_broken) by Rob Tuytel
- [Brown Leather](https://polyhaven.com/a/brown_leather) by Rob Tuytel
- [Rough Linen](https://polyhaven.com/a/rough_linen) by colormass, Rico Cilliers
- [Wood Planks Dirt](https://polyhaven.com/a/wood_planks_dirt) by Rob Tuytel
- [Rust Coarse 01](https://polyhaven.com/a/rust_coarse_01) by Dimitrios Savva, Rico Cilliers
- [Pine Bark](https://polyhaven.com/a/pine_bark) by Dimitrios Savva
- [Dark Wood](https://polyhaven.com/a/dark_wood) by Dario Barresi, Dimitrios Savva, Rico Cilliers
- [Slate Floor](https://polyhaven.com/a/slate_floor) by Dimitrios Savva
- [Gravelly Sand](https://polyhaven.com/a/gravelly_sand) by Dario Barresi
- [Fine Grained Wood](https://polyhaven.com/a/fine_grained_wood) by Rob Tuytel
- [Leather White](https://polyhaven.com/a/leather_white) by Rob Tuytel
- [Mud Cracked Dry 03](https://polyhaven.com/a/mud_cracked_dry_03) by Dario Barresi, Dimitrios Savva
- [Worn Mossy Plasterwall](https://polyhaven.com/a/worn_mossy_plasterwall) by Amal Kumar
- [Roof Slates 02](https://polyhaven.com/a/roof_slates_02) by Rob Tuytel
- [Thatch Roof Angled](https://polyhaven.com/a/thatch_roof_angled) by Rob Tuytel, Dimitrios Savva
- [Muddy Tracks](https://polyhaven.com/a/muddy_tracks) by Amal Kumar
- [Forest Ground 04](https://polyhaven.com/a/forest_ground_04) by Rob Tuytel, Rico Cilliers
- [Old Stone Wall 02](https://polyhaven.com/a/old_stone_wall_02) by Charlotte Baglioni
- [Rock Wall 04](https://polyhaven.com/a/rock_wall_04) by Dario Barresi, Charlotte Baglioni
- [Bark Willow 02](https://polyhaven.com/a/bark_willow_02) by Charlotte Baglioni
- [Plaster Stone Wall 02](https://polyhaven.com/a/plaster_stone_wall_02) by Charlotte Baglioni
- [Moss Wood](https://polyhaven.com/a/moss_wood) by Rob Tuytel
- [Grassy Cobblestone](https://polyhaven.com/a/grassy_cobblestone) by Dario Barresi, Charlotte Baglioni


## Prop scans

[Poly Haven CC0](https://polyhaven.com/license)

- [Gothic Statue](https://polyhaven.com/a/gothic_statue) by Benny Weimer
- [Large Castle Door](https://polyhaven.com/a/large_castle_door) by Tina
- [Wine Barrel 01](https://polyhaven.com/a/wine_barrel_01) by James Ray Cock
- [Root Cluster 01](https://polyhaven.com/a/root_cluster_01) by Jenelle van Heerden, Rico Cilliers
- [Rock 07](https://polyhaven.com/a/rock_07) by Jenelle van Heerden
- [Ornate Medieval Mace](https://polyhaven.com/a/ornate_medieval_mace) by Ulan Cabanilla
- [Wooden Candlestick](https://polyhaven.com/a/wooden_candlestick) by Josh Dean
- [Stone 01](https://polyhaven.com/a/stone_01) by Dario Barresi, Rico Cilliers
- [Dead Tree Trunk](https://polyhaven.com/a/dead_tree_trunk) by Rob Tuytel
- [Rock Face 01](https://polyhaven.com/a/rock_face_01) by Dario Barresi
- [Brass Candleholders](https://polyhaven.com/a/brass_candleholders) by Tina
- [Ornate Medieval Dagger](https://polyhaven.com/a/ornate_medieval_dagger) by Sofia Pahaoja
- [Wooden Bowl 01](https://polyhaven.com/a/wooden_bowl_01) by Oliver Harries
- [Wooden Spoon](https://polyhaven.com/a/wooden_spoon) by Ronnie Barter
- [Wooden Stool 01](https://polyhaven.com/a/wooden_stool_01) by Kuutti Siitonen
- [Wooden Bucket 02](https://polyhaven.com/a/wooden_bucket_02) by James Ray Cock
- [Wooden Crate 02](https://polyhaven.com/a/wooden_crate_02) by James Ray Cock, Jurita Burger
- [Wooden Ladder](https://polyhaven.com/a/wooden_ladder) by Miroslav Turura
- [Wooden Axe 02](https://polyhaven.com/a/wooden_axe_02) by Ulan Cabanilla
- [Brass Pot 01](https://polyhaven.com/a/brass_pot_01) by Rico Cilliers
- [Wooden Cutting Board](https://polyhaven.com/a/wooden_cutting_board) by Kuutti Siitonen
- [Dead Tree Trunk 02](https://polyhaven.com/a/dead_tree_trunk_02) by Jenelle van Heerden, Rico Cilliers
- [Pine Roots](https://polyhaven.com/a/pine_roots) by Rob Tuytel
- [Tree Stump 01](https://polyhaven.com/a/tree_stump_01) by Rob Tuytel
- [Wooden Broom](https://polyhaven.com/a/wooden_broom) by Balen
- [Rock Moss Set 02](https://polyhaven.com/a/rock_moss_set_02) by Kless Gyzen
- [Wooden Barrels 01](https://polyhaven.com/a/wooden_barrels_01) by James Ray Cock
- [Street Rat](https://polyhaven.com/a/street_rat) by Sean Buckley
- [Wooden Bookshelf Worn](https://polyhaven.com/a/wooden_bookshelf_worn) by Ulan Cabanilla
- [Wooden Table 02](https://polyhaven.com/a/wooden_table_02) by Serhii Khromov
- [Wooden Lantern 01](https://polyhaven.com/a/wooden_lantern_01) by James Ray Cock

## Bread in the bakehouse and infirmary

The three loaves use photogrammetry by ambientCG, released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). They were rescaled, remeshed, and given individual materials in Unreal.

- [Bread 001](https://ambientcg.com/view?id=3DBread001)
- [Bread 003](https://ambientcg.com/view?id=3DBread003)
- [Bread 006](https://ambientcg.com/view?id=3DBread006)

## Additional stonework, timber and thatch

- [Dark Rock 02](https://polyhaven.com/a/dark_rock_02) by Amal Kumar
- [Large Sandstone Blocks 01](https://polyhaven.com/a/large_sandstone_blocks_01) by Rob Tuytel
- [Lichen Rock](https://polyhaven.com/a/lichen_rock) by Rico Cilliers
- [Medieval Blocks 02](https://polyhaven.com/a/medieval_blocks_02) by Rob Tuytel
- [Medieval Blocks 06](https://polyhaven.com/a/medieval_blocks_06) by Rob Tuytel
- [Mossy Sandstone](https://polyhaven.com/a/mossy_sandstone) by Dimitrios Savva
- [Old Planks 02](https://polyhaven.com/a/old_planks_02) by Rob Tuytel
- [Old Sandstone 02](https://polyhaven.com/a/old_sandstone_02) by Dimitrios Savva
- [Rock 08](https://polyhaven.com/a/rock_08) by Rob Tuytel
- [Rock Boulder Cracked](https://polyhaven.com/a/rock_boulder_cracked) by Dario Barresi, Dimitrios Savva
- [Rock Pitted Mossy](https://polyhaven.com/a/rock_pitted_mossy) by Dimitrios Savva, Rico Cilliers
- [Rock Surface](https://polyhaven.com/a/rock_surface) by Amal Kumar
- [Rough Block Wall](https://polyhaven.com/a/rough_block_wall) by Rob Tuytel
- [Rough Wood](https://polyhaven.com/a/rough_wood) by Rob Tuytel
- [Sandstone Blocks 08](https://polyhaven.com/a/sandstone_blocks_08) by Rob Tuytel
- [Sandstone Cracks](https://polyhaven.com/a/sandstone_cracks) by Rob Tuytel
- [Seaside Rock](https://polyhaven.com/a/seaside_rock) by Dimitrios Savva
- [Seaworn Sandstone Brick](https://polyhaven.com/a/seaworn_sandstone_brick) by Dimitrios Savva
- [Stone Block Wall](https://polyhaven.com/a/stone_block_wall) by Amal Kumar
- [Stone Wall 02](https://polyhaven.com/a/stone_wall_02) by Dario Barresi, Charlotte Baglioni
- [Stone Wall 04](https://polyhaven.com/a/stone_wall_04) by Amal Kumar
- [Stone Wall 05](https://polyhaven.com/a/stone_wall_05) by Charlotte Baglioni
- [Weathered Brown Planks](https://polyhaven.com/a/weathered_brown_planks) by Dimitrios Savva, Rico Cilliers
- [Weathered Plank Siding](https://polyhaven.com/a/weathered_plank_siding) by Dimitrios Savva
- [Weathered Planks](https://polyhaven.com/a/weathered_planks) by Dario Barresi, Dimitrios Savva

## Field recordings and performed effects

- [Leather - Rub & creaks](https://freesound.org/people/Vrymaa/sounds/734630/) by Vrymaa under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [rope leathery creaking](https://freesound.org/people/vestibule-door/sounds/664929/) by vestibule-door under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Bone Snapping](https://freesound.org/people/DarkDelight/sounds/819900/) by DarkDelight under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Bone slowly being broken](https://freesound.org/people/animationIsaac/sounds/160828/) by animationIsaac under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [fire ambience, flames, crackles, pops, burning](https://freesound.org/people/ahriik/sounds/508110/) by ahriik under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Campfire](https://freesound.org/people/Defaultv/sounds/536935/) by Defaultv under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [INFECTED ZOMBIE MAN DYING GROWL](https://freesound.org/people/spootyskater/sounds/612699/) by spootyskater under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Creepy Low Breathing - Monster Growling](https://freesound.org/people/SamsCollegeAccount/sounds/722982/) by SamsCollegeAccount under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Zombie Monster growl and scream](https://freesound.org/people/NachtmahrTV/sounds/618115/) by NachtmahrTV under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Zombie Breathing Groan](https://freesound.org/people/xSylviaMoonx/sounds/377337/) by xSylviaMoonx under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Footsteps rainboots in mud](https://freesound.org/people/YannSauvin/sounds/816760/) by YannSauvin under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Footsteps-Mud&Grass](https://freesound.org/people/jonccox/sounds/231317/) by jonccox under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Mud Footsteps](https://freesound.org/people/Ultra-Edward/sounds/840086/) by Ultra-Edward under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Stepping in puddles w ambient rain](https://freesound.org/people/mffm/sounds/236293/) by mffm under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Slow Creaking Stereo.wav](https://freesound.org/people/harveyism/sounds/130364/) by harveyism under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [ratchet pulley winch pull metal plastic junk slide rattle.flac](https://freesound.org/people/kyles/sounds/454148/) by kyles under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Hang Man's Rope](https://freesound.org/people/jergonda/sounds/254735/) by jergonda under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [winch and metallic chain.wav](https://freesound.org/people/vestibule-door/sounds/669695/) by vestibule-door under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Sea waves on the rocks - Open sea](https://freesound.org/people/HarmonicMess/sounds/838666/) by HarmonicMess under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Short Sand Beach: Waves](https://freesound.org/people/ghosttropic/sounds/717144/) by ghosttropic under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Waves Splashing Against Stone Shore](https://freesound.org/people/vazdaz/sounds/835680/) by vazdaz under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Sea Waves Against Rocks](https://freesound.org/people/emainta/sounds/648860/) by emainta under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Wind and distant crashing waves from cliff top. 02.wav](https://freesound.org/people/carthny/sounds/592426/) by carthny under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Waves between rocks in groyne](https://freesound.org/people/Sadiquecat/sounds/761898/) by Sadiquecat under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Footsteps Dirt Gravel](https://freesound.org/people/PotatokingXII/sounds/352870/) by PotatokingXII under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [01-20 Footsteps, sneakers on dry leaves](https://freesound.org/people/SpliceSound/sounds/218305/) by SpliceSound under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Sword stab 2](https://freesound.org/people/ihitokage/sounds/395373/) by ihitokage under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Slicing through flesh](https://freesound.org/people/NeoSpica/sounds/504615/) by NeoSpica under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Arrow Loose](https://freesound.org/people/saturdaysoundguy/sounds/394185/) by saturdaysoundguy under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [ARROW_WOOD_IMPACT_SINGLE_ARCHERY_01](https://freesound.org/people/JoeDinesSound/sounds/534956/) by JoeDinesSound under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [PICKINGUP_ARROWS_ARCHERY_FOLEY_01](https://freesound.org/people/JoeDinesSound/sounds/534954/) by JoeDinesSound under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [door knocking](https://freesound.org/people/ghaelen/sounds/336390/) by ghaelen under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [door knocking pounding](https://freesound.org/people/ghaelen/sounds/336391/) by ghaelen under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [DOOR CREAKS set1](https://freesound.org/people/HowardV/sounds/393796/) by HowardV under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Wooden Creaking Door](https://freesound.org/people/Sandwichbill/sounds/842232/) by Sandwichbill under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Footsteps Boots - Hardwood, walk](https://freesound.org/people/Vrymaa/sounds/734600/) by Vrymaa under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Footsteps Knight - Castle hall, tiles](https://freesound.org/people/Vrymaa/sounds/770067/) by Vrymaa under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Steps: Leather Boots on Wood 2](https://freesound.org/people/Sheyvan/sounds/539208/) by Sheyvan under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Outdoor Rain with Distant Ocean](https://freesound.org/people/el_boss/sounds/571005/) by el_boss under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Rain at night under house archway, drops falling at different intervals and intensity, wind on tree](https://freesound.org/people/felix.blume/sounds/709870/) by felix.blume under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Thunderstorm and Rain from a Window](https://freesound.org/people/Colonnades/sounds/856192/) by Colonnades under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Heavy Breath Wheezing](https://freesound.org/people/Borgory/sounds/353663/) by Borgory under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [human-laboured-suffocating-breathing-male](https://freesound.org/people/roisin.gleeson/sounds/653100/) by roisin.gleeson under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Fast breathing, struggle male](https://freesound.org/people/aslamshoev/sounds/343412/) by aslamshoev under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).
- [Female Grunts Breaths Struggle](https://freesound.org/people/petebuchwald/sounds/724211/) by petebuchwald under [CC0](http://creativecommons.org/publicdomain/zero/1.0/).

## At the coast

- [Waves Real Shingle.wav](https://freesound.org/people/loljames/sounds/251952/) by loljames under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Walking on Stones on the Beach](https://freesound.org/people/justamudkip/sounds/872318/) by justamudkip under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Seagull](https://freesound.org/people/AlienXXX/sounds/798340/) by AlienXXX under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Gull.wav](https://freesound.org/people/nigelcoop/sounds/73497/) by nigelcoop under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Anchored boat rolling_Below deck recording.wav](https://freesound.org/people/KaleidacousticsAudio/sounds/627067/) by KaleidacousticsAudio under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Creaking pier](https://freesound.org/people/morosopher/sounds/191497/) by morosopher under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Exterior | Walking down steep pebble beach / scree](https://freesound.org/people/Anya_Media/sounds/872764/) by Anya_Media under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Calm Sea and Footsteps on pebbles.MP3](https://freesound.org/people/Thoughtrecords/sounds/584992/) by Thoughtrecords under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Large Splash](https://freesound.org/people/roboroo/sounds/436792/) by roboroo under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Waterfall sound.](https://freesound.org/people/Tom_Kaszuba/sounds/660255/) by Tom_Kaszuba under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Wooden Gear inside of old Watermill](https://freesound.org/people/tombinambur/sounds/347628/) by tombinambur under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

## Real thunder at Saltmere

The well uses Fission9’s double discharge and a brief fragment of the Pécel recording. The rolling thunder across the parish uses separate field takes.

- [Loud Thunderclap](https://freesound.org/people/JPBILLINGSLEYJR/sounds/570351/) by JPBILLINGSLEYJR under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Very close lightning strike.](https://freesound.org/people/Simon%20Spiers/sounds/437243/) by Simon Spiers under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Huge Thunderclap](https://freesound.org/people/Fission9/sounds/576041/) by Fission9 under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Thunder, Close](https://freesound.org/people/Fission9/sounds/505113/) by Fission9 under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- [Close lightning strike 2018 07 07](https://freesound.org/people/csengeri/sounds/434359/) by csengeri under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
