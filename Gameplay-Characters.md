# Gameplay: Figurer, sigte og kamera

> **Forudsætninger:** [Gameplay: Overblik](Gameplay-Overview), [Protocol: Snapshot](Protocol-Snapshot), [Protocol: Input](Protocol-Input)

En figur på skærmen er **ren kosmetik**. Serveren ejer positionen, våbnet og om spilleren lever. Klienten tegner det: netværkskoden flytter figurens rod, og `CharacterVisual` animerer alt under roden – hop, dash, drejning mod sigtet, våbnet i hånden og slag. `CharacterVisual` kender intet til netværk; den har en håndfuld public metoder, som netværkskoden kalder.

## Hvad ligger hvor

| Del | Fil | Ligger i |
|---|---|---|
| Figurens animation | `Assets/Scripts/Gameplay/CharacterVisual.cs` (+ `GhostFader`) | Basisprojektet (Gameplay) |
| Våbnets greb, munding, projektil | `Assets/Scripts/Gameplay/WeaponGrip.cs` | Basisprojektet (Gameplay) |
| Sigtepunkt fra musen | `Assets/Scripts/Gameplay/CursorAim.cs` | Basisprojektet (Gameplay) |
| Kameraer | `CameraFollow.cs`, `FixedFollowCamera.cs` i `Assets/Scripts/Gameplay` | Basisprojektet (Gameplay) |
| Figur-prefab | `Assets/Prefabs/Characters/PlayerCharacter.prefab` | Basisprojektet |
| Oprette figurer, flytte dem, kalde `CharacterVisual` | `Assets/Scripts/Networking/NetworkBootstrap.cs` | Netværkskoden (I skriver den) |

Retningen er altid den samme: netværkskoden kender gameplay-koden, aldrig omvendt. Gameplay-assemblyen (`KnockKnockArena.Gameplay`) refererer ikke til `Networking`.

## Prefab'en

`NetworkBootstrap` har feltet `PlayerViewPrefab`, og i `Main.unity` peger det på `PlayerCharacter.prefab`. Hver spiller i snapshottet får sin egen instans (`Instantiate(PlayerViewPrefab)`), og `CharacterVisual` hentes med `GetComponent` og gemmes pr. entity-id.

```
PlayerCharacter          CharacterVisual (roden; pivot ved FØDDERNE)
└── Visual               kroppens mesh – det, der hopper (_visual)
    ├── Jock_Hand_Left   venstre hånd (_leftHand)
    ├── Jock_Hand_Right  højre hånd (_rightHand og _weaponHand)
    └── Outline          cel-outline af kroppen
```

Pivoten skal sidde ved fødderne: figuren placeres i `ArenaMap.GroundY`. Er `PlayerViewPrefab` tom, laver `NetworkBootstrap` en terning (1 × 2 × 1) i stedet – uden `CharacterVisual`, og med tilstanden vist som farve (dig blå, andre orange, døde grå). `Jock.prefab` i samme mappe bruges ikke af scenen.

Prefab'en overskriver nogle af scriptets standardværdier:

| Field | Standard i koden | I `PlayerCharacter.prefab` |
|---|---|---|
| `_hopCooldown` / `_sprintHopCooldown` | 0,15 / 0,1 s | 0,5 / 0,25 s |
| `_punchSwingDuration` | 0,12 s | 0,25 s |
| `_punchWindBack` / `_punchThrust` | 0,15 / 0,4 m | 0,5 / 2 m |
| `_punchCrossAmount` | 0,6 | 1 |
| `_spawnWeapon` | `Glock` | `Glock` (+ `Glock.prefab` som model) |

## Koblingsfladen

Det her er hele `CharacterVisual`'s offentlige API – alt, netværkskoden behøver:

| Metode / property | Hvad den gør |
|---|---|
| `SetMotionState(isMoving, isSprinting, isDashing, dashDurationSeconds)` | Bevægelsestilstand. Styrer hop, dash-bue og ghosts |
| `SetAimPoint(Vector3)` / `ClearAimPoint()` | Punktet figuren drejer mod og våbenhånden peger på |
| `SetWeapon(WeaponId)` | Skifter modellen i hånden. Må kaldes hver frame – den bygger kun om, når våbnet faktisk skifter |
| `ApplyRecoil(fireIntervalSeconds)` | Rekyl på våbenhånden for ét skud |
| `Punch()` | Ét slag med den næste næve |
| `PlayPunchHit(Vector3)` | Lyden af et slag, der rammer |
| `TryGetMuzzle(out Vector3)` | Mundingens verdensposition; `false` med bare næver |
| `HeldWeaponGrip` | Det holdte våbens `WeaponGrip`, eller `null` |
| `WeaponHand` | Hånden våbnet sidder i |

## Bevægelse: hop, dash og landing

