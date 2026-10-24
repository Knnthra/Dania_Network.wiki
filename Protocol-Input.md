# Protocol: Input

> **Forudsætninger:** [Protocol: UDP Overview](Protocol-UDP-Overview), Video 1.5 (Bit flags), Video 6.1 (Don't trust the client), Video 6.5 (Forudsig, og ret ind)

Klienten sender ét input-pakke pr. klient-tick (30 Hz) – **input, aldrig position** (Video 6.1). Hver input-pakke tæller også som livstegn, så under spil holder de dig forbundet helt af sig selv; har du ikke noget at sende, overtager [Heartbeat](Protocol-UDP-Overview).

## Input (type 1, klient → server)

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| type | byte | 1 | = 1 |
| version | byte | 1 | = 6 |
| playerId | byte | 1 | Dit spiller-id fra LoginResponse |
| inputIndex | uint32 | 4 | Din tæller: +1 pr. pakke, start ved 1. Nøglen til reconciliation |
| tick | uint32 | 4 | Dit bedste bud på serverens aktuelle tick (seneste snapshots serverTick). Bruges til lag compensation |
| movement | byte | 1 | Bit flags: W=1, A=2, S=4, D=8, Walk=16 (Ctrl), Sprint=32 (Shift), Dash=64 (Space, edge-triggered — sæt den kun i ÉT input pr. tastetryk) |
| aimX | float | 4 | Aim point (world-space, XZ-planet) – fra din cursor-raycast |
| aimZ | float | 4 | |
| buttons | byte | 1 | Bit flags: Fire=1, SwitchWeapon=2, Respawn=4 |
| weaponId | byte | 1 | Våbnet der skiftes til; kun aflæst når SwitchWeapon-bitten er sat |

Datagram i alt: 22 bytes.

Movement-bitfeltet er præcis WASD-eksemplet fra Video 1.5: én byte i stedet for fire bools — og med Walk/Sprint/Dash er der stadig én bit i reserve. Bevægelsen er karakter-relativ (W = mod aim-punktet); selve reglen står på [Protocol: UDP Overview](Protocol-UDP-Overview).

### Eksempel: spiller 1 holder W+D nede (input nr. 42)

```
01                    type = 1 (Input)
06                    version = 6
01                    playerId = 1
2A 00 00 00           inputIndex = 42
8C 00 00 00           tick = 140
09                    movement = 0b0000_1001 = W | D
00 00 00 00           aimX = 0.0
00 00 00 00           aimZ = 0.0
00                    buttons = ingen
00                    weaponId = 0
```

## Regler og afvisninger

- Send fra **den samme socket**, du sendte Join fra – serveren genkender dig på dit UDP-endpoint. Fra et ukendt endpoint afvises pakken (`unknown endpoint`)
- `playerId`, der ikke matcher endpointets spiller, afvises (`bad player id N`)
- Ét input er ét tick værd, og serveren bruger i gennemsnit højst ét input pr. tick: et **budget** pr. spiller, +1 pr. tick og −1 pr. brugt input, højst 4 gemte pladser. Et input, der kommer et tick for sent, indhentes; flere inputs end ticks bliver aldrig brugt – at spamme inputs gør dig altså IKKE hurtigere (60 inputs/s løber 6 m/s, ikke 12)
- Inputs bruges i **indeks-rækkefølge**, uanset hvilken rækkefølge de ankommer i. Mangler det næste indeks, venter serveren op til 3 ticks på det og springer det så over. Højst 8 inputs venter pr. spiller; resten droppes (`input queue full`). Et input med et indeks, serveren allerede har brugt eller har i kø, droppes (`stale input N`). Uden `--verbose` logges et droppet input højst én gang i sekundet pr. spiller, med antallet siden sidst
- Fire-knappen (skud, respawn ved død) er beskrevet på [Protocol: Combat & Weapons](Protocol-Combat). Sæt `tick`-feltet til dit senest modtagne snapshots `serverTick` – det er dét tick, dit skud lag-kompenseres til

## Våbenskift (SwitchWeapon-bitten)

- Sæt SwitchWeapon-bitten i `buttons` og det ønskede våben-id i `weaponId` i ÉT input – ikke i alle inputs, mens knappen holdes nede
- Serveren er autoritativ: skiftet sker kun, hvis våbnets bit er sat i dit `ownedWeapons`-bitfield (se [Protocol: Snapshot](Protocol-Snapshot)). Ukendte id'er og ikke-ejede våben ignoreres (serverlog: `unknown weapon N` / `weapon <navn> not owned`, fx `weapon Ak47 not owned`)
- Bekræftelsen er `activeWeapon`-feltet i dit næste snapshot – opdatér din våben-UI derfra, ikke fra dit eget input (samme princip som bevægelse: klienten foreslår, serveren bestemmer)

## inputIndex og reconciliation (Video 6.5)

Serveren husker det nyeste inputIndex, den har behandlet for dig, og skriver det i DIT snapshot som `lastProcessedInputIndex`. Din prediction skal:

1. Gemme alle afsendte inputs i en liste
2. Ved snapshot: smid alle inputs ≤ `lastProcessedInputIndex` væk
3. Sæt din position til snapshottets autoritative position
4. Genafspil de resterende (ubekræftede) inputs oven på den

Uden trin 3-4 hopper din spiller tilbage ved hvert snapshot, så snart der er latency.
