# Gameplay: UI

> **Forudsætninger:** [Gameplay: Overview](Gameplay-Overview), [Protocol: Snapshot](Protocol-Snapshot), [Protocol: Events](Protocol-Events)

Klienten har to slags UI, og de bor to forskellige steder:

| Slags | Hvor | Hvad |
|---|---|---|
| **IMGUI** (`OnGUI`) | `NetworkBootstrap` (netværkskode) | Connect-panelet, stats-HUD'en, chat, kill feed, death overlay, scoreboard, leaderboard |
| **Canvas** (uGUI + TextMeshPro) | `Assets/Scripts/Gameplay/UI` (basisprojektet) | `StatusHud`, `ActionBar`/`ActionButton`, crosshair'et, `DashCooldownIcon` |

IMGUI-panelerne er udviklerværktøjer, der læser direkte i `NetworkBootstrap`'s egne felter. Canvas-komponenterne er "billeder af tilstand": de har en offentlig metode, som `NetworkBootstrap` kalder hver frame, og de ved ikke, hvor tallene kommer fra. Indstillingsmenuen (F1) er også IMGUI, men ligger i basisprojektet; se [Gameplay: Sound & Settings](Gameplay-Sound-and-Settings).

## Canvas-UI'et i basisprojektet

Alle canvas-komponenter står i scenen `Main`: `Action Bar`, `Status Hud` og `Dash Icon` under `HUD Canvas`, og `Crosshair` under `Crosshair Canvas`. De er koblet til `NetworkBootstrap` gennem felterne `ActionBar`, `StatusHud`, `DashCooldownIcon` og `Crosshair`.

| Komponent | Metode | Kaldes fra | Data |
|---|---|---|---|
| `StatusHud` | `Set(int health, int ammo, bool showAmmo)` | `UpdateActionBar` | `_me.Health`, `_me.Ammo` fra snapshottet; `showAmmo` er falsk for melee (`WeaponStats.For(...).IsMelee`) |
| `ActionBar` | `Refresh(byte ownedWeapons, WeaponId activeWeapon)` | `UpdateActionBar` | `_me.OwnedWeapons` fra snapshottet og `DisplayedWeapon` (det forudsagte våben) |
| `DynamicCrosshair` | `SetSpread(float)`, `SetVisible(bool)` | `UpdateCrosshair` | `_cosmeticBloom`, klientens spejling af serverens spread |
| `DashCooldownIcon` | `Set(int ticksLeft, int totalTicks, float tickRate)` | `UpdateDashIcon` | `_predictedDash.CooldownTicks`, `GameConstants.DashCooldownTicks` (150), `GameConstants.TickRate` (30) |

`ActionBar` og `DashCooldownIcon` slås fra med `SetActive(false)`, når I ikke er i spillet, og crosshair'et skjules med `SetVisible(false)`.

### StatusHud

Health nederst til venstre og ammo nederst til højre, som i Counter-Strike. Felterne `_healthText`, `_ammoGroup` og `_ammoText` peger på TMP-tekster i scenen. Ved health på eller under `_lowHealthThreshold` (25) skifter tallet til `_lowHealthColor` (rød). `_ammoGroup` skjules, når `showAmmo` er falsk, fordi en knytnæve ikke har ammo.

### ActionBar og ActionButton

`ActionBar._slots` er en liste af `Slot { Weapon, Button, Icon }`. I scenen er der fire slots: `Punch`, `Glock`, `Ak47`, `RocketLauncher`. Tasten, der står på en slot, er dens plads i listen + 1 (`ActionButton.SetKeyLabel`). Selve tasterne læses i `NetworkBootstrap.CollectWeaponSwitchKeys` (1 = Punch, 2 = Glock, 3 = Ak47, 4 = RocketLauncher), så listen og tasterne skal passe sammen.

`Refresh` regner for hver slot ud, om våbnet er ejet (`ownedWeapons & 1 << (int)slot.Weapon`), og kalder `ActionButton.SetWeapon(icon, owned, selected)`. Knappen viser ikonet, når våbnet er ejet, og ellers den tomme ramme (`_background`). Den skalerer blødt mod tre størrelser: `_missingScale` (0,8) for ikke ejet, 1 for ejet og `_selectedScale` (1,2) for våbnet i hånden.

Fordi `activeWeapon` er det **forudsagte** våben, lyser den nye slot med det samme, I trykker, i stedet for en round trip senere.

### Crosshair'et

Tre komponenter på objektet `Crosshair`:

- **`ProceduralCrosshair`** er en `Graphic`, der tegner crosshair'et som mesh. Stilarter: `Cross`, `Circle`, `Dot`, `CrossAndCircle` (standard), `None`. Egenskaben `Spread` skubber armene og ringen udad.
- **`DynamicCrosshair`** omsætter spread i grader til pixels (`_spreadMultiplier`, 6 i koden, 3 i scenen). Når spread vokser, springer crosshair'et op med det samme; når det falder, glider det tilbage med `_contractSpeed`.
- **`CrosshairFollowMouse`** flytter crosshair'et hen til musen (Input System). Når crosshair'et er skjult, når menuen (`GameMenu.Open`) er åben, eller når musen er over et UI-element, skjuler den crosshair'et og viser den almindelige musemarkør.

