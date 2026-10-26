# Gameplay: Våben og skud

> **Forudsætninger:** [Gameplay: Overblik](Gameplay-Overview), [Protocol: Combat](Protocol-Combat), [Protocol: Snapshot](Protocol-Snapshot)

Serveren afgør alt, der betyder noget: om et skud blev affyret, hvem det ramte, hvor meget skade det gjorde. Klienten tegner kun. Denne side følger et våben fra `WeaponId` i snapshottet til modellen i hånden, og et skud fra klikket til kuglen, blodet og eksplosionen.

## Hvem gør hvad

| Del | Hvor | Rolle |
|---|---|---|
| `WeaponId`, `WeaponBits`, `ShotsFiredPacket` | Shared | Våben-id'erne, ejede våben som bitfelt, skudpakken |
| `WeaponStats`, `SpreadModel` | Shared | Våbentabellen fra `weapons.json` og spread-modellen |
| `WeaponGrip` | Basisprojektet (Gameplay) | Sidder på våbenprefabet: greb, munding, kugle, træf-effekt, lyd |
| `PickupMarker.HeldPrefabFor` | Basisprojektet (Gameplay) | Slår modellen op for et `WeaponId` |
| `CharacterVisual` | Basisprojektet (Gameplay) | `SetWeapon`, `ApplyRecoil`, `Punch`, `TryGetMuzzle`, `HeldWeaponGrip` |
| `BulletVisual`, `SplatterEffect`, `ExplosionEffect` | Basisprojektet (Gameplay) | Kuglen, blodet, rakettens eksplosion |
| `ActionBar`, `StatusHud`, `DynamicCrosshair` | Basisprojektet (Gameplay/UI) | Våbenbaren, liv/ammo i hjørnerne, crosshair'et |
| `TickShotCosmetics`, `UpdateRemoteShots`, `SpawnBlood`, `SpawnPredictedRocket`, `RequestWeapon` | Netværkskoden (`NetworkBootstrap`) | Bestemmer *hvornår* der tegnes, ud fra input, snapshots og events |
| `TracerEffect`, `MeleeSwingEffect`, `Networking.ExplosionEffect` | Netværkskoden (`Assets/Scripts/Networking`) | Pladsholdere: streg, slag-bue, orange kugle |

Gameplay-delene får alt skubbet ind udefra og kender ikke netværket. Derfor ligger de i basisprojektet. De tre pladsholdere ligger i Networking-mappen og følger altså ikke med basisprojektet.

## Fra WeaponId til modellen i hånden

1. Snapshottet bærer `ActiveWeapon` for hver spiller.
2. `ApplySnapshot` kalder `CharacterVisual.SetWeapon(shownWeapon)` hver gang. Metoden gør kun noget, når våbnet faktisk skifter.
3. `SetWeapon` henter prefabet med `PickupMarker.HeldPrefabFor(weapon)`, instantierer det under `_weaponHand` og sætter `Position`, `Rotation` og `Scale` fra prefabets `WeaponGrip`. Colliders og `HoverAndRotate` fjernes, så våbnet i hånden ikke opfører sig som en pickup på jorden.

Opslaget `HeldPrefabFor` er et register, der bygges fra scenen. Hver `PickupMarker` for et våben melder sit `HeldPrefab` i `Awake` (`WeaponFor` oversætter `Ak47Weapon` til `Ak47` og `RocketLauncherWeapon` til `RocketLauncher`). Glock'en ligger aldrig på banen, så `CharacterVisual` registrerer den selv med `RegisterHeldPrefab` ud fra felterne `_spawnWeapon` og `_spawnWeaponPrefab` (på `PlayerCharacter.prefab`: Glock og `Glock.prefab`). `Punch` har ingen model, og hånden er tom.

Følgen er, at et våben uden pickup i scenen heller ikke har en model i hånden. Se [Gameplay: Pickups](Gameplay-Pickups).

For din egen spiller viser klienten det *ønskede* våben, mens et skift er undervejs (se "Våbenskift" nedenfor). Andre spillere viser altid serverens værdi.

## WeaponGrip

