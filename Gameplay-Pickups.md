# Gameplay: Pickups

> **Forudsætninger:** [Protocol: Pickups](Protocol-Pickups), [Gameplay: Din egen bane](Gameplay-Your-Own-Map)

Pickups er faste steder på banen. Serveren afgør, hvem der samler op, og hvornår en pickup kommer igen. Klienten sender ingenting for at samle op. Den viser bare pickup'en, når snapshottet siger `active`, og skjuler den ellers. Denne side viser, hvordan pickups kommer fra scenen til `arena.json` og tilbage til skærmen.

## Hvem gør hvad

| Del | Hvor | Rolle |
|---|---|---|
| `PickupType` | Shared (`Protocol/Udp/PickupType.cs`) | Typerne 0–5. Ligger i sin egen fil, fordi basisprojektets map-parser bruger den |
| `ArenaMapData`, `ArenaMap.Pickups` | Shared | Læser listen `pickups` i `arena.json`. Pickup-id = indeks |
| `PickupMarker` | Basisprojektet (Gameplay) | Markerer et sted som pickup med en `Type`, og for våben et `HeldPrefab` |
| `SpawnPointMarker` | Basisprojektet (Gameplay) | Markerer et spawn point (cyan gizmo, ingen model) |
| *KnockKnock > Create Marker Prefabs*, *Export Arena from World Painter* | Basisprojektet (Editor) | Laver markør-prefabs og skriver `arena.json` |
| `HoverAndRotate` | Basisprojektet (Gameplay) | Får en pickup til at svæve og dreje |
| `CreatePickupViews`, `ApplySnapshot`, feedlinjen | Netværkskoden (`NetworkBootstrap`) | Binder pickups til scenen, tænder og slukker dem, skriver i feedet |

## Markørerne på banen

*KnockKnock > Create Marker Prefabs (Pickups + Spawn)* (`MarkerPrefabCreator`) laver ét prefab pr. værdi i `PickupType`, `Pickup_<Type>.prefab`, plus `SpawnPoint.prefab` i `Assets/Prefabs/Markers`. Et nyt prefab er et tomt objekt med `PickupMarker` og en terning som pladsholder. Et prefab, der findes i forvejen, røres ikke. Derfor kan I trygt udskifte terningen med en rigtig model.

I kursets projekt har de fire typer, der ligger på banen (`Ak47Weapon`, `RocketLauncherWeapon`, `GlockAmmo`, `Health`), fået udskiftet terningen og har `HoverAndRotate`. `Pickup_Ak47Ammo` og `Pickup_RocketAmmo` har stadig pladsholder-terningen.

Markørerne males på World Painterens **prop-lag** (Props-tilstand). Props står oven på blokkene, og ved bake bliver de til rigtige objekter i scenen. *KnockKnock > Export Arena from World Painter* (`ArenaServerExport`) går alle props igennem. Et prop, hvis prefab har en `PickupMarker`, bliver en post `{ "type", "x", "z" }` i `pickups`. Et prop med `SpawnPointMarker` bliver et spawn point. Hele forløbet står på [Gameplay: Din egen bane](Gameplay-Your-Own-Map).

`PickupMarker.OnDrawGizmos` tegner en trådkugle i Scene view: grøn for Health, gul for våben og blå for ammo. Radius er `GameConstants.PickupRadius` (2,0 m). Har I sat en anden radius i serverens `pickups.json`, viser gizmoen stadig 2,0 m.

Kursets bane har 13 pickups: 4 × `Ak47Weapon`, 1 × `RocketLauncherWeapon`, 4 × `GlockAmmo` og 4 × `Health`.

## PickupType

| Værdi | Navn | På klienten |
|---|---|---|
| 0 | `Ak47Weapon` | `HeldPrefab` = `AK47.prefab` |
| 1 | `RocketLauncherWeapon` | `HeldPrefab` = `RocketLauncher.prefab` |
| 2 | `GlockAmmo` | Kun model |
| 3 | `Ak47Ammo` | Pladsholder-prefab, ikke på kursets bane |
| 4 | `RocketAmmo` | Pladsholder-prefab, ikke på kursets bane |
| 5 | `Health` | Kun model |

Hvad hver type giver (ammo, liv, respawn-tid), er serverens regel. Se [Protocol: Pickups](Protocol-Pickups).

## Fra arena.json til views: CreatePickupViews

Positionerne står ikke i snapshottet. De står i banefilen. `CreatePickupViews` kører ét af to steder:

- i `Start`, hvis scenen allerede har sin bane (`ArenaMap.IsLoaded`, fra `ArenaMapStamp`)
- ellers i `TryApplyServerConfig`, efter `/api/config` har leveret serverens bane

For hver post `i` i `ArenaMap.Pickups` leder metoden efter den nærmeste `PickupMarker` i scenen med samme `Type`, også inaktive. Står den under 1 m fra positionen i banefilen, bliver selve markørens GameObject view'et. Der spawnes intet, og der er ingen prefab-reference i netværkskoden.

Findes markøren ikke, laves en magenta terning (0,7 m) med navnet `Pickup i (type) — MISSING in scene`, og konsollen advarer `[Arena] Pickup i (type) is in the map data but has no marker in the scene`. Det sker typisk, når en markør er flyttet eller slettet efter sidste eksport.

