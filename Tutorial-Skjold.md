# Tutorial: Skjold – en ny feature hele vejen igennem

*Til projektperioden (P01).*

> **Forudsætninger:** [Extending the server](Extending-the-Server), [Protocol: Snapshot](Protocol-Snapshot), [Protocol: Pickups](Protocol-Pickups), [Gameplay: Pickups](Gameplay-Pickups)

Denne side bygger én ny feature fra data til Docker. Eksemplet er en skjold-pickup. Hvert trin siger, hvilken fil I retter, hvad I skriver, og hvordan I ser, at trinnet virker. Koden er prøvet af i en kopi af projektet. Server, Shared og tests er bygget og kørt med `dotnet build` og `dotnet test`, og klientkoden er kompileret mod Unitys egne assemblies.

---

## Hvad vi bygger

En spiller, der samler skjoldet op, tager halv skade i 10 sekunder. Alle kan se, hvem der har et skjold. Spilleren med skjoldet får en cyan ring ved fødderne.

Serveren afgør det hele. Den ser, hvem der går over pickup'en. Den halverer skaden, og den slår skjoldet fra igen efter 10 sekunder. Klienten tegner bare det, snapshottet siger.

Featuren rører alle lag. Den kræver en ny pickup-type, et nyt field i snapshottet, en ny regel på serveren og en ny tegning i klienten. Derfor skal protokolversionen også bumpes.

### Hvorfor prediction ikke ændres

Skjoldet ændrer ikke bevægelsen. `MovementSimulation` forbliver uændret. Klienten forudsiger kun sin egen bevægelse, og skade er altid serverens afgørelse. Derfor kan skjoldet ikke give `bitMismatches`. Det holder eksemplet enkelt. En fart-pickup ville også skulle ind i `MovementSimulation` på begge sider. Den slags står under "Input og prediction" på [Extending the server](Extending-the-Server).

---

## Planen

| Trin | Lag | Filer | Tjek |
|---|---|---|---|
| 1 | Data og typen | `PickupType.cs`, `ArenaMapData.cs`, `GameConstants.cs`, `data/pickups.json` | Serveren starter og logger `Shield 2 m` |
| 2 | Banen | `data/arena.json` via World Painter | Hashet er nyt, og `/api/config/arena` har to `Shield` |
| 3 | Snapshottet | `PlayerEntityState.cs` | Spiller-entityen er 40 bytes |
| 4 | Serveren | `PlayerState.cs`, `GameWorld.cs` | Loggen siger `took Shield` |
| 5 | Protokollen | `ProtocolConstants.cs` | En v6-klient afvises |
| 6 | Klienten | `ShieldVisual.cs` og `Resources/Mat_Shield` (nye), `NetworkBootstrap.cs`, `PickupMarker.cs` | Ringen ses i Unity og i et build |
| 7 | Tests | `tests/KnockKnockArena.Tests.Shield` (ny) | `dotnet test` er grøn |
| 8 | Docker | `Dockerfile` (uændret) | Server browseren viser jeres server |

Shared-filerne ligger i `KnockKnockClient/Assets/Shared`. Serveren og Unity-klienten compiler de samme filer. En rettelse dér gælder altså begge sider på én gang.

---

## Trin 1 – data og typen

Serveren skal kende ordet `Shield`, før en datafil må bruge det. Derfor starter vi med typen og tager datafilen lige efter.

**`KnockKnockClient/Assets/Shared/Protocol/Udp/PickupType.cs`** får en ny værdi sidst:

```csharp
        Health = 5,
        Shield = 6, // half damage for ShieldDurationSeconds
    }
```

Værdien skal være 6. De gamle værdier 0–5 må ikke flytte sig, for de står i hvert snapshot.

**`KnockKnockClient/Assets/Shared/Simulation/ArenaMapData.cs`**: banefilens parser kender kun typerne i arrayet `PickupTypes`. Tilføj `Shield` dér:

```csharp
        private static readonly PickupType[] PickupTypes =
        {
            PickupType.Ak47Weapon, PickupType.RocketLauncherWeapon,
            PickupType.GlockAmmo, PickupType.Ak47Ammo, PickupType.RocketAmmo, PickupType.Health,
            PickupType.Shield,
        };
```

Uden den linje afviser både server og klient banefilen med `pickup N has unknown type "Shield"`.

**`KnockKnockClient/Assets/Shared/Simulation/GameConstants.cs`** får to tal under de andre pickup-konstanter:

```csharp
        public const ushort RocketAmmoPickupAmount = 2;
        public const float ShieldPickupRespawnSeconds = 30f;
        /// <summary>How long a shield halves the damage its carrier takes.</summary>
        public const float ShieldDurationSeconds = 10f;
```

Respawn-tiden er 30 sekunder. Den er længere end skjoldets 10 sekunder. Så kan den samme spiller ikke stå på pickup'en og have skjold hele tiden.

**`data/pickups.json`** får en post for den nye type:

```json
    { "type": "Health",               "radiusMeters": 2.0 },
    { "type": "Shield",               "radiusMeters": 2.0 }
```

