# Scriptformaat

Een script is de tekst (titel, 2 hooks, de takes) met per hook en per take één concrete regel **Filmen**. Geen
montage en geen visuele hook: dat doet de videobot zelf.

## Opbouw

```
S<n> · <titel>
Invalshoek: <één regel>

H1  <prijsvraag> + <lead>    Filmen: …   ← met "bereken het in 2 minuten"
H2  <twijfelvraag> + <lead>  Filmen: …   ← een veelgestelde vraag die doet stoppen met scrollen

Aanbod                       alleen tekst in beeld, voor seconde 10
T1  <pijn>                   Filmen: …
T2  <wending>                Filmen: …
T3  <antwoord op de hook>    Filmen: …
T4  <slot, pakt hook terug>  Filmen: …
Oproep                       Filmen: …

Shootlijst per plek (alle scripts samen)
Dit missen we nog (contentcheck.md, §4)

Feiten: <feit> (<bron>, <datum>) · …
Controle: Nieuw ✓ · prijsvraag met 2 minuten ✓ · twijfelvraag ✓ · body beantwoordt de hook ✓ · open loop tot T3 ✓ ·
          slot pakt de hook terug ✓ · aanbod voor 10 s in beeld ✓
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

- **H1** Wat kost een nieuw plat dak? Bereken het in 2 minuten. Je legt twee offertes naast elkaar op de keukentafel. De ene is duizenden euro's goedkoper.
  Filmen: aan de keukentafel, twee offertes, bovenaanzicht en dan de spreker.
- **H2** Twee offertes voor je plat dak. Wie van de twee zwijgt over iets? Je zit aan de keukentafel en de goedkoopste lacht je toe.
  Filmen: aan de keukentafel, een offerte in elke hand.
- **Aanbod, tekst in beeld**: Bereken je prijs hieronder

| Take | Tekst | Filmen |
| --- | --- | --- |
| T1 | Je tekent de goedkoopste. Drie weken later ligt je dak open en is het hout nat. Dat stond niet in de offerte. | B-roll: oude dakbedekking lostrekken (5 s) · hand op nat hout (5 s). |
| T2 | Dan maar de duurste? Ook niet. Stel eerst één vraag. | Op het dak, stapt naar de lens. |
| T3 | Wat zit er allemaal in? Bij ons is dat vanaf ongeveer 85 euro per vierkante meter: de oude laag eraf, isolatie en een nieuwe dichting. En we zeggen vooraf wat nat hout extra kost. | B-roll: isolatieplaat leggen (5 s) · dichting branden (5 s). |
| T4 | Dan vergelijk je twee offertes die allebei alles vertellen. | Aan de dakrand, recht in de lens. |
| Oproep | Wat kost jouw dak, alles inbegrepen? Bereken het in 2 minuten. Klik hieronder. | Recht in de lens, wijst naar onder. |

T3 beantwoordt H1 (wat het kost en wat erin zit) en H2 (wat een offerte verzwijgt).

Feiten: "vanaf ongeveer 85 euro per vierkante meter" en "vooraf zeggen wat nat hout extra kost" (onboardingcall, 12/11)
Controle: Nieuw ✓ · prijsvraag met 2 minuten ✓ · twijfelvraag ✓ · body beantwoordt de hook ✓ · open loop tot T3 ✓ · slot pakt de hook terug ✓ · aanbod voor 10 s in beeld ✓ · filmen ✓

**Shootlijst (woning en werf)**
1. Keukentafel: H1, H2
2. Op het dak: T2
3. Aan de dakrand: T4, oproep
4. B-roll: oude dakbedekking lostrekken · hand op nat hout · isolatieplaat leggen · dichting branden (elk ±5 s)

## JSON voor `script_zetten`

```json
{
  "titel": "Wat kost een nieuw plat dak?",
  "invalshoek": "wat een goedkope offerte verzwijgt",
  "hooks": [
    { "id": "H1", "tekst": "Wat kost een nieuw plat dak? Bereken het in 2 minuten. Je legt twee offertes naast elkaar op de keukentafel. De ene is duizenden euro's goedkoper.",
      "filmen": { "plek": "keukentafel", "actie": "twee offertes, bovenaanzicht en dan de spreker" } },
    { "id": "H2", "tekst": "Twee offertes voor je plat dak. Wie van de twee zwijgt over iets? Je zit aan de keukentafel en de goedkoopste lacht je toe." }
  ],
  "takes": [
    { "id": "T1", "tekst": "Je tekent de goedkoopste. Drie weken later ligt je dak open en is het hout nat. Dat stond niet in de offerte.",
      "filmen": { "plek": "op het dak", "actie": "alleen b-roll",
                  "extra_beeld": ["oude dakbedekking lostrekken (5 s)", "hand op nat hout (5 s)"] } },
    { "id": "Oproep", "tekst": "Wat kost jouw dak, alles inbegrepen? Bereken het in 2 minuten. Klik hieronder.",
      "filmen": { "plek": "aan de dakrand", "actie": "recht in de lens, wijst naar onder" } }
  ],
  "feiten": [
    { "tekst": "vanaf ongeveer 85 euro per vierkante meter", "bron": "onboardingcall", "datum": "2026-11-12", "take": "T3" }
  ]
}
```
Het aanbod is tekst in beeld en staat dus niet bij de takes.
`filmen` per hook en take: `plek`, `actie`, en bij b-roll `extra_beeld` (één shot per gezegd ding). Geen `montage`.
