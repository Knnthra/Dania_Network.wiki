# Protocol: Login

> **Forudsætninger:** [Protocol: Overview](Protocol-Overview), Video 4.2 (Beskeder på en strøm), Video 2.1 (BinaryWriter)

Login er det FØRSTE, klienten sender på en ny TCP-forbindelse. Før login er lykkedes, afvises ChatSend med `not authenticated`.

---

## LoginRequest (type 0, klient → server)

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| version | byte | 1 | Protokolversion = 6 |
| username | string | 2 + N | Brugernavn |
| password | string | 2 + N | Password (plaintext, bevidst – se noten nederst) |

### Eksempel: login som `test` / `test`

Payload (13 bytes):

```
06                    version = 6
04 00                 username-længde = 4
74 65 73 74           "test"
04 00                 password-længde = 4
74 65 73 74           "test"
```

Hele beskeden på ledningen (framing + payload, 18 bytes):

```
0D 00 00 00  00  06 04 00 74 65 73 74 04 00 74 65 73 74
└─ length=13 ─┘  └type┘ └───────────── payload ─────────────┘
```

---

## LoginResponse (type 100, server → klient)

Svar på LoginRequest.

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| version | byte | 1 | Protokolversion = 6 |
| success | bool | 1 | `01` = login OK |
| error | string | 2 + N | Fejlbesked; tom string ved success |
| playerId | byte | 1 | Dit spiller-id (1–maxPlayers). `0` ved fejl |
| sessionToken | bytes | 16 | **Opakt** token. Gem det og send det uændret i UDP-join. Det skal ALDRIG parses. 16 nul-bytes ved fejl |

Mulige `error`-værdier: `invalid credentials`, `already logged in`, `server full` samt `protocol version N not supported, server runs 6` (derefter lukkes forbindelsen).

### Eksempel: success, playerId 2

Payload (21 bytes):

```
06                                            version = 6
01                                            success = true
00 00                                         error-længde = 0 (tom)
02                                            playerId = 2
A6 E7 7F 68 47 54 A7 47 B0 07 A4 EF 0A D1 61 3A   sessionToken (16 bytes, opakt)
```

Framet: `15 00 00 00 64 ...payload...` (length=21, type=100=0x64)

---

## ServerInfo (type 101, server → klient)

Sendes automatisk én gang, lige efter en succesfuld LoginResponse.

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| version | byte | 1 | Protokolversion = 6 |
| serverVersion | string | 2 + N | Serverens version, fx `0.6.0` |
| tickRate | byte | 1 | Serverens tick rate i Hz (bruges fra UDP-delen) |
| maxPlayers | byte | 1 | Maks. spillere på denne instans (1–99) |
| playersOnline | byte | 1 | Spillere online lige nu (inkl. dig) |
| mapName | string | 2 + N | Navnet på den bane, serveren kører |
| mapHash | uint32 | 4 | Fingeraftryk af den collision-geometri, serveren simulerer imod |

**mapHash er jeres sikkerhedsnet.** I har hentet banen fra `/api/config` (se [Map & Collision](Map-and-Collision)) og regnet et hash ud af den, I indlæste. Passer det ikke med dette tal, ser I en anden bane, end serveren håndhæver – stop der i stedet for at spille videre og undre jer over usynlige vægge.

### Eksempel

Payload (21 bytes):

```
06                    version = 6
05 00                 serverVersion-længde = 5
30 2E 36 2E 30        "0.6.0"
1E                    tickRate = 30
0C                    maxPlayers = 12
01                    playersOnline = 1
04 00                 mapName-længde = 4
4D 61 69 6E           "Main"
E2 78 A5 98           mapHash = 0x98A578E2 (little-endian)
```

Framet: `15 00 00 00 65 ...payload...` (length=21, type=101=0x65)

---

> **Note om password:** Login sendes ukrypteret. Det er en bevidst, pædagogisk beslutning – i M11 (Video 11.3: Hvad Wireshark ser – og hvad TLS skjuler) ser I selv passwordet i Wireshark og lærer, hvorfor rigtige systemer bruger TLS. Brug ALDRIG et password her, som I bruger andre steder.
