# Scriptformaat

Een script is de tekst (titel, 2 hooks, de takes) met per hook en per take één concrete regel **Filmen**. Geen
montage en geen visuele hook: dat doet de videobot zelf.

## Opbouw

```
Bovenaan de oplevering, één keer: Vast slot voor alle scripts = calculatortekst + CTA (letterlijk),
één keer algemeen opgenomen, achteraan in elke video. Geen aparte CTA per script.

S<n> · <titel>
Invalshoek: <één regel>

H1  <prijsvraag>             Filmen: …   ← met "bereken het in 2 minuten"
H2  <twijfelvraag>           Filmen: …   ← een veelgestelde vraag die doet stoppen met scrollen

T1  <zin>                    Filmen: …
…
Slot  vast slot: calculatortekst + CTA (zie bovenaan)   Filmen: niets, algemene opname

Shootlijst per plek (alle scripts samen)

Feiten: <feit> (<bron>, <datum>) · …
Controle: Nieuw ✓ · prijsvraag met 2 minuten ✓ · twijfelvraag ✓ · hooks sluiten aan ✓ · vast slot ✓
```

Elke hook is een aparte video met dezelfde takes. Richtduur standaard ±35 s, of wat de gebruiker vraagt.

## Feiten
Per feit: *wat* (letterlijk zoals in het script), *bron* (gesprek of mail in Client Check + datum). Een feit zonder bron komt
niet in het script. Bedragen met "vanaf" of "ongeveer"; een promotie alleen met einddatum.

## Wat de klant ziet in het portaal
De titel, de hooks als "Opening 1" en "Opening 2", en daarna de takes als lopende tekst.

## Voorbeeld (testklant, VERZONNEN feiten, alleen om het formaat te tonen)

**S1 · Wat kost een nieuw plat dak?**
Invalshoek: de prijsvraag die elke eigenaar heeft

- **H1** Wat kost een nieuw plat dak nu eigenlijk? Bereken het in 2 minuten.
  Filmen: op het dak, recht in de lens, veel ruimte boven het hoofd.
- **H2** Lekt je plat dak weer na de eerste regen?
  Filmen: bij de dakrand, wijst naar de oude, gebarsten dakbedekking.

| Take | Tekst | Filmen |
| --- | --- | --- |
| T1 | Bij ons begint een nieuw plat dak vanaf ongeveer 85 euro per vierkante meter. | Op het dak, recht in de lens. |
| T2 | Daarin zit alles: de oude laag eraf, isolatie, en een nieuwe dichting. | B-roll: oude dakbedekking lostrekken (5 s) · isolatieplaat leggen (5 s) · dichting branden (5 s). |
| Slot | Vast slot: calculatortekst + CTA (zie bovenaan). | Niets filmen: algemene opname. |

Feiten: "vanaf ongeveer 85 euro per vierkante meter" (onboardingcall, 12/11)
Controle: Nieuw ✓ · prijsvraag met 2 minuten ✓ · twijfelvraag ✓ · hooks sluiten aan ✓ · vast slot ✓ · filmen ✓

**Shootlijst (werf)**
1. Op het dak, recht in de lens: H1, T1
2. Bij de dakrand: H2
3. B-roll: oude dakbedekking lostrekken · isolatieplaat leggen · dichting branden (elk ±5 s)
4. Vast slot (calculatortekst + CTA): één keer, voor alle scripts

## JSON voor `script_zetten`

```json
{
  "titel": "Wat kost een nieuw plat dak?",
  "invalshoek": "de prijsvraag die elke eigenaar heeft",
  "hooks": [
    { "id": "H1", "tekst": "Wat kost een nieuw plat dak nu eigenlijk? Bereken het in 2 minuten.",
      "filmen": { "plek": "op het dak", "actie": "recht in de lens, veel ruimte boven het hoofd" } },
    { "id": "H2", "tekst": "Lekt je plat dak weer na de eerste regen?" }
  ],
  "takes": [
    { "id": "T2", "tekst": "Daarin zit alles: de oude laag eraf, isolatie, en een nieuwe dichting.",
      "filmen": { "plek": "op het dak", "actie": "alleen b-roll",
                  "extra_beeld": ["oude dakbedekking lostrekken (5 s)", "isolatieplaat leggen (5 s)", "dichting branden (5 s)"] } },
    { "id": "Slot", "tekst": "Daarom hebben wij een gratis online calculator gemaakt. (… volledige calculatortekst …) Benieuwd wat jouw dak kost? Klik hieronder en bereken het zelf.",
      "filmen": { "actie": "niets filmen: vast slot, één algemene opname voor alle scripts" } }
  ],
  "feiten": [
    { "tekst": "vanaf ongeveer 85 euro per vierkante meter", "bron": "onboardingcall", "datum": "2026-11-12", "take": "T1" }
  ]
}
```
In het portaal staat het vaste slot wel als laatste take in elk script (de klant leest de volledige tekst).
`filmen` per hook en take: `plek`, `actie`, en bij b-roll `extra_beeld` (één shot per gezegd ding). Geen `montage`.
