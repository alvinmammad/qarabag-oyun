# Model kataloqu

98 fayl. Ölçülər metrlə, miqyas tətbiq olunandan sonra: en (x) × torpaqdan hündürlük (y) × uzunluq (z). Üçbucaq sayında `near` hərəkətli hissələrlə birlikdədir.

**Miqyas** sütunundakı rəqəm faylı oyuna salanda `scale.setScalar(...)`-a yazılan rəqəmdir. `modelLoader.js` bunu özü edir.

## 1-ci paket

### Zirehli və artilleriya texnikası

| Fayl | Nədir | Ölçü, m | Miqyas | near / far | KB | Ayrıca düyünlər | Qeyd |
|---|---|---|---|---|---|---|---|
| [tank.glb](models/tank.glb) | T-72 tankı (Azərbaycan rəngləri) | 3.6 × 3.77 × 9.94 | 100 | 7211 / 1462 | 330 | `turret`, `barrel` |  |
| [tank_am.glb](models/tank_am.glb) | T-72 tankı (Ermənistan rəngləri) | 3.6 × 3.77 × 9.94 | 100 | 7211 / 1462 | 301 | `turret`, `barrel` |  |
| [ifv.glb](models/ifv.glb) | BMP-2 (Azərbaycan rəngləri) | 3.16 × 3.53 × 6.73 | 100 | 6014 / 1195 | 277 | `turret`, `atgm`, `barrel` |  |
| [ifv_am.glb](models/ifv_am.glb) | BMP-2 (Ermənistan rəngləri) | 3.16 × 3.53 × 6.73 | 100 | 6014 / 1195 | 254 | `turret`, `atgm`, `barrel` |  |
| [2s3.glb](models/2s3.glb) | 2S3 özüyeriyən haubitsa (Azərbaycan rəngləri) | 3.24 × 4.7 × 8.74 | 100 | 5028 / 869 | 214 | `barrel`, `turret` | barrel qüllənin içində deyil, ayrıca düyündür. modelLoader.js bunu özü düzəldir |
| [2s3_am.glb](models/2s3_am.glb) | 2S3 özüyeriyən haubitsa (Ermənistan rəngləri) | 3.24 × 4.7 × 8.74 | 100 | 5028 / 869 | 175 | `barrel`, `turret` | barrel qüllənin içində deyil, ayrıca düyündür. modelLoader.js bunu özü düzəldir |
| [shilka.glb](models/shilka.glb) | ZSU-23-4 Şilka (Azərbaycan rəngləri) | 3.12 × 3.93 × 6.53 | 100 | 6484 / 1298 | 285 | `turret`, `barrel`, `radar` |  |
| [shilka_am.glb](models/shilka_am.glb) | ZSU-23-4 Şilka (Ermənistan rəngləri) | 3.12 × 3.93 × 6.53 | 100 | 6484 / 1298 | 263 | `turret`, `barrel`, `radar` |  |
| [sam_osa.glb](models/sam_osa.glb) | 9K33 Osa (Azərbaycan rəngləri) | 3.18 × 4.87 × 9.14 | 100 | 4698 / 1166 | 262 | `turret`, `launcher`, `radar`, `wheels` | wheels bir düyündür, təkərlər ayrıca fırlanmır |
| [sam_osa_am.glb](models/sam_osa_am.glb) | 9K33 Osa (Ermənistan rəngləri) | 3.18 × 4.87 × 9.14 | 100 | 4698 / 1166 | 225 | `turret`, `launcher`, `radar`, `wheels` | wheels bir düyündür, təkərlər ayrıca fırlanmır |
| [buk.glb](models/buk.glb) | Buk (9A310) (Azərbaycan rəngləri) | 3.24 × 4.65 × 8.48 | 100 | 6386 / 1376 | 296 | `turret`, `launcher` |  |
| [buk_am.glb](models/buk_am.glb) | Buk (9A310) (Ermənistan rəngləri) | 3.24 × 4.65 × 8.48 | 100 | 6386 / 1376 | 271 | `turret`, `launcher` |  |
| [grad.glb](models/grad.glb) | BM-21 Qrad (Azərbaycan rəngləri) | 2.66 × 3.08 × 7.41 | 100 | 4852 / 766 | 258 | `turret`, `launcher`, `wheels` | wheels bir düyündür, təkərlər ayrıca fırlanmır |
| [grad_am.glb](models/grad_am.glb) | BM-21 Qrad (Ermənistan rəngləri) | 2.66 × 3.08 × 7.41 | 100 | 4852 / 766 | 222 | `turret`, `launcher`, `wheels` | wheels bir düyündür, təkərlər ayrıca fırlanmır |
| [smerch.glb](models/smerch.glb) | BM-30 Smerç (Azərbaycan rəngləri) | 3.34 × 4.5 × 12.13 | 100 | 5646 / 1368 | 269 | `turret`, `launcher`, `wheels` | wheels bir düyündür, təkərlər ayrıca fırlanmır |
| [smerch_am.glb](models/smerch_am.glb) | BM-30 Smerç (Ermənistan rəngləri) | 3.34 × 4.5 × 12.13 | 100 | 5646 / 1368 | 232 | `turret`, `launcher`, `wheels` | wheels bir düyündür, təkərlər ayrıca fırlanmır |