| Felt | Betydning |
|---|---|
| `Position`, `Rotation`, `Scale` | Modellens lokale placering i hånden. Justeres i Inspectoren, til grebet ser rigtigt ud |
| `Muzzle` | Transform ved løbets ende. Kugler og lyd starter her. Tom: forkanten af modellens bounds (`MuzzleWorldPosition`) |
| `ProjectilePrefab` | Kuglen (`BulletVisual`) eller raketten. Tom for et skydevåben: en `TracerEffect`-streg |
| `ProjectileSpeed` | Kuglens fart i m/s (80 som standard, 100 på Glock og AK47). Bruges ikke til raketten |
| `HitEffectPrefab` | Spawnes, hvor kuglen lander. For rocket launcheren: eksplosionen |
| `FireSounds`, `FireVolume` | Afspilles ved mundingen på hvert skud, et tilfældigt klip |
| `ImpactSounds`, `ImpactVolume` | Afspilles, hvor skuddet lander. For rocket launcheren: eksplosionen |

`WeaponGrip.Awake` lægger alle fire- og impact-klip i et statisk sæt. `IsWeaponSound` bruger det, så `SpatialAudio` og indstillingsmenuens Weapons-knap genkender våbenlyde, uanset hvem der afspiller dem. Se [Gameplay: Lyd og indstillinger](Gameplay-Sound-and-Settings).

Alt på `WeaponGrip` er kosmetik. Serveren skyder fra spillerens centrum, så en kugle kan se ud til at komme fra løbet, mens træffet blev afgjort fra kroppen.

## Våbentabellen på klienten

Klienten har ingen våbentabel indbygget. Ved forbindelse henter `NetworkBootstrap` `/api/config` ([REST API](REST-API)), og `TryApplyServerConfig` kalder `WeaponStats.ParseTable` og `WeaponStats.Load`. Klienten bruger dermed serverens `data/weapons.json`.

`ParseTable` kræver præcis én post pr. `WeaponId`, i samme rækkefølge og med rigtigt navn i `"id"`. Ellers afvises forbindelsen med `Server config rejected`.

Klienten læser tabellen til:

- `IsMelee`: slag-bue eller skud, og om ammo vises
- `CooldownSeconds`: spejling af serverens cooldown, og hvor længe rekylen varer
- `MeleeRangeMeters`, `MeleeArcDeg`: størrelsen på slag-buen
- `projectileSpeed` for `RocketLauncher`: rakettens fart (`GameConstants.ResolveRocketSpeed`, 18 m/s hvis feltet mangler)
- spread-felterne: crosshair'et

**Crosshair'et.** `TickShotCosmetics` holder en kosmetisk bloom-værdi: `SpreadModel.Decay` hvert tick, `SpreadModel.OnShot` for hvert skud, og nulstilling ved våbenskift (samme regel som serveren). `UpdateCrosshair` giver den til `DynamicCrosshair.SetSpread`. Det er kun bloom-delen, ikke `baseSpreadDeg`. Klienten slår aldrig selv spread-terningen. Serveren gør det, og den kosmetiske kugle flyver lige mod markøren.

## Dit eget skud: TickShotCosmetics

`TickShotCosmetics(buttons, aim)` kører én gang pr. input-tick (30 Hz). Den spejler serverens regler, så der kun tegnes skud, serveren vil acceptere: Fire-knappen er nede, spilleren lever, cooldown er udløbet, sigtet er uden for dødzonen (`DeadZoneMeters`, 2 m, for skydevåben), og `Ammo` er over 0 for skydevåben.

Derefter:

1. `ApplyRecoil(stats.CooldownSeconds)` sparker våbenhånden.
2. **Melee (Punch):** `MeleeSwingEffect.Spawn` tegner buen med samme rækkevidde og vinkel som serverens tjek, og `CharacterVisual.Punch()` slår.
3. **Rocket launcher:** `SpawnPredictedRocket(aim)` og `PlayFireSound` (se "Raketten").
4. **Skydevåben:** bloom vokser, fire-lyden spiller ved mundingen, og en `Physics.Raycast` fra mundingen mod sigtepunktet finder, hvor kuglen stopper. Så `BulletVisual.Spawn(grip.ProjectilePrefab, from, to, grip.ProjectileSpeed, grip.HitEffectPrefab)`, eller `TracerEffect.Spawn(from, to)`, hvis våbnet ikke har en kugle.