Husk kommaet efter `Health`-linjen.

**Tjek:** start serveren lokalt fra repoets rod:

```
dotnet run --project src/KnockKnockArena.Server
```

Startloggen viser radius for hver type, og `Shield` står sidst:

```
[INFO] Pickup radii: Ak47Weapon 2 m, RocketLauncherWeapon 2 m, GlockAmmo 2 m, Ak47Ammo 2 m, RocketAmmo 2 m, Health 2 m, Shield 2 m
```

---

## Trin 2 – banen

Skjoldene skal ligge et sted på banen. Placeringerne står i `data/arena.json`. Den fil skriver I ikke i hånden. Banefilen har et hash over alle vægge, spawn points og pickups. Retter I filen i hånden, nægter serveren at starte:

```
[ERR ] Could not load the game content: ...arena.json: map hash mismatch: the file says 0x98A578E2 but its contents hash to 0x23B8AB20. Re-export the map instead of editing it by hand.
```

Brug i stedet World Painter, som beskrevet på [Gameplay: Your own map](Gameplay-Your-Own-Map):

1. Åbn Unity. Unity compiler `PickupType.cs` igen og kender nu `Shield`.
2. Kør *KnockKnock > Create Marker Prefabs (Pickups + Spawn)*. Den laver kun det nye `Assets/Prefabs/Markers/Pickup_Shield.prefab`. Prefabet har en `PickupMarker` med `Type = Shield` og en terning som pladsholder.
3. Udskift terningen med jeres model, og tilføj `HoverAndRotate`, hvis skjoldet skal svæve.
4. Vælg jeres World Painter i scenen `Main`, og klik *Open World Painter Window*.
5. Vælg layer 7. Pickups som skjoldet ligger på det layer.
6. Læg prefabet i prop-paletten, og placer to skjold på banen.
7. Tryk *Create & Bake* i World Painter-vinduet. Skjoldene bliver stillet på banen i scenen, og eksporten skriver `data/arena.json`, `Assets/Arena/arena.json` og `StreamingAssets/arena.json` med det nye hash.
8. Gem scenen med Ctrl+S.

Vælg pladser, hvor der ikke står en væg. I vores prøve lå skjoldene på (160, 236) og (236, 160). Det er to modsatte hjørner af kursets bane.

**Tjek:** start serveren igen med `dotnet run --project src/KnockKnockArena.Server`. Hashet i linjen `Arena "Main" loaded from …` er nu et andet end før, og serveren starter uden `map hash mismatch`. Det viser, at serveren læser den nye bane.

Spørg så serveren om banen:

```
curl.exe http://localhost:8080/api/config/arena
```

Svaret er banefilen. Søg efter `"Shield"`, og den skal stå to gange, én gang for hvert skjold:

```
{ "type": "Shield", "x": 160.0, "z": 236.0 },
```

Jeres hash og koordinater bliver nogle andre, hvis jeres skjold ligger andre steder.

---

## Trin 3 – snapshottet: et nyt field i spiller-entityen

Klienten skal vide, hvem der har et skjold. Det skal derfor med i snapshottet. Spiller-entityen har ingen byte med flag i forvejen. `state` er en enum med 0 og 1, ikke et bitfield. Vi tilføjer derfor en ny byte, `effects`, sidst i spiller-entityen.

`effects` er et bitfield ligesom `ownedWeapons`. Bit 0 er skjoldet. De andre syv bits er fri til senere effekter, fx en fart-pickup. Så koster næste effekt ingen ny byte.

**`KnockKnockClient/Assets/Shared/Protocol/Udp/PlayerEntityState.cs`** får fire rettelser.

Størrelsen vokser fra 39 til 40 bytes:

```csharp
        public const int SerializedSize = 40;
```

`SerializedSize` er det antal bytes, `WriteTo` skriver. I finder tallet ved at lægge størrelsen af hver `writer.Write(...)` sammen. En `byte` og en enum med `: byte` fylder 1 byte, en `ushort` 2 bytes og en `float` 4 bytes.

| Det, `WriteTo` skriver | Type | Bytes | I alt |
|---|---|---|---|
| `EntityId` | ushort | 2 | 2 |
| `(byte)EntityType.Player` | byte | 1 | 3 |
| `X`, `Z`, `AimX`, `AimZ` | 4 × float | 16 | 19 |
| `Health`, `(byte)ActiveWeapon`, `OwnedWeapons` | 3 × byte | 3 | 22 |
| `Ammo`, `Frags`, `Deaths` | 3 × ushort | 6 | 28 |
| `(byte)State`, `DashTicksLeft`, `DashCooldownTicks` | 3 × byte | 3 | 31 |
| `DashDirectionX`, `DashDirectionZ` | 2 × float | 8 | 39 |
| `Effects` (ny) | byte | 1 | **40** |

Byten med `EntityType.Player` er ikke et field i klassen, men `WriteTo` skriver den. Tæller I kun fields, får I én byte for lidt. Tilføjer I selv et field senere, lægger I dets størrelse til, fx 2 for en `ushort` og 4 for en `float`. Testene i trin 7 tjekker både tallet og længden af det, `WriteTo` skriver.

