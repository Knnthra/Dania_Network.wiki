# Gameplay: Effekter

> **Forudsætninger:** [Gameplay: Overblik](Gameplay-Overview), [Gameplay: Figurer, sigte og kamera](Gameplay-Characters), [Protocol: Combat](Protocol-Combat)

Alle effekter er **kosmetik**. Serveren har allerede afgjort skaden, døden og eksplosionen, før effekten spiller. En effekt viser kun, hvordan det ser ud – og ingen effekt sender noget til serveren.

To regler går igen:

- **Effekter spiller på events, ikke på snapshots.** Snapshottet viser tilstand (liv, position). Kun `PlayerDamaged` ved, hvor skuddet gik ind, og kun `RocketExploded` ved, hvor raketten sprang.
- **Højden er klientens.** Serveren simulerer kun XZ. Hver effekt får sin Y fra klienten – brysthøjde, mundingens højde eller raketmodellens højde.

## Oversigt

| Effekt | Fil | Ligger i | Udløses af | Fjernes |
|---|---|---|---|---|
| Blod | `Gameplay/SplatterEffect.cs`, prefab `Prefabs/Effects/BloodSplatter.prefab` | Basisprojektet | `PlayerDamaged` (TCP) | `Destroy` efter `autoDestroyDelay` (3 s) |
| Død (terning-statue) | `Gameplay/DeathVoxelEffect.cs` | Basisprojektet | `State` skifter til `Dead` i snapshottet | Når sidste terning er væk |
| Raketeksplosion | `Gameplay/ExplosionEffect.cs`, prefab `Prefabs/Effects/Explosion.prefab` | Basisprojektet | Raketten når sit mål / `RocketExploded` (TCP) | `Destroy` efter `autoDestroyDelay` (6 s) |
| Eksplosion, placeholder | `Networking/ExplosionEffect.cs` | Netværkskoden | Som ovenfor, når launcheren ingen effekt har | Efter 0,4 s |
| Landingsstøv | `Prefabs/Effects/DustParticles.prefab` via `CharacterVisual` | Basisprojektet | Hver landing efter hop eller dash | Genbruges, én pr. figur |
| Kugle | `Gameplay/BulletVisual.cs`, prefab `Prefabs/Projectiles/Bullet.prefab` | Basisprojektet | Dit skud / `ShotsFired` (UDP) | Ved ankomst, ellers efter flyvetid + 1 s |
| Nedslag (gnister) | `Prefabs/Effects/Projectil_Hit_Effect.prefab` | Basisprojektet | Kuglen lander | `Destroy` efter 3 s |
| Tracer | `Networking/TracerEffect.cs` | Netværkskoden | Skud med et våben uden projektil | Efter 0,1 s |
| Slag-bue | `Networking/MeleeSwingEffect.cs` | Netværkskoden | Dit eget slag | Efter 0,15 s |
| Svæv og drej | `Gameplay/HoverAndRotate.cs` | Basisprojektet | Altid (pickups) | – |

"Ligger i basisprojektet" betyder, at effekten er med i det Unity-projekt, I får. Hvem der **kalder** den, er stadig netværkskoden: alle kaldene står i `NetworkBootstrap.cs`. Filerne i `Networking` (placeholder-eksplosionen, tracer og slag-bue) er ikke med i basisprojektet.

## To måder at lave en effekt på

**1. Prefab med `Play()`** – `SplatterEffect` og `Gameplay.ExplosionEffect`. Partikelsystemerne bygges i kode i `Awake` og står stoppet. Den, der instantierer prefab'en, kalder `Play()`, som starter systemerne og kalder `Destroy(gameObject, autoDestroyDelay)`. Grunden er, at en effekt, der startede i `Awake`, ville blinke ét frame ved prefab'ens egen position først.

```csharp
GameObject burst = Instantiate(BloodEffect, position, Quaternion.identity);
foreach (Gameplay.SplatterEffect splatter in burst.GetComponentsInChildren<Gameplay.SplatterEffect>())
{
    splatter.SetIntensity(Mathf.Clamp(hit.Damage / 20f, 0.4f, 3f));
    splatter.Play();
}
```

**2. Statisk `Spawn(...)`** – `DeathVoxelEffect`, `BulletVisual`, `TracerEffect`, `MeleeSwingEffect` og `Networking.ExplosionEffect`. Metoden laver selv sit `GameObject`, tilføjer komponenten, og komponentens `Update` tæller alderen op og kalder `Destroy(gameObject)`, når den er færdig. Ingen prefab nødvendig.

## Blod (SplatterEffect)

`NetworkBootstrap.BloodEffect` peger på `BloodSplatter.prefab`. Er feltet tomt, kommer der intet blod, og intet andet går i stykker.