`ProceduralCrosshair` og `CrosshairFollowMouse` ligger i Gameplay-mappen, men uden namespace.

Spread kommer fra `TickShotCosmetics`: den bruger `SpreadModel.OnShot` og `SpreadModel.Decay` fra Shared, altså samme regel som serveren. Se [Protocol: Combat](Protocol-Combat).

### DashCooldownIcon

En mørk radial overlay (`_overlay`, `Image.Type.Filled`, `Radial360`) dækker ikonet og trækker sig tilbage med uret, mens cooldown løber ned. `_secondsText` viser de hele sekunder, der er tilbage. Når dash er klar igen, popper ikonet (`_readyPopScale` 1,25 i `_readyPopSeconds` 0,2 s). Ikonet får den forudsagte dash-tilstand, så det starter på tastetrykket.

## IMGUI i NetworkBootstrap

`NetworkBootstrap.OnGUI` tegner kun connect-panelet, indtil I er forbundet. Derefter tegner den resten hver frame. Teksten er hvid, og panelerne i spillet har `HudPanel` som baggrund, en sort flade med 65 % alpha (connect-panelet er helt sort).

| Panel | Metode | Vises | Data |
|---|---|---|---|
| Connect | `DrawConnectPanel` | Før forbindelse | Felterne `Host`, `Port`, `Username`, `Password`, `SimulatedLatencyMs`; knapperne Connect, Create account, Find LAN servers, Browse, Quick join |
| Stats-HUD | `DrawHud` | Øverst til venstre, når "Show stats" er slået til | HP, våben, ammo, frags, deaths fra `_me`; serverinfo fra `ServerInfoMessage`; inputs, heartbeats, reconciliations og `bitMismatches` fra `NetworkClient` og prediction |
| Tastehjælp | `DrawKeyHint` | I stedet for stats-HUD'en, når den er slået fra | Konstanten `KeyHint` |
| Death overlay | `DrawDeathOverlay` | Når `_me.State` er `Dead` | "YOU DIED", nedtælling fra `GameConstants.RespawnDelaySeconds` (2 s), derefter "CLICK (fire) TO RESPAWN" |
| Chat | `DrawChat` | Nederst til venstre | De sidste 10 linjer fra `ChatBroadcast`. Enter åbner og sender, Esc annullerer (`HandleChatKeys`) |
| Kill feed | `DrawFeed` | Øverst til højre | Højst 6 linjer, hver i 6 s: `PlayerJoined`, `PlayerLeft`, `PlayerDied`, `PickupTaken`, `RocketExploded` |
| Scoreboard | `DrawScoreboard` | Mens Tab holdes | Spillerne fra det sidste snapshot, sorteret efter frags (flest først) og så deaths. Navne fra `_usernames` |
| Leaderboard | `DrawLeaderboard` | Mens L holdes | `GET /api/leaderboard`, hentet når L trykkes ned. Se [REST API](REST-API) |

Navnene i scoreboardet kommer fra TCP-events, for snapshottet har kun id'er: `_usernames` fyldes fra `LoginResponse` (jeres eget navn), `PlayerJoined` og `PlayerDied`. Serveren sender hele listen af spillere som `PlayerJoined`, når I logger ind.

Mens chatten eller menuen er åben, er `IsTyping` sand, og så læser spillet hverken taster eller klik.

## Sådan tilføjer I et nyt UI-element

Et canvas-element (fx en tæller for frags):

1. Lav en komponent i `Assets/Scripts/Gameplay/UI`, namespace `KnockKnockArena.Gameplay`, med en offentlig `Set(...)`-metode og `[SerializeField]`-felter til sine TMP-tekster. Den må ikke referere til netværkskoden.
2. Byg objektet under `HUD Canvas` i scenen `Main`, og træk teksterne ind i komponentens felter.
3. I `NetworkBootstrap`: tilføj et felt af komponentens type under `[Header("Gameplay couplings")]`, og træk objektet ind på `Network` i Inspector.
4. Kald `Set(...)` fra `UpdateActionBar` (eller en ny metode, som `Update` kalder) med tal fra `_me` eller snapshottet. Skal elementet reagere på en event, så kald det fra den relevante `case` i `DrainTcpMessages`.
5. Skjul det uden for spillet, som `UpdateActionBar` gør: `_client == null || !_client.InGame || _me == null`.

En ny slot i action-baren (et nyt våben): tilføj en `Slot` med det nye `WeaponId`, en `ActionButton` og et ikon i `ActionBar._slots`, og en ny tast i `CollectWeaponSwitchKeys`. Selve våbnet er beskrevet i [Gameplay: Weapons & Shots](Gameplay-Weapons-and-Shots) og [Extending the server](Extending-the-Server).

Et nyt IMGUI-panel: skriv en `DrawXxx()`-metode i `NetworkBootstrap` og kald den fra `OnGUI`. Brug `HudPanel` som baggrund, så den hvide tekst kan læses på den lyse bane.

Viser elementet noget, klienten allerede får, virker det mod den centrale server (lag 1). Kræver det nye felter i snapshottet eller en ny event, er det lag 3: bump versionen.
