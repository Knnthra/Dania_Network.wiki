# Protocol: Combat & Weapons

> **Forudsætninger:** [Protocol: Input](Protocol-Input), [Protocol: Snapshot](Protocol-Snapshot), Video 8.4 (Serveren spoler tilbage til det, skytten så)

Al hit detection er server-side. Klienten sender KUN sit input (fire-bit + aim point) – serveren afgør, om der rammes. Klientens mundingsild/lyd/tracer er ren kosmetik ("favor the shooter"-visuals, Video 8.4).

## Våbentabellen

Tabellen er **data**, ikke konstanter i koden: den ligger i en `weapons.json`, som serveren startes med (`--weapons`), og I henter den med [config-opslaget](REST-API) på `GET /api/config` (feltet `weapons`, eller `GET /api/config/weapons` for sig selv). Vil I tune et våben, retter I filen og genstarter serveren.

I bruger tabellen til crosshair og action bar. **Serverens kopi er den, der afgør skade** – jeres er kun til at tegne med.

```json
{ "id": "Glock", "melee": false, "damage": 10, "cooldownSeconds": 0.35, "priority": 1,
  "baseSpreadDeg": 1.0, "spreadPerShotDeg": 0.8, "maxSpreadDeg": 4.0,
  "spreadRecoveryDegPerSec": 6.0 }
```

Melee-våben har i stedet `meleeRangeMeters` og `meleeArcDeg` og udelader spread-felterne. Rækkefølgen i filen skal følge WeaponId (Punch, Glock, Ak47, RocketLauncher), og hvert element skal være navngivet – ellers afviser serveren filen ved opstart i stedet for at bytte om på våbnene.

Den bane, kurset kører med:

| Id | Våben | Type | Damage | Cooldown | Prio | baseSpread | spreadPerShot | maxSpread | recovery | Range/arc |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Punch | Melee | 5 | 0,6 s | 0 | – | – | – | – | 1,8 m / 90° |
| 1 | Glock | Hitscan | 10 | 0,35 s | 1 | 1,0° | 0,8° | 4,0° | 6°/s | ∞ |
| 2 | AK47 | Hitscan | 12 | 0,15 s | 2 | 1,5° | 1,2° | 10,0° | 4°/s | ∞ |
| 3 | Rocket launcher | Projektil | 100 direkte / 60 splash | 1,2 s | 3 | – | – | – | – | Se raket-afsnittet |

**Opsamling af våben:** samler du et våben op, du IKKE har, får du det — og trækker det med det samme, hvis dets Prio er højere end det, du står med (ellers lægges det i arsenalet, og du skifter selv). Samler du et våben op, du allerede har, får du kun ammo, og dit aktive våben røres ikke. Prio afgør KUN hvad du skifter til — aldrig hvad et våben gør.

Ammo: pulje pr. skydevåben, ingen reload. Glock starter med 24 skud; melee er frit. Ammo for dit AKTIVE våben står i snapshottet.

## Sådan affyres et skud

1. Sæt Fire-bitten i `buttons` og send dit aktuelle aim point i samme input
2. Full-auto: hold Fire-bitten sat i hvert input – serverens cooldown bestemmer skudtakten. Semi-auto (Glock) er klient-adfærd: send kun Fire ved klik
3. Serveren udleder selv skudretningen: spillerens position → aim point (raketten: **mundingen** → aim point, se raket-afsnittet). **Skydevåben: aim points nærmere end 2 m afvises** (dead zone – retningen bliver meningsløs, når cursoren står oven på din egen figur). Verbose-log: `behind check failed (aim point in dead zone)`. **Melee (punch) er undtaget:** sigt direkte PÅ din modstander, også på klos hold. Kun et aim point oven på din egen position (under 0,1 m væk) afvises – verbose-log `melee aim point on own position`
4. **Giv de ANDRE spilleres modeller colliders, så jeres cursor-raycast lander PÅ dem.** Uden collider går strålen igennem figuren og rammer jorden BAGVED – og med et vinklet kamera ligger det punkt flere meter forbi spilleren i XZ. Sigter I på siden af et hoved, går skuddet så forbi serverens 2,3 m-boks, selvom crosshairet står midt på modellen: forfra opsluges fejlen af skudlinjen, fra siden misser I. (Samme 2½D-fælde som med kasserne – spillerens verden er 3D, aim-punktet er 2D.) Jeres EGEN model skal IKKE have collider: cursoren ville lande på jeres eget hoved, og et aim point på jer selv er inde i dead zone
5. Skud uden ammo ignoreres (verbose-log: `no ammo`)

