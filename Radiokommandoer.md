# Radiokommandoer – Radio for HomePod v1.0.0

Kommandoene under forutsetter at bryterne er eksponert via HomeKit Bridge og har navnene angitt i Hjem. Bruk «Slå på» og «Slå av» for å styre Home Assistant-bryterne. Det reduserer risikoen for at Siri velger sin egen radiotjeneste i stedet.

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

## Kilder

- [Apple – Styr hjemmet ditt med Siri](https://support.apple.com/no-no/105027)
- [Home Assistant – HomeKit Bridge](https://www.home-assistant.io/integrations/homekit/)
- [Home Assistant – Input boolean](https://www.home-assistant.io/integrations/input_boolean/)
- [Home Assistant – Media player](https://www.home-assistant.io/integrations/media_player/)
- Brukerens bekreftede kommandoer: «Hei Siri, slå på P4» og «Hei Siri, slå av radio» på valgt HomePod.
- Opprinnelig YAML for Spill radio og Stopp avspilling (Marte).