### Yük və xidməti maşınlar

| Fayl | Nədir | Ölçü, m | Miqyas | near / far | KB | Ayrıca düyünlər | Qeyd |
|---|---|---|---|---|---|---|---|
| [kamaz.glb](models/kamaz.glb) | KamAZ-43118, tentli yük maşını | 3 × 3.38 × 9.31 | 100 | 6166 / 1360 | 195 | `wheels`, `wheel_fl`, `wheel_fr`, `wheel_ml`, `wheel_mr`, `wheel_rl`, `wheel_rr` |  |
| [ural.glb](models/ural.glb) | Ural-4320, tentli yük maşını | 2.64 × 3.14 × 7.38 | 100 | 4661 / 737 | 201 | `wheels` | wheels bir düyündür, təkərlər ayrıca fırlanmır |
| [fuel_truck.glb](models/fuel_truck.glb) | KamAZ yanacaqdaşıyan | 3 × 3.18 × 8.95 | 1 | 2987 / 638 | 138 | `wheels`, `wheel_fl`, `wheel_fr`, `wheel_ml`, `wheel_mr`, `wheel_rl`, `wheel_rr` |  |
| [ambulance.glb](models/ambulance.glb) | UAZ-452 təcili yardım | 2.36 × 2.33 × 4.55 | 1 | 2996 / 692 | 129 | `wheels`, `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` | Yanlardakı və arxadakı ağ dairələr aypara üçün boş saxlanılıb |

### Mülki maşınlar

| Fayl | Nədir | Ölçü, m | Miqyas | near / far | KB | Ayrıca düyünlər | Qeyd |
|---|---|---|---|---|---|---|---|
| [car_vaz2107.glb](models/car_vaz2107.glb) | VAZ-2107 | 1.97 × 1.43 × 4.16 | 1 | 2208 / 484 | 101 | `wheels`, `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` |  |
| [car_niva.glb](models/car_niva.glb) | VAZ-2121 Niva | 2.06 × 1.62 × 3.8 | 1 | 2352 / 458 | 127 | `wheels`, `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` |  |
| [bus_paz.glb](models/bus_paz.glb) | PAZ-3205 avtobus | 3.11 × 2.96 × 7.06 | 1 | 2400 / 456 | 156 | `wheels`, `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` |  |

### Hava texnikası

