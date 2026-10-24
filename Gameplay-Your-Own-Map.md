# Gameplay: Your own map

> **Forudsætninger:** [Gameplay: Overview](Gameplay-Overview), [Protocol: Map & Collision](Map-and-Collision), [Extending the server](Extending-the-Server) (lag 2)

En bane i KnockKnock Arena består af to ting, der skal passe sammen: **billedet**, som klienten tegner (blokke, kasser, træer), og **collision-data** i `arena.json`, som serveren simulerer mod, og som klientens prediction regner mod. Begge dele kommer ud af det samme værktøj, **World Painter**, og basisprojektet har det med. Denne side viser, hvordan I maler en bane, eksporterer den og kører den på jeres egen server.

## World Painter

Åbn vinduet med **Tools > World Painter**. Øverst vælger I banens `WorldPainter`-objekt (feltet *Painter*), eller I laver et nyt med *New*. I scenen `Main` ligger kursets bane allerede som et `WorldPainter`-objekt, så I kan male videre på den eller rydde den.

Banen er et 3D-gitter af celler. Én celle er `gridSize` meter (feltet på `WorldPainter` i Inspector). Venstre kolonne i vinduet viser lagene (`Y = 0`, `Y = 1`, ...), og I maler ét lag ad gangen.

| Betjening | Hvad den gør |
|---|---|
| Venstre museknap | Maler i cellen. **Højre museknap** sletter |
| *Draw* / *□ Box* | Mal celle for celle, eller træk en firkant og slip for at fylde den (hold Shift for et kvadrat) |
| *▼ Fill* | Maler eller sletter fra det aktuelle lag og ned til lag 0 (kun blokke) |
| *▼ Below* / *▲ Above* | Viser lagene under og over som svage "ghost"-farver |
| *↓ Copy* / *↑ Copy* | Kopierer laget under eller over ind i det aktuelle lag |
| Scrollhjul over gitteret | Skifter lag. Midterste museknap panorerer |
| `W`, `D`, `X0`, `Z0` (bunden) | Gitterets bredde og dybde i celler, og verdenskoordinaten for hjørnet nederst til venstre |

Fire knapper i værktøjslinjen vælger, hvad I maler: **Blocks**, **Foliage**, **Water** og **Props**. Kun *Blocks* og *Props* betyder noget for serveren. Foliage (græs, buske) og Water (vandfald) er rent kosmetiske.

### Blocks: jorden og væggene

Blokkene vælges i paletten under gitteret. Paletten er listen `palette` på `WorldPainter` i Inspector, og hver post (`BlockType`) har bl.a. disse felter:

| Felt | Betydning for serveren |
|---|---|
| `prefab` | Modellen, der stemples i cellen. Kun billedet |
| `serverWall` | Cellen eksporteres som **væg** på serveren. Sæt den på synlige vægge og forhindringer |
| `mergeCollider` | Usynlig væg (ingen grafik, kun en collider i scenen). Eksporteres **altid** også som servervæg, så en usynlig kant blokerer begge steder |

Jord-blokke må ikke have `serverWall`. Eksporten lægger alle lag fladt ned på XZ-planet, så en `serverWall`-blok blokerer, uanset hvilket lag den står i.

### Props: spawns, pickups og kasser

Prop-laget maler **oven på** blokkene: en prop erstatter aldrig jorden, og den stilles på gulvet i sin celle ved bake. Mal derfor props i laget **over** jorden. Paletten er listen `propPalette` (`PropType`) på `WorldPainter`, og hver post har en `prefab`, en `color` (kun til gitteret i vinduet) og flaget `serverObstacle`.

Markørerne til spawns og pickups laver I med **KnockKnock > Create Marker Prefabs (Pickups + Spawn)**. Den lægger prefabs i `Assets/Prefabs/Markers`: én `Pickup_<Type>` pr. `PickupType` og én `SpawnPoint`. Findes en prefab allerede, rører den den ikke. Læg dem i `propPalette` og mal dem i *Props*-tilstand.

Eksporten ser på komponenterne i prefab'en, ikke på navnet:

| Prop-prefab | Bliver i `arena.json` |
|---|---|
| Har en `PickupMarker` | En pickup med markørens `Type` |
| Har en `SpawnPointMarker` | Et spawn point |
| `serverObstacle` slået til (fx en kasse) | En væg på størrelse med det, der faktisk står i scenen efter bake: prop'ens colliders, ellers dens renderers |
| Ingen af delene | Ren pynt, serveren ser den ikke |

En markør er aldrig solid, heller ikke hvis `serverObstacle` er sat. Kursets bane har 128 vægge, én pr. kasse, så kasserne er prop'er med `serverObstacle`. Pickup-typerne og hvad de giver, står på [Protocol: Pickups](Protocol-Pickups), og hvordan de tegnes i klienten, står på [Gameplay: Pickups](Gameplay-Pickups).

*Save* og *Load* i bunden gemmer det malede i `Assets/WorldPainterData/<dataFileName>.json`. Feltet `dataFileName` på `WorldPainter` skal være udfyldt, ellers nægter de.

## Eksport: fra maling til arena.json

Knappen **Create & Bake** i World Painter-vinduet bager banens grafik, gemmer den som `Assets/Prefabs/<dataFileName>_Map.prefab` (eller `WorldPainter_Map.prefab`, hvis `dataFileName` er tom) og kører derefter eksporten automatisk. I kan også køre eksporten alene:

| Menu | Kilde |
|---|---|
| **KnockKnock > Export Arena from World Painter** | `WorldPainter`-objektet i den åbne scene (`ArenaServerExport`) |
| **KnockKnock > Export Arena from Scene** | En håndbygget scene: `BoxCollider`'e under et objekt, der hedder præcis `ArenaCollision`, `SpawnPointMarker`'e (eller børn af `SpawnPoints`) og `PickupMarker`'e (`ArenaExporter`) |

Begge veje ender i `ArenaExporter.ExportData`. Bemærk, at knapperne *Bake* i Inspector og i Scene-view-værktøjet kun bager grafikken. De eksporterer **ikke**.

Hvad eksporten regner ud:

- **Vægge:** naboceller med `serverWall`/`mergeCollider` slås sammen til så få rektangler som muligt. Kasser med `serverObstacle` får hver deres boks
- **Bounds:** findes der et objekt `ArenaBounds` med en `BoxCollider`, bruges den. Ellers yderkanten af alt malet (World Painter) eller væggene plus 2 m (Export from Scene)
- **Spawn points og pickups:** de malede markører plus markører placeret i hånden uden for painteren. Pickups sorteres efter x, så z, så type, så pickup-id'erne er de samme ved hver eksport, så længe I ikke flytter dem
- **`groundY`:** gennemsnitshøjden af spawn-markørerne. Den bruges kun af klienten til at tegne figurerne på gulvet
- **`name`:** navnet på den aktive scene (kursets bane hedder derfor `Main`)

Alle tal afrundes til 3 decimaler.

### Hvad eksporten skriver

| Fil | Hvem læser den |
|---|---|
| `KnockKnockClient/Assets/Arena/arena.json` | Klienten i editoren, via `ArenaMapStamp` i scenen |
| `KnockKnockClient/Assets/StreamingAssets/arena.json` | Et bygget player (determinisme-tjekket `-dump-bits`, se [Map & Collision](Map-and-Collision)) |
| `data/arena.json` (i repoets rod) | Serveren |

Kan `data/arena.json` ikke skrives, får I en advarsel i Console om at kopiere `Assets/Arena/arena.json` derhen i hånden. Til sidst logger eksporten en linje med antal vægge, spawn points og pickups, banens hash og bounds, efterfulgt af vægtabellen.

### Stemplet: ArenaMapStamp

Eksporten beregner banens hash (se [Map & Collision](Map-and-Collision)) og skriver den ind i filen som `"hash"`. Samtidig "stempler" den scenen: komponenten `ArenaMapStamp` på objektet `ArenaMap` får en reference til `Assets/Arena/arena.json` og hashet. Findes objektet ikke, laver eksporten det.