Det nye field kommer efter dash-felterne:

```csharp
        public float DashDirectionZ;

        /// <summary>Bitfield of active effects. Bit 0 = shield (half damage).</summary>
        public byte Effects;

        public const byte ShieldBit = 1 << 0;

        public bool HasShield => (Effects & ShieldBit) != 0;
```

`WriteTo` skriver byten sidst:

```csharp
            writer.Write(DashDirectionZ);
            writer.Write(Effects);
```

`ReadData` læser den sidst. Rækkefølgen skal være den samme som i `WriteTo`:

```csharp
                DashDirectionZ = reader.ReadSingle(),
                Effects = reader.ReadByte(),
```

### Byte for byte

Player-typedata bliver 37 bytes, og med entity-headeren 40 bytes. Kun den sidste række er ny:

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| x … dashDirZ | – | 36 | Uændret, se [Protocol: Snapshot](Protocol-Snapshot) |
| **effects** | byte | 1 | **Nyt.** Bitfield: bit 0 = skjold. `01` = skjold, `00` = intet |

Eksemplet fra [Protocol: Snapshot](Protocol-Snapshot) med skjold på spiller 1:

```
64                    type = 100 (Snapshot)
6B                    version = 107 (var 06)
8E 00 00 00           sequence = 142
8E 00 00 00           serverTick = 142
26 00 00 00           lastProcessedInputIndex = 38
01                    entityCount = 1
  01 00               entityId = 1
  01                  entityType = 1 (Player)
  00 00 60 40         x = 3.5
  00 00 00 C0         z = -2.0
  00 00 00 00         aimX = 0.0
  00 00 00 00         aimZ = 0.0
  64                  health = 100
  01                  activeWeapon = 1 (Glock)
  03                  ownedWeapons = punch + glock
  18 00               ammo = 24
  00 00               frags = 0
  00 00               deaths = 0
  00                  state = alive
  00                  dashTicksLeft = 0
  00                  dashCooldownTicks = 0
  00 00 00 00         dashDirX = 0.0
  00 00 00 00         dashDirZ = 0.0
  01                  effects = 0b0000_0001 (skjold)   ← ny
```

Datagrammet fylder nu 55 bytes. Før var det 54 bytes. Testen i trin 7 tjekker præcis disse bytes.

På kursets bane med én spiller er der 15 pickups à 5 bytes. Snapshottet fylder så 15 + 40 + 75 = 130 bytes. Før skjoldet var det 119 bytes.

**Tjek:** `dotnet build`. Testen for det nye field kommer i trin 7.

---

## Trin 4 – serveren

Serveren skal gøre fire ting. Den skal give skjoldet, halvere skaden, fjerne skjoldet igen og skrive flaget i snapshottet.

### Timeren på PlayerState

**`src/KnockKnockArena.Server/Game/PlayerState.cs`** får et field under `LifeState`:

```csharp
    public PlayerLifeState LifeState = PlayerLifeState.Alive;

    /// <summary>The first server tick WITHOUT a shield. 0 = no shield.</summary>
    public uint ShieldEndsAtTick;

    /// <summary>True while the shield halves incoming damage.</summary>
    public bool HasShield(uint serverTick) => serverTick < ShieldEndsAtTick;
```

Vi gemmer det tick, hvor skjoldet slutter. Vi gemmer ikke en bool. `HasShield` regner svaret ud fra det aktuelle tick. Derfor skal ingen kode huske at slukke skjoldet, når tiden er gået. Pickup-respawn bruger samme mønster med `RespawnAtTick`, og skud bruger det med `NextFireAllowedTick`.

### Effekten i ApplyPickup

**`src/KnockKnockArena.Server/Game/GameWorld.cs`**: `ApplyPickup` skal kende `ServerTick`. Metoden var `static`, så fjern `static`:

```csharp
    private void ApplyPickup(PlayerState player, PickupType type)
```

Tilføj en ny `case` efter `Health`:

```csharp
            case PickupType.Shield:
                // A new shield restarts the timer; it does not stack.
                player.ShieldEndsAtTick = ServerTick +
                    (uint)(GameConstants.ShieldDurationSeconds * GameConstants.TickRate);
                break;
```

10 sekunder ved 30 ticks i sekundet giver 300 ticks. Tages skjoldet på tick 1, slutter det på tick 301. Spilleren har det altså på tick 1 til og med tick 300.

Respawn-tiden står i `RespawnSecondsFor`. Uden en linje for `Shield` ville skjoldet få ammo-tiden på 15 sekunder:

```csharp
        PickupType.Health => GameConstants.HealthPickupRespawnSeconds,
        PickupType.Shield => GameConstants.ShieldPickupRespawnSeconds,
```

### Halv skade i ApplyDamage

Al skade går gennem `ApplyDamage`. Det gælder hitscan, melee, raketten og splash. Derfor er det ét sted, vi halverer:

```csharp
    private void ApplyDamage(PlayerState? attacker, byte attackerId, string attackerName, WeaponId weapon,
        PlayerState victim, int damage, List<KillEvent> kills, float hitX, float hitZ)
    {
        // The shield halves every kind of damage: hitscan, melee, rocket and splash.
        if (victim.HasShield(ServerTick))
            damage /= 2;

        byte dealt = (byte)Math.Min(damage, victim.Health);
```

Med kursets våbentabel giver det disse tal:

| Våben | Damage | Med skjold |
|---|---|---|
| Punch | 5 | 2 |
| Glock | 10 | 5 |
| AK47 | 12 | 6 |
| Rocket launcher (direkte) | 100 | 50 |
| Splash (højst) | 60 | 30 |

`damage` er et heltal. Heltalsdivision runder ned, så et punch giver 5 / 2 = 2.

Skaden halveres, før den bliver til `PlayerDamaged`. Klienterne får altså den halve skade i eventen.

### Døden tager skjoldet

En død spiller skal ikke respawne med et skjold. Nulstil timeren der, hvor spilleren dør, også i `ApplyDamage`:

```csharp
        victim.LifeState = PlayerLifeState.Dead;
        victim.ShieldEndsAtTick = 0; // death costs the shield too
        victim.DeathTick = ServerTick;
```

### Flaget i snapshottet

Sidst i `Tick` bygges en `PlayerEntityState` pr. spiller. Sæt `Effects` dér:

```csharp
                    DashDirectionZ = player.Dash.DirectionZ,
                    Effects = player.HasShield(ServerTick) ? PlayerEntityState.ShieldBit : (byte)0,
                });
```

Snapshottet bygges efter `UpdatePickups`. Et skjold, der tages på et tick, står derfor allerede i snapshottet fra samme tick.

**Tjek:** start serveren, log ind, og gå over et skjold. Loggen skriver:

```
[INFO] Pickup: alice#1 took Shield (pickup 13)
```

Nummeret er skjoldets plads i `pickups`-listen. Feedet i klienten viser `alice took Shield`, uden at feed-koden er rettet.

---

## Trin 5 – protokollen: bump versionen

Protokollen har ændret sig to steder. `PickupType` har en ny værdi, og spiller-entityen har en byte mere. En v6-klient læser 39 bytes pr. spiller. Den ville læse næste entity én byte forkert, og resten af snapshottet ville blive skrald. Derfor skal versionen bumpes.

Versionen skal være 100 + gruppens nummer, så hver gruppe får sit eget tal. Alle grupper starter fra version 6 og ændrer protokollen hver på sin måde. Fik to grupper samme version, kunne en klient joine den anden gruppes server, fordi versionstjekket går igennem. Så ville klienten læse den anden gruppes bytes forkert. Med hver sin version bliver klienten afvist med en tydelig fejl i stedet. Det kan fx ske i klasselokalet, hvor *Find LAN servers* viser alle gruppernes servere i samme liste.

**`KnockKnockClient/Assets/Shared/Protocol/ProtocolConstants.cs`**: gruppe 7 bruger 100 + 7 = 107:

```csharp
        /// v107: group 7's shield. PickupType.Shield = 6, and one new byte at the end
        ///     of the player entity: [effects:byte], bit 0 = shield.
        public const byte Version = 107;
```

107 er `6B` i hex. Den byte står nu som nummer to i hvert snapshot og først i hver TCP-payload.

### Sådan bliver en gammel klient afvist

En v6-klient bliver stoppet tre steder, før den når at læse et snapshot.

1. **Server browseren** henter `/api/status`, hvor `protocolVersion` er 107. Klienten markerer serveren som `(incompatible)` og slår Join fra. Testklienten fra M10 skriver det samme:
   ```
   [client]   localhost:8080: "Hold 7"  0/12 players  map "Main"  join localhost:36363  v107  (incompatible)
   ```
2. **Config-opslaget** sker før login. En v6-klient kender ikke typen `Shield` i banefilen. Unity-klienten stopper med `Server config rejected: pickup N has unknown type "Shield"`. N er det første skjolds plads i `pickups`-listen.
3. **Login** er den sidste kontrol. En klient, der springer config-opslaget over, sender en `LoginRequest` med version `06`. Serveren svarer i sin egen version og lukker forbindelsen:
   ```
   [WARN] REJECT LoginRequest from 172.17.0.1:46130: protocol version 6 not supported, server runs 107
   ```
   Svaret starter med `6B 00`. Det er version 107 og `success = false`, og derefter kommer fejlteksten.

**Tjek:** peg en v6-klient på jeres server. Den må aldrig komme ind i spillet.

---

## Trin 6 – klienten

Klienten skal vise to ting. Skjold-pickup'en på banen og ringen på en spiller med skjold.

### Pickup'en på banen

Den er allerede på plads fra trin 2. `CreatePickupViews` finder markøren `Pickup_Shield` i scenen. Snapshot-løkken tænder og slukker den ud fra `active`. Der skal ingen kode til.

