# Protocol: Map & Collision

> **Forudsætninger:** [Protocol: UDP Overview](Protocol-UDP-Overview), Video 6.5 (Forudsig, og ret ind), Video 6.6 (Samme bits overalt)

Jeres prediction skal replikere serverens bevægelse **bitperfekt** – ellers ser I småryk, hver gang I bevæger jer langs en væg. Denne side er den autoritative beskrivelse af **collision-reglen**. Selve banen står ikke her: den er data, som I henter fra serveren.

**Valideret på fire runtimes.** Kursets bane indlæst, 2000 ticks bevægelse (gang, løb, sprint, dash) og en tur ind i alle fire sider af hver væg kørt igennem på **.NET 10** (serveren, både Windows og Linux/Docker), **Unity Mono** (editoren) og **IL2CPP** (et standalone build, altså den delte kode oversat til C++). Alle floats udskrevet som rå bits: **byte-identisk output på alle fire.** Testen ligger i den delte kode (`SimulationDigest`), så I kan køre den selv: `dotnet run --project src/KnockKnockArena.TestClient -- --dump-bits arena.json out.txt` på .NET, menuen *KnockKnock → Validate: dump map + simulation bits* i Unity, eller `-dump-bits out.txt` på et build – og sammenligne filerne.

## Banen er data – hent den med config-opslaget

Banen ligger i en **arena.json**, som serveren startes med (`--map`). I henter den ved join:

```
GET http://<host>:8080/api/config
```

Svaret indeholder feltet `arena` med filens **rå tekst** (plus `weapons`, `mapName`, `mapHash`, `tickRate` og `protocolVersion`). Vil I bare kigge på den, ligger den også for sig selv på `GET /api/config/arena`.

Formatet:

```json
{
  "name": "dev-arena-v1",
  "bounds": { "minX": 130.0, "maxX": 234.0, "minZ": 150.0, "maxZ": 254.0 },
  "groundY": 26.0,
  "walls": [
    { "minX": 174.0, "minZ": 205.997, "maxX": 178.0, "maxZ": 209.997 }
  ],
  "spawnPoints": [ { "x": 140.0, "z": 244.0 } ],
  "pickups": [ { "type": "Ak47Weapon", "x": 140.0, "z": 200.0 } ]
}
```

| Felt | Betydning |
|---|---|
| `bounds` | Det spilbare rektangel. Spilleren klemmes ind i det, som første skridt i push-out |
| `groundY` | Gulvets højde i verden. **Kun til jeres rendering** – serveren simulerer ren XZ og har ingen højde i protokollen |
| `walls` | AABB'er på XZ-planet, i **FAST rækkefølge**. Rækkefølgen er en del af reglen: push-out itererer dem i præcis den rækkefølge, de står i filen |
| `spawnPoints` | Spawn-positioner. Spiller-id N starter på indeks (N-1) % antal |
| `pickups` | Pickup-placeringer. **Pickup-id = indeks her**, og entity-id i snapshottet = 100 + indeks |
| `hash` | Fingeraftryk af banen, se nedenfor. Valgfrit – men står det der, skal det passe, ellers afviser parseren filen med `map hash mismatch` (slet linjen, hvis I retter i banen) |

Eksemplet ovenfor er formatet, ikke kursets bane. Kursets bane (designnavnet "Møllen") hedder `Main` i filen og i `mapName`: 144 × 144 m, 128 vægge (én pr. kasse), 12 spawn points og 13 pickups – hent den med config-opslaget som alle andre.

Vil I lave jeres egen bane, så skriv filen og start serveren med den – ingen genoversættelse af noget som helst.

### Bane-hash: sådan opdager I, at I ser en anden bane end serveren

`mapHash` står både i config-svaret og i [ServerInfo](Protocol-Login) over TCP. Det er et FNV-1a-hash, ikke over filens tekst, men over **de parsede float-bits** – bounds, groundY, spillerens halve bredde (1,15), og derefter hver væg, hvert spawn point og hver pickup i rækkefølge, med antal foran hver liste.

Præcis rækkefølge (sådan som den delte kode, `ArenaMapData.ComputeHash`, gør det):

1. Start med offset `2166136261`. Hvert tal blandes ind som 4 bytes little-endian (mindst betydende byte først): for hver byte `hash ^= byte; hash *= 16777619` (uint32, overløb er meningen). En float blandes ind som sine rå bits (`BitConverter.GetBytes`)
2. `bounds.minX`, `bounds.maxX`, `bounds.minZ`, `bounds.maxZ`, så `groundY`, så spillerens halve bredde `1.15`
3. Antal vægge (uint32), og for hver væg: `minX`, `minZ`, `maxX`, `maxZ`
4. Antal spawn points (uint32), og for hvert: `x`, `z`
5. Antal pickups (uint32), og for hver: `type` (enum-værdien som uint32, se [Pickups](Protocol-Pickups)), `x`, `z`