## Spread (server-authoritative bloom)

Serveren ejer spread-tilstanden og ruller det tilfældige udsving pr. skud – klienten KAN ikke påvirke det. Modellen (spejl den deterministisk til dit crosshair):

```
bloom starter på 0 (nulstilles ved våbenskift og respawn)
aktuel spread = baseSpread + bloom
pr. skud:  bloom = min(bloom + spreadPerShot, maxSpread - baseSpread)
pr. tick:  bloom = max(0, bloom - recovery * (1/30))
```

Skuddets retning drejes ±(aktuel spread) grader, uniformt tilfældigt, VALGT AF SERVEREN. Dit crosshair skal kun vise størrelsen (base + bloom) – klienten kender antallet af egne skud og kan derfor spejle bloom-værdien uden at kende serverens tilfældighed.

## Lag compensation (rewind)

- Serveren gemmer 1 sekund positionshistorik pr. spiller (30 ticks)
- Dit skud evalueres mod de andres position på **det tick, du sigtede efter**: feltet `tick` i din input-pakke. Sæt det til `serverTick` fra dit senest modtagne snapshot – så rammer du dét, du så på skærmen
- Ticket clampes til historikkens vindue (maks. 1 sekund tilbage): et tick i fremtiden dømmes mod nutiden; et for gammelt tick klampes til det ældste i historikken (29 ticks tilbage)
- Serverkonsollen har kommandoerne `rewind on` og `rewind off`, der slår lag compensation til og fra uden genstart (bruges i M08). Loggen viser altid begge vurderinger (`rewind: …` og `present: …`), uanset indstillingen
- Banegeometrien blokerer hitscan, melee OG sigtelinjer – vægge stopper alt
- Konsekvensen kender I fra rigtige spil: man kan dø LIGE efter, man er kommet i dækning ("I was behind the wall!") – det er ofrets side af rewind

## Melee (Punch)

- Server-side check i en 90°-bue foran spilleren (retning = mod aim point), med samme rewind som hitscan
- Rækkevidde måles center-til-center og tillægges spillerens halve bredde (1,15 m): Punch rammer ud til ca. 2,95 m fra centrum
- Højst ÉN ramt pr. sving (den nærmeste). Vægge blokerer

## Raketten (projektil)