`BulletVisual` flytter kuglen i lige linje og efterlader `HitEffectPrefab` ved ankomst. Serveren har allerede afgjort træffet, så et mål kan falde, før kuglen når frem.

## Andres skud: ShotsFired

`NetworkClient` lægger hver `ShotsFired`-pakke i køen `ShotEvents`. `UpdateRemoteShots` springer dine egne skud over (de blev tegnet ved klikket) og venter `RemoteShotDelaySeconds` = 3 ticks = 0,1 s. Andre spillere vises interpolationsforsinkelsen bagud, så skuddet ellers ville starte fra et sted, skytten endnu ikke er nået til.

`PlayRemoteShot` gør så:

- melee: `visual.Punch()`
- ellers `ApplyRecoil` og `PlayFireSound`
- rocket launcher: ikke mere, raketten er en entity i snapshottet
- skydevåben: kugle fra skyttens munding til `(EndX, EndZ)` i mundingens højde. `HitEffectPrefab` kun når `HitPlayer` er falsk, fordi et træf får blod i stedet

## Træf og blod: PlayerDamaged

Blod kommer fra TCP-eventet `PlayerDamaged` ([Combat](Protocol-Combat)), som bærer træfpunktet. `SpawnBlood`:

- Ved `Punch` spiller angriberens `CharacterVisual.PlayPunchHit` slag-lyden.
- `BloodEffect` er et felt på `NetworkBootstrap` (i `Main` sat til `BloodSplatter.prefab`). Tomt felt: intet blod.
- Ved Glock og AK47 venter blodet på kuglen. Dit eget træf venter afstand / `ProjectileSpeed` minus den simulerede rundtur. Andres træf venter `RemoteShotDelaySeconds` + afstand / fart.
- Burst'et spawnes i brysthøjde (`GroundY` + 1,4 m). Hver `SplatterEffect` får `SetIntensity(Damage / 20)`, begrænset til 0,4–3, og så `Play()`.

## Raketten

Din egen raket forudsiges. `SpawnPredictedRocket` bygger rakettens model ved mundingen i samme øjeblik, du klikker. `UpdatePredictedRockets` flyver den med `ResolveRocketSpeed()` i XZ og lader højden stige eller falde, til raketten krydser punktet under crosshair'et. Den stopper ved sigtepunktet eller den første væg (`Raycast.ArenaHitDistance`), hvad der end kommer først. Dér kalder den selv `SpawnRocketExplosion` og skjuler modellen.

Når serverens raket-entity dukker op i snapshottet, overtager den den forudsagte model i stedet for at lave en ny. Når `RocketExploded` kommer, spilles serverens eksplosion kun, hvis den lokale ikke allerede blev vist inden for 1,5 m. Det sker fx, hvis en spiller gik ind i banen.

Andres raketter tegnes fra snapshottet (`CreateRocketView`). Modellen er `ProjectilePrefab` på rocket launcherens `WeaponGrip` (en rød kugle, hvis den mangler). Eksplosionen er dens `HitEffectPrefab` med `Gameplay.ExplosionEffect.Play()` og `ImpactSounds`. Mangler effekten, bruges pladsholderen `Networking.ExplosionEffect`.

## Våbenskift, action bar og ammo

`CollectWeaponSwitchKeys` læser tasterne 1–4 (Punch, Glock, Ak47, RocketLauncher) og kalder `RequestWeapon`. Et våben, du ikke ejer (`OwnedWeapons`), ignoreres. Ellers vises det med det samme. Ønsket rider med i hvert input som `ButtonBits.SwitchWeapon`, til et snapshot har behandlet det input, der først bar det, eller i højst 15 ticks.

`UpdateActionBar` kalder `ActionBar.Refresh(_me.OwnedWeapons, DisplayedWeapon)`. Slots sættes i Inspectoren (`_slots`: `Weapon`, `Button`, `Icon`). Tastetallet på en slot er dens plads i listen + 1. Den faktiske tastebinding står kun i `CollectWeaponSwitchKeys`.

