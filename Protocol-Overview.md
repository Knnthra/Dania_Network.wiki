# Protocol: Overview

> **Forudsætninger:** Video 2.1 (BinaryWriter), Video 2.3 (Endianness), Video 2.4 (strings), Video 4.2 (Beskeder på en strøm)

## De tre kanaler

| Kanal | Formål |
|---|---|
| REST | Kontooprettelse, leaderboard, serverstatus og config (bane og våbentabel, hentes før join) |
| TCP | Login (→ session token), chat, vigtige events: død/kill feed, pickup taget, joined/left, server-info |
| UDP | Input-pakker (klient→server), snapshots (server→alle) |

**Session-flow:** REST-konto → TCP-login → login-svaret indeholder et session token → klienten sender tokenet i UDP-join → serveren binder UDP-endpointet til brugeren.

## Byte-konventioner (gælder ALT i protokollen)

- **Endianness: little-endian.** Alle tal på flere bytes sendes med mindst betydende byte først. Det matcher C#'s `BinaryWriter`/`BinaryReader` og `BitConverter` direkte – du skal altså ikke konvertere noget, hvis du bruger dem.
- **Versionsfelt:** Første byte i enhver payload er protokolversionen. Den er `6`. Serveren afviser andre versioner med log-årsagen `bad version N`. Sender I en `LoginRequest` med forkert version, svarer serveren med et `LoginResponse` med fejlen *"protocol version N not supported, server runs 6"* og lukker forbindelsen – så I får at vide, hvad der er galt, i stedet for at vente forgæves
- **Strings:** `[længde i bytes : ushort (2 bytes)] [UTF-8 bytes]`. Længden tæller **bytes, ikke tegn** – `æ` fylder fx 2 bytes i UTF-8. Bemærk: dette er IKKE det format, `BinaryWriter.Write(string)` bruger (den har et variabelt længde-prefix) – skriv længden selv som ushort og brug `Encoding.UTF8.GetBytes`. Maks. 1024 bytes (ellers `string too long N`).
- **Bool:** 1 byte, `00` = false, `01` = true.

## TCP-framing

TCP er en stream – beskederne skal selv adskilles (Video 4.2). Hver besked er pakket sådan:

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| Length | int32 | 4 bytes | Payloadens længde i bytes. Tæller IKKE type-byten med |
| Type | byte | 1 byte | Besked-typen, se tabellen nedenfor |
| Payload | – | Length bytes | Beskedens indhold. Første byte er altid protokolversionen |

Modtag-algoritmen: læs 4 bytes → det er længden L → læs 1 byte → det er typen → læs præcis L bytes → det er payloaden. **OBS:** ét `stream.Read`-kald kan returnere færre bytes end ønsket – du SKAL læse i en løkke, til du har alle bytes.

## UDP-pakker

UDP har rigtige pakkegrænser, så dér er ingen længde-framing – layoutet er `[type:byte] [version:byte] [felter]`. Se [Protocol: UDP Overview](Protocol-UDP-Overview) for pakketyperne (Join, Input, Heartbeat, Snapshot, ShotsFired, DiscoveryRequest/-Response).

## Besked-typer (TCP)

Konvention: 0–99 er klient→server, 100–199 er server→klient (samme konvention på UDP).

| Type | Navn | Retning | Wiki-side |
|---|---|---|---|
| 0 | LoginRequest | klient → server | [Protocol: Login](Protocol-Login) |
| 1 | ChatSend | klient → server | [Protocol: Chat](Protocol-Chat) |
| 100 | LoginResponse | server → klient | [Protocol: Login](Protocol-Login) |
| 101 | ServerInfo | server → klient | [Protocol: Login](Protocol-Login) |
| 102 | ChatBroadcast | server → alle | [Protocol: Chat](Protocol-Chat) |
| 103 | PlayerJoined | server → alle | [Protocol: Events](Protocol-Events) |
| 104 | PlayerLeft | server → alle | [Protocol: Events](Protocol-Events) |
| 105 | PlayerDied | server → alle | [Protocol: Combat & Weapons](Protocol-Combat) |
| 106 | PickupTaken | server → alle | [Protocol: Pickups](Protocol-Pickups) |
| 107 | RocketExploded | server → alle | [Protocol: Combat & Weapons](Protocol-Combat) |
| 108 | PlayerDamaged | server → alle | [Protocol: Combat & Weapons](Protocol-Combat) |

## Afvisninger

Serveren logger hver afvist besked med en årsag. De vigtigste:

| Log-årsag | Betyder | Konsekvens |
|---|---|---|
| `invalid length N` | Length-preflikset er negativt eller urealistisk stort – streamen er ude af sync | Forbindelsen lukkes |
| `connection closed mid-message` | Forbindelsen røg midt i en besked | Forbindelsen lukkes |
| `unknown type N` | Ukendt besked-type | Beskeden ignoreres, forbindelsen består |
| `bad version N` | Forkert protokolversion i payloaden | Beskeden ignoreres. Er det en `LoginRequest`, svarer serveren med en fejl og lukker forbindelsen |
| `malformed payload` | Payloaden er kortere end felterne kræver | Beskeden ignoreres |
| `payload truncated` | En streng er længere end resten af payloaden | Beskeden ignoreres |
| `string too long N` | En streng er over 1024 bytes | Beskeden ignoreres |
| `not authenticated` | Chat sendt før login | Beskeden ignoreres |