- **Hvor:** XZ fra `PlayerDamaged`, Y = `ArenaMap.GroundY + 1,4` m (`BloodHeight`, brysthøjde).
- **Hvor meget:** `SetIntensity(Damage / 20)`, klemt til 0,4–3. Et slag (5 skade) giver en plet, en raket (op til 100) et svineri. `amount` (60 i prefab'en) ganges med tallet, dog mindst 4 partikler.
- **Hvordan:** to partikelsystemer. "Droplets" (60 % af partiklerne) er klart rødt og mørkner, mens de flyver; "FineSpray" (40 %) er mindre, mørkere og hurtigere.
- **Slag:** ved `WeaponId.Punch` spiller angriberens `CharacterVisual.PlayPunchHit` også lyden af slaget.

**Forsinkelsen.** Serverens hitscan er øjeblikkelig, men kuglen på skærmen flyver med endelig fart. Uden forsinkelse ville blodet komme før kuglen. Derfor venter blodet for Glock og AK47:

| Skytte | Ventetid |
|---|---|
| Dig selv | Afstand fra munding til træfpunkt ÷ `ProjectileSpeed`, minus 2 × `SimulatedLatencyMs` (eventet har brugt en round trip på at komme tilbage, mens kuglen fløj). Aldrig under 0 |
| En anden spiller | 100 ms (`RemoteShotDelaySeconds`, samme forsinkelse som deres skud tegnes med) + afstand ÷ `ProjectileSpeed` |
| Slag og raket | Ingen – slaget er øjeblikkeligt, og raketblodet følger eksplosionen |

Mangler våbnet en `ProjectileSpeed` over 0, bruges 80 m/s. Under 0,01 s spilles blodet med det samme, ellers via coroutinen `SpawnBloodAfter`.

## Død (DeathVoxelEffect)

Når en spillers `State` skifter til `Dead`, kalder `NetworkBootstrap` `DeathVoxelEffect.Spawn(view.transform)` – **før** figuren skjules, fordi effekten læser renderernes form og farver.

- Effekten sampler overfladen af hver mesh i figuren (skinned meshes bages i den positur, de døde i), snapper punkterne til et grid og farver hver terning fra materialets tekstur. Renderers med "Outline" i navnet springes over.
- Gridafstanden vælges, så der bliver omkring 220 terninger (`TargetVoxels`), mellem 0,15 og 0,6 m.
- Terningerne står stille som en statue og suges så lige op én ad gangen, toppen først (`PeelSpeed` = 3 m/s ned ad figuren, lidt tilfældig ventetid). Hver terning flyver i 1 s og skrumper til ingenting i sidste del af flyvningen.
- Alle terninger er ét partikelsystem (ét draw call), men bevægelsen styres manuelt i `Update`. Materialet er `Resources/Mat_VoxelDeath.mat`.
- Når systemet ikke har flere partikler, destroyer effekten sig selv.

## Eksplosion

Der findes **to** klasser med navnet `ExplosionEffect`:

- `KnockKnockArena.Gameplay.ExplosionEffect` (basisprojektet) – fire partikelsystemer: hvidt glimt, ildkugle, røg og gnister med tung tyngdekraft. Den sidder på `Explosion.prefab`, som er rocket launcherens `WeaponGrip.HitEffectPrefab`.
- `KnockKnockArena.Networking.ExplosionEffect` (netværkskoden) – en orange kugle, der vokser til 7 m i diameter (2 × splash-radius 3,5 m) på 0,4 s. Bruges kun, hvis launcheren ingen `HitEffectPrefab` har.

`SpawnRocketExplosion(position)` i `NetworkBootstrap` vælger mellem dem og spiller launcherens `ImpactSounds`. Den kaldes to steder: når **din egen** forudsagte raket når sit kendte endepunkt (sigtepunktet eller første væg), og når `RocketExploded` ankommer. Har din egen raket allerede eksploderet inden for 1,5 m af serverens punkt, spilles eventets eksplosion ikke igen. Højden er rakettens tegnede højde.

## Landingsstøv

`CharacterVisual` har feltet `_landingDustPrefab` (i prefab'en `DustParticles.prefab`). Ved hver landing – efter et hop og når et dash er færdigt – kaldes `SpawnLandingDust()`. Den første gang instantieres støvet ved figurens fødder, roteret 90° om X. Bagefter flyttes **samme** instans og afspilles igen, så der aldrig bygges et nyt objekt pr. hop. Samtidig spilles en af `_landingSounds` som `SoundKind.Footstep`.

## Kugle, nedslag og tracer

Et skud med Glock eller AK47 tegnes som en kugle, der flyver fra mundingen. `BulletVisual.Spawn(prefab, from, to, speed, hitEffect)` instantierer projektilet, fjerner dets colliders og flytter det med `speed` m/s mod `to`. Ved ankomst instantieres `hitEffect` (`Destroy(effect, 3f)`), og kuglen destroyes.

Det hele læses af våbnets `WeaponGrip`: `ProjectilePrefab`, `ProjectileSpeed` (100 m/s for Glock og AK47) og `HitEffectPrefab`. Har våbnet intet `ProjectilePrefab`, tegnes i stedet `TracerEffect`: en tynd gul linje, der fader ud på 0,1 s.

| | Dit skud | En andens skud |
|---|---|---|
| Hvornår | På dit tryk, hvis serveren ville acceptere det (cooldown, ammo, dead zone) | 100 ms efter `ShotsFired` ankom |
| Til | Det, musen peger på, eller første fysik-objekt imellem (`Physics.Raycast`) | `EndX`/`EndZ` fra serveren, i mundingens højde |
| Nedslag | Altid `HitEffectPrefab` | Kun når skuddet **ikke** ramte en spiller (`HitPlayer`) |

Kuglen er et billede af et skud, der allerede er afgjort. Det er derfor, man engang imellem ser et mål falde, før kuglen når frem. Se [Gameplay: Våben og skud](Gameplay-Weapons-and-Shots).

## Slag-bue (MeleeSwingEffect)

Når **du** slår, tegner `MeleeSwingEffect.Spawn` en hvid bue af 12 punkter foran dig. Radius er våbnets `MeleeRangeMeters` + `ArenaMap.PlayerHalfExtent` (1,15 m), og vinklen er `MeleeArcDeg` – præcis det område, serveren tester. Buen fader ud på 0,15 s. Andre spilleres slag vises kun som næven (`CharacterVisual.Punch`), ikke som bue.

## HoverAndRotate

`HoverAndRotate` får et objekt til at svæve op og ned (`hoverAmplitude` 0,2 m, `hoverSpeed` 2) og dreje om Y (`rotateSpeed` 90°/s), 0,3 m (`hoverHeight`) over startpositionen. Den sidder på pickup-prefabs i `Prefabs/Markers` (`Pickup_Ak47Weapon`, `Pickup_RocketLauncherWeapon`, `Pickup_GlockAmmo`, `Pickup_Health`). Når samme model bruges i en hånd eller som raket, fjerner `CharacterVisual.SetWeapon` og `NetworkBootstrap` komponenten, så modellen ikke driver af sted. Se [Gameplay: Pickups](Gameplay-Pickups).

## Sådan tilføjer I en ny effekt

Eksempel: et støvpust, når en spiller dør.

1. **Byg effekten i basisprojektet.** Enten en prefab med en komponent, der bygger stoppede partikelsystemer i `Awake` og har en `Play()` med `Destroy(gameObject, delay)` (kopiér mønstret fra `SplatterEffect`), eller en klasse med `public static void Spawn(Vector3 position)`, der laver sit eget objekt og destroyer sig selv i `Update`.
2. **Sørg for, at den rydder op.** Hver effekt skal ende med `Destroy`. Ellers hober objekterne sig op i en lang kamp.
3. **Find eventet.** Hvad ved serveren, og hvornår? Hit: `PlayerDamaged`. Drab: `PlayerDied` ([Protocol: Combat](Protocol-Combat)). Raket: `RocketExploded`. Pickup: `PickupTaken` ([Protocol: Pickups](Protocol-Pickups)). En tilstand i snapshottet bruges kun via **skiftet**, som død gør det med `_lastLifeStates`.
4. **Kald den fra netværkskoden.** Tilføj et public `GameObject`-field på `NetworkBootstrap` (som `BloodEffect`), sæt prefab'en i Inspector, og instantier den i den `case` i `DrainTcpMessages`, der håndterer eventet. Tjek for `null`, så effekten er valgfri.
5. **Vælg højden selv.** Eventet har kun X og Z. Brug `ArenaMap.GroundY` plus en højde, eller højden af en figur, I allerede tegner.
6. **Test med latency.** Sæt `SimulatedLatencyMs` op og tjek, at effekten kommer på et sted og tidspunkt, der passer med det, I ser – også for andre spilleres handlinger.

## Se også

- [Protocol: Combat](Protocol-Combat) – `ShotsFired`, `PlayerDamaged`, `RocketExploded`, `PlayerDied`
- [Gameplay: Våben og skud](Gameplay-Weapons-and-Shots) – `WeaponGrip`, projektiler og nedslag
- [Gameplay: Lyd og indstillinger](Gameplay-Sound-and-Settings) – `SpatialAudio` og lydtyperne
