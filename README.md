# Radio for HomePod – v1.0.0

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmartesv87%2FRadio-HA-HomePod%2Fblob%2Fmain%2Fradio_homepod.yaml)

En gjenbrukbar Home Assistant automation-blueprint for norske radiokanaler på HomePod og andre kompatible mediespillere. Styr radioen fra Home Assistant, Apple Hjem eller Siri.

## Funksjoner

- 23 radiokanalnøkler fra det opprinnelige scriptet.
- Én valgt mediespiller per automasjon; flere rom kan styres uavhengig.
- Hovedbryter, standardkanal og valgfrie individuelle kanalbrytere.
- Kanalbytte ved å slå på ny kanal; forrige kanalbryter slås av.
- Stopp ved å slå av hovedbryteren eller den aktive kanalbryteren.
- Fast volum (30 % som standard), eller behold eksisterende volum.
- Konfigurerbar NRK P1-manifest-ID (standard: Trøndelag).
- NRK henter dynamisk strøm-URL via REST; de andre bruker direkte strøm-URL.

## Krav og begrensninger

- Home Assistant Core 2024.10 eller nyere er angitt som minimum for syntaksen; dette er ikke en bekreftet kompatibilitetsmatrise.
- En fungerende `media_player`-entitet som kan spille aktuelle nettstrømmer, stoppe avspilling og eventuelt endre volum. Blueprinten installerer ikke HomePod-integrasjonen.
- RESTful Command-konfigurasjonen nedenfor for NRK.
- HomeKit Bridge kun dersom Apple Hjem og Siri skal brukes.
- Separate Toggle-helpers for hvert rom. Blueprinten oppretter ikke disse eller HomeKit Bridge automatisk.

Kanal-ID-er og nettadresser er hentet fra et eksisterende oppsett; tilgjengeligheten til hver radiostrøm kan endres hos kringkasterne. V1.0.0 er kontrollert lokalt for YAML-struktur og maler, men ikke kjørt på en ekte Home Assistant-/HomePod-installasjon.

## 1. Konfigurer NRK REST-kommando

Legg dette i `configuration.yaml`. Hvis du allerede har en `rest_command:`-blokk, legg kun undernøkkelen inn i den eksisterende blokken. Har du allerede samme kommando konfigurert, trenger du ikke endre noe.

```yaml
rest_command:
  nrk_radio_manifest:
    url: "https://psapi.nrk.no/playback/manifest/channel/{{ channel_id }}"
    method: GET
    headers:
      Accept: "application/vnd.nrk.psapi+json; version=9; player=tv-player; device=player-core"
```

Kjør konfigurasjonssjekk og last inn konfigurasjonen på nytt (RESTful Command kan lastes på nytt via `rest_command.reload` når integrasjonen allerede er satt opp; start Home Assistant på nytt ved førstegangsoppsett dersom nødvendig).

Du trenger ikke opprette et eget Spill radio-script for denne blueprinten; den inneholder avspillingslogikken selv.

## 2. Opprett helpers

I Home Assistant:

1. Gå til **Settings > Devices & services > Helpers**.
2. Velg **Create helper > Toggle**.
3. Opprett én hovedbryter og én bryter per ønsket kanal for høyttaleren.
4. Har du eksisterende helpers, gjenbruk dem.

Eksempel for kjøkkenet:

| Navn i HA | Entity ID (eksempel) | Navn i Apple Hjem |
|---|---|---|
| Radio Kjøkken | `input_boolean.radio_kjokken` | Radio |
| P1 Kjøkken | `input_boolean.p1_kjokken` | P1 |
| P1+ Kjøkken | `input_boolean.p1plus_kjokken` | P1 Pluss |
| P4 Kjøkken | `input_boolean.p4_kjokken` | P4 |
| P7 Kjøkken | `input_boolean.p7_kjokken` | P7 |
| Radio Rock Kjøkken | `input_boolean.radiorock_kjokken` | Radio Rock |

Opprett bare bryterne du trenger. Egen hovedbryter og egne kanalbrytere kreves for hver høyttaler. Ikke bruk samme helper i flere kanalvalg eller flere automasjoner.

## 3. Installer blueprinten

### Fra lokal YAML-fil

1. Legg `radio_homepod.yaml` i `config/blueprints/automation/radio/radio_homepod.yaml` ved hjelp av for eksempel File editor eller Studio Code Server.
2. Gå til **Settings > Automations & scenes > Blueprints**. Last om automasjonene hvis blueprinten ikke er synlig.
3. Velg **Radio for HomePod – v1.0.0** og opprett en automasjon.