| Fayl | Nədir | Ölçü, m | Miqyas | near / far | KB | Ayrıca düyünlər | Qeyd |
|---|---|---|---|---|---|---|---|
| [mi8.glb](models/mi8.glb) | Mi-8/Mi-17 nəqliyyat helikopteri, silahsız | 20.4 × 4.96 × 24.97 | 1 | 5769 / 1021 | 213 | `door`, `rotor`, `tail_rotor` | Ölçü vint daxil. door sürüşən qapıdır |
| [ka27.glb](models/ka27.glb) | Ka-27/Ka-32 helikopteri, silahsız | 15.33 × 5.52 × 15.61 | 1 | 5530 / 846 | 192 | `rotor_bottom`, `rotor_top` | Ölçü vint daxil. İki vint əks istiqamətdə fırlanır |
| [an2.glb](models/an2.glb) | An-2 təyyarəsi | 18.18 × 4.5 × 12.53 | 100 | 4214 / 1137 | 158 | `prop` |  |
| [tb2.glb](models/tb2.glb) | Bayraktar TB2, silahsız | 12 × 2.24 × 6.92 | 100 | 4368 / 868 | 126 | `camera`, `prop` | camera ayrıca düyündür |
| [aerostar.glb](models/aerostar.glb) | Aerostar kəşfiyyat PUA-sı, silahsız | 8.72 × 1.5 × 4.53 | 100 | 3288 / 679 | 125 | `prop` |  |

### Yanmış texnika

| Fayl | Nədir | Ölçü, m | Miqyas | near / far | KB | Ayrıca düyünlər | Qeyd |
|---|---|---|---|---|---|---|---|
| [tank_wreck.glb](models/tank_wreck.glb) | Yanmış tank | 6.29 × 2.76 × 8.49 | 100 | 2945 / 861 | 208 |  |  |
| [ifv_wreck.glb](models/ifv_wreck.glb) | Yanmış BMP | 4.39 × 2.52 × 8.56 | 100 | 2750 / 759 | 195 |  |  |
| [kamaz_wreck.glb](models/kamaz_wreck.glb) | Yanmış KamAZ | 4.85 × 3.02 × 11.16 | 100 | 2957 / 621 | 202 |  |  |
| [ural_wreck.glb](models/ural_wreck.glb) | Yanmış Ural | 5.37 × 2.84 × 8.51 | 100 | 2323 / 522 | 187 |  |  |

### Əsgər və əşyaları

| Fayl | Nədir | Ölçü, m | Miqyas | near / far | KB | Ayrıca düyünlər | Qeyd |
|---|---|---|---|---|---|---|---|
| [soldier.glb](models/soldier.glb) | Əsgər (Azərbaycan forması) | 1.78 × 1.82 × 0.37 | 1 | 3966 / 908 | 401 |  | Modeldə silah yoxdur. En T-poza ölçüsüdür |
| [soldier_am.glb](models/soldier_am.glb) | Əsgər (Ermənistan forması) | 1.78 × 1.82 × 0.37 | 1 | 3966 / 908 | 374 |  | Kliplər soldier ilə eynidir. En T-poza ölçüsüdür |
| [soldier_crate_clips.glb](models/soldier_crate_clips.glb) | Yalnız animasiya: yeşiklə 3 əlavə klip |  | 1 | — | 66 |  | Mesh yoxdur, soldier və soldier_am üçündür |
| [crate_ammo.glb](models/crate_ammo.glb) | Bağlı taxta yeşik, içi boş | 0.68 × 0.26 × 0.33 | 1 | 328 / 10 | 47 |  | Əldə daşımaq üçün attachToHand |
| [binoculars.glb](models/binoculars.glb) | Durbin | 0.16 × 0.16 × 0.07 | 1 | 308 / 76 | 18 |  | hand_r sümüyünə sıfır yerdəyişmə ilə bağlanır |
| [radio_handset.glb](models/radio_handset.glb) | Rabitə dəstəyi | 0.08 × 0.21 × 0.28 | 1 | 284 / 52 | 18 |  | hand_r sümüyünə sıfır yerdəyişmə ilə bağlanır |
| [field_map.glb](models/field_map.glb) | Xəritə, adsız və uydurma | 0.62 × 0.03 × 0.46 | 1 | 118 / 4 | 40 |  | radio_talk üçün əsgərə nisbətən yeri: (−0.20, 0, −0.625) |

