# Protocol: UDP Overview

> **Forudsætninger:** [Protocol: Overview](Protocol-Overview), Video 5.1 (Datagrammer), Video 5.2/5.4 (Join og heartbeat), Video 5.5 (LAN discovery)

UDP-kanalen er selve spillet: klienten sender input-pakker, serveren sender snapshots. Alt andet (login, chat, events) kører på TCP.

## Datagram-layout

UDP har rigtige pakkegrænser – ét datagram er én pakke, så der er INGEN længde-framing som på TCP:

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| Type | byte | 1 | Pakketypen, se tabellen |
| Version | byte | 1 | Protokolversion = 6 |
| Felter | – | resten | Pakkens indhold |

## Pakketyper (UDP)

| Type | Navn | Retning | Wiki-side |
|---|---|---|---|
| 0 | Join | klient → server | denne side |
| 1 | Input | klient → server | [Protocol: Input](Protocol-Input) |
| 2 | Heartbeat | klient → server | denne side |
| 3 | DiscoveryRequest | klient → broadcast | denne side (LAN discovery, v6) |
| 100 | Snapshot | server → klient | [Protocol: Snapshot](Protocol-Snapshot) |
| 101 | ShotsFired | server → alle | [Protocol: Combat](Protocol-Combat) – andres skud, ét datagram pr. tick |
| 102 | DiscoveryResponse | server → den spørgende klient | denne side (LAN discovery, v6) |

## Join (type 0)

Binder din UDP-socket til din bruger via session-tokenet fra [LoginResponse](Protocol-Login).

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| type | byte | 1 | = 0 |
| version | byte | 1 | = 6 |
| sessionToken | bytes | 16 | Tokenet fra LoginResponse, uændret |

Datagram i alt: 18 bytes.

**Der findes intet join-svar.** Bekræftelsen er, at snapshots begynder at ankomme. UDP er upålidelig, så: **send Join hvert 0,5 sekund, indtil du modtager dit første snapshot.** Et gentaget Join er harmløst (serveren genkender dig på tokenet) – det bruges også, hvis din klient genstarter og skal "genindtræde" med samme session.

Ugyldigt token afvises med log-årsagen `bad token` (der sendes intet svar).

## Heartbeat (type 2)

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| type | byte | 1 | = 2 |
| version | byte | 1 | = 6 |
| playerId | byte | 1 | Dit spiller-id |

**Serveren tæller ENHVER pakke som et livstegn** – join, input eller heartbeat. Så længe du sender inputs 30 gange i sekundet, behøver du aldrig sende en Heartbeat.

**Men I skal bygge den, og I kommer til at bruge den.** Der er huller i et normalt spil, hvor klienten er i live og ikke har noget at sende:

- spilleren skriver i chatten (tastaturet er optaget, figuren står stille)
- spilleren er død og venter på at respawne (serveren ignorerer alligevel en død spillers bevægelse)
- vinduet har mistet fokus, eller spilleren står i en menu

Alternativet er at sende 30 tomme inputs i sekundet i de situationer. Det virker, men det er 30 pakker i sekundet for at sige "jeg er her endnu" – og det er præcis dét, Heartbeat findes for at undgå.

**Sådan gør referenceklienten det:** den holder øje med, hvornår den sidst sendte NOGET, og sender en Heartbeat, hvis der er gået **1 sekund**. Under spil nulstiller inputtene den timer hele tiden, så tælleren står på 0. Åbner du chatten, begynder den at tikke. Læg den på sin **egen tråd** – ikke i spil-loopet: de situationer, den findes til, er netop dem, hvor spil-loopet ikke kører.

**Timeout:** Har serveren intet hørt på UDP i **5 sekunder**, disconnectes du helt: entity forsvinder fra snapshottet, og alle får et [PlayerLeft](Protocol-Events)-event på TCP. Med ca. 1 sekund mellem heartbeats kan I tabe tre i træk – fire i træk giver omkring 5 sekunders stilhed og en timeout.

## LAN discovery (type 3 og 102) – ny i v6

Find servere på jeres lokalnet uden at kende deres adresse: send én `DiscoveryRequest` som **broadcast** til spilporten (standard 36363), og hver server svarer direkte med en `DiscoveryResponse`. Ingen login, ingen token.

**DiscoveryRequest** – `[type=3][version][nonce:u32]`, 6 bytes:

| Felt | Type | Bytes | Beskrivelse |
|---|---|---|---|
| type | byte | 1 | 3 |
| version | byte | 1 | Jeres protokolversion (6) |
| nonce | uint32 | 4 | Et tilfældigt tal – serveren sender det tilbage, så I kan genkende svarene på JERES søgning |

**DiscoveryResponse** – `[type=102][version][nonce:u32][gamePort:u16][httpPort:u16][playersOnline:byte][maxPlayers:byte][serverName:string][mapName:string]`:

| Felt | Type | Bytes | Beskrivelse |
|---|---|---|---|
| type | byte | 1 | 102 |
| version | byte | 1 | **Serverens** protokolversion – læs den FØR resten |
| nonce | uint32 | 4 | Samme nonce, som I sendte |
| gamePort | ushort | 2 | Port til TCP-login og UDP-join (bag port mapping: den annoncerede port, `--public-port`) |
| httpPort | ushort | 2 | REST-port (til `/api/config`; bag port mapping: den annoncerede port, `--public-http-port`) |
| playersOnline | byte | 1 | Spillere logget ind |
| maxPlayers | byte | 1 | Maks. spillere |
| serverName | string | 2 + N | Instansens navn |
| mapName | string | 2 + N | Banens navn |

Eksempel (server "Alpha", spilport 36363, REST 8080, 0/12 spillere, bane "Main"):

```
03 06 78 56 34 12                                  request, nonce 0x12345678
66 06 78 56 34 12 0B 8E 90 1F 00 0C                response: type, version, nonce, 36363, 8080, 0, 12
05 00 41 6C 70 68 61 04 00 4D 61 69 6E             "Alpha", "Main"
```

Sådan gør I:
1. Opret en UDP-socket, sæt **`EnableBroadcast = true`** (ellers nægter OS'et at sende til en broadcast-adresse), og send requesten til `255.255.255.255:<spilport>`.
2. Har jeres maskine flere netkort (VPN, Hyper-V, WSL, Docker), så send den også til hvert netkorts *directed broadcast* (IP OR NOT netmaske, fx `192.168.1.255`) – Windows sender `255.255.255.255` ud på ét netkort, som systemet selv vælger.
3. Lyt i ca. 2 s. Svarets **afsenderadresse** er den adresse, I joiner på. Samme server kan svare flere gange – fjern dubletter.
4. Er svarets versionsbyte forskellig fra jeres, så vis serveren som inkompatibel og parse ikke resten. Serveren svarer requests fra alle versioner, netop så I kan se den.

Broadcasts stopper ved routeren: discovery finder kun servere på jeres eget netsegment. Servere længere væk finder I med `GET /api/status` ([REST API](REST-API)).

## Serverens tick-loop

- Serveren opdaterer verden **30 gange i sekundet** (tick rate 30 Hz, jf. ServerInfo)
- Indkomne inputs køes op og behandles ved næste tick – **ét input flytter dig præcis ét fast time step** (1/30 s)
- Efter hvert tick sendes et fuldt [snapshot](Protocol-Snapshot) til alle spillere i verden

## Bevægelsesreglen (replikér den i din prediction)

Bevægelsen er **karakter-relativ**: spilleren vender mod aim-punktet, W bevæger MOD det, A/D strafer. Dash-tilstanden (ticksTilbage, cooldown, retning) er en del af simulationstilstanden og står i dit snapshot — seed din replay fra den, præcis som med positionen.

```
# 0) Cooldown tæller ALTID ned
hvis dash.cooldown > 0: dash.cooldown -= 1

# 1) Rå input-akser
frem = 0; højre = 0
hvis W er trykket: frem += 1
hvis S er trykket: frem -= 1
hvis A er trykket: højre -= 1
hvis D er trykket: højre += 1

# 2) Karakter-relativ retning (facing = mod aim-punktet)
hvis (frem, højre) != (0, 0):
    facing = (aimX - x, aimZ - z)
    hvis facing.længde² >= 0.01:                     # dead zone: cursor oven på spilleren
        facing = facing / facing.længde
        # right-vektor = (facing.z, -facing.x)
        retning.x = facing.x * frem + facing.z * højre
        retning.z = facing.z * frem - facing.x * højre
    ellers:
        retning = (højre, frem)                      # fallback: world-akse WASD
    hvis retning.længde² > 1: retning = retning / retning.længde

# 3) Dash-start (Dash-bitten er EDGE-triggered: sæt den kun i ÉT input pr. tastetryk)
hvis Dash-bit og retning != (0,0) og dash.ticksTilbage == 0 og dash.cooldown == 0:
    dash.ticksTilbage = 16; dash.cooldown = 150; dash.retning = retning

# 4) Flyt
hvis dash.ticksTilbage > 0:
    dash.ticksTilbage -= 1
    position += dash.retning * 18.75 * (1/30)        # dash: 10 m over 16 ticks
ellers hvis retning != (0, 0):
    fart = 6.0                                        # run (standard)
    hvis Walk-bit: fart = 3.0                         # Ctrl
    ellers hvis Sprint-bit og W og ikke S: fart = 9.0 # Shift, kun fremad
    position += retning * fart * (1/30)
```

Konstanter: **walk 3 / run 6 / sprint 9 m/s**, dash **10 m over 16 ticks (18,75 m/s), cooldown 150 ticks (5 s) fra dash-START**, tick **1/30 s**. Husk determinisme-regel 5 ([Map & Collision](Map-and-Collision)): alle kædede float-udtryk brydes op med eksplicitte `(float)`-casts.

Efter bevægelses-steppet køres **collision-reglen** (clamp mod bounds + push-out af vægge i fast rækkefølge) – den og banegeometrien står ordret på [Protocol: Map & Collision](Map-and-Collision). Jeres prediction skal køre BEGGE dele pr. input.