### Fra GitHub

Bruk knappen øverst i denne filen, eller gå til **Settings > Automations & scenes > Blueprints > Import Blueprint** og lim inn denne URL-en, forhåndsvis og importer:

`https://github.com/martesv87/Radio-HA-HomePod/blob/main/radio_homepod.yaml`

## 4. Konfigurer automasjonen

| Felt | Eksempel |
|---|---|
| Høyttaler | `media_player.hpkjokken_2` |
| Hovedbryter for radio | `input_boolean.radio_kjokken` |
| Standard radiokanal | NRK P1 |
| NRK P1-distrikt | `p1_trondelag` |
| Bruk fast startvolum | På |
| Startvolum | 30 % |
| NRK P1 | `input_boolean.p1_kjokken` |
| NRK P1+ | `input_boolean.p1plus_kjokken` |
| P4 | `input_boolean.p4_kjokken` |
| P7 | `input_boolean.p7_kjokken` |
| Radio Rock | `input_boolean.radiorock_kjokken` |

Kanalgruppene kan utvides ved behov. Velg **maksimalt én** helper i hvert kanalfelt (velgeren tillater flere teknisk for å støtte tomme valg). La ubrukte felt stå tomme. Standardkanalen kan spilles også uten egen kanalbryter; det anbefales å knytte en bryter til standardkanalen for tydelig status.

Bruk kun en gyldig NRK-manifest-ID for et annet P1-distrikt. Andre distrikts-ID-er er ikke verifisert i denne versjonen.

Gi automasjonen et romspesifikt navn, for eksempel **Radio – Kjøkken**. Gjenta med andre mediespillere og egne helpers om ønskelig.

### Overgang fra tidligere automasjoner

Behold det eksisterende oppsettet som sikkerhetskopi. Før blueprinten tas i bruk på et rom, deaktiver gamle radioautomasjoner som reagerer på de samme helperne (for eksempel Radio Siri – Kjøkken og eventuell status-/stoppautomasjon). Sett bryterne til av og stopp radioen manuelt før du aktiverer den nye automasjonen. Da unngår du konkurrerende avspillingskommandoer. Ikke slett det felles Spill radio-scriptet hvis andre automasjoner fortsatt bruker det.

## 5. Apple Hjem og Siri

1. Gå til **Settings > Devices & services** og konfigurer eller bruk din eksisterende **HomeKit Bridge**.
2. Eksponer hovedbryteren og ønskede kanalbrytere (`input_boolean`) til Hjem. Hvis en bridge allerede er satt opp, oppdater dens entitetsvalg i stedet for å opprette duplikater.
3. Legg hver HomePod og tilhørende brytere i samme rom i Hjem-appen. Bruk samme korte kanalnavn (for eksempel P4) i hvert rom, men separate helper-ID-er i Home Assistant.
4. Du kan slå på og av radioen med bryterne i Hjem eller med Siri.

## Siri – start, kanalbytte og stopp

Du kan bruke samme korte kommando på hver HomePod, uten å si hvilket rom du er i. I det eksisterende oppsettet fungerer for eksempel **«Hei Siri, slå på P4»** på HomePod-en du snakker til.

### Anbefalt oppsett: samme kanalnavn, forskjellige rom

- Opprett separate helpers og en automasjon for hver HomePod i Home Assistant.
- Gi den tilsvarende kanalbryteren samme korte navn i Apple Hjem i hvert rom, for eksempel **P4**. Helpernes entity-ID-er i Home Assistant må fortsatt være forskjellige.
- Plasser hver HomePod og bryterne som er knyttet til den, i samme rom i Hjem-appen.
- Bruk samme oppsett for hovedbryteren **Radio** og øvrige kanaler.

Eksempel for P4 (entity-ID-ene for bad og soverom er eksempler):

| Rom i Apple Hjem | Helper i Home Assistant | Navn i Apple Hjem |
|---|---|---|
| Kjøkken | `input_boolean.p4_kjokken` | P4 |
| Bad | `input_boolean.p4_bad` | P4 |
| Soverom | `input_boolean.p4_soverom` | P4 |