**Animasiyalar**

- `soldier`: idle 3 s, walk 1 s, run 0.72 s, crouch 2.4 s, prone 2.4 s, aim 2 s, fire 0.4 s, reload 2.4 s, throw 1.9 s, die 1.9 s, observe_binoculars 5 s, radio_talk 6 s, carry_crate 1 s
- `soldier_am`: idle 3 s, walk 1 s, run 0.72 s, crouch 2.4 s, prone 2.4 s, aim 2 s, fire 0.4 s, reload 2.4 s, throw 1.9 s, die 1.9 s, observe_binoculars 5 s, radio_talk 6 s, carry_crate 1 s
- `soldier_crate_clips`: idle_crate 3 s, put_down_crate 2.7 s, pick_up_crate 2.8 s

### Köhnə versiyalar (old)

| Fayl | Nədir | Ölçü, m | Miqyas | near / far | KB | Ayrıca düyünlər | Qeyd |
|---|---|---|---|---|---|---|---|
| [old/rifleman_soldier.glb](models/old/rifleman_soldier.glb) | İlk əsgər modeli | 1.26 × 1.79 × 0.88 | 10 | 63948 / yoxdur | 3397 |  | far yoxdur, 13 material. Oyun üçün soldier-i işlət |
| [old/mi24_gunship.glb](models/old/mi24_gunship.glb) | Mi-24 helikopteri, animasiyalı | 16.58 × 5.95 × 21.07 | 100 | 26997 / yoxdur | 1824 |  | far yoxdur, ağırdır. Yeni versiyası hazırlanmayıb |
| [old/mi8_transport.glb](models/old/mi8_transport.glb) | İlk Mi-8, desant animasiyaları ilə | 20.37 × 6.67 × 24.77 | 100 | 32221 / yoxdur | 2087 |  | far yoxdur, ağırdır. Oyun üçün mi8-i işlət, bunu yalnız desant klipləri lazım olsa |

**Animasiyalar**

- `rifleman_soldier`: Idle 5 s, Walk 1.13 s, Run 0.73 s, Aim 3 s, Fire 1.2 s, Kneel_Aim 3 s, Kneel_Fire 1.2 s, Rope_Slide 2 s, Rope_Land 3.07 s
- `mi24_gunship`: Engine_Start 5 s, Engine_Stop 5 s, Idle_Ground 2 s, Takeoff 3 s, Hover 4 s, Fly_Forward 4 s, Attack 4 s, Landing 3 s
- `mi8_transport`: Engine_Start 5 s, Engine_Stop 5 s, Idle_Ground 2 s, Takeoff 3 s, Hover 4 s, Fly_Forward 4 s, Desant_Open 3 s, Desant_Hover 4 s, Desant_Close 3 s, Landing 3 s

## 2-ci paket

### İstehkamlar və maneələr