- Affyres mod aim point og flyver ligeud med `projectileSpeed` fra våbentabellen (**30 m/s**) – ingen tyngdekraft, retningen ændres aldrig
- **Skyd i jorden:** raketten detonerer, når den når SIGTEPUNKTET, hvis den ikke rammer noget forinden. Serveren har ingen jord (den er ren XZ), så uden den regel ville et skud mod gulvet bare fortsætte forbi punktet og flyve videre til nærmeste væg. At nå det punkt, der blev sigtet på, ER nedslaget
- **Raketten spawner ved MUNDINGEN**, ikke i skyttens centrum. Første snapshot viser den altså allerede ude foran – det er ikke en fejl i jeres interpolation
- Mundingen ligger **ikke på skyttens midterakse**: våbnet holdes i en hånd, ude til siden. Den beskrives med to tal i spillerens eget koordinatsystem — `muzzleForwardMeters` og `muzzleRightMeters` i våbentabellen (rocket launcher: **2,34 m frem, 1,54 m til højre**). Regn den ud som `position + forward · forwardTal + right · rightTal`, hvor `right = (forwardZ, −forwardX)` — samme konvention som bevægelsesreglen. **Glemmer I sidevejs-leddet, spawner raketten halvanden meter ved siden af løbet**
- **Retningen er MUNDING → aim point**, regnet fra det punkt raketten faktisk starter. Beholder man retningen centrum → aim point, flyver raketten PARALLELT med sigtelinjen — den starter 1,5 m til højre for centrum og bliver 1,5 m til højre for alt, spilleren sigter på, hele vejen. Fra mundingen passerer banen præcis gennem sigtepunktet
- **Højden er ren klient-rendering** — serveren flyver kun i XZ. Referenceklienten lader sit eget raket-visual stige/dykke, så det krydser det præcise 3D-punkt under crosshairet (samme lektie som sporkuglerne: de skal ramme punktet under crosshairet), og flader derefter ud. XZ-farten er hele tiden den autoritative `projectileSpeed`, så serverens eksplosion lander stadig, hvor visualet er nået til
- **Referenceklienten forudsiger også sin egen raket-eksplosion.** Når visualet når sit kendte endepunkt (sigtepunktet eller den første væg – det kan klienten regne ud med den delte banegeometri), afspiller den braget med det samme i stedet for at vente en rundtur på `RocketExploded`; ellers ligger raketten synligt på jorden et øjeblik, før den springer. Serverens event afspiller så ikke et nyt brag. Undtagelsen er, når serverens raket døde et andet sted (en spiller løb ind i banen) – så afspilles serverens brag der. Skade og splash afgøres stadig KUN af serveren
- Hitscan-våben har ikke brug for de to tal: et hitscan-skud dømmes fra centrum og **tegnes** kun fra løbet, og dér kan klienten bare spørge modellen, hvor mundingen sidder
- Afstanden **klampes mod det første, der er i vejen** (væg, arena-grænse eller en anden spiller): står du op ad en mur og skyder ind i den, spawner raketten mod muren og detonerer på den næste tick – den kan ikke havne på den anden side. Står nogen lige foran dig, spawner den foran dem, ikke bagved
- Raketten er en **entity i snapshottet** (se [Protocol: Snapshot](Protocol-Snapshot)) – interpolér den som en spiller. Den simuleres i NUTID: man undviger den i realtid, der er ingen rewind på projektiler
- Detonerer ved kontakt med banegeometri, arena-grænserne eller en spiller
- **Direkte hit:** 100 damage til den ramte
- **Splash:** op til 60 damage med lineært fald mod radiuskanten (3,5 m): `damage = 60 · (1 − afstand/3,5)`, rundet ned til heltal. Vægge blokerer splash (ingen skade gennem mure). Den direkte ramte får ikke splash oveni
- **Selvskade: ja** – din egen splash rammer også dig (man kan dø af sin egen raket). Din egen raket kan dog ikke KONTAKT-detonere på dig
- Eksplosionen annonceres som TCP-event (nedenfor) + entity-despawn i snapshottet. Afspil eksplosions-effekten på EVENTEN – snapshottet fortæller kun, at raketten er væk

## RocketExploded (TCP, type 107, server → alle)

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| version | byte | 1 | = 6 |
| rocketEntityId | ushort | 2 | Rakettens entity-id fra snapshottet |
| x | float | 4 | Detonationspunktet |
| z | float | 4 | |
| ownerId | byte | 1 | Spilleren, der affyrede raketten |

Payload i alt 12 bytes; framet: `0C 00 00 00 6B ...` (type=107=0x6B)

## ShotsFired (UDP, type 101, server → alle)

Hvert tick, hvor nogen har skudt, sender serveren ÉT datagram til alle med tickets skud – træf og miss. Det er sådan, I kan vise **andres** skud: hånden, der rykker, slaget, sporkuglen. Uden det ser I kun følgerne (blod ved træf, raketten som entity), og en spiller, der misser, skyder usynligt.

```
[type=101][version] [serverTick:u32] [count:u8]
pr. skud: [shooterId:u8] [weapon:u8] [endX:f32] [endZ:f32] [hitPlayer:u8]
```

| Felt | Betydning |
|---|---|
| `shooterId` | Hvem der skød. **Spring jeres egne over** – dem tegnede I, da I trykkede |
| `weapon` | Våben-id. Melee = slag, raketkaster = kun rekyl (raketten er en entity) |
| `endX/endZ` | Hvor skuddet **endte**, som serveren afgjorde det: indgangspunktet i den ramte spiller, ellers første væg eller arenaens kant. Tegn sporkuglen fra skyttens munding hertil – så stopper den ved væggen i stedet for at flyve igennem |
| `hitPlayer` | 1, hvis skuddet ramte en spiller |