Si «Hei Siri, slå på P4» til HomePod-en på kjøkkenet for å starte P4 der. Si samme kommando til HomePod-en på soverommet for å starte P4 på soverommet. Siri bruker romtilknytningen i Apple Hjem; blueprinten styrer mediespilleren som er tilordnet helperen. Det kreves ikke noen egen Siri-kommando eller talegjenkjenning i blueprinten.

### Kommandoer til HomePod-en du snakker med

| Ønsket handling | Si til Siri |
|---|---|
| Start standardkanalen | «Hei Siri, slå på Radio.» |
| Start NRK P1 | «Hei Siri, slå på P1.» |
| Start NRK P1+ | «Hei Siri, slå på P1 Pluss.» |
| Start eller bytt til P4 | «Hei Siri, slå på P4.» |
| Start eller bytt til P7 | «Hei Siri, slå på P7.» |
| Start eller bytt til Radio Rock | «Hei Siri, slå på Radio Rock.» |
| **Stopp radioen (anbefalt)** | **«Hei Siri, slå av radio»** |
| Stopp aktiv P4 | «Hei Siri, slå av P4.» |
| Sjekk bryterstatus | «Hei Siri, er Radio slått på?» |

For øvrige kanaler bruker du «Hei Siri, slå på [kanalnavn]», med navnet du har gitt bryteren i Apple Hjem. Både «Hei Siri, slå på P4» og «Hei Siri, slå av radio» er bekreftet brukt i eksisterende oppsett. Bruk sistnevnte for å stoppe radioen uansett hvilken kanal som spiller. De øvrige kommandoene er eksempler med tilsvarende navngivning. Siris tolkning kan variere.

### Styr radioen i et annet rom

Hvis du ønsker å styre en annen HomePod, eller Siri velger feil rom, kan du spesifisere rommet:

- «Hei Siri, slå på P4 på kjøkkenet.»
- «Hei Siri, slå på P4 på soverommet.»
- «Hei Siri, slå av Radio på badet.»

Hvis flere HomePod-er har samme romtilknytning i Apple Hjem, kan det være nødvendig å bruke egne bryternavn for å skille dem. Test romstyringen etter oppsett.

Ikke bruk «Spill P4» dersom du vil styre Home Assistant-bryteren; Siri kan tolke det som en direkte medieforespørsel. Volum kan styres separat med HomePod/Siri eller mediespilleren. Stopp via hovedbryteren for å synkronisere bryterne.

## Home Assistant – Developer tools > Actions

Bruk eksisterende helper-ID-er eller erstatt dem med dine egne. Disse handlingene utløser blueprinten når bryteren endrer status.

**Start standardkanal:**

```yaml
action: input_boolean.turn_on
target:
  entity_id: input_boolean.radio_kjokken
```

**Start P1 eller bytt til P1:**

```yaml
action: input_boolean.turn_on
target:
  entity_id: input_boolean.p1_kjokken
```

**Bytt til P4:**

```yaml
action: input_boolean.turn_on
target:
  entity_id: input_boolean.p4_kjokken
```

**Stopp radioen:**

```yaml
action: input_boolean.turn_off
target:
  entity_id: input_boolean.radio_kjokken
```

**Stopp aktiv kanal:**

```yaml
action: input_boolean.turn_off
target:
  entity_id: input_boolean.p4_kjokken
```

**Volum til 30 % på kjøkkenet:**

```yaml
action: media_player.volume_set
target:
  entity_id: media_player.hpkjokken_2
data:
  volume_level: 0.30
```

Eksempel på direkte mediespillerstyring (omgår blueprintens bryterstyring):

```yaml
action: media_player.media_stop
target:
  entity_id: media_player.hpkjokken_2
```

Bruk normalt hovedbryteren i stedet. Direkte start/stopp via andre integrasjoner, eller «Run actions» på automasjonen, synkroniserer ikke kanalbryterne. En helper som allerede er på, endrer ikke status ved ny turn_on; slå av og på ved behov for å starte på nytt.


Se også [Radiokommandoer.md](Radiokommandoer.md) for en separat kommandoreferanse.

## Kanalliste

| Kanal | Intern nøkkel |
|---|---|
| NRK P1 | p1 |
| NRK P1+ | p1plus |
| NRK P2 | p2 |
| NRK P3 | p3 |
| NRK P3 Musikk | p3musikk |
| NRK mP3 | mp3 |
| NRK Nyheter | nyheter |
| NRK Jazz | jazz |
| NRK Klassisk | klassisk |
| NRK Sport | sport |
| P4 | p4 |
| P5 | p5 |
| P6 | p6 |
| P7 | p7 |
| P8 | p8 |
| P9 | p9 |
| P10 | p10 |
| P11 | p11 |
| P12 | p12 |
| Radio Norge | radionorge |
| Radio Rock | radiorock |
| Topp 40 | topp40 |
| Vinyl | vinyl |