Gizmoen i Scene view får alle ukendte typer ammo-farven. Vil I kunne skelne skjoldet, så giv det sin egen farve i **`KnockKnockClient/Assets/Scripts/Gameplay/PickupMarker.cs`**:

```csharp
            Gizmos.color = Type == PickupType.Health ? Color.green
                : Type == PickupType.Shield ? Color.cyan
                : (Type == PickupType.Ak47Weapon || Type == PickupType.RocketLauncherWeapon)
```

### Ringen på spilleren

Tegningen hører til basisprojektet. Den ved intet om netværket. Netværkskoden kalder bare én metode med flaget fra snapshottet. Det er samme deling som `CharacterVisual.SetWeapon`.

Først skal ringen have et materiale. Lav det i Unity:

1. Højreklik på mappen `KnockKnockClient/Assets/Resources`, og vælg *Create > Material*. Kald det `Mat_Shield`.
2. Sæt *Shader* til *Universal Render Pipeline/Unlit*, og giv det en cyan farve.

Materialet skal ligge i `Resources`, for så kommer dets shader med i et build. Koden henter det med `Resources.Load`. En primitiv uden eget materiale bruger Unitys gamle standard-shader. Den virker i editoren, men i et build af et URP-projekt bliver ringen magenta.

Opret så **`KnockKnockClient/Assets/Scripts/Gameplay/ShieldVisual.cs`**:

```csharp
using UnityEngine;

namespace KnockKnockArena.Gameplay
{
    /// <summary>
    /// A cyan ring at a player's feet while the player has a shield. PURELY VISUAL:
    /// the server decides who has a shield; the networking layer calls SetShield
    /// with the flag from each snapshot.
    /// </summary>
    public sealed class ShieldVisual : MonoBehaviour
    {
        [SerializeField] private float _diameter = 3f;

        private GameObject _ring;

        public void SetShield(bool on)
        {
            if (on && _ring == null)
                _ring = CreateRing();
            if (_ring != null && _ring.activeSelf != on)
                _ring.SetActive(on);
        }

        private GameObject CreateRing()
        {
            // A flat cylinder as a disc on the ground. No collider: the cursor must
            // still land on the player, not on the ring.
            GameObject ring = GameObject.CreatePrimitive(PrimitiveType.Cylinder);
            Destroy(ring.GetComponent<Collider>());
            ring.name = "Shield";
            ring.transform.SetParent(transform, false);
            ring.transform.localPosition = new Vector3(0f, 0.05f, 0f);
            ring.transform.localScale = new Vector3(_diameter, 0.02f, _diameter);
            ring.GetComponent<Renderer>().sharedMaterial = Resources.Load<Material>("Mat_Shield");
            return ring;
        }
    }
}
```

Ringen er en flad cylinder, der ligger på jorden. Den har ingen collider. `CursorAim` sigter efter alle colliders i scenen. Med en collider ville cursoren lande på jeres egen ring. Aim point'et ville så ligge inden for dead zone, og skuddet ville blive afvist. Vil I hellere have en model eller en partikeleffekt, så skift indholdet af `CreateRing`.

**`KnockKnockClient/Assets/Scripts/Networking/NetworkBootstrap.cs`**: i `ApplySnapshot` sætter løkken våbnet for hver spiller. Sæt skjoldet lige efter:

```csharp
                if (_characterVisuals.TryGetValue(player.EntityId, out CharacterVisual weaponVisual) && weaponVisual != null)
                    weaponVisual.SetWeapon(shownWeapon);

                // The shield comes from the snapshot: the server owns who has one.
                ShieldVisual shieldVisual = view.GetComponent<ShieldVisual>();
                if (shieldVisual == null)
                    shieldVisual = view.AddComponent<ShieldVisual>();
                shieldVisual.SetShield(player.HasShield);
```

Komponenten lægges på spillerens view første gang, den skal bruges. Så skal prefabet ikke rettes. Det gælder også for jeres egen spiller. Ringen følger serverens flag og vises derfor en round trip efter opsamlingen. Det er i orden, fordi skjoldet ikke påvirker bevægelsen.

Klienten halverer ikke noget. Health står i snapshottet og er allerede halveret af serveren.

Vil I vise en nedtælling i HUD'en, mangler klienten sluttidspunktet. Snapshottet sender kun flaget. En nedtælling kræver et field mere, fx `shieldTicksLeft`, og så et nyt versionsbump.

**Tjek:** byg klienten, og join jeres server med to klienter. Gå over et skjold med den ene. Begge klienter viser ringen på den spiller. Skyd på spilleren med Glock'en. Health falder 5 pr. skud i stedet for 10. Efter 10 sekunder forsvinder ringen, og skuddene tager 10 igen. Konsollen må ikke vise fejl.

---

## Trin 7 – tests

Vi skriver to slags tests. Den ene tjekker bytes i snapshottet. Den anden tjekker serverens regel på den rigtige `GameWorld`, ét tick ad gangen.