| Fayl | Nədir | Ölçü, m | Miqyas | near / far | KB | Ayrıca düyünlər | Qeyd |
|---|---|---|---|---|---|---|---|
| [trench_straight.glb](models/trench_straight.glb) | Səngər, düz hissə | 5.99 × 1.74 × 4 | 1 | 1160 / 116 | 153 |  | Modul 4 m. Açıq ucları +Z və −Z |
| [trench_corner.glb](models/trench_corner.glb) | Səngər, döngə | 4.96 × 1.72 × 5 | 1 | 1199 / 129 | 155 |  | Modul 4 m. Açıq ucları +Z və +X |
| [trench_t.glb](models/trench_t.glb) | Səngər, T-qovşaq | 5.06 × 1.74 × 4.05 | 1 | 1198 / 154 | 156 |  | Modul 4 m. Açıq ucları +Z, −Z və +X |
| [dugout.glb](models/dugout.glb) | Blindaj | 9.1 × 2.72 × 8.95 | 1 | 1997 / 311 | 161 |  | Girişi −Z tərəfdədir |
| [bunker_concrete.glb](models/bunker_concrete.glb) | Beton dot | 10.9 × 2.76 × 9.98 | 1 | 1771 / 260 | 274 |  | Ambrazuralar və qapı bağlıdır, içi yoxdur |
| [caponier.glb](models/caponier.glb) | Texnika sığınacağı | 14.65 × 4.54 × 18.86 | 100 | 2398 / 166 | 256 | `net` | Döşəməsi 4.2 × 8.6 m, girişi −Z. net tor örtüyüdür, gizlədilə bilər |
| [artillery_pit.glb](models/artillery_pit.glb) | Boş artilleriya mövqeyi | 10.82 × 4.19 × 8.45 | 1 | 2492 / 412 | 250 | `net` | Silah yoxdur. net tor örtüyüdür, gizlədilə bilər |
| [camo_net.glb](models/camo_net.glb) | Texnika üstünə atılmış maskalanma toru | 7.4 × 2.72 × 10.87 | 100 | 990 / 140 | 143 |  |  |
| [barbed_wire.glb](models/barbed_wire.glb) | Tikanlı məftil | 4 × 1.45 × 2.07 | 1 | 531 / 134 | 286 |  | Modul, X oxu boyunca addım 4 m. Məftil topası −Z tərəfdədir |
| [dragon_teeth.glb](models/dragon_teeth.glb) | Beton "əjdaha dişləri" | 4.96 × 1.05 × 2.99 | 1 | 620 / 152 | 243 |  | Modul, X oxu boyunca addım 4 m. 180° çevrilmiş modul da uyğun gəlir |
| [minefield_sign.glb](models/minefield_sign.glb) | Mina sahəsi xəbərdarlığı: lövhə və ip | 4 × 1.52 × 0.66 | 1 | 212 / 46 | 52 |  | Modul, X oxu boyunca addım 4 m. Lövhə −Z tərəfə baxır |
| [roadblock.glb](models/roadblock.glb) | Yol postu, şlaqbaum ilə | 10.44 × 1.23 × 4.6 | 1 | 968 / 204 | 157 | `boom` | boom.rotation.z > 0 açır |

### Hərbi düşərgə

| Fayl | Nədir | Ölçü, m | Miqyas | near / far | KB | Ayrıca düyünlər | Qeyd |
|---|---|---|---|---|---|---|---|
| [hq_field.glb](models/hq_field.glb) | Səhra qərargahı: çadır, antena, generator | 15.22 × 12 × 12.5 | 100 | 3954 / 430 | 213 |  |  |
| [barracks.glb](models/barracks.glb) | Konteyner kazarma | 21.3 × 3.96 × 10.5 | 100 | 2856 / 200 | 223 |  |  |
| [workshop.glb](models/workshop.glb) | Təmir çadırı | 11.2 × 4.88 × 18.1 | 100 | 3260 / 594 | 249 |  |  |

### Kənd