Listen `_pickupViews` har samme rækkefølge som `ArenaMap.Pickups`, så indeks `i` er pickup-id `i`.

## Aktiv eller taget: snapshottet

Sidst i `ApplySnapshot`:

```csharp
for (int i = 0; i < snapshot.Pickups.Count && i < _pickupViews.Count; i++)
    _pickupViews[i].SetActive(snapshot.Pickups[i].Active);
```

En taget pickup bliver deaktiveret og forsvinder. Den dukker op igen, når serverens respawn-timer udløber og `Active` bliver sand. Der er ingen opsamlings-animation. `HoverAndRotate` starter forfra i `OnEnable`, når objektet tændes igen.

Det, pickup'en giver, kommer også gennem snapshottet: `OwnedWeapons`, `ActiveWeapon`, `Ammo` og `Health`. `ActionBar` og `StatusHud` viser det ([Gameplay: UI](Gameplay-UI)). Det automatiske skift til et bedre våben (`priority` i `weapons.json`) sker på serveren.

## Våbnet i hånden: HeldPrefab

En våben-pickup ved, hvilken model spilleren ender med at holde. `PickupMarker.Awake` registrerer `HeldPrefab` under `WeaponFor(Type)`, og `PickupMarker.HeldPrefabFor(weaponId)` slår den op, når en spiller holder våbnet. Også rocket launcherens projektil og eksplosion findes via dette opslag. Se [Gameplay: Våben og skud](Gameplay-Weapons-and-Shots).

| Kilde | Registrerer |
|---|---|
| `PickupMarker.Awake` | `Ak47Weapon` → `Ak47`, `RocketLauncherWeapon` → `RocketLauncher` (via `WeaponFor`) |
| `CharacterVisual.Awake` → `RegisterHeldPrefab` | Spawn-våbnet (Glock), som aldrig ligger på banen |

To ting følger af det:

- Registret bygges i `Awake`. En pickup, der er inaktiv, når scenen indlæses, registrerer ikke sit våben.
- Har banen ingen pickup til et våben, har våbnet ingen model i hånden.

Registret tømmes ved start af Play mode (`RuntimeInitializeOnLoadMethod`), så en slettet pickup ikke efterlader en gammel model.

## Feedlinjen: PickupTaken

TCP-eventet `PickupTaken` ([Protocol: Pickups](Protocol-Pickups)) giver én linje i feedet øverst til højre:

```csharp
case PickupTaken taken:
    AddFeedLine($"{taken.Username} took {taken.Type}");
```

`taken.Type` er en `PickupType`, så linjen bliver fx `alice took Ak47Weapon`. Feedet viser højst 6 linjer, og hver linje forsvinder efter 6 s (`ExpireFeed`). Det tegnes med OnGUI i `DrawFeed`.

## Sådan tilføjer I en ny pickup-type (visuelt)

En ny `PickupType` ændrer protokollen, fordi snapshottets `Type`-byte får en ny værdi. Serversiden (effekten i `GameWorld.ApplyPickup`, respawn-tid, versionsbump) står i [Extending the Server](Extending-the-Server), lag 3. Her er klientsiden, med en fart-pickup som eksempel.

1. **Shared:** `Protocol/Udp/PickupType.cs`: `SpeedBoost = 6`.
2. **Shared:** `Simulation/ArenaMapData.cs`: tilføj `PickupType.SpeedBoost` til arrayet `PickupTypes`. `TryParsePickupType` kender kun typerne i det array. Uden den fejler `arena.json` med `pickup i has unknown type "SpeedBoost"`, både på serveren og i klientens config-opslag.
3. **Data:** en post i `data/pickups.json` (`"type": "SpeedBoost"`, `radiusMeters`).
4. **Prefab:** kør *KnockKnock > Create Marker Prefabs*. Den laver kun det nye `Pickup_SpeedBoost.prefab`. Udskift terningen med jeres model, og tilføj `HoverAndRotate`, hvis den skal svæve.
5. **Gizmo (valgfrit):** `PickupMarker.OnDrawGizmos` giver alle ukendte typer ammo-farven. Tilføj en farve, hvis I vil kunne skelne den.
6. **Er det et våben:** tilføj typen i `PickupMarker.WeaponFor`, og sæt `HeldPrefab` på prefabet. Se tjeklisten på [Gameplay: Våben og skud](Gameplay-Weapons-and-Shots).
7. **Banen:** læg prefabet i World Painterens prop-palette, mal det, bake og eksportér. Byg klienten igen, og giv serveren den nye `arena.json`.
8. **Netværkskoden:** `CreatePickupViews`, snapshot-løkken og feedlinjen virker uændret for en ny type. Skal effekten vises (fx et fart-ikon), læser I den fra snapshottet eller fra `PickupTaken`.

**Tjek:** pickup'en står på sin plads (ingen magenta terning), forsvinder, når nogen går over den, kommer igen efter respawn-tiden, og feedet skriver `<navn> took SpeedBoost`.

## Se også

- [Protocol: Pickups](Protocol-Pickups): regler, `PickupTaken`, `PickupType`
- [Protocol: Snapshot](Protocol-Snapshot): pickup-entities og `active`-flaget
- [Protocol: Combat](Protocol-Combat): våben, ammo og skade
- [Protocol: Events](Protocol-Events)
- [Extending the Server](Extending-the-Server)
