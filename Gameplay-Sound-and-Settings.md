# Gameplay: Sound & Settings

> **Forudsætninger:** [Gameplay: Overview](Gameplay-Overview), [Gameplay: Weapons & Shots](Gameplay-Weapons-and-Shots), [Gameplay: Characters](Gameplay-Characters)

Al lyd i spillet går gennem én statisk klasse, `SpatialAudio`, og kan skrues ned eller slås fra i indstillingsmenuen `GameMenu` (F1). Begge ligger i basisprojektet (`Assets/Scripts/Gameplay/SpatialAudio.cs` og `Assets/Scripts/Gameplay/UI/GameMenu.cs`). Netværkskoden bestemmer, *hvornår* skud og eksplosioner lyder, og placerer lytteren.

## SpatialAudio

`SpatialAudio.Play` afspiller en lyd én gang på en position i verden:

```csharp
SpatialAudio.Play(AudioClip[] clips, Vector3 position, float volume = 1f,
    float maxDistance = -1f, float pitchJitter = 0.05f, SoundKind kind = SoundKind.Other);
```

Med et array vælges et tilfældigt klip. Der findes også en overload med ét `AudioClip`. For hvert kald laves et GameObject (`"Sound " + clip.name`) med en `AudioSource`, som destrueres, når klippet er spillet færdigt.

| Indstilling | Værdi | Hvorfor |
|---|---|---|
| `spatialBlend` | 1 | Fuld 3D-lyd |
| `rolloffMode` | `Linear` | Unitys logaritmiske standard rækker 500 m. Kursets bane er 144 m bred, så alt ville lyde lige højt overalt |
| `MinDistance` | 4 m | Fuld styrke inden for denne afstand |
| `MaxDistance` | 50 m | Stille herfra. Parameteren `maxDistance` overstyrer pr. kald |
| `dopplerLevel` | 0 | Ingen tonehøjde-wobble ved dash |
| `pitch` | 1 ± `pitchJitter` | Hurtige gentagelser (AK-salve, fodtrin) lyder ikke ens |

`volume` er en skala, hvor 1 er filen som optaget. Den gives til `PlayOneShot`, så den må gerne være over 1; derfor kan felterne i Inspector gå op til 10. `MinDistance` og `MaxDistance` er offentlige statiske felter, så én linje ændrer, hvor langt man hører alt.

### Lytteren

Scenen `Main` har ingen `AudioListener`. Den komplette klients `NetworkBootstrap.UpdateAudioListener` laver `"Audio Listener (player)"`, slår alle andre listeners fra og sætter den på jeres egen figurs forudsagte position, drejet som kameraet. Metoden kører kun, mens I er forbundet; før jeres figur er i spillet, står lytteren ved kameraet. Så betyder "tæt på" tæt på *jer*, ikke på kameraet højt oppe. Basisprojektet har en reserve: `AudioListenerFallback` laver sig selv ved start og står der, hvor kameraet kigger – på den figur, `FixedFollowCamera` følger, ellers ved kameraet. Den slår sig fra, så snart en anden listener er aktiv. Jeres egen netværkskode får altså lyd uden at gøre noget, og laver I jeres egen listener, tager den over.

## Hvilke lyde spilles hvor

| Lyd | Felt (prefab) | Afspilles i | `SoundKind` |
|---|---|---|---|
| Fodtrin | `CharacterVisual._landingSounds`, `_landingVolume` (`PlayerCharacter`) | `CharacterVisual`, hver gang et hop eller en dash lander | `Footstep` |
| Slag, sving | `CharacterVisual._punchSwingSounds`, `_punchSwingVolume` | `CharacterVisual.Punch`, for alle spilleres slag | `Weapon` |
| Slag, træf | `CharacterVisual._punchHitSounds`, `_punchHitVolume` | `CharacterVisual.PlayPunchHit`, kaldt af `NetworkBootstrap.SpawnBlood` ved `PlayerDamaged` med `WeaponId.Punch` | `Weapon` |
| Skud | `WeaponGrip.FireSounds`, `FireVolume` (`Glock`, `AK47`, `RocketLauncher`) | `NetworkBootstrap`: egne skud i `TickShotCosmetics`, andres skud og egne raketter i `PlayFireSound` | `Weapon` |
| Raketeksplosion | `WeaponGrip.ImpactSounds`, `ImpactVolume` (`RocketLauncher`) | `NetworkBootstrap.SpawnRocketExplosion` | `Weapon` |