Opret projektet **`tests/KnockKnockArena.Tests.Shield/KnockKnockArena.Tests.Shield.csproj`** som en kopi af M09's. Det skal referere både Shared og serveren, fordi `GameWorld` ligger på serveren:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <IsPackable>false</IsPackable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.14.1" />
    <PackageReference Include="xunit" Version="2.9.3" />
    <PackageReference Include="xunit.runner.visualstudio" Version="3.1.4" />
  </ItemGroup>

  <ItemGroup>
    <Using Include="Xunit" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\..\src\KnockKnockArena.Shared\KnockKnockArena.Shared.csproj" />
    <ProjectReference Include="..\..\src\KnockKnockArena.Server\KnockKnockArena.Server.csproj" />
  </ItemGroup>

</Project>
```

Tilføj det til solution'en, så `dotnet test` i roden også kører det:

```
dotnet sln KnockKnockArena.slnx add tests/KnockKnockArena.Tests.Shield/KnockKnockArena.Tests.Shield.csproj
```

### Snapshottet: ShieldSnapshotTests.cs

**`tests/KnockKnockArena.Tests.Shield/ShieldSnapshotTests.cs`** tjekker eksemplet fra trin 3 byte for byte og et round trip begge veje:

```csharp
using KnockKnockArena.Shared.Protocol;
using KnockKnockArena.Shared.Protocol.Udp;

namespace KnockKnockArena.Tests.Shield;

public class ShieldSnapshotTests
{
    private static string Hex(byte[] bytes) => BitConverter.ToString(bytes);

    private static SnapshotPacket OnePlayer(byte effects)
    {
        SnapshotPacket snapshot = new() { Sequence = 142, ServerTick = 142, LastProcessedInputIndex = 38 };
        snapshot.Players.Add(new PlayerEntityState
        {
            EntityId = 1, X = 3.5f, Z = -2.0f, Health = 100, ActiveWeapon = WeaponId.Glock,
            OwnedWeapons = 3, Ammo = 24, State = PlayerLifeState.Alive, Effects = effects,
        });
        return snapshot;
    }

    [Fact]
    public void PlayerEntity_Is40Bytes() => Assert.Equal(40, PlayerEntityState.SerializedSize);

    [Fact]
    public void Version_IsTheGroupsOwn() => Assert.Equal(107, ProtocolConstants.Version);

    [Fact]
    public void OnePlayerWithShield_IsTheWikiExample()
    {
        byte[] datagram = OnePlayer(PlayerEntityState.ShieldBit).ToDatagram();

        Assert.Equal(55, datagram.Length);
        Assert.Equal(
            "64-6B-8E-00-00-00-8E-00-00-00-26-00-00-00-01-" +   // header, entityCount 1
            "01-00-01-" +                                       // entityId 1, Player
            "00-00-60-40-00-00-00-C0-00-00-00-00-00-00-00-00-" + // x, z, aimX, aimZ
            "64-01-03-18-00-00-00-00-00-" +                     // health .. deaths
            "00-00-00-00-00-00-00-00-00-00-00-" +               // state, dash
            "01",                                               // effects: shield
            Hex(datagram));
    }

    [Fact]
    public void Shield_RoundTrips()
    {
        SnapshotPacket back = SnapshotPacket.FromDatagram(OnePlayer(PlayerEntityState.ShieldBit).ToDatagram());
        Assert.True(back.Players[0].HasShield);
        Assert.Equal(3.5f, back.Players[0].X);
    }

    [Fact]
    public void NoShield_IsEffects00()
    {
        byte[] datagram = OnePlayer(0).ToDatagram();
        Assert.Equal(0, datagram[^1]);
        Assert.False(SnapshotPacket.FromDatagram(datagram).Players[0].HasShield);
    }
}
```

`Shield_RoundTrips` tjekker også `X` efter `effects`-byten. Læser `ReadData` i en anden rækkefølge end `WriteTo`, går netop den slags tal galt.

### Reglen: ShieldRuleTests.cs

**`tests/KnockKnockArena.Tests.Shield/ShieldRuleTests.cs`** kører den rigtige `GameWorld` uden netværk, ligesom M09's `InputRuleTests`. Anna skyder på bob med Glock'en. Bob spawner oven på et skjold. Våbentabellen har ingen spread, så hvert skud rammer:

```csharp
using System.Net;
using KnockKnockArena.Server.Auth;
using KnockKnockArena.Server.Game;
using KnockKnockArena.Shared.Protocol.Udp;
using KnockKnockArena.Shared.Simulation;

namespace KnockKnockArena.Tests.Shield;

public class ShieldRuleTests
{
    // 100 x 100 m, no walls. Anna spawns at (10, 50), bob at (20, 50) on the shield.
    private const string TestMap = """
        {
          "name": "test",
          "bounds": { "minX": 0.0, "maxX": 100.0, "minZ": 0.0, "maxZ": 100.0 },
          "walls": [],
          "spawnPoints": [ { "x": 10.0, "z": 50.0 }, { "x": 20.0, "z": 50.0 } ],
          "pickups": [ { "type": "Shield", "x": 20.0, "z": 50.0 } ]
        }
        """;

    private readonly GameWorld _world;
    private readonly PlayerState _anna;
    private readonly PlayerState _bob;
    private uint _inputIndex;

