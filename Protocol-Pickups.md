# Protocol: Pickups

> **Forudsætninger:** [Protocol: Snapshot](Protocol-Snapshot), [Protocol: Map & Collision](Map-and-Collision)

Pickups er faste steder på banen. Serveren afgør, om du er tæt nok (walk-over, radius fra spillerens centrum – **2,0 m** som standard, men den kan sættes pr. pickup-type i serverens `pickups.json`) – klienten sender ingenting for at samle op. Radius måles fra centrum, og spilleren er selv 1,15 m bred til hver side, så den svarer nogenlunde til at røre pickup'en. Status (aktiv/taget) står i hvert snapshot; selve opsamlingen annonceres desuden som TCP-event.

## Placeringer

Positioner sendes **IKKE** i snapshottet – de står i banefilen, som I henter med [config-opslaget](REST-API). Listen `pickups` i arena.json er tabellen:

```json
"pickups": [
  { "type": "Ak47Weapon", "x": 140.0, "z": 200.0 }
]
```

**Pickup-id = indeks i den liste**, og entity-id i snapshottet = 100 + pickup-id. Snapshottet bærer kun typen og `active`-flaget; positionen slår I selv op på id'et.

Hvad hvert våben giver med af ammo, står ikke i banefilen – det er en regel, ikke en placering: AK47 +30 skud, rocket launcher +2 raketter, Glock-ammo +12 skud, health +25 HP (cap 100).

**Ammo får I ved at samle samme våben op igen** – eller fra de fire GlockAmmo-kasser på kursets bane (+12 Glock-skud). Ejer du allerede våbnet, giver pickup'en kun ammo, og dit aktive våben røres ikke.

## Regler

- **Respawn-timere:** våben 20 s, ammo 15 s, health 25 s. Nedtællingen starter, når pickup'en tages
- Samler du et våben op, du allerede har, får du kun ammo
- Health-pickups kan kun samles op, hvis du har mistet liv – ved fuldt liv bliver den liggende
- Døde spillere kan ikke samle op
- Kun én spiller kan tage en pickup pr. tick (serveren afgør hvem)

## PickupTaken (TCP, type 106, server → alle)

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| version | byte | 1 | = 6 |
| playerId | byte | 1 | Spilleren, der samlede op |
| username | string | 2 + N | |
| pickupId | byte | 1 | Indeks i tabellen ovenfor |
| pickupType | byte | 1 | Typen (0-5, se PickupType) |

### Eksempel: `alice` (1) tager Ak47Weapon (pickup 0)

Payload (11 bytes):

```
06                    version = 6
01                    playerId = 1
05 00                 username-længde = 5
61 6C 69 63 65        "alice"
00                    pickupId = 0
00                    pickupType = 0 (Ak47Weapon)
```

Framet: `0B 00 00 00 6A ...payload...` (length=11, type=106=0x6A)

## PickupType-værdier

| Værdi | Navn |
|---|---|
| 0 | Ak47Weapon |
| 1 | RocketLauncherWeapon |
| 2 | GlockAmmo (+12 Glock-skud) |
| 3 | Ak47Ammo (+30 AK47-skud – ikke på kursets bane) |
| 4 | RocketAmmo (+2 raketter – ikke på kursets bane) |
| 5 | Health |
