# REST API

> **Forudsætninger:** Video 10.1–10.3 (REST, HTTP verbs, HttpClient i C# og Unity)

Base-URL: `http://<server>:8080`. Alt er JSON med **camelCase** felter. Ingen authentication på REST-endpoints.

## POST /api/accounts – opret konto

Request body:

```json
{ "username": "knud", "password": "hunter22" }
```

Regler: username 3–16 tegn (bogstaver, tal, underscore), password 4–64 tegn. Passwordet hashes server-side (PBKDF2 med salt, M11 Video 11.1 – Video 11.3 forklarer, hvorfor klienten IKKE hasher). Brugernavne er unikke uden hensyn til store og små bogstaver (`Knud` og `knud` er samme konto).

Svar:

| Status | Betydning | Body |
|---|---|---|
| 201 Created | Kontoen er oprettet | `{ "username": "knud" }` |
| 400 Bad Request | Ugyldigt username/password | `{ "error": "username must be 3-16 characters: letters, digits, underscore" }` eller `{ "error": "password must be 4-64 characters" }` |
| 409 Conflict | Brugernavnet er taget | `{ "error": "username already taken" }` |

Prøv selv (PowerShell):

```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:8080/api/accounts `
  -ContentType "application/json" -Body '{"username":"knud","password":"hunter22"}'
```

## GET /api/leaderboard – K/D-leaderboard

Top 50 sorteret efter K/D (frags divideret med deaths, hvor deaths tæller mindst 1), derefter frags. Session-scores lægges på kontoen, når spilleren forlader serveren – også ved UDP-timeout, og når serveren lukkes pænt med Ctrl+C eller SIGTERM.

```json
[
  { "username": "alice", "frags": 42, "deaths": 17, "kd": 2.47 },
  { "username": "bob",   "frags": 10, "deaths": 12, "kd": 0.83 }
]
```

## GET /api/status – serverstatus

```json
{
  "serverName": "Alpha",
  "version": "0.6.0",
  "protocolVersion": 6,
  "uptimeSeconds": 3600,
  "playersOnline": 3,
  "playersInGame": 2,
  "maxPlayers": 12,
  "gamePort": 36363,
  "httpPort": 8080,
  "tickRate": 30,
  "mapName": "Main",
  "mapHash": "0x98A578E2"
}
```

`playersOnline` = logget ind på TCP; `playersInGame` = joinet via UDP og i snapshottet. `serverName`, `gamePort` og `httpPort` er det, en **server browser** skal bruge: spørg en liste af `host:httpPort` om `/api/status`, vis navn, spillere og bane, og join på `host:gamePort`. Står serveren bag port mapping (Docker), er `gamePort`/`httpPort` de porte, den er startet med at annoncere (`KKARENA_PUBLIC_PORT`/`KKARENA_PUBLIC_HTTP_PORT`). Det er sådan, I finder servere uden for jeres LAN – broadcast-discovery ([Protocol: UDP Overview](Protocol-UDP-Overview)) stopper ved routeren.

## GET /api/config – bane og våbentabel

**Det her skal I kalde, før I joiner.** Serveren har hverken banen eller våbentabellen kompileret ind – begge dele er filer, den blev startet med, og det her er måden at få fat i dem på.

```json
{
  "protocolVersion": 6,
  "tickRate": 30,
  "mapName": "Main",
  "mapHash": "0x98A578E2",
  "arena": "{ \"name\": \"Main\", ... }",
  "weapons": "{ \"weapons\": [ ... ] }"
}
```

`arena` og `weapons` er filernes **rå tekst**, ikke en omkodet udgave af dem. Det er med vilje: alt, serveren pakker om på vejen ud, er en chance for, at I ender med andre tal end den – og andre tal betyder ødelagt prediction.

- **`arena`** – parsér den og byg jeres collision-geometri. Formatet og reglerne står i [Map & Collision](Map-and-Collision)
- **`mapHash`** – regn selv hash'et ud af den bane, I indlæste, og sammenlign. Det samme tal kommer igen i [ServerInfo](Protocol-Login) over TCP
- **`weapons`** – våbentabellen, som I bruger til crosshair og action bar. Se [Protocol: Combat](Protocol-Combat). Serverens kopi er den, der afgør skade

De to dokumenter ligger også for sig selv, hvis I bare vil kigge:

```
GET /api/config/arena
GET /api/config/weapons
```

## Kald fra C#/Unity

```csharp
using System.Net.Http;
using System.Text;

HttpClient http = new HttpClient();

// Create account
var body = new StringContent(
    "{\"username\":\"knud\",\"password\":\"hunter22\"}",
    Encoding.UTF8, "application/json");
HttpResponseMessage response = await http.PostAsync("http://localhost:8080/api/accounts", body);

// Leaderboard
string json = await http.GetStringAsync("http://localhost:8080/api/leaderboard");
```

I Unity: `await` virker i async-metoder; alternativt brug `UnityWebRequest` (Video 10.2 viser den, når klienten henter config).