Lyden følger med modellen: skud og eksplosion hører til våbnets prefab (`WeaponGrip`), fodtrin og slag til figurens prefab (`CharacterVisual`). Udskifter I en lyd, rører I kun prefab'en.

`ImpactSounds` afspilles i dag kun for raketkasteren. `Glock` og `AK47` har tomme lister, og ingen kode spiller en lyd, hvor en kugle lander. Vil I have en kuglelyd, skal I både fylde listen og tilføje kaldet.

### SoundKind og våbenlyde

`SoundKind` har tre værdier: `Other`, `Footstep` og `Weapon`. Typen bestemmer, hvilken af menuens kontakter der gælder for lyden. `Other` påvirkes ikke af menuen.

`WeaponGrip` registrerer sine `FireSounds` og `ImpactSounds` i et statisk `HashSet` i `Awake`. Kalder nogen `SpatialAudio.Play` med `SoundKind.Other` og et klip i det sæt, gøres lyden til `Weapon` (`WeaponGrip.IsWeaponSound`). Så rammer menuens Weapons-kontakt også jeres egen skudkode, selv om I glemmer at angive typen. Et klip kendes først, når et objekt med det `WeaponGrip` er vågnet: en model i en hånd eller en våbenmodel i en pickup i scenen. Angiv derfor `kind:` selv, når I ved, hvad lyden er.

## Indstillingsmenuen (F1)

`GameMenu` er en statisk klasse. Den står ikke i scenen: `[RuntimeInitializeOnLoadMethod(AfterSceneLoad)]` laver objektet `"Settings menu (F1)"` (`DontDestroyOnLoad`), så menuen findes i både basisprojektet og den komplette klient.

| Medlem | Hvad |
|---|---|
| `GameMenu.Open` | `bool`, sand mens menuen er åben. F1 skifter, Esc lukker, knappen Close lukker |
| `GameMenu.Sections` | `event Action`, ekstra sektioner, tegnet med `GUILayout` øverst i menuen i den rækkefølge, de blev tilføjet |
| `GameMenu.DrawSound()` | Lydsektionen: Footsteps og Weapons, hver med kontakt og volumen fra 0 til 200 %. Gemmer med `SpatialAudio.SaveSettings()`, når noget ændres |
| `GameMenu.MenuSlider(value, min, max, options)` | En slider, der kan ses på den sorte baggrund: grå skinne, hvid knap, rav-farvet under musen og mens den trækkes |

Menuen er et 480 × 420 px sort vindue midt på skærmen, tegnet over alle andre paneler (`GUI.depth = -100`). Rækkefølgen er: overskrift, `Sections`, lydsektionen, Close. Vinduet har fast størrelse og ingen scroll.

Mens menuen er åben, viser `CrosshairFollowMouse` musemarkøren i stedet for crosshair'et. I den komplette klient gør `GameMenu.Open` også `NetworkBootstrap.IsTyping` sand, så et klik på en slider ikke bliver et skud. `Disconnect` lukker menuen.

`NetworkBootstrap` tilføjer sine egne sektioner i `Start` (`GameMenu.Sections += DrawSettingsSections`) og fjerner dem i `OnDestroy`:

- **Show stats:** stats-HUD'en øverst til venstre til eller fra (se [Gameplay: UI](Gameplay-UI)).
- **Netcode:** `EnablePrediction`, `EnableReconciliation`, `EnableInterpolation`, og sliders for `SimulatedLatencyMs` (0-300 ms hver vej) og `SimulatedJitterMs` (0-100 ms). Værdierne gives til `NetworkClient` i hver `OnGUI`, så det virker uden at forbinde igen.