Hvorfor over bittene og ikke over teksten? Fordi det er dét, der fanger den lumske fejl. Hvis jeres klient og serveren læser den samme fil, men laver forskellige floats ud af den, er teksten ens og bittene forskellige – og jeres prediction er stille og roligt forkert. Hash'er I bittene, får I en hash, der ikke passer, og I ved det ved join i stedet for ved den første væg.

Regn hash'et ud, når I har indlæst banen, og sammenlign med `mapHash`. Passer de ikke, så spil ikke videre: enten kører I en anden bane, eller også læser I den anderledes.

## Spillerens collision-form

Spilleren kolliderer som en **akse-justeret kvadrat på 2,3×2,3 m** (halv bredde 1,15 m — figurens kropsbredde; hænderne tæller ikke med, lemmer må gerne klippe ind i vægge). Reglen "push-out ad korteste akse" kan ikke defineres entydigt for en cirkel ved hjørner, så formen er bevidst forenklet, for at reglen kan replikeres 1:1.

## Collision-reglen (replikér ORDRET)

Kør efter HVERT bevægelses-step (dvs. pr. input):

```
half = 1.15

# 1) Clamp mod arena bounds fra banefilen (indrykket med half)
hvis x < bounds.minX + half: x = bounds.minX + half
hvis x > bounds.maxX - half: x = bounds.maxX - half
hvis z < bounds.minZ + half: z = bounds.minZ + half
hvis z > bounds.maxZ - half: z = bounds.maxZ - half

# 2) Push-out af hver væg, i tabellens rækkefølge (0, 1, 2, ...)
for hver væg i vægtabellen:
    # Udvid væggen med spillerens halve bredde (Minkowski-sum);
    # spilleren er derefter et PUNKT mod den udvidede boks
    minX = væg.minX - half;  maxX = væg.maxX + half
    minZ = væg.minZ - half;  maxZ = væg.maxZ + half

    # STRENGT større/mindre end: står man PRÆCIS på fladen, er man udenfor
    hvis ikke (x > minX og x < maxX og z > minZ og z < maxZ): fortsæt til næste væg

    # Afstand til hver af de fire flader; mindste skub vinder.
    # Ved lighed vinder den FØRSTE i rækkefølgen: vest, øst, syd, nord
    pushVest = x - minX
    pushØst  = maxX - x
    pushSyd  = z - minZ
    pushNord = maxZ - z

    mindste = pushVest; flade = VEST
    hvis pushØst  < mindste: mindste = pushØst;  flade = ØST
    hvis pushSyd  < mindste: mindste = pushSyd;  flade = SYD
    hvis pushNord < mindste: mindste = pushNord; flade = NORD

    hvis flade == VEST: x = minX
    hvis flade == ØST:  x = maxX
    hvis flade == SYD:  z = minZ
    hvis flade == NORD: z = maxZ
```

Bevægelses-steppet FØR collision står på [Protocol: UDP Overview](Protocol-UDP-Overview) (retning, normalisering, 6 m/s · 1/30 s).

## Determinisme-reglerne (derfor virker bitperfekt replikering)

1. **Samme operationer i samme rækkefølge.** Brug almindelig float-matematik (`+ - * /`, `Mathf.Sqrt`/`Math.Sqrt` på float) i præcis rækkefølgen ovenfor. IEEE 754 garanterer så samme bits på begge sider
2. **Bliv i float.** Regn ikke "mere præcist" i double undervejs – anden afrunding, andre bits
3. **Strengt `>` og `<` i overlap-testen.** Står spilleren præcis på en udvidet vægflade, tæller det som UDENFOR – det er det, der gør, at man kan glide langs en væg
4. **Genimplementér ikke frit.** Følg pseudokoden linje for linje. "Ækvivalent" matematik med andre mellemresultater giver andre bits – og småryk ved vægge
5. **Tving afrunding pr. operation i kædede udtryk.** .NET-runtimes MÅ holde mellemresultater i højere præcision (Unitys Mono gør det!), så bevægelses-steppets gange/divisioner skal wrappes i eksplicitte `(float)`-casts: `x = (float)(x + (float)((float)(retningX * 6.0f) * deltaTime))` osv. Uden dem får I sjældne 1-ulp-afvigelser ved væg-glid (målt: 9 pr. ~1800 snapshots). Enkeltoperationer gemt i lokale variable er sikre – det er KÆDERNE, der skal brydes op
