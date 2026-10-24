# Getting Started

> **Forudsætninger:** Video 12.1 (VM og container), Video 12.2 (Serveren i et image)

## Kør serveren lokalt med Docker

```
docker run -p 36363:36363/tcp -p 36363:36363/udp -p 8080:8080/tcp knockknock-arena
```

- Port **36363** bruges til BÅDE TCP (login/chat/events) og UDP (input/snapshots) – samme portnummer, to protokoller
- Port **8080** er REST API'et (kontooprettelse, leaderboard, status)
- Vil du beholde konti mellem genstarter: tilføj `-v kka-data:/data`
- Verbose pakke-log (dit vigtigste fejlsøgningsværktøj): tilføj `-e KKARENA_VERBOSE=1`

Alternativt fra kildekoden: `dotnet run --project src/KnockKnockArena.Server -- --verbose`

> **Hvorfor 36363 og ikke Steams 27015?** Apples baggrundstjeneste (AppleMobileDeviceService, som også følger med iTunes og Elgato Stream Deck) lytter på `127.0.0.1:27015` og "stjæler" localhost-forbindelser til den port: forbindelsen lukkes med det samme, selvom serveren kører. Derfor bruger KnockKnock **36363**, som hverken IANA, Steam eller Apple bruger.

## Konfiguration

| Env-var | Arg | Default | Beskrivelse |
|---|---|---|---|
| `KKARENA_PORT` | `--port` | 36363 | Spil-port (TCP + UDP) |
| `KKARENA_HTTP_PORT` | `--http-port` | 8080 | REST API |
| `KKARENA_MAX_PLAYERS` | `--max-players` | 12 | Maks. spillere (højst 99 – en højere værdi clampes til 99) |
| `KKARENA_DATA_DIR` | `--data-dir` | data | Mappe til accounts.json; relative stier til bane-, våben- og pickupfil findes også her (Docker: `/data`) |
| `KKARENA_MAP` | `--map` | arena.json | Banefilen |
| `KKARENA_WEAPONS` | `--weapons` | weapons.json | Våbentabellen |
| `KKARENA_PICKUPS` | `--pickups` | pickups.json | Pickup-tabellen |
| `KKARENA_NAME` | `--name` | maskinnavnet | Instansens navn i LAN discovery og server browser |
| `KKARENA_PUBLIC_PORT` | `--public-port` | spilporten | Den spilport, instansen annoncerer (i `/api/status` og discovery), når den står bag port mapping, fx `-p 36395:36363` → `36395` |
| `KKARENA_PUBLIC_HTTP_PORT` | `--public-http-port` | REST-porten | Den REST-port, instansen annoncerer bag port mapping |
| `KKARENA_VERBOSE` | `--verbose` | off | Log hver modtaget pakke med evt. afvisningsårsag |
| – | `--dev-accounts` | off | Opret tre udviklingskonti i en ny accounts.json (bevidst uden miljøvariabel, så en delt server aldrig får den ved et uheld) |

## Forbindelses-flowet (det skal jeres klient igennem)

1. **REST:** Opret en konto – `POST /api/accounts` (se [REST API](REST-API)). Gøres én gang
2. **TCP:** Forbind til port 36363 og send [LoginRequest](Protocol-Login). Svaret indeholder jeres **session token**
3. **UDP:** Send [Join](Protocol-UDP-Overview) med tokenet til port 36363, indtil snapshots begynder at ankomme
4. Send [inputs](Protocol-Input), modtag [snapshots](Protocol-Snapshot) – I er i gang

På den centrale server (adresse udleveres på Moodle) kører hovedarenaen på port 36363 (TCP og UDP) med REST på 8080, testarenaen på 36364/8081. Det er standardportene, så klienten virker uden at ændre portfelterne.

## Testbrugere

En lokal udviklingsserver startet med `--dev-accounts` opretter tre udviklingskonti i en ny `accounts.json`: `alice`/`password1`, `bob`/`password2`, `test`/`test`. Brug dem til de første eksperimenter – og opret jeres egen konto via REST, når I når dertil. Den centrale server har dem **ikke** (ellers kunne alle logge ind som `test`): dér opretter I jeres egen konto.

**OBS:** Login sendes ukrypteret (det ser I selv i Wireshark i M11, Video 11.3). Brug ALDRIG et password, I bruger andre steder.