    public ShieldRuleTests()
    {
        ArenaMap.Load(ArenaMapData.Parse(TestMap));
        // Zero spread, so every Glock shot hits. Glock damage = 10.
        WeaponStats.Load(new[]
        {
            new WeaponStats(true, 5, 0.6f, 0, 0f, 0f, 0f, 0f, 1.8f, 90f),
            new WeaponStats(false, 10, 0.35f, 1, 0f, 0f, 0f, 6f, 0f, 0f),
            new WeaponStats(false, 12, 0.15f, 2, 0f, 0f, 0f, 8f, 0f, 0f),
            new WeaponStats(false, 100, 1.2f, 3, 0f, 0f, 0f, 0f, 0f, 0f),
        });
        _world = new GameWorld();
        _world.SpawnOrRebind(new PlayerSession(1, "anna", new byte[16]), new IPEndPoint(IPAddress.Loopback, 50001), out _anna);
        _world.SpawnOrRebind(new PlayerSession(2, "bob", new byte[16]), new IPEndPoint(IPAddress.Loopback, 50002), out _bob);
    }

    /// <summary>Runs one tick and returns bob as the snapshot shows him.</summary>
    private PlayerEntityState Tick()
    {
        List<(IPEndPoint EndPoint, byte[] Datagram)> sends = new();
        _world.Tick(sends, new(), new(), new(), new(), new());
        byte[] snapshot = sends.First(s => s.Datagram[0] == (byte)UdpPacketType.Snapshot).Datagram;
        return SnapshotPacket.FromDatagram(snapshot).Players.First(p => p.EntityId == 2);
    }

    /// <summary>Anna fires the Glock at bob on the next tick.</summary>
    private void AnnaFires()
    {
        Assert.True(_world.TryEnqueueInput(_anna, new InputPacket
        {
            PlayerId = 1,
            InputIndex = ++_inputIndex,
            Tick = _world.ServerTick,
            AimX = 20f,
            AimZ = 50f,
            Buttons = ButtonBits.Fire,
        }, out _));
    }

    [Fact]
    public void Shield_HalvesTheDamage()
    {
        Tick();                       // tick 1: bob takes the shield
        Assert.True(_bob.HasShield(_world.ServerTick));

        AnnaFires();
        Tick();                       // tick 2: 10 damage, halved to 5

        Assert.Equal(95, _bob.Health);
    }

    [Fact]
    public void Shield_EndsAfterTenSeconds()
    {
        Tick();                       // tick 1: shield until tick 1 + 300 = 301
        PlayerEntityState bob = Tick();
        while (_world.ServerTick < 300)
            bob = Tick();
        Assert.True(bob.HasShield);   // tick 300: the last tick with a shield

        bob = Tick();                 // tick 301: the shield is gone
        Assert.False(bob.HasShield);

        AnnaFires();
        Tick();
        Assert.Equal(90, _bob.Health); // full damage again
    }

    [Fact]
    public void Death_RemovesTheShield()
    {
        Tick();
        _bob.Health = 5;
        AnnaFires();
        Tick();                       // 10 halved to 5: bob dies with the shield on
        Assert.Equal(PlayerLifeState.Dead, _bob.LifeState);
        Assert.False(Tick().HasShield);
    }
}
```

`Tick()` læser bob fra det rigtige snapshot-datagram. Testen tjekker altså hele vejen fra timeren på serveren til bitten i snapshottet. Testen for halv skade fejler, hvis I fjerner `damage /= 2`. Prøv det. En test, der aldrig har fejlet, har I ikke set virke.

```
dotnet test tests/KnockKnockArena.Tests.Shield
```

```
Passed!  - Failed:     0, Passed:     8, Skipped:     0, Total:     8
```

### De gamle tests skal skrives om

`dotnet test` på hele solution'en giver nu 32 røde tests i M02–M10. Det er forventet. De tjekker protokol v6 byte for byte, og den protokol har I ændret. Fejlene har to årsager:

| Årsag | Tests | Sådan ser fejlen ud | Rettelse |
|---|---|---|---|
| Versionsbyten | 26 i M02, M04, M05, M06, M07, M08, M09 og M10 | `Expected: "64-06-…"`, `Actual: "64-6B-…"`, `bad version 6`, `Version_IsSix`, og i M10 er `Compatible` falsk | `06` bliver `6B` i dumpet. `6` bliver `107` i `Version_IsSix` og i M10's JSON-svar (`"protocolVersion":6`) |
| Spiller-entityen er 40 bytes | 6 i M02 (`SerializationTests`) | `Expected: 39`, `Actual: 40` og `EndOfStreamException` | `39` bliver `40`, og spiller-dumpene får `-00` sidst. Det er `effects = 0` |

Ret testene, så de beskriver jeres protokol. Skriv i jeres README, hvilke tests I har rettet, og hvorfor. Det er versionsreglen fra [Extending the server](Extending-the-Server).

**Tjek:** `dotnet test` i roden er grøn for alle projekter, også `KnockKnockArena.Tests.Shield`.

---

## Trin 8 – Docker

`Dockerfile` i roden kopierer `data/arena.json`, `data/weapons.json` og `data/pickups.json` ind i imaget. De nye skjold kommer derfor med, uden at Dockerfilen rettes. Byg et image med jeres eget navn:

```
docker build -t knockknock-arena-hold7 .
```

Kør det med jeres servernavn:

```
docker run -d --name hold7-arena -e KKARENA_NAME="Hold 7" \
  -p 36363:36363/tcp -p 36363:36363/udp -p 8080:8080/tcp \
  -v hold7-data:/data knockknock-arena-hold7
