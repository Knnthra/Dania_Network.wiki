# Gameplay: Overview

> **Forudsætninger:** [Getting Started](Getting-Started), [Protocol: Overview](Protocol-Overview), [Protocol: Snapshot](Protocol-Snapshot)

Denne side viser, hvordan den komplette klient i `KnockKnockClient` er bygget op: hvad der står i scenen, hvilke scripts der hører til basisprojektet, og hvilke I selv skriver som netværkskode. Den vigtigste regel er retningen: **netværkskoden kender gameplay-koden, men gameplay-koden kender ikke netværkskoden.** Gameplay-scripts får deres tilstand skubbet ind udefra, så de virker, uanset hvem der kalder dem.

## Basisprojekt og netværkskode

Basisprojektet, I får udleveret, er Unity-projektet **uden** mappen `Assets/Scripts/Networking`. Alt andet er med: gameplay, UI, effekter, prefabs, scenen og World Painter.

| Assembly (asmdef) | Mappe | Refererer til | Hvem ejer den |
|---|---|---|---|
| `KnockKnockArena.Shared` | `Assets/Shared` | ingenting (`noEngineReferences: true`) | Fælles med serveren: protokol, `ArenaMap`, `MovementSimulation`, `WeaponStats` |
| `KnockKnockArena.Gameplay` | `Assets/Scripts/Gameplay` (inkl. `UI`) | Shared, `UnityEngine.UI`, `Unity.InputSystem`, `Unity.TextMeshPro` | Basisprojektet |
| `KnockKnockArena.Gameplay.Editor` | `Assets/Scripts/Gameplay/Editor` | Gameplay, Shared | Basisprojektet (arena-eksport, marker-prefabs, våbentabel-eksport) |
| `KnockKnockArena.Networking` | `Assets/Scripts/Networking` | Shared, **Gameplay** | Jeres netværkskode |
| `KnockKnockArena.Networking.Editor` | `Assets/Scripts/Networking/Editor` | Networking, Gameplay, Shared | Kun den komplette klient (`SceneSetup`, `PlayerBuild`) |

Fordi Gameplay ikke refererer til Networking, kan mappen slettes, uden at basisprojektet holder op med at kompilere. World Painter ligger for sig selv i `Assets/Editor/WorldPainter`.

**Tommelfingerregel for, hvor I ændrer noget:** udseende, lyd og UI-opførsel ligger i Gameplay. *Hvornår* noget vises, og *med hvilke tal*, bestemmes i `NetworkBootstrap`, fordi det er den, der har snapshottet og eventsene.

## Scenen `Main`

`Assets/Scenes/Main.unity` har disse hovedobjekter:

| Objekt | Komponent | Del |
|---|---|---|
| `Main Camera` | `FixedFollowCamera` | Gameplay |
| `ArenaMap` | `ArenaMapStamp` (indlæser `arena.json` i `Awake`) | Gameplay |
| `Cursor Aim` | `CursorAim` (leverer sigtepunktet) | Gameplay |
| `HUD Canvas` | `Action Bar` (`ActionBar` + fire `ActionButton`), `Status Hud` (`StatusHud`), `Dash Icon` (`DashCooldownIcon`) | Gameplay |
| `Crosshair Canvas` | `Crosshair` (`ProceduralCrosshair`, `DynamicCrosshair`, `CrosshairFollowMouse`) | Gameplay |
| `Network` | `NetworkBootstrap` | Netværkskode |

Desuden `Directional Light`, `Global Volume`, den bagte bane og `BakedFoliage`. Pickups står i scenen som objekter med `PickupMarker` (se [Gameplay: Pickups](Gameplay-Pickups)). Indstillingsmenuen `GameMenu` står **ikke** i scenen: den laver sig selv, når spillet starter (se [Gameplay: Sound & Settings](Gameplay-Sound-and-Settings)).

I basisprojektet mangler `Network`-objektet. Resten af scenen er den samme.

## NetworkBootstrap: koblingspunktet

`NetworkBootstrap` er det ene scene-objekt, der ejer forbindelsen. Den kobler ind i gameplay-koden gennem felter i Inspector:

| Felt | Type | Hvad det bruges til |
|---|---|---|
| `AimSource` | `CursorAim` | Sigtepunktet, der sendes i hver input-pakke |
| `PlayerViewPrefab` | `GameObject` | Prefab'en til hver spiller (i scenen: `PlayerCharacter`). Pivot ved fødderne. Tom = farvede terninger som placeholder |
| `BloodEffect` | `GameObject` | Blod ved træf (i scenen: `BloodSplatter`) |
| `Crosshair` | `DynamicCrosshair` | Får våbnets spread hver frame |
| `ActionBar` | `ActionBar` | Får ejede våben og det aktive våben |
| `StatusHud` | `StatusHud` | Får health og ammo |
| `DashCooldownIcon` | `DashCooldownIcon` | Får dash-cooldown |
| `LocalPlayerSpawned` | `UnityEvent<Transform>` | Kaldes med din egen figur, når den spawner, og med `null` ved disconnect. I scenen er den koblet til `FixedFollowCamera.SetTarget` |

`NetworkBootstrap` holder en view pr. entity i snapshottet:

- **Spillere:** `_playerViews` (GameObject) og `_characterVisuals` (`CharacterVisual` på prefab'en). En ny spiller instantieres fra `PlayerViewPrefab`. Andre spillere får en `BoxCollider`, så musen kan ramme dem. Se [Gameplay: Characters](Gameplay-Characters).
- **Raketter:** `_rocketViews`. Modellen er raketkasterens `WeaponGrip.ProjectilePrefab`. Se [Gameplay: Weapons & Shots](Gameplay-Weapons-and-Shots).
- **Pickups:** `_pickupViews`. Der spawnes intet: `CreatePickupViews` finder den `PickupMarker` i scenen, der står på hver pickups plads, og snapshottets `Active` viser eller skjuler den.
- **Effekter:** blod (`SpawnBlood`), dødens voxel-effekt (`DeathVoxelEffect.Spawn`), raketeksplosion (`SpawnRocketExplosion`), kugler (`BulletVisual.Spawn`). Se [Gameplay: Effects](Gameplay-Effects).

Tre placeholder-effekter ligger i netværkskoden, ikke i Gameplay: `TracerEffect` (streg, når et våben ikke har en projectile-prefab), `MeleeSwingEffect` (slagets bue) og en `ExplosionEffect` (en voksende kugle, når raketkasteren ikke har en `HitEffectPrefab`). Den rigtige eksplosion hedder også `ExplosionEffect`, men ligger i Gameplay.

## Hvad der sker hver frame

`NetworkBootstrap.Update` kører i denne rækkefølge, når klienten er forbundet:

| # | Metode | Hvad den gør |
|---|---|---|
| 1 | `DrainTcpMessages` | Tømmer TCP-køen: login, chat, kill feed, `PlayerDamaged` (blod), `RocketExploded` (eksplosion) |
| 2 | `ApplySnapshot` | Kun hvis `TryTakeSnapshot` har et nyt snapshot: opretter og fjerner views, reconciler din egen position, lægger andre spillere og raketter i deres `InterpolationBuffer`, sætter våben i hånden (`CharacterVisual.SetWeapon`), viser død og respawn, viser og skjuler pickups |
| 3 | `UpdateRemoteViews` | Flytter andre spillere og raketter til render-tick (3 ticks i fortiden) og giver `CharacterVisual` bevægelse og sigtepunkt |
| 4 | `UpdateRemoteShots` | Tegner andres skud fra `ShotsFired`, forsinket lige så meget som interpolationen |
| 5 | `UpdateAudioListener` | Flytter lytteren hen til din egen figur |
| 6 | `UpdatePredictedRockets` | Flyver dine egne raketter, som er vist med det samme |
| 7 | `CollectWeaponSwitchKeys` | Tasterne 1-4 og Space (dash) |
| 8 | `SampleAndSendInputs` | 30 inputs i sekundet: sender input, kører prediction med `MovementSimulation`, tegner dine egne skud (`TickShotCosmetics`) og placerer din figur mellem de to sidste ticks |
| 9 | `UpdateCrosshair`, `UpdateActionBar`, `UpdateDashIcon` | Skubber tal ind i canvas-UI'et |
| 10 | `ExpireFeed` | Fjerner kill feed-linjer ældre end 6 s |

Gameplay-komponenterne har deres egen `Update`: `CharacterVisual` drejer figuren og laver hop, dash og rekyl ud fra det, den sidst fik skubbet ind. Kameraet følger i `LateUpdate`. IMGUI-panelerne (HUD, chat, scoreboard) tegnes i `NetworkBootstrap.OnGUI`; se [Gameplay: UI](Gameplay-UI).

## Hvor data kommer fra

| Kilde | Hvornår | Hvad klienten bruger det til |
|---|---|---|
| `ArenaMapStamp` i scenen | `Awake` | Banen (`ArenaMap.Load`) og dens hash, før der er en server |
| `GET /api/config` | Ved Connect, før TCP | Serverens bane og våbentabel (`ArenaMap.Load`, `WeaponStats.Load`). Afvises, hvis banens hash ikke passer med scenens. Se [REST API](REST-API) |
| TCP-events | Løbende | Navne, chat, kill feed, blod, eksplosioner. Se [Protocol: Events](Protocol-Events), [Protocol: Combat](Protocol-Combat), [Protocol: Pickups](Protocol-Pickups) |
| UDP-snapshot | 30 gange i sekundet | Spillere, raketter, pickups. Se [Protocol: Snapshot](Protocol-Snapshot) |
| UDP `ShotsFired` | Når andre skyder | Andres skud og slag |
| `GET /api/leaderboard` | Når I trykker L | Leaderboard-panelet |

Regel: **tilstand kommer fra snapshottet, effekter kommer fra events.** Snapshottet viser, at health falder; kun `PlayerDamaged` siger, hvor skuddet ramte.

## Sådan tilføjer I en ny gameplay-del

1. Skriv komponenten i `Assets/Scripts/Gameplay` (namespace `KnockKnockArena.Gameplay`). Den må ikke referere til `KnockKnockArena.Networking`.
2. Giv den offentlige metoder, som tager tilstanden ind (fx `Set(...)`, `Refresh(...)`), ligesom `StatusHud` og `CharacterVisual`.
3. Læg komponenten i scenen eller på en prefab.
4. I `NetworkBootstrap`: tilføj et felt af komponentens type under `[Header("Gameplay couplings")]`, træk objektet ind i Inspector, og kald metoden fra `Update` (data fra snapshottet) eller fra `DrainTcpMessages` (data fra en event).
5. Tjek, at basisprojektet stadig kompilerer, hvis mappen `Networking` mangler.

Bruger udvidelsen nye felter i protokollen, er det lag 3 i [Extending the server](Extending-the-Server): bump versionen.