| Fayl | Nədir | Ölçü, m | Miqyas | near / far | KB | Ayrıca düyünlər | Qeyd |
|---|---|---|---|---|---|---|---|
| [village_stone_1.glb](models/village_stone_1.glb) | Daş ev 1 | 12.62 × 6.8 × 10.47 | 100 | 1657 / 189 | 223 |  |  |
| [village_stone_1_ruined.glb](models/village_stone_1_ruined.glb) | Daş ev 1, dağılmış | 13.51 × 4.78 × 13.26 | 100 | 2852 / 781 | 247 |  |  |
| [village_stone_2.glb](models/village_stone_2.glb) | Daş ev 2 | 13.31 × 8.63 × 10.06 | 100 | 2688 / 498 | 230 |  |  |
| [village_stone_2_ruined.glb](models/village_stone_2_ruined.glb) | Daş ev 2, dağılmış | 15.48 × 6.65 × 14.31 | 100 | 3454 / 1153 | 255 |  |  |
| [village_brick.glb](models/village_brick.glb) | Kərpic ev | 11.21 × 7.85 × 9.31 | 100 | 1777 / 394 | 217 |  |  |
| [village_brick_ruined.glb](models/village_brick_ruined.glb) | Kərpic ev, dağılmış | 13.18 × 5.33 × 12.16 | 100 | 2786 / 891 | 256 |  |  |
| [village_school.glb](models/village_school.glb) | Kənd məktəbi | 25.5 × 6.06 × 12.31 | 100 | 2470 / 284 | 222 |  |  |
| [village_mosque.glb](models/village_mosque.glb) | Kənd məscidi | 11.81 × 15.29 × 12.64 | 100 | 2252 / 471 | 249 |  |  |
| [barn_karabakh.glb](models/barn_karabakh.glb) | Tövlə | 10.02 × 4.7 × 10.9 | 100 | 1852 / 176 | 214 |  |  |
| [stone_wall.glb](models/stone_wall.glb) | Daş hasar | 2 × 1.63 × 0.53 | 100 | 476 / 100 | 91 |  | Modul, X oxu boyunca addım 2 m |
| [iron_gate.glb](models/iron_gate.glb) | Dəmir darvaza | 4.16 × 2.31 × 0.64 | 100 | 974 / 248 | 68 | `leaf_l`, `leaf_r` | leaf_l və leaf_r öz menteşəsində rotation.y ilə açılır |
| [tandir.glb](models/tandir.glb) | Təndir, talvarı ilə | 3.74 × 2.46 × 3.46 | 100 | 752 / 160 | 113 | `shelter` | shelter talvardır, gizlədilə bilər |
| [water_tank.glb](models/water_tank.glb) | Su çəni | 3.31 × 2.34 × 2.46 | 100 | 714 / 90 | 70 |  |  |
| [grape_trellis.glb](models/grape_trellis.glb) | Üzüm talvarı | 5.96 × 3.19 × 4.8 | 100 | 976 / 188 | 139 |  |  |

### Şuşa və abidələr

| Fayl | Nədir | Ölçü, m | Miqyas | near / far | KB | Ayrıca düyünlər | Qeyd |
|---|---|---|---|---|---|---|---|
| [shusha_mosque.glb](models/shusha_mosque.glb) | Yuxarı Gövhər Ağa məscidi | 23.13 × 25.67 × 29.68 | 1 | 5944 / 946 | 685 |  |  |
| [shusha_house.glb](models/shusha_house.glb) | Şuşa evi | 14.02 × 9.27 × 10.39 | 1 | 2013 / 352 | 439 |  |  |
| [shusha_house_ruined.glb](models/shusha_house_ruined.glb) | Şuşa evi, dağılmış | 16.3 × 7.6 × 11.8 | 1 | 3668 / 842 | 538 |  |  |
| [shusha_wall.glb](models/shusha_wall.glb) | Qala divarı | 10 × 7.41 × 3.48 | 1 | 956 / 96 | 509 |  | Modul, X oxu boyunca addım 10 m. Xarici tərəfi −Z |
| [shusha_tower.glb](models/shusha_tower.glb) | Qala bürcü | 10 × 11.22 × 9.35 | 1 | 2180 / 252 | 731 |  | Modul, X oxu boyunca addım 10 m, divarla birləşir. Xarici tərəfi −Z |
| [shusha_gate.glb](models/shusha_gate.glb) | Qala qapısı | 10 × 7.61 × 8.27 | 1 | 1445 / 190 | 707 |  | Modul, X oxu boyunca addım 10 m, divarla birləşir. Xarici tərəfi −Z |
| [khudafarin_bridge.glb](models/khudafarin_bridge.glb) | Xudafərin körpüsü, 11 tağlı | 130 × 13.06 × 18.36 | 1 | 5372 / 1263 | 561 |  | X oxu boyunca uzanır, y = 0 su səviyyəsidir |

### Təbiət