## 6. Test og feilsøking

Test først ett rom i Home Assistant, før du prøver Siri.

| Test | Forventet resultat |
|---|---|
| Slå på hovedbryter | Standardkanalen starter. En tilkoblet standardkanalbryter tennes. |
| Velg en annen kanal | Ny kanal starter, gammel kanalbryter slås av, hovedbryter forblir på. |
| Slå av aktiv kanal | Hovedbryter slås av, valgt høyttaler stopper. |
| Slå av hovedbryter | Alle kanalbrytere for rommet slås av, valgt høyttaler stopper. |
| Start radio i et annet rom | Første rom påvirkes ikke. |
| Behold eksisterende volum | Ikke send volumkommando. |
| NRK og direktekanal | Test minst NRK P1 og P4 for å sjekke begge avspillingsmetoder. |
| Si «Hei Siri, slå på P4» til HomePod på kjøkkenet | P4 starter på kjøkkenet uten at andre rom påvirkes. |
| Si samme kommando til HomePod på soverommet | P4 starter på soverommet med soverommets egne helpers. |

**Bryterstatus:** Blueprinten bruker ønsket radiostatus fra helperne, ikke HomePods kortvarige idle-/paused-status. Det er bevisst valgt for å unngå at HomeKit-bryteren slås av under oppstart. Det betyr at stopp fra HomePods egne avspillingskontroller, eksterne avspillingsfeil eller direkte bruk av andre scripts ikke nødvendigvis blir reflektert. Stopp via hovedbryteren. Etter en HA-omstart kan helperstatus gjenopprettes uten at radioen spiller; slå av og på for nytt valg.

**NRK starter ikke:** Kontroller at `rest_command.nrk_radio_manifest` finnes, at manifest-ID er riktig og at REST-responsen inneholder en URL. Se automasjonens **Traces** for feilmeldinger.

**Ingen kanaler spiller:** Kontroller at riktig spiller er valgt, kan spille URL-er og er tilgjengelig. Sjekk at hver helper er unik, og at ikke gamle automasjoner bruker samme helper. Test med Developer tools > Actions.

**Siri velger feil radio:** Kontroller at både HomePod og kanalbryter ligger i riktig rom i Apple Hjem, og at blueprintens automasjon peker mot riktig mediespiller. Si «Slå på [bryternavn]», ikke «Spill [kanal]». Prøv å angi rommet eksplisitt eller et mer særpreget bryternavn hvis Siri fortsatt tolker kommandoen feil.

**Raskt kanalbytte:** Hendelser håndteres i kø per rom, med kontroll av siste brytervalg for å unngå at eldre hendelser overskriver nyere. Avspillingskommandoer som allerede er sendt kan ta tid; vent gjerne til ny kanal er startet. Integrasjonens avspillingsrespons er ikke verifisert automatisk. Hvis spilleren avviser en kommando, kan en helper fortsatt vise ønsket status og må eventuelt slås av manuelt.

**Teststatus:** Lokal YAML- og maltest er ikke det samme som full Home Assistant-validering. Test på egen installasjon før bruk av flere rom.

## Kilder

- Brukerens bekreftede kommandoer: «Hei Siri, slå på P4» og «Hei Siri, slå av radio» på valgt HomePod.
- Opprinnelige brukerleverte YAML-konfigurasjoner: Spill radio, Stopp avspilling og rest_command.nrk_radio_manifest.
- [Home Assistant – Blueprint schema](https://www.home-assistant.io/docs/blueprint/schema/)
- [Home Assistant – Blueprint selectors](https://www.home-assistant.io/docs/blueprint/selectors/)
- [Home Assistant – RESTful Command](https://www.home-assistant.io/integrations/rest_command/)
- [Home Assistant – Input boolean](https://www.home-assistant.io/integrations/input_boolean/)
- [Home Assistant – Media player](https://www.home-assistant.io/integrations/media_player/)
- [Home Assistant – HomeKit Bridge](https://www.home-assistant.io/integrations/homekit/)
- [Apple – Styr hjemmet ditt med Siri](https://support.apple.com/no-no/105027)