## PlayerPrefs-nøgler

| Nøgle | Type, standard | Ejer | Gemmes |
|---|---|---|---|
| `kka.sound.footsteps` | int, 1 | `SpatialAudio` (Gameplay) | Når lydsektionen ændres |
| `kka.sound.footstepsVolume` | float, 1 | `SpatialAudio` | Samme |
| `kka.sound.weapons` | int, 1 | `SpatialAudio` | Samme |
| `kka.sound.weaponsVolume` | float, 1 | `SpatialAudio` | Samme |
| `kka.ui.stats` | int, 1 | `NetworkBootstrap` | Når Show stats ændres |
| `kka.connect.host`, `.port`, `.user`, `.password`, `.latency`, `.browse` | Inspector-værdien | `NetworkBootstrap` | Ved Connect og Create account |

Latency fra menuens slider gemmes altså først ved næste Connect. Jitter og de tre netcode-kontakter gemmes ikke. Passwordet ligger som klartekst på maskinen (på Windows i registreringsdatabasen).

## Sådan tilføjer I en indstillingssektion

1. Skriv en metode, der tegner sektionen med `GUILayout`. Brug `GameMenu.MenuSlider` til sliders, så de kan ses på den sorte baggrund.
2. Tilmeld den: `GameMenu.Sections += DrawMySection;` i `Start` (eller `OnEnable`), og afmeld den igen i `OnDestroy` (eller `OnDisable`). `Sections` er statisk, så en glemt afmelding peger på et destrueret objekt.
3. Gem værdien med `PlayerPrefs.SetInt`/`SetFloat` og en egen nøgle med præfikset `kka.`, og kald `PlayerPrefs.Save()`. Læs den i `Start`, ikke i en `MonoBehaviour`'s feltinitialisering; Unity tillader ikke PlayerPrefs dér.
4. Hører indstillingen til gameplay, så læg komponenten i `Assets/Scripts/Gameplay`. Hører den til netværket (som netcode-kontakterne), så læg den i netværkskoden.
5. Hold sektionen kort: vinduet er 420 px højt, og indhold udenfor klippes af.

## Sådan tilføjer I en lydtype

Eksempel: en egen kontakt for pickup-lyde.

1. `SpatialAudio.cs`: tilføj `Pickup` til `enum SoundKind`, felterne `PickupsEnabled` og `PickupsVolume` (læst med `PlayerPrefs.GetInt("kka.sound.pickups", 1)` og `GetFloat("kka.sound.pickupsVolume", 1f)`), gem dem i `SaveSettings()`, og tilføj en linje i `Factor`: `SoundKind.Pickup => PickupsEnabled ? PickupsVolume : 0f`.
2. `GameMenu.DrawSound()`: tilføj en `GUILayout.Toggle` og en `Slider` som for Weapons, og tag de nye værdier med i `if`-testen og tildelingerne.
3. Afspil lyden med typen, der hvor den sker. Opsamling annonceres med `PickupTaken` (se [Protocol: Pickups](Protocol-Pickups)), så kaldet hører til i `case PickupTaken` i `NetworkBootstrap.DrainTcpMessages`. Pickup'ens view ligger på `_pickupViews[taken.PickupId]`, og et felt `public AudioClip[] PickupSounds;` på `NetworkBootstrap` giver klippene: `SpatialAudio.Play(PickupSounds, view.transform.position, 1f, kind: SoundKind.Pickup)`.
4. Hører lyden til et objekt (en figur, et våben), så læg klippene på dens prefab, ligesom `CharacterVisual` og `WeaponGrip` gør.

Lyd ændrer ikke protokollen. Bruger lyden kun events og snapshot-felter, klienten allerede får, virker den mod den centrale server (lag 1 i [Extending the server](Extending-the-Server)). Se [Protocol: Combat](Protocol-Combat) og [Protocol: Events](Protocol-Events) for de events, der kan udløse lyde.