`ArenaMapStamp` indlæser banen i `Awake`, så scenen har vægge, bounds og gulvhøjde, før nogen server er i spil. Passer filens hash ikke med det stemplede, logger den `... hashes to 0x... but this scene was baked against 0x... — re-bake the map`. Eksporten markerer scenen som ændret, så **gem scenen** bagefter, ellers forsvinder stemplet.

## Reglerne for en bane

Både serveren og klienten indlæser filen med den samme kode, `ArenaMapData.Parse`. Den afviser en fil, der bryder reglerne:

| Regel | Fejlbesked |
|---|---|
| `bounds` skal have `maxX > minX` og `maxZ > minZ` | `"bounds" must have maxX > minX and maxZ > minZ` |
| Hver væg skal have `max` større end `min` på begge akser | `wall N is inside out: max must exceed min on both axes` |
| Mindst ét spawn point | `"spawnPoints" must hold at least one point` |
| Pickup-typen skal være et af navnene i `PickupType`, stavet præcis (store og små bogstaver tæller) | `pickup N has unknown type "..."` |
| Står der et `hash`, skal det passe med indholdet | `map hash mismatch: the file says 0x... but its contents hash to 0x.... Re-export the map instead of editing it by hand.` |

`name` og `groundY` må mangle, `hash` er valgfrit. Eksporten kører selv filen gennem parseren og stopper med `Arena export aborted: the exported map does not load — ...`, hvis den ikke kan indlæses. Har banen ingen spawn points, lægger eksporten ét midt på banen og advarer om det.

Ting, parseren ikke tjekker, men som I skal huske:

- **Spilleren er 2,3 × 2,3 m** (halv bredde `ArenaMap.PlayerHalfExtent = 1.15`). En gang mellem to vægge skal være bredere end 2,3 m, ellers kan ingen komme igennem
- **Bounds trækkes 1,15 m ind:** spilleren klemmes ind i rektanglet med sin halve bredde
- **Spawn points:** spiller-id N starter på spawn point nummer (N-1) % antal, og en respawn vælger et tilfældigt spawn point, men aldrig det, der ligger nærmest dødsstedet. Serveren tager som standard 12 spillere, og kursets bane har 12 spawn points
- **Pickup-id = indeks i listen**, og `pickupId` er én byte i `PickupTaken`. Kursets bane har 13 pickups
- **Væggenes rækkefølge er en del af collision-reglen.** Ret ikke i filen, eksportér igen

## Hvorfor klient og server skal have samme bane

Serveren afgør, hvor væggene er. Klienten forudsiger sin egen bevægelse mod sin egen kopi af væggene. Er kopierne forskellige, går figuren på skærmen gennem en kasse, som serveren stopper den ved, og reconciliation retter hele tiden.

Derfor tjekker den komplette klient ved join. Den henter banen fra serveren med `GET /api/config` (feltet `arena`, se [REST API](REST-API)) og sammenligner serverbanens hash med hashet fra scenens stempel. Er de forskellige, afbryder den med:

```
Server config rejected: this client is showing "Main" (0x...) but the server is simulating "..." (0x...). Re-bake the map, or point the server at the same arena.json.
```

Kunne scenen ikke indlæse sin egen bane, er der intet at sammenligne med, og klienten bruger serverens bane, som den er.

## Jeres egen server med banen

Serveren læser banen **én gang ved opstart**, så genstart den efter hver eksport. Der skal ikke oversættes noget: banen er data.

**Lokalt**, fra repoets rod: `dotnet run --project src/KnockKnockArena.Server -- --verbose` læser `data/arena.json`. En anden fil vælges med `--map` (eller miljøvariablen `KKARENA_MAP`). En relativ sti findes i datamappen (`data`), så `--map arena-hold7.json` betyder `data/arena-hold7.json`. Ved opstart skriver serveren `Arena "..." loaded from ...: N walls, N spawn points, N pickups, hash 0x...`. Er filen ugyldig, nægter serveren at starte og skriver stien og fejlbeskeden.

**I Docker** (Modul 12) er der to veje:

1. `Dockerfile` kopierer `data/arena.json` ind i imaget som `/app/content/arena.json` og sætter `KKARENA_MAP` til den. Eksportér, byg imaget igen (`docker build -t knockknock-arena .`), og start en ny container
2. Læg filen i datavolumen og peg på den med `-e KKARENA_MAP=arena-hold7.json`, som vist på [Extending the server](Extending-the-Server). En relativ sti findes i `/data`

Tjek bagefter, at `GET /api/config` svarer med jeres `mapName` og `mapHash`, og at klienten forbinder uden `Server config rejected`.

## Sådan laver I jeres egen bane

1. Åbn scenen `Main` i basisprojektet og vælg banens `WorldPainter`-objekt
2. Udfyld `dataFileName` i Inspector, og tryk *Save* i World Painter-vinduet, så I har en kopi af kursets bane, før I ændrer den
3. Kør **KnockKnock > Create Marker Prefabs (Pickups + Spawn)**, og læg markørerne fra `Assets/Prefabs/Markers` i `propPalette`, hvis de ikke allerede er der
4. Åbn **Tools > World Painter**, og mal jorden i *Blocks*-tilstand
5. Mal væggene med en blok-type, der har `serverWall` slået til, og læg kasser som prop'er med `serverObstacle`
6. Skift til *Props*, gå ét lag op over jorden, og mal spawn points og pickups
7. Tryk **Create & Bake** (eller **KnockKnock > Export Arena from World Painter**, hvis grafikken allerede er bagt)
8. Læs Console: eksport-linjen (antal vægge, spawn points, pickups, hash) og eventuelle `Arena export:`-advarsler
9. Gem scenen (Ctrl+S), så stemplet i `ArenaMapStamp` kommer med
10. Tryk Play og tjek, at figurerne står på gulvet, og at væggene sidder, hvor I ser dem
11. Genstart serveren lokalt, så den læser den nye `data/arena.json`, og forbind med klienten
12. Commit `data/arena.json`, `Assets/Arena/arena.json`, `Assets/StreamingAssets/arena.json`, scenen og de bagte assets samlet
13. Til Docker: byg imaget igen (eller læg filen i volumen med `KKARENA_MAP`), start containeren, og tjek `/api/config`

## Typiske fejl

- **Ingen vægge online:** blok-typen mangler `serverWall`, eller kasserne mangler `serverObstacle`. Console siger `Exported ZERO walls — the arena is an empty box server-side.`, hvis der slet ingen er
- **Hele banen er en væg:** jord-blokkene har `serverWall`. Eksporten flader alle lag ned, så jorden bliver én stor væg
- **Banen ændret, men ikke eksporteret:** *Bake* i Inspector eller i Scene-view eksporterer ikke. Brug *Create & Bake* i vinduet eller eksport-menuen
- **Scenen ikke gemt efter eksporten:** når scenen åbnes igen (eller bygges), bærer stemplet det gamle hash, mens `Assets/Arena/arena.json` er den nye bane. `ArenaMapStamp` logger så `... but this scene was baked against 0x... — re-bake the map`
- **Serveren ikke genstartet:** den kører videre på den bane, den læste ved opstart
- **Ny bane kun på den ene side:** fx et Docker-image bygget før eksporten, eller en klient fra et gammelt build. Hash-tjekket afviser med `Server config rejected: this client is showing ...`
- **Rettet i `arena.json` i hånden:** hashet passer ikke længere, og både server og klient afviser filen med `map hash mismatch`. Ret banen i World Painter og eksportér igen
- **Pickups eller spawns malet i jordens lag:** prop'er skal males i laget over jorden, ellers står de i jorden, og `groundY` bliver for lav
- **Ingen spawn-markører:** eksporten lægger ét spawn point midt på banen og advarer. Alle starter så samme sted
- **`WorldPainter`-objektet er roteret eller skaleret:** eksporten advarer, fordi væggene så ikke passer med grafikken. Hold det på rotation 0 og skala 1
- **For smalle gange:** under 2,3 m kan spilleren ikke komme igennem, selvom det ser ud, som om der er plads