**Timing:** andre spillere vises en interpolationsforsinkelse i fortiden (se [Protocol: Snapshot](Protocol-Snapshot)). Tegner I skuddet i det øjeblik, pakken ankommer, skyder figuren fra et sted, den endnu ikke er nået til. Referenceklienten venter derfor samme forsinkelse (3 ticks = 100 ms), før skuddet vises – og holder blodet fra `PlayerDamaged` tilbage, til kuglen er fremme.

Det er kosmetik, derfor UDP: mister I en pakke, mister I én sporkugle. Over TCP ville ét tabt segment holde alle efterfølgende skud tilbage.

## PlayerDamaged (TCP, type 108, server → alle)

Sendes hver gang nogen tager skade — også når skaden dræber (kill feedet er et selvstændigt event om noget andet).

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| version | byte | 1 | = 6 |
| victimId | byte | 1 | Spilleren, der tog skade |
| x | float | 4 | **Træfpunktet** på XZ-planet |
| z | float | 4 | |
| attackerId | byte | 1 | Hvem der gav den. Lig victimId ved selvskade fra egen raket |
| weaponId | byte | 1 | Våbnet |
| damage | byte | 1 | Hvor meget der blev taget |

Payload i alt 13 bytes; framet: `0D 00 00 00 6C ...` (type=108=0x6C)

**Hvorfor det her event findes:** snapshottet bærer allerede alles health, så I KAN se, at nogen tog skade. Men I kan ikke se HVOR skuddet gik ind — det ved kun serveren: det er strålens indgangspunkt i offerets kasse, udregnet under hit detection. Uden eventet har blodet ingen anden plads end midten af kroppen.

`x`/`z` er indgangspunktet for hitscan og melee. For **splash** er det offerets egen position — en trykbølge har ikke ét indgangspunkt.

**Højden er jeres.** Serveren har ingen Y overhovedet; referenceklienten afspiller blodet i brysthøjde, hvilket ser rigtigere ud end ved fødderne.

> Samme regel som RocketExploded (Video 9.1 og 9.5): **effekter afspilles på EVENTS**, tilstand ligger i snapshots. Fristes I til at udlede skade af et health-fald mellem to snapshots, får I nogenlunde det rigtige tidspunkt og det forkerte sted.

## Død og respawn

- 100 HP, ingen regeneration. Ved 0 HP: state=dead i snapshottet, position fryses på dødsstedet, `deaths` +1 (og morderens `frags` +1 – ikke ved selvmord med egen raket, og heller ikke hvis raketskytten har forladt serveren)
- Døde spillere: bevægelse og aim ignoreres, men inputs kvitteres stadig (`lastProcessedInputIndex` fortsætter – ellers ville jeres reconciliation hænge)
- **Respawn:** tryk Fire (eller Respawn-bitten) tidligst **2 sekunder** efter døden. Spawn point vælges tilfældigt, EKSKLUSIVE det nærmeste ved dødsstedet. Ingen spawn-beskyttelse
- Døden koster alt: du respawner med Punch + Glock (24 skud), aktivt våben Glock

## PlayerDied (TCP, type 105, server → alle)

Kill feed-eventen. Vigtige events sendes på TCP (den pålidelige kanal) – et tabt snapshot gør ingenting, en tabt kill feed-linje ville mangle for evigt.

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| version | byte | 1 | = 6 |
| killerId | byte | 1 | Morderens spiller-id |
| killerUsername | string | 2 + N | |
| victimId | byte | 1 | Ofrets spiller-id |
| victimUsername | string | 2 + N | |
| weaponId | byte | 1 | Våbnet, der dræbte (se våbentabellen) |

### Eksempel: `alice` (1) dræber `bob` (2) med Glock

Payload (16 bytes):

```
06                    version = 6
01                    killerId = 1
05 00                 killerUsername-længde = 5
61 6C 69 63 65        "alice"
02                    victimId = 2
03 00                 victimUsername-længde = 3
62 6F 62              "bob"
01                    weaponId = 1 (Glock)
```

Framet: `10 00 00 00 69 ...payload...` (length=16, type=105=0x69)