```

**Tjek:** spørg serveren om dens status:

```
curl http://localhost:8080/api/status
```

```json
{"serverName":"Hold 7","version":"0.6.0","protocolVersion":107,"uptimeSeconds":6,"playersOnline":0,"playersInGame":0,"maxPlayers":12,"gamePort":36363,"httpPort":8080,"tickRate":30,"mapName":"Main","mapHash":"0x23B8AB20"}
```

`docker logs hold7-arena` skal vise `protocol v107` og `Shield 2 m`.

Sæt `localhost:8080` i `ServerBrowserList` på `NetworkBootstrap`, og tryk Browse i jeres klient. "Hold 7" står i listen med Join slået til. En v6-klient ser den samme server som `(incompatible)`. Andre hold finder jeres server på samme måde, når I giver dem `host:8080`.

---

## Tjekliste

- [ ] `PickupType.Shield = 6`, og `Shield` står i `ArenaMapData.PickupTypes`
- [ ] `data/pickups.json` har en `Shield`-post, og serverloggen viser `Shield 2 m`
- [ ] `data/arena.json` er eksporteret fra World Painter, ikke rettet i hånden
- [ ] `PlayerEntityState` skriver og læser `effects` sidst, og `SerializedSize` er 40
- [ ] `ApplyDamage` halverer skaden, og døden nulstiller `ShieldEndsAtTick`
- [ ] `ProtocolConstants.Version` er 107, og en v6-klient afvises med `protocol version 6 not supported, server runs 107`
- [ ] Ringen vises på alle klienter og forsvinder efter 10 sekunder
- [ ] `dotnet test` er grøn, også de omskrevne M02–M10-tests, og jeres README siger hvorfor
- [ ] Jeres server kører i Docker som "Hold 7" og findes af server browseren
- [ ] Protokolændringen står byte for byte i jeres README, som i trin 3
- [ ] `git status`: ingen `accounts.json`, holdlister eller nøgler

## Typiske fejl

- **Glemt versionsbump.** En v6-klient kommer ind og læser 39 bytes pr. spiller. Næste entity starter én byte forkert, så positioner og health bliver skrald. Den kan også få `unknown entity type` midt i et snapshot.
- **`effects` læst et andet sted end den er skrevet.** `WriteTo` og `ReadData` skal have samme rækkefølge. Står byten forskellige steder, får alle felter efter den forkerte værdier. Round trip-testen fanger det.
- **Skjoldet gemt som bool.** Et `bool HasShield` på `PlayerState` skal slukkes af kode, når tiden er gået. Glemmer I det, har spilleren skjold resten af livet. `ShieldEndsAtTick` slukker sig selv.
- **Skjoldet overlever døden.** Uden `ShieldEndsAtTick = 0` i `ApplyDamage` respawner spilleren med resten af skjoldet. Testen `Death_RemovesTheShield` fanger det.
- **Skaden halveret på klienten.** Klienten viser kun health fra snapshottet. Halverer den selv, passer tallene ikke med serverens. En snydeklient kunne også bare lade være at halvere for de andre. Serveren er den eneste, der regner skade.
- **Halveret kun i `FireHitscan`.** Så virker skjoldet mod Glock og AK47, men ikke mod punch og raketten. Halvér i `ApplyDamage`, som al skade går igennem.
- **Banefilen rettet i hånden.** Serveren nægter at starte med `map hash mismatch`. Eksportér fra World Painter i stedet, og byg klienten igen.
- **Kun serverens banefil er ny.** Klienten viser stadig den gamle bane og afviser med `Server config rejected`. Klient og server skal have samme eksport.
- **`Shield` mangler i `ArenaMapData.PickupTypes`.** Både server og klient afviser banefilen med `pickup N has unknown type "Shield"`.
- **Ringen med collider.** Cursoren lander på ringen ved jeres egne fødder. Aim point'et ligger så inden for dead zone, og skuddet bliver afvist.

## Se også

- [Extending the server](Extending-the-Server): de tre lag, versionsreglen og de andre opskrifter
- [Protocol: Snapshot](Protocol-Snapshot): spiller-entityen før ændringen
- [Protocol: Pickups](Protocol-Pickups): regler og `PickupType`
- [Gameplay: Pickups](Gameplay-Pickups): markører, prefabs og `CreatePickupViews`
- [Gameplay: Your own map](Gameplay-Your-Own-Map): World Painter og eksporten
- [REST API](REST-API): `/api/status` og server browseren
