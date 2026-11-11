# Extending the server – gør spillet til jeres eget

*Til projektperioden (P01).*

Efter Modul 12 udvider I spillet i tre lag (P01): **klienten**, **data** og **kode**. Denne side er opskrifterne: hvilke filer I rører, hvad protokollen siger til det, og hvordan I tjekker, at intet andet gik i stykker.

---

## Reglerne først

- **Den centrale server** kører altid standardopsætningen og den officielle protokol, **v6**. Ingen udvidelser dér – kun lag 1 (klienten) virker mod den.
- **Jeres egen server** kører jeres udvidelser, i Docker (Modul 12), med jeres eget navn (`KKARENA_NAME`), så andre hold kan finde den med server browseren.
- **Versionsreglen:** enhver ændring af protokollen bumper versionen – også en ny pakketype, en ny værdi i en enum, der sendes (`PickupType`, `WeaponId`, entity-typer), eller et nyt felt. Der findes ingen "lille" ændring, som en gammel klient bare kan ignorere.
- **Jeres versionsnummer:** `ProtocolConstants.Version` (`KnockKnockClient/Assets/Shared/Protocol/ProtocolConstants.cs`) sættes til **100 + gruppens nummer** (gruppe 7 bruger 107). Serveren afviser så en v6-klient med `protocol version 6 not supported, server runs 107` – og det er meningen.
- M01–M12's tests skal stadig være grønne. Ændrer en udvidelse noget, en test dækker (fx `ProtocolConstants.Version`), skriver I testen om og forklarer hvorfor i jeres README.

---

## Lag 1 – klienten (protokollen ændres ikke)

Alt, klienten allerede får, kan bruges på nye måder – uden at røre serveren:

| Idé | Hvad den læser |
|---|---|
| Minimap | Spillernes, pickups' og raketternes positioner i snapshottet ([Snapshot](Protocol-Snapshot)) |
| Statistikvindue | `GET /api/leaderboard` ([REST API](REST-API)) |
| Spectator-kamera | En anden spillers entity i snapshottet |
| Replay | Gem hvert snapshot med tick, afspil dem igen gennem `InterpolationBuffer` |
| Kill feed-effekter, lyd | `PlayerDied`, `PlayerDamaged`, `RocketExploded` ([Combat](Protocol-Combat), [Events](Protocol-Events)) |

**Tjek:** klienten virker mod den centrale server, og I kan pege på de felter i protokollen, den læser.

---

## Lag 2 – data (ingen kodeændring, jeres egen server)

| Fil | Hvad I kan ændre | Regler |
|---|---|---|
| `data/weapons.json` | `damage`, `cooldownSeconds`, `priority`, spread (`baseSpreadDeg`, `spreadPerShotDeg`, `maxSpreadDeg`, `spreadRecoveryDegPerSec`), melee (`meleeRangeMeters`, `meleeArcDeg`), raketfart (`projectileSpeed`) | Præcis én post pr. våben, i `WeaponId`-rækkefølge (Punch, Glock, Ak47, RocketLauncher) – ellers nægter serveren at starte. Et **nyt** våben er lag 3 |
| `data/pickups.json` | `radiusMeters` pr. pickup-type | Over 0 og højst 20 m; en type, der mangler, får 2 m |
| `data/arena.json` | Jeres egen bane: vægge, spawn points, pickup-placeringer | Males i scenen `Main` med **Tools > World Painter** (spawns og pickups er markører på prop-laget, lavet med *KnockKnock > Create Marker Prefabs*) og eksporteres med **KnockKnock > Export Arena from World Painter**. Eksporten skriver `Assets/Arena/arena.json`, `StreamingAssets/arena.json` og `data/arena.json` og stempler hashet i scenen – byg klienten igen bagefter. Klient og server skal have samme bane, ellers afviser klientens hash-tjek forbindelsen (Modul 10) |

**Sådan kører I dem i Docker** (Modul 12): læg filerne i volumen og peg på dem med en relativ sti – den findes i datamappen:

```
docker run -d --name vores-arena -e KKARENA_NAME="Hold 7" \
  -e KKARENA_MAP=arena-hold7.json -e KKARENA_WEAPONS=weapons-hold7.json \
  -p 36363:36363/tcp -p 36363:36363/udp -p 8080:8080/tcp -v hold7-data:/data knockknock-arena
```

(eller byg et image med filerne i `/app/content`, som i `Dockerfile`).