Snapshottet bærer kun ammo for det *aktive* våben (`Ammo`). `StatusHud.Set(_me.Health, _me.Ammo, !IsMelee)` viser det nederst til højre og skjuler ammo-pladen for melee. Dev-HUD'en (`DrawHud`) viser også `ActiveWeapon (Ammo ammo)`.

## Sådan tilføjer I et nyt våben (fx shotgun)

Et nyt `WeaponId` ændrer protokollen. Det virker kun mod jeres egen server ([Extending the Server](Extending-the-Server), lag 3).

**Shared** (`KnockKnockClient/Assets/Shared`, kompileres af både server og klient)

1. `Protocol/Udp/WeaponId.cs`: `Shotgun = 4`.
2. `Protocol/Udp/ShotsFiredPacket.cs`: `FromDatagram` afviser `weapon > (byte)WeaponId.RocketLauncher`. Ret grænsen, ellers kaster pakken.
3. En pickup-type til våbnet: se [Gameplay: Pickups](Gameplay-Pickups) (husk listen `PickupTypes` i `ArenaMapData.cs`).
4. `Protocol/ProtocolConstants.cs`: `Version` = 100 + gruppens nummer.

**Data**

5. `data/weapons.json`: en ny post *sidst* med `"id": "Shotgun"`, `melee`, `damage`, `cooldownSeconds`, `priority` og spread-felterne.
6. `data/pickups.json`: radius for den nye pickup-type.

**Server:** skudlogikken i `GameWorld.TryFire`, og hvad pickup'en giver i `ApplyPickup`. Se [Extending the Server](Extending-the-Server).

**Basisprojektet (Gameplay)**

7. `PickupMarker.WeaponFor`: `PickupType.ShotgunWeapon => WeaponId.Shotgun`.
8. Et våbenprefab i `Assets/Prefabs/Weapons` med `WeaponGrip`: et `Muzzle`-barn, `ProjectilePrefab` (fx `Prefabs/Projectiles/Bullet.prefab`), `HitEffectPrefab` (fx `Prefabs/Effects/Projectil_Hit_Effect.prefab`) og lyde.
9. Pickup-prefabet i `Assets/Prefabs/Markers` med `HeldPrefab` = våbenprefabet. Mal det på banen og eksportér ([Gameplay: Din egen bane](Gameplay-Your-Own-Map)).
10. Ny slot i `ActionBar` i scenen `Main`: `Weapon` = Shotgun, en `ActionButton`, et ikon.
11. Justér `Position`/`Rotation`/`Scale` i Play mode, til våbnet sidder rigtigt.

**Netværkskoden (`NetworkBootstrap`)**

12. `CollectWeaponSwitchKeys`: `KeyCode.Alpha5` → `RequestWeapon(WeaponId.Shotgun)`.
13. `TickShotCosmetics`: virker uændret for ét skud. Skal skuddet se ud som flere hagl, tegner I flere `BulletVisual.Spawn` her.
14. `SpawnBlood`: tilføj `WeaponId.Shotgun` til de to tjek på `Glock`/`Ak47`, så blodet venter på kuglen.
15. `PlayRemoteShot` tegner én kugle pr. `ShotRecord`. Hvor mange hagl andre ser, afhænger af, hvor mange records jeres server sender.

**Tjek:** start jeres server med den nye `weapons.json`, saml våbnet op, skift med 5, og se at crosshair'et, ammo-tallet og andre klienters kugler passer.

## Se også

- [Protocol: Combat](Protocol-Combat): våbentabellen, spread, `ShotsFired`, `PlayerDamaged`, `RocketExploded`, `PlayerDied`
- [Protocol: Snapshot](Protocol-Snapshot): `ActiveWeapon`, `OwnedWeapons`, `Ammo`, raket-entities
- [Protocol: Events](Protocol-Events): `PlayerJoined`, `PlayerLeft`
- [Protocol: Pickups](Protocol-Pickups)
- [Extending the Server](Extending-the-Server)
