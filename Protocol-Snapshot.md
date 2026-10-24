# Protocol: Snapshot

> **Forudsætninger:** [Protocol: UDP Overview](Protocol-UDP-Overview), Video 7.1/7.4 (pickups i snapshottet, sekvenstjekket), Video 7.5 (De andre i fortiden)

Serveren sender et **fuldt snapshot af hele spiltilstanden** til hver spiller i verden, hvert tick (30 Hz). Ingen delta compression – hvert snapshot kan læses alene, også i Wireshark.

Snapshottet er **personligt**: feltet `lastProcessedInputIndex` gælder modtagerens egne inputs. Resten af indholdet er ens for alle.

## Snapshot (type 100, server → klient)

Header:

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| type | byte | 1 | = 100 |
| version | byte | 1 | = 6 |
| sequence | uint32 | 4 | +1 pr. snapshot. Smid pakker væk, der er ældre end den nyeste, du har set (håndterer uorden OG duplikater) |
| serverTick | uint32 | 4 | Serverens tick-nummer, da snapshottet blev taget |
| lastProcessedInputIndex | uint32 | 4 | Det nyeste af DINE inputs, serveren havde behandlet. 0 = ingen endnu. Bruges til reconciliation |
| entityCount | byte | 1 | Antal entities i listen |

Derefter `entityCount` entities, hver med:

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| entityId | ushort | 2 | Id-områder: spillere 1-99 (= spiller-id), pickups 100+ (= 100 + pickup-id), raketter 1000+. Spiller-området er absolut: serveren tillader højst 99 spillere |
| entityType | byte | 1 | 1 = Player, 2 = Rocket, 3 = Pickup |
| typedata | – | – | Afhænger af entityType, se nedenfor |

### Player-typedata (entityType = 1), 36 bytes

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| x | float | 4 | Position på XZ-planet |
| z | float | 4 | |
| aimX | float | 4 | Spillerens aim point – brug det til at rotere remote spilleres krop/hænder |
| aimZ | float | 4 | |
| health | byte | 1 | 0–100 |
| activeWeapon | byte | 1 | 0=Punch, 1=Glock, 2=AK47, 3=Rocket launcher |
| ownedWeapons | byte | 1 | Bitfield: bit N = våben-id N. Punch+Glock = 0b0000_0011 = 3 |
| ammo | ushort | 2 | Ammo for spillerens AKTIVE våben (0 for melee). Sendes for alle spillere |
| frags | ushort | 2 | Kills denne session |
| deaths | ushort | 2 | Dødsfald denne session |
| state | byte | 1 | 0 = alive, 1 = dead. Døde spillere står i listen med frosset position, indtil de respawner |
| dashTicksLeft | byte | 1 | Resterende dash-ticks; spilleren dasher, mens > 0 |
| dashCooldownTicks | byte | 1 | Ticks til næste dash må starte (tælles fra dash-START) |
| dashDirX | float | 4 | Normaliseret dash-retning, låst ved dash-start |
| dashDirZ | float | 4 | |

Dash-felterne er **simulationstilstand**, ikke kosmetik: din reconciliation skal seede replayet med dem (præcis som med x/z), ellers genafspilles ubekræftede inputs med forkert dash-tilstand. For remote spillere kan `dashTicksLeft > 0` bruges til dash-effekter (ghost trail).

### Rocket-typedata (entityType = 2), 17 bytes

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| x | float | 4 | Position |
| z | float | 4 | |
| directionX | float | 4 | Normaliseret flyveretning (konstant hele flugten) |
| directionZ | float | 4 | |
| ownerId | byte | 1 | Spilleren, der affyrede raketten |

En raket, der forsvinder fra listen, er detoneret – eksplosionseffekten afspilles på [RocketExploded-eventen](Protocol-Combat) (TCP), ikke på despawnen.

### Pickup-typedata (entityType = 3), 2 bytes

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| pickupType | byte | 1 | Se [Protocol: Pickups](Protocol-Pickups) |
| active | bool | 1 | `01` = kan samles op, `00` = taget (venter på respawn) |

Positionen står i banefilen (`pickups` i arena.json fra `/api/config`) – slå den op på pickup-id = entityId − 100. Alle pickups er med i HVERT snapshot, kun active-flaget skifter.

### Eksempel: ét snapshot med én spiller

Spiller 1 står på (3.5, -2.0), fuldt liv, Glock aktiv, ejer Punch+Glock:

```
64                    type = 100 (Snapshot)
06                    version = 6
8E 00 00 00           sequence = 142
8E 00 00 00           serverTick = 142
26 00 00 00           lastProcessedInputIndex = 38
01                    entityCount = 1
  01 00               entityId = 1
  01                  entityType = 1 (Player)
  00 00 60 40         x = 3.5
  00 00 00 C0         z = -2.0
  00 00 00 00         aimX = 0.0
  00 00 00 00         aimZ = 0.0
  64                  health = 100
  01                  activeWeapon = 1 (Glock)
  03                  ownedWeapons = punch + glock
  18 00               ammo = 24
  00 00               frags = 0
  00 00               deaths = 0
  00                  state = alive
  00                  dashTicksLeft = 0 (dasher ikke)
  00                  dashCooldownTicks = 0 (dash klar)
  00 00 00 00         dashDirX = 0.0
  00 00 00 00         dashDirZ = 0.0
```

I alt 54 bytes. (Genkend floats: 3.5 = `00 00 60 40` little-endian – slå selv 0x40600000 op.)

På kursets bane har et snapshot med én spiller dog entityCount = 14 (1 spiller + 13 pickups à 5 bytes) = 119 bytes.

## Sådan bruger klienten snapshottet

- **Sequence-tjek først:** ignorér snapshottet, hvis sequence ≤ det nyeste, du har set
- **Din egen spiller:** position + `lastProcessedInputIndex` → reconciliation (se [Protocol: Input](Protocol-Input))
- **Andre entities:** gem de seneste snapshots og **interpolér** mellem dem (Video 7.5) – brug ikke positionen rå, medmindre du kan lide hakkende bevægelse
- **Spawn/despawn:** en entity, der dukker op i listen, skal oprettes (Instantiate); en entity, der forsvinder fra listen, skal fjernes (Destroy). Dictionary fra entityId → GameObject er mønstret