| Fayl | Nədir | Ölçü, m | Miqyas | near / far | KB | Ayrıca düyünlər | Qeyd |
|---|---|---|---|---|---|---|---|
| [tree_oak.glb](models/tree_oak.glb) | Palıd | 14.04 × 13.44 × 11.96 | 1 | 796 / 198 | 455 |  |  |
| [tree_oak_autumn.glb](models/tree_oak_autumn.glb) | Palıd, payız | 14.04 × 13.44 × 11.96 | 1 | 796 / 198 | 443 |  |  |
| [tree_hornbeam.glb](models/tree_hornbeam.glb) | Vələs | 9.76 × 12.21 × 10.43 | 1 | 800 / 202 | 379 |  |  |
| [tree_hornbeam_autumn.glb](models/tree_hornbeam_autumn.glb) | Vələs, payız | 9.76 × 12.21 × 10.43 | 1 | 800 / 202 | 427 |  |  |
| [tree_walnut.glb](models/tree_walnut.glb) | Qoz | 12.52 × 13.14 × 11.01 | 1 | 800 / 202 | 491 |  |  |
| [tree_walnut_autumn.glb](models/tree_walnut_autumn.glb) | Qoz, payız | 12.52 × 13.14 × 11.01 | 1 | 800 / 202 | 523 |  |  |
| [tree_plane.glb](models/tree_plane.glb) | Çinar | 12.53 × 16.85 × 12.41 | 1 | 800 / 202 | 450 |  |  |
| [tree_plane_autumn.glb](models/tree_plane_autumn.glb) | Çinar, payız | 12.53 × 16.85 × 12.41 | 1 | 800 / 202 | 489 |  |  |
| [tree_pine.glb](models/tree_pine.glb) | Şam | 12.1 × 15.31 × 12.09 | 1 | 768 / 192 | 504 |  |  |
| [tree_pine_autumn.glb](models/tree_pine_autumn.glb) | Şam, payız | 12.1 × 15.31 × 12.09 | 1 | 768 / 192 | 509 |  |  |
| [mulberry_tree.glb](models/mulberry_tree.glb) | Tut ağacı | 8.38 × 8.19 × 8.52 | 100 | 938 / 156 | 150 |  |  |
| [pomegranate_tree.glb](models/pomegranate_tree.glb) | Nar ağacı | 4.04 × 3.91 × 3.92 | 100 | 994 / 118 | 181 |  |  |
| [bush_1.glb](models/bush_1.glb) | İtburnu kolu | 3.22 × 2.11 × 2.98 | 1 | 544 / 116 | 187 |  |  |
| [bush_2.glb](models/bush_2.glb) | Yemişan kolu | 3.77 × 4.12 × 3.52 | 1 | 572 / 118 | 187 |  |  |
| [bush_3.glb](models/bush_3.glb) | Ardıc kolu | 3.08 × 2.42 × 2.63 | 1 | 592 / 116 | 153 |  |  |
| [rock_1.glb](models/rock_1.glb) | Qaya 1 | 0.81 × 0.38 × 0.7 | 1 | 140 / 36 | 92 |  | Alt hissəsi yerin altındadır, y = 0 torpaq səviyyəsidir |
| [rock_2.glb](models/rock_2.glb) | Qaya 2 | 1.75 × 0.92 × 1.63 | 1 | 260 / 64 | 260 |  | Alt hissəsi yerin altındadır, y = 0 torpaq səviyyəsidir |
| [rock_3.glb](models/rock_3.glb) | Qaya 3 | 3.68 × 1.98 × 2.79 | 1 | 420 / 104 | 311 |  | Alt hissəsi yerin altındadır, y = 0 torpaq səviyyəsidir |
| [rock_4.glb](models/rock_4.glb) | Qaya 4 | 8.67 × 4.61 × 5.91 | 1 | 597 / 147 | 361 |  | Alt hissəsi yerin altındadır, y = 0 torpaq səviyyəsidir |
| [rock_cliff.glb](models/rock_cliff.glb) | Uçurum bölməsi | 18 × 10.72 × 7.03 | 1 | 600 / 149 | 262 |  | Modul, X oxu boyunca addım 18 m. Arxası və yanları açıqdır, yamaca söykə |