- **Hop:** Mens `isMoving` er sand, hopper `Visual` op og ned (`_hopHeight` = 0,5 m). Hvert hop varer `_hopCooldown`, eller `_sprintHopCooldown` ved sprint, så sprint giver hurtigere hop. Hænderne dykker med hoppet og har desuden en konstant lille svæven (`_handIdleBobAmount`), så de aldrig står helt stille.
- **Dash:** Når `isDashing` går fra falsk til sand, springer `Visual` i en parabel med top i `_leapHeight` (1,5 m) midt i dashet. Varigheden kommer fra argumentet `dashDurationSeconds`.
- **Ghosts:** Under et dash laves `_ghostCount` (3) kopier af `Visual` – den første med det samme, resten jævnt fordelt. En kopi beholder kun `Transform`, `MeshFilter` og `Renderer`, starter på alpha `_startAlpha` (0,4) og fades ud over `_ghostDuration` (0,6 s) af `GhostFader`, som til sidst destroyer den. Fade sker gennem shader-property'en `_Alpha`.
- **Landing:** Hver gang et hop eller et dash lander, kaldes `SpawnLandingDust()`: støv og en landingslyd. Se [Gameplay: Effekter](Gameplay-Effects).

## Sigte og våben i hånden

`SetAimPoint` gemmer et punkt. Hver frame drejer roden mod punktet i XZ-planet (`Slerp` med `_rotationSpeed` = 10), og våbenhånden peger direkte på punktet med `LookAt`. Er punktet tættere på end 2 m (afstand² > 4) eller bag figuren, peger hånden ikke – ellers ville armen snurre rundt.

`SetWeapon` henter modellen fra `PickupMarker.HeldPrefabFor(weapon)`: våbnets pickup siger, hvordan våbnet ser ud i en hånd. Spawn-våbnet ligger aldrig på banen, så `CharacterVisual` registrerer selv `_spawnWeaponPrefab` i `Awake`. Modellen placeres i `_weaponHand` efter dens `WeaponGrip` (`Position`, `Rotation`, `Scale`), og dens colliders og `HoverAndRotate` fjernes, så den ikke opfører sig som en pickup. `Punch` har ingen model, så hånden er tom.

`ApplyRecoil` skubber våbenhånden 0,25 m tilbage og vipper den 12° op (plus lidt tilfældig sideværts drejning). Rekylen går lineært tilbage til nul på præcis ét skudinterval – I sender våbnets `CooldownSeconds` med, så et hurtigt våben falder til ro mellem skuddene.

## Slag (Punch)

`Punch()` skiftevis venstre og højre næve. Ét slag har tre faser: 25 % træk tilbage, 40 % stød frem, 35 % tilbage – fordelt over `_punchSwingDuration`. Næven går frem og lidt på tværs af kroppen (`_punchCrossAmount`). Er begge næver i gang, droppes slaget. Animationen er kosmetisk: serveren har allerede afgjort, om slaget rammer.

## Lokal og fjern spiller

Den samme prefab bruges til alle, men netværkskoden fodrer den forskelligt:

| | Din egen figur | Andre spillere |
|---|---|---|
| Position | Forudsagt (`MovementSimulation`), blandet mellem de to sidste ticks hver frame | Interpoleret fra `InterpolationBuffer`, 3 ticks (100 ms) i fortiden |
| `isMoving` | En af W/A/S/D holdes nede | Figurens fart > 0,5 m/s |
| `isSprinting` | Sprint + W, uden S og uden Walk | Figurens fart > 7,5 m/s |
| `isDashing` | Det forudsagte dash (`TicksLeft > 0`) | `DashTicksLeft > 0` i snapshottet |
| Sigtepunkt | `CursorAim.AimPoint` | `AimX`/`AimZ` fra snapshottet, interpoleret |
| Våben | Det, du lige har valgt (før serveren har svaret), ellers snapshottet | `ActiveWeapon` fra snapshottet |
| Rekyl, slag | På dit eget tryk (`TickShotCosmetics`) | Fra `ShotsFired`, 100 ms forsinket (`PlayRemoteShot`) |

Andre spillere får desuden en `BoxCollider` (centrum 0, 2, 0; størrelse 2,3 × 4 × 2,3 m), så musen kan lande på dem. Din egen figur får ingen, ellers ville musen lande på dit eget hoved.

## Død og respawn

Snapshottet bærer `State` (`Alive`/`Dead`) hver gang. `NetworkBootstrap` husker den sidste tilstand pr. spiller og reagerer på **skiftet**:

- **Alive → Dead:** `DeathVoxelEffect.Spawn(view.transform)` laver terning-statuen, og bagefter skjules figuren (`SetViewVisible(view, false)` slår renderers og colliders fra). Rækkefølgen betyder noget: effekten læser renderernes form og farver, mens de stadig er synlige.
- **Dead → Alive:** figuren vises igen.
- **Allerede død, når du joiner:** figuren skjules uden effekt.