**Tjek:** klienten henter jeres filer med config-opslaget (`/api/config`), crosshair'et følger jeres våbentabel, og banens hash passer (ingen `Server config rejected`).

---

## Lag 3 – kode (protokollen ændres: bump versionen)

### En ny pickup-type (fx fart)

1. `PickupType.cs` (Shared): en ny værdi efter `Health = 5`, fx `SpeedBoost = 6`
2. `ArenaMapData.cs` (Shared): den nye type i listen `PickupTypes` – ellers afviser både server og klient banefilen med `pickup N has unknown type`
3. `data/pickups.json`: en post for den nye type; `arena.json`: pickups af typen (World Painter-markøren)
4. Serveren: effekten i `GameWorld.ApplyPickup` (og en timer på `PlayerState`, hvis effekten skal slutte igen)
5. Klienten: udseendet for den nye type, der hvor pickups tegnes (`CreatePickupViews`/`PickupMarker`) – se [Gameplay: Pickups](Gameplay-Pickups)
6. Protokollen: pickup-entitetens `Type`-byte i snapshottet har nu en værdi, en v6-klient ikke kender → **bump versionen**

Er effekten noget, prediction skal kende (fart!), rører den også `MovementSimulation` – se "Input og prediction" herunder.

Se hele vejen i [Tutorial: Skjold](Tutorial-Skjold). Den bygger en skjold-pickup fra data til Docker, med et nyt field i snapshottet og tests.

### Et nyt våben (fx shotgun)

1. `WeaponId.cs` (Shared): en ny værdi efter `RocketLauncher = 3`. `OwnedWeapons` er én byte, så der er plads til 8 våben (Modul 1)
2. `data/weapons.json`: en ny post sidst – tabellen skal stadig have præcis én post pr. `WeaponId`
3. Serveren: skudlogikken i `GameWorld.TryFire` (flere stråler med hver sin spread for en shotgun), og hvordan våbnet fås (en pickup-type, se ovenfor)
4. `ShotsFiredPacket.cs` (Shared): `FromDatagram` afviser et våben-id over `RocketLauncher` – flyt grænsen til det nye våben
5. Klienten: model, skud, lyd og action bar – hele vejen står i [Gameplay: Weapons & Shots](Gameplay-Weapons-and-Shots)
6. Protokollen: `WeaponId` i input, snapshot, `ShotsFired` og kill feed har en ny værdi → **bump versionen**

### Input og prediction (fx hop)

1. `InputPacket` (Shared): en ny knap-bit i `Buttons` eller et nyt felt
2. `MovementSimulation` (Shared): den nye bevægelse. Koden er **fælles** for server og klient – det er den, der gør prediction bitperfekt (Modul 6)
3. Snapshottet: hvis tilstanden er ny (fx højde eller "i luften"), et nyt felt i `PlayerEntityState`
4. **Bump versionen**
5. **Tjek bitperfektheden:** to klienter ved 300 ms latency med `bitMismatches=0` i HUD'en, og `SimulationDigest` (testklientens `--dump-bits`) ens på server og klient

---

## Tjekliste før I viser en udvidelse

- [ ] `dotnet test` – M01–M12's tests grønne (eller omskrevne med begrundelse)
- [ ] `ProtocolConstants.Version` bumpet, hvis lag 3; en v6-klient afvises med `protocol version 6 not supported`
- [ ] Jeres server kører i Docker med jeres eget navn og findes af server browseren
- [ ] `bitMismatches=0` ved 300 ms, hvis bevægelsen er rørt
- [ ] Wiki-agtig beskrivelse af protokolændringen i jeres README – byte for byte, som på [Protocol Overview](Protocol-Overview)
- [ ] `git status`: ingen `accounts.json`, holdlister eller nøgler

## Typiske fejl

- **Glemt at bumpe versionen:** en v6-klient forbinder, læser en værdi, den ikke kender, og viser forkert eller crasher – i stedet for at blive afvist ved login
- **Kun serveren ændret i `MovementSimulation`:** klienten forudsiger med den gamle regel, og reconciliation retter hele tiden (`bitMismatches` stiger)
- **Ny post i `weapons.json` uden ny `WeaponId`** (eller omvendt): serveren nægter at starte med `"weapons" holds N entries but there are M weapon ids`
- **Ny bane kun på serveren:** klienten afviser med `Server config rejected: this client is showing "Main" … but the server is simulating …` – bag banen ind i scenen og byg klienten igen
