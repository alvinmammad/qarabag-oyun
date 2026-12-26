# Qarabağ: Müasir Cəbhə — 3D modellər

98 GLB faylı və onları oyuna qoşmaq üçün hazır kod. Paket iki hissədir, çünki hər mesajda ən çoxu 30 MB fayl göndərmək olur:

- **1-ci hissə:** texnika, maşınlar, hava texnikası, yanmış texnika, əsgər və əşyaları, köhnə versiyalar (42 fayl)
- **2-ci hissə:** istehkamlar, hərbi düşərgə, kənd, Şuşa və abidələr, təbiət (56 fayl)

Hər iki zip-i eyni yerə aç: hər ikisində qovluğun adı `qarabag_models`-dir və fayllar bir-birini tamamlayır. Sənədlər və kod hər ikisində eynidir.

```
qarabag_models/
  README.md         bu fayl
  CATALOG.md        bütün modellərin cədvəli: ölçü, miqyas, üçbucaq, klip, qeyd
  models.json       eyni məlumat, kod üçün
  modelLoader.js    Three.js yükləyicisi
  models/           GLB fayllar
  models/old/       ilk versiyalar
  previews/         hər modelin görünüşləri (JPEG)
```

## Ən vacib qayda: miqyas

Fayllar iki müxtəlif miqyasdadır. Səhv salsan, model 100 dəfə böyük və ya kiçik görünər.

| Miqyas | Hansı modellər | Nə etməli |
|---|---|---|
| 1:100 | zirehli texnika, `kamaz`, `ural`, təyyarə və PUA-lar, yanmış texnika, kənd, hərbi düşərgə, `caponier`, `camo_net`, `mulberry_tree`, `pomegranate_tree` | `scale.setScalar(100)` |
| 1:1 (metr) | qalanların hamısı: mülki və xidməti maşınlar, `mi8`, `ka27`, əsgər, Şuşa, körpü, səngərlər, digər ağaclar, kollar, qayalar | miqyas dəyişmir |
| 1:10 | yalnız `old/rifleman_soldier` | `scale.setScalar(10)` |

Dəqiq rəqəm hər model üçün `models.json`-da `scale` sahəsindədir. `modelLoader.js` onu özü tətbiq edir.

## Tez başlanğıc

`qarabag_models` qovluğunu layihənin statik fayllar qovluğuna qoy (Vite-də `public/assets/`), `modelLoader.js`-i isə kod qovluğuna köçür. Bu kod Three.js r188 ilə yoxlanıb.

```js
import { ModelLibrary, updateDetail, aimTurret, rollWheels, spinRotors,
         play, updateAnimation, attachToHand } from './modelLoader.js';

const lib = await new ModelLibrary('/assets/qarabag_models/').init();

const tank = await lib.create('tank');        // miqyas artıq düzgündür, 1 vahid = 1 m
tank.position.set(10, 0, 5);
scene.add(tank);

const soldier = await lib.create('soldier');
scene.add(soldier);
play(soldier, 'walk');

const objects = [tank, soldier];

// hər kadrda:
updateDetail(objects, camera);                // near / far keçidi
updateAnimation(soldier, dt);
aimTurret(tank, yaw, pitch);
```

`create()` eyni faylı bir dəfə yükləyir, sonrakı nüsxələr geometriya və teksturanı paylaşır. Ağac, kol, qaya kimi yüzlərlə təkrarlanan modellərdə `InstancedMesh` işlətmək daha sərfəlidir.

### Yükləyicisiz qoşmaq

GLB-lər Meshopt ilə sıxılıb, ona görə dekoder mütləqdir:

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { MeshoptDecoder } from 'three/addons/libs/meshopt_decoder.module.js';