Med character-prefab'en sætter `NetworkBootstrap` desuden `view.SetActive(player.State == PlayerLifeState.Alive)`, så figuren er deaktiveret, mens spilleren er død.

## CursorAim

`CursorAim` (på et objekt i scenen; `NetworkBootstrap.AimSource` peger på den) skyder hver frame en stråle fra kameraet gennem musen. Den rammer først **rigtig geometri** (`Physics.Raycast` på `_aimLayers`, standard alle lag, op til `_maxAimDistance` = 1000 m) – kassen, væggen, en anden spiller. Rammer den intet, falder den tilbage til et vandret plan i `ArenaMap.GroundY` (eller y = 0, hvis ingen bane er indlæst). Resultatet står i `AimPoint` og `HasAim`.

`CursorAim` leverer kun punktet. At pakke det i input-pakken er netværkskodens job ([Protocol: Input](Protocol-Input)).

## Kameraerne

Kameraet kender heller ikke netværket. `NetworkBootstrap` har UnityEvent'en `LocalPlayerSpawned`, som kaldes med din figurs transform, når den spawner, og med `null` ved disconnect. I `Main.unity` er den koblet til `FixedFollowCamera.SetTarget` på `Main Camera`.

| | `FixedFollowCamera` (brugt i scenen) | `CameraFollow` (alternativ) |
|---|---|---|
| Position | `distance` og `height` ved vinklen `angle`, bag målet (fra start syd for det) | Målet + `_offset` (0, 16, −9) |
| Følger | Glidende med `SmoothDamp` (`followSmoothTime` = 0,1 s) | Låst, uden udglatning |
| Kigger | Mod et punkt 1 m over målet | Fast retning, sat i `Start` |
| Drejer | Når højre musetast holdes nede (`rightMouseRotate`, `rotateSensitivity` 0,2) | Aldrig |
| I `Main.unity` | `distance` 25, `height` 10, `angle` 25 | Ikke i scenen |

Begge har `SetTarget(Transform)`. `CameraFollow` drejer aldrig: nord (+Z) er altid op på skærmen. `FixedFollowCamera` starter med nord opad, men kan drejes rundt om figuren: hold **højre musetast** nede, og bevæg musen til siden. Imens låses musen, og `CursorAim` sættes på pause, så `AimPoint` bliver på det sted, I sigtede på. Figuren bliver ved med at kigge derhen, og crosshair'et følger stedet. Når I slipper, sættes musemarkøren på stedet, så sigtet ikke hopper, og kameraet bliver i den nye retning. Mens F1-menuen er åben, drejer kameraet ikke.

`FixedFollowCamera` holder sig til målets højde fra det øjeblik, målet blev sat, og hopper altså ikke med figuren.

## Sådan tilføjer I en ny figur-animation

Eksempel: figuren skal bøje sig, når den bliver ramt.

1. **I basisprojektet:** tilføj en public metode i `CharacterVisual`, fx `public void Flinch()`, der starter en coroutine og lægger en offset på `_visual` eller hænderne. Læg den oven i det, `Update` allerede gør (hop, bob, rekyl lægges sammen), så I ikke overskriver dem.
2. **Find hvor netværkskoden ved det:** et hit står i TCP-eventet `PlayerDamaged` ([Protocol: Combat](Protocol-Combat)). I `NetworkBootstrap` håndteres det i `DrainTcpMessages` → `SpawnBlood(hit)`.
3. **Kald metoden:** slå offerets figur op i `_characterVisuals` med entity-id'et og kald `Flinch()`. Tjek for `null` – spilleren kan være uden for view.
4. **Test begge sider:** din egen figur og en anden spillers, med `SimulatedLatencyMs` sat op, så I ser, at animationen kommer på det rigtige tidspunkt.

En ny figur-model laver I som en ny prefab med `CharacterVisual` på roden, pivot ved fødderne og `_visual`, hænderne og `_weaponHand` sat i Inspector. Sæt den i `NetworkBootstrap.PlayerViewPrefab`.

Et nyt kamera skal blot have en `public void SetTarget(Transform)`; tilføj det som listener på `LocalPlayerSpawned` (vælg det under *Dynamic Transform*).

## Se også

- [Gameplay: Våben og skud](Gameplay-Weapons-and-Shots) – `WeaponGrip`, mundingen og projektiler
- [Gameplay: Effekter](Gameplay-Effects) – landingsstøv, død, blod
- [Protocol: Snapshot](Protocol-Snapshot) – `State`, `DashTicksLeft`, `AimX`/`AimZ`, `ActiveWeapon`
- [Protocol: Combat](Protocol-Combat) – `ShotsFired`, `PlayerDamaged`, død og respawn
