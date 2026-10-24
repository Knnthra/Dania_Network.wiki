# KnockKnock Arena – Serverdokumentation

Velkommen til protokoldokumentationen for KnockKnock Arena-serveren. Det er denne wiki, I implementerer jeres Unity-klient op imod – præcis som man arbejder mod en tredjeparts API i industrien.

## Status

| Del | Status |
|---|---|
| TCP: login, chat, events | ✅ Implementeret |
| UDP: join, input, snapshots, heartbeat/timeout | ✅ Implementeret |
| Bane + collision (bitperfekt replikérbar regel) | ✅ Implementeret (kursets bane "Main" / Møllen) |
| Skud: hitscan m. spread, melee, lag compensation, død/respawn, kill feed | ✅ Implementeret |
| Raket (projektil m. splash) og pickups | ✅ Implementeret |
| REST: kontooprettelse, leaderboard, status, config (bane og våbentabel) | ✅ Implementeret |
| Docker-image | ✅ Dockerfile klar (image publiceres inden kursusstart) |

**Protokolversion: 6 (frosset til kurset – ændringer sker kun ved at bumpe versionen og tilføje nye pakketyper)**

## Sider

- [Getting Started](Getting-Started) – kør serveren, forbindelses-flowet, testbrugere. **Start her.**
- [REST API](REST-API) – kontooprettelse, leaderboard, status, config (bane og våbentabel)
- [Protocol: Overview](Protocol-Overview) – de tre kanaler, framing, endianness, datatyper. **Læs denne før protokolsiderne.**
- [Protocol: Login](Protocol-Login) – LoginRequest, LoginResponse, ServerInfo
- [Protocol: Chat](Protocol-Chat) – ChatSend, ChatBroadcast
- [Protocol: Events](Protocol-Events) – PlayerJoined, PlayerLeft
- [Protocol: UDP Overview](Protocol-UDP-Overview) – datagram-layout, join-flow, heartbeat/timeout, bevægelsesreglen
- [Protocol: Input](Protocol-Input) – input-pakken og reconciliation
- [Protocol: Snapshot](Protocol-Snapshot) – snapshottet og entity-listen
- [Protocol: Map & Collision](Map-and-Collision) – banegeometrien og collision-reglen (kritisk for prediction!)
- [Protocol: Combat & Weapons](Protocol-Combat) – våbentabellen, spread, lag compensation, raketten, død/respawn, kill feed
- [Protocol: Pickups](Protocol-Pickups) – placeringer, respawn-timere, PickupTaken-eventen
- [Extending the server](Extending-the-Server) – projektperioden: data- og kodeudvidelser, versionsreglen og tjeklisten

## Brugere

Den centrale server: adressen står på Moodle; hovedarenaen på port 36363 (TCP og UDP) med REST på 8080, testarenaen på 36364/8081.

Opret jeres egen konto via [REST API'et](REST-API). Til de første eksperimenter på jeres egen maskine opretter en lokal server startet med `--dev-accounts` desuden tre udviklingskonti (den centrale server har dem ikke):

| Username | Password |
|---|---|
| `alice` | `password1` |
| `bob` | `password2` |
| `test` | `test` |

## Fejlsøgning

Afviste pakker logges altid med årsag (fx `invalid length`, `unknown type 77`, `bad version 2`, `not authenticated`). Startes serveren med `--verbose` (eller `KKARENA_VERBOSE=1`), logges desuden hver modtaget pakke. Får din klient ingen svar, så spørg underviseren om at se serverloggen – eller kør serveren selv lokalt med `--verbose`.
