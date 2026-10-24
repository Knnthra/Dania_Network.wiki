# Protocol: Events

> **Forudsætninger:** [Protocol: Overview](Protocol-Overview), [Protocol: Login](Protocol-Login)

Events er server→klient-beskeder om vigtige hændelser. Denne side dækker joined/left. Død/kill feed, skade, raket og pickups står på [Combat](Protocol-Combat) og [Pickups](Protocol-Pickups).

Begge events sendes til alle spillere, der er logget ind. Du får IKKE et PlayerJoined-event om dig selv – dit eget id står i LoginResponse.

---

## PlayerJoined (type 103, server → alle)

En spiller er logget ind.

**Roster-replay ved login:** Lige efter jeres eget login modtager I desuden én PlayerJoined pr. spiller, der ALLEREDE var online – broadcasts dækker jo kun fremtidige joins. Byg jeres id→navn-tabel af disse events (scoreboard, kill feed), så er den komplet fra start. I får stadig ikke en PlayerJoined om jer selv (jeres id står i LoginResponse).

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| version | byte | 1 | Protokolversion = 6 |
| playerId | byte | 1 | Den nye spillers id |
| username | string | 2 + N | Den nye spillers brugernavn |

### Eksempel: `alice` (spiller 2) joiner

Payload (9 bytes):

```
06                    version = 6
02                    playerId = 2
05 00                 username-længde = 5
61 6C 69 63 65        "alice"
```

Framet: `09 00 00 00 67 ...payload...` (length=9, type=103=0x67)

---

## PlayerLeft (type 104, server → alle)

En spiller har forladt serveren (lukket forbindelsen, mistet forbindelsen eller UDP-timeout efter 5 s).

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| version | byte | 1 | Protokolversion = 6 |
| playerId | byte | 1 | Spillerens id. Id'et kan blive genbrugt af en senere spiller |
| username | string | 2 + N | Spillerens brugernavn |

Payload-layoutet er identisk med PlayerJoined – kun type-byten (104=0x68) adskiller dem.
