# Protocol: Chat

> **Forudsætninger:** [Protocol: Overview](Protocol-Overview), [Protocol: Login](Protocol-Login)

Chat kræver login. Sendes ChatSend før login, afvises den med `not authenticated`.

---

## ChatSend (type 1, klient → server)

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| version | byte | 1 | Protokolversion = 6 |
| text | string | 2 + N | Chat-beskeden. Tom besked afvises (`empty chat message`) |

Afsenderen identificeres af TCP-forbindelsen – der sendes hverken token eller spiller-id.

### Eksempel: `Hej`

Payload (6 bytes):

```
06           version = 6
03 00        text-længde = 3 bytes
48 65 6A     "Hej"
```

Framet: `06 00 00 00 01 06 03 00 48 65 6A` (length=6, type=1)

**OBS – æøå:** String-længden er i BYTES, ikke tegn. `Hæk` fylder 4 bytes (`48 C3 A6 6B`), fordi `æ` er 2 bytes i UTF-8. Bruger du en forkert encoding, ser serveren spørgsmålstegn – tjek encodingen, FØR du undrer dig over chatten.

---

## ChatBroadcast (type 102, server → alle)

Serveren sender chatlinjen til ALLE spillere – **også afsenderen selv**. Din egen besked skal altså først vises, når den kommer retur fra serveren; så viser alle klienter chatten identisk.

| Felt | Type | Størrelse | Beskrivelse |
|---|---|---|---|
| version | byte | 1 | Protokolversion = 6 |
| playerId | byte | 1 | Afsenderens spiller-id |
| username | string | 2 + N | Afsenderens brugernavn |
| text | string | 2 + N | Chat-beskeden |

### Eksempel: `alice` (spiller 2) skriver `Hej`

Payload (14 bytes):

```
06                    version = 6
02                    playerId = 2
05 00                 username-længde = 5
61 6C 69 63 65        "alice"
03 00                 text-længde = 3
48 65 6A              "Hej"
```

Framet: `0E 00 00 00 66 ...payload...` (length=14, type=102=0x66)
