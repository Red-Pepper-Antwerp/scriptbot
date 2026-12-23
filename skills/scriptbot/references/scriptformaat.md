# Scriptformaat

Een script is de tekst (titel, 2 hooks, de takes) met per hook en per take één concrete regel **Filmen**. Geen
montage en geen visuele hook: dat doet de videobot zelf.

## Opbouw

```
Bovenaan de oplevering, één keer: Aanbod (7-10 s) en Oproep (30-35 s), gelijk in alle scripts,
één keer algemeen opgenomen.

S<n> · <titel>
Invalshoek: <één regel>

H1  <prijsvraag> + <lead>    Filmen: …   ← met "bereken het in 2 minuten"
H2  <twijfelvraag> + <lead>  Filmen: …   ← een veelgestelde vraag die doet stoppen met scrollen

Aanbod                       Filmen: niets, algemene opname
T1  <punt 1>                 Filmen: …
T2  <punt 2 + haakje>        Filmen: …
T3  <punt 3 = het antwoord>  Filmen: …
Oproep                       Filmen: niets, algemene opname

Shootlijst per plek (alle scripts samen)

Feiten: <feit> (<bron>, <datum>) · …
Controle: Nieuw ✓ · prijsvraag met 2 minuten ✓ · twijfelvraag ✓ · body beantwoordt de hook ✓ · open loop tot punt 3 ✓ ·
          aanbod voor 10 s ✓
```

Elke hook is een aparte video. Ze delen de takes alleen als die op beide hooks antwoorden (SKILL.md, stap 5). Richtduur standaard ±35 s, of wat de gebruiker vraagt.

## Feiten
Per feit: *wat* (letterlijk zoals in het script), *bron* (gesprek of mail in Client Check + datum). Een feit zonder bron komt
niet in het script. Bedragen met "vanaf" of "ongeveer"; een promotie alleen met einddatum.

## Wat de klant ziet in het portaal
De titel, de hooks als "Opening 1" en "Opening 2", en daarna de takes als lopende tekst.

## Voorbeeld (testklant, VERZONNEN feiten, alleen om het formaat te tonen)

**S1 · Wat kost een nieuw plat dak?**
Invalshoek: de prijsvraag die elke eigenaar heeft

- **Aanbod** Je eigen prijs bereken je hieronder. Maar kijk eerst dit.
- **Oproep** Bereken in 2 minuten wat jouw plat dak kost. Klik hieronder.

- **H1** Wat kost een nieuw plat dak? Bereken het in 2 minuten. Drie dingen bepalen je prijs en het derde zie je pas als het dak openligt.
  Filmen: op het dak, recht in de lens, veel ruimte boven het hoofd.
- **H2** Twee offertes voor je plat dak. Waarom is de ene zoveel duurder? Dat zit in drie dingen en het derde zie je pas als het dak openligt.
  Filmen: aan de dakrand, een offerte in elke hand.

| Take | Tekst | Filmen |
| --- | --- | --- |
| Aanbod | Zie bovenaan. | Niets filmen: algemene opname. |
| T1 | Eén: de oppervlakte. Een nieuw plat dak begint vanaf ongeveer 85 euro per vierkante meter. | B-roll: rolmeter over het dak (5 s) · overzicht van het dak (5 s). |
| T2 | Twee: wat erin zit. De oude laag eraf, isolatie en een nieuwe dichting. Staat dat er niet in, dan betaal je het achteraf. En dan het derde. | B-roll: oude dakbedekking lostrekken (5 s) · isolatieplaat leggen (5 s) · dichting branden (5 s). |
| T3 | De staat van je dak onder die oude laag. Is het hout nat, dan moet het eruit. Vraag dus altijd wat dat kost voor je tekent. | Spreker knielt bij het open dak, wijst op het hout. |
| Oproep | Zie bovenaan. | Niets filmen: algemene opname. |

Punt 3 beantwoordt H1 (wat de prijs bepaalt) en H2 (waarom de ene offerte duurder is).

Feiten: "vanaf ongeveer 85 euro per vierkante meter" (onboardingcall, 12/11)
Controle: Nieuw ✓ · prijsvraag met 2 minuten ✓ · twijfelvraag ✓ · body beantwoordt de hook ✓ · open loop tot punt 3 ✓ · aanbod voor 10 s ✓ · filmen ✓

**Shootlijst (werf)**
1. Op het dak, recht in de lens: H1
2. Aan de dakrand: H2
3. Bij het open dak: T3
4. B-roll: rolmeter · overzicht dak · oude dakbedekking lostrekken · isolatieplaat leggen · dichting branden (elk ±5 s)
5. Aanbod en oproep: één keer, voor alle scripts

## JSON voor `script_zetten`

```json
{
  "titel": "Wat kost een nieuw plat dak?",
  "invalshoek": "de prijsvraag die elke eigenaar heeft",
  "hooks": [
    { "id": "H1", "tekst": "Wat kost een nieuw plat dak? Bereken het in 2 minuten. Drie dingen bepalen je prijs en het derde zie je pas als het dak openligt.",
      "filmen": { "plek": "op het dak", "actie": "recht in de lens, veel ruimte boven het hoofd" } },
    { "id": "H2", "tekst": "Twee offertes voor je plat dak. Waarom is de ene zoveel duurder? Dat zit in drie dingen en het derde zie je pas als het dak openligt." }
  ],
  "takes": [
    { "id": "Aanbod", "tekst": "Je eigen prijs bereken je hieronder. Maar kijk eerst dit.",
      "filmen": { "actie": "niets filmen: algemene opname voor alle scripts" } },
    { "id": "T2", "tekst": "Twee: wat erin zit. De oude laag eraf, isolatie en een nieuwe dichting. Staat dat er niet in, dan betaal je het achteraf. En dan het derde.",
      "filmen": { "plek": "op het dak", "actie": "alleen b-roll",
                  "extra_beeld": ["oude dakbedekking lostrekken (5 s)", "isolatieplaat leggen (5 s)", "dichting branden (5 s)"] } },
    { "id": "Oproep", "tekst": "Bereken in 2 minuten wat jouw plat dak kost. Klik hieronder.",
      "filmen": { "actie": "niets filmen: algemene opname voor alle scripts" } }
  ],
  "feiten": [
    { "tekst": "vanaf ongeveer 85 euro per vierkante meter", "bron": "onboardingcall", "datum": "2026-11-12", "take": "T1" }
  ]
}
```
In het portaal staan aanbod en oproep wel in elk script, zodat de klant de volledige tekst leest.
`filmen` per hook en take: `plek`, `actie`, en bij b-roll `extra_beeld` (één shot per gezegd ding). Geen `montage`.