const loader = new GLTFLoader().setMeshoptDecoder(MeshoptDecoder);
const { scene: model } = await loader.loadAsync('/assets/qarabag_models/models/tank.glb');
model.scale.setScalar(100);                   // yalnız 1:100 modellərdə
model.getObjectByName('far').visible = false; // yoxsa near və far üst-üstə görünər
```

## Ortaq qaydalar

- **Oxlar:** ön tərəf −Z, yuxarı +Y, torpaq səviyyəsi y = 0. İstisna: `old/` qovluğundakı üç modelin önü +Z tərəfdədir, yükləyici onları özü çevirir.
- **Detal səviyyəsi:** `near` yaxın, `far` uzaq görünüşdür (təxminən 4 dəfə və daha az üçbucaq). İkisindən yalnız biri görünməlidir.
- **Hərəkətli hissələr** (`turret`, `wheels`, `rotor` və s.) `near`-in içində deyil, onun yanındadır. `far` görünəndə onları da gizlət. `far`-da qüllə və təkərlər gövdəyə birləşikdir.
- **`_far` ilə bitən hissələr** (`rotor_far`, `net_far`, `boom_far`, `shelter_far` və s.) `far` ilə birgə göstərilir.
- **Material:** hər modeldə bir material, bir atlas və normal map var. `old/` istisnadır.
- **`lodDistance`** (`models.json`) mənim verdiyim başlanğıc dəyərdir, oyunda sınanmayıb. Kameraya uyğun dəyiş.

## Hərəkətli hissələr

Bucaqlar radianladır.

| Düyün | Fırlanma | İşarə |
|---|---|---|
| `turret` | `rotation.y` | müsbət: sola |
| `barrel`, `launcher` | `rotation.x` | müsbət: yuxarı |
| `radar` | `rotation.y` | |
| `wheel_*` | `rotation.x` | mənfi: irəli |
| `rotor`, `rotor_top`, `rotor_bottom` | `rotation.y` | Ka-27-də ikisi əks istiqamətdə |
| `tail_rotor` | `rotation.x` | |
| `prop` (An-2, PUA-lar) | `rotation.z` | |
| `boom` (`roadblock`) | `rotation.z` | müsbət: açılır |
| `leaf_l`, `leaf_r` (`iron_gate`) | `rotation.y` | əks işarələrlə |

- `2s3`: `barrel` qüllənin içində deyil. Yükləyicisiz işləyəndə bir dəfə `turret.attach(barrel)` çağır, sonra lülə qüllə ilə birgə dönəcək.
- `ural`, `grad`, `smerch`, `sam_osa`: bütün təkərlər bir `wheels` düyünündədir, ayrıca fırlanmır.

## Əsgər

`soldier` və `soldier_am` eyni skeletə (Mixamo sümük adları) və eyni 13 klipə malikdir. Modeldə silah yoxdur.

- **Dövrəvi:** `idle`, `walk`, `run`, `crouch`, `prone`, `aim`, `observe_binoculars`, `radio_talk`, `carry_crate`
- **Bir dəfəlik:** `fire`, `reload`, `throw`, `die`. Bunları `play(obj, 'die', { loop: false })` ilə oynat.

Əşyalar sağ əldəki `hand_r` sümüyünə bağlanır:

```js
const bino = await lib.create('binoculars');
attachToHand(soldier, bino);
play(soldier, 'observe_binoculars');
```

`radio_talk` üçün `radio_handset` işlət. `field_map` isə yerə qoyulur: əsgərə nisbətən `(-0.20, 0, -0.625)`.

Yeşik üçün üç klip ayrıca fayldadır:

```js
await lib.addClips(soldier, 'soldier_crate_clips');  // idle_crate, put_down_crate, pick_up_crate
play(soldier, 'pick_up_crate', { loop: false });
```

- Yeşik yerdə olanda əsgərə nisbətən yeri `(0, 0, -0.485)`-dir.
- Hər iki klipdə keçid anı 1.35 saniyədir. `pick_up_crate`-də həmin an `attachToHand(soldier, crate)` çağır. `put_down_crate`-də isə yeşiyi əldən ayırıb yerə qoy.

## Bir-birinə qoşulan modullar

| Model | Addım | Qeyd |
|---|---|---|
| `trench_straight`, `trench_corner`, `trench_t` | 4 m | açıq uclar: düz ±Z; döngə +Z və +X; T ±Z və +X. 90° addımla çevrilir |
| `barbed_wire`, `minefield_sign`, `dragon_teeth` | 4 m | x üzrə |
| `stone_wall` | 2 m | x üzrə |
| `shusha_wall`, `shusha_tower`, `shusha_gate` | 10 m | x üzrə, bir-biri ilə birləşir |
| `rock_cliff` | 18 m | x üzrə; arxası açıqdır, yamaca söykə |

## Nəzərə al

- **Lisenziya:** bütün geometriya və teksturalar bu oyun üçün sıfırdan hazırlanıb. Fotolar yalnız istinad olub, paketdə foto yoxdur.
- **Rəmzlər:** rəsmi bayraq, nişan və hərbi hissə nömrəsi yoxdur. `ambulance`-ın ağ dairələri aypara üçün boşdur.
- **Yoxlanmayan:** modellər sənin oyununda işlədilməyib, FPS real videokartda ölçülməyib.
