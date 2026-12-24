# Contentcheck: wat missen we nog van deze klant?

Voor elke shoot kijk je welke foto's en video's we van de klant al hebben en wat er nog ontbreekt. Wat ontbreekt en op deze
locatie kan, komt op de shootlijst, naast de scripts. Zo brengt de videograaf in één bezoek ook de beelden mee voor Google
Mijn Bedrijf, de website en socials.

Je maakt **geen route of rijplanning** en je maakt geen afspraken met de klant.

## 1. Wat elke klant nodig heeft

| # | Beeld | Foto of video | Vooral voor |
| --- | --- | --- | --- |
| 1 | Zaakvoerder, portret, kijkt in de lens | foto | Google, website |
| 2 | Team samen, in werkkledij | foto | Google, website, vacatures |
| 3 | Gevel met naam of logo, overdag | foto | Google (omslagfoto) |
| 4 | Binnen: toonzaal, salon, kantoor of atelier | foto | Google, website |
| 5 | Voertuigen met belettering | foto | Google, socials |
| 6 | Toestellen, producten of materiaal van dichtbij | foto | Google, website |
| 7 | Aan het werk: ploeg op de werf, behandeling, plaatsing | foto en video | Google, ads (b-roll) |
| 8 | Afgewerkt resultaat | foto en video | Google, ads, website |
| 9 | Voor en na, vanuit hetzelfde standpunt | foto | ads, website, socials |
| 10 | Contact met een klant: advies, plaatsbezoek, overhandiging | foto en video | website, ads |
| 11 | Klant die zijn ervaring vertelt | video | ads, website |

Laat weg wat niet bij de klant past en zeg dat in één regel (een schoonheidssalon heeft geen camionette, een zaak met één
persoon geen teamfoto). Vul aan met wat voor deze klant telt: elk product of elke dienst waarvoor we adverteren, heeft
minstens één eigen beeld van punt 6 of 7.

Vraagt de klant of het team in Client Check om een bepaald beeld, kijk dan eerst of het al bestaat. "Zat niet in de map van
de laatste shoot" is niet hetzelfde als "bestaat niet": oudere foto's staan vaak in "Aanleveringen" of al op Google. Bestaat
het, geef dan de link en laat de gebruiker kiezen of er toch een nieuwe moet komen.

## 2. Waar je kijkt

Kijk in deze volgorde en noteer per beeld waar het staat (link of map).

1. **Client Check** (`search_conversations` en `search_wrike_tasks` met "foto", "shoot" en "beelden"): wat is al gevraagd, wat
   vond de klant niet goed, wat staat al in de shoottaak?
2. **Google Drive**: de map van de klant onder "01. Klanten", met alle submappen. Gebruik de Google Drive-koppeling van de
   gebruiker, of de Drive-map op de computer. Kijk ook in "Aanleveringen": daar staan beelden die de klant zelf stuurde.
3. **NAS**: de klantmap met rauwe beelden. Dat kan alleen op een computer die met de NAS verbonden is. Vraag één keer waar de
   klantmap staat (bv. `/Volumes/…` of `Z:\…`) en lees daar enkel; verplaats, hernoem of wis er niets.
   Kijk in de mappen SCRIPT, BROLL en FOTOS van elke shoot en bekijk van elke video een paar beelden, want de bestandsnaam zegt
   niet wat erin zit. Staan er bestanden op `.ug-tmp`, dan is een upload afgebroken: meld dat, er kunnen beelden ontbreken.
4. **Google Mijn Bedrijf**: welke foto's staan online en van wanneer zijn ze? Heeft de gebruiker de Zapier-koppeling met
   Google Business Profile, gebruik dan twee GET-aanroepen:
   - `https://mybusinessbusinessinformation.googleapis.com/v1/accounts/-/locations?readMask=name,title&pageSize=100` geeft het
     locatienummer van de klant;
   - `https://mybusiness.googleapis.com/v4/accounts/-/locations/<nummer>/media?pageSize=100` geeft de foto's met datum en link.

   Die lijst bevat ook foto's die Google nog niet toont. Kijk voor recente foto's op Google Maps of ze publiek staan.
   Heb je die koppeling niet, open dan het openbare profiel op Google Maps in de browser of vraag een schermafbeelding.
5. **Portaal** (`scripts_van_klant`): welke scripts zijn er en welke b-roll vragen ze?

**Bekijk de beelden zelf.** Een bestandsnaam als `C0062.MP4` zegt niets. Kan je een beeld niet openen, schrijf dan "niet
bekeken" en tel het niet mee als "hebben we". De Google Drive-koppeling opent geen bestanden boven 10 MB: bekijk die in de
Drive-map op de computer of geef de link aan de gebruiker.

## 3. Oordeel per beeld

- **Hebben we**: bekeken, bruikbaar en in de huidige look van de zaak. Met link of map.
- **Vernieuwen**: het bestaat, maar het is ouder dan twee jaar, onscherp, verkeerd van kleur, van voor een verbouwing of
  afgekeurd door de klant. Zeg welke van de vijf.
- Bestaat iets enkel als video terwijl er een **foto** nodig is, zeg dat dan apart. Een beeld uit een video vervangt geen portret.
- **Ontbreekt**: je hebt **alle** bronnen bekeken en het staat nergens.
- **Niet zeker**: je vindt het niet, maar een bron was niet bereikbaar. Schrijf welke. Zeg nooit "ontbreekt" als je de NAS of
  Drive niet kon openen. Is het beeld op deze shoot snel gemaakt, zet het dan toch in de lijst met "NAS nog nakijken" erbij.

Let op voor Google Mijn Bedrijf:
- Gebruik de originele foto, niet een versie die met AI bewerkt is. Draagt een foto een C2PA-label, vraag dat dan eerst na. Laat de videograaf licht en witbalans ter plaatse goed zetten.
- Geen klant herkenbaar in beeld zonder akkoord. Zonder akkoord: enkel handen, rug of detail.

## 4. Wat je toont

Bij een aanvraag voor scripts komt dit blok meteen na de shootlijst per plek. Vraagt de gebruiker enkel wat er nog
ontbreekt, dan toon je alleen dit.

```
Dit missen we nog · <klant> · shoot <datum>
Bekeken: Client Check ✓ · Drive ✓ · NAS ✗ (niet verbonden) · Google ✓ (<aantal>, laatste van <datum>) · portaal ✓

Mee te nemen op deze shoot (belangrijkste eerst)
1. <beeld> · foto/video · <plek> · <wat er precies in beeld komt> · voor <kanaal> · <reden: ontbreekt / vernieuwen, waarom / NAS nog nakijken>
…

Kan niet op deze shoot
- <beeld>: <wat er nodig is, bv. een werf die klaar is>

Niet zeker
- <beeld>: <welke bron nog bekeken moet worden>

Hebben we al
- <beeld>: <link of map>
```

Regels voor de lijst:
- **Hoogstens 6 beelden** per shoot, de belangrijkste eerst. De scripts gaan voor.
- Elke regel is een concrete filminstructie zoals bij de scripts: wat, waar en hoe. Nooit "sfeerbeelden" of "wat foto's van het team".
- Zit een beeld al in de b-roll van een script, zet het er dan niet nog eens bij. Heeft Google er een foto van nodig, schrijf
  dan "ook als foto" bij die b-roll.
- Foto's voor Google liggend of vierkant, video's voor ads verticaal.
- Moet de klant iets voorzien (het voltallige team, een gewassen camionette, een klant die akkoord gaat), zet dat er apart
  onder als "Vooraf te vragen aan de klant". De gebruiker vraagt het zelf, jij verstuurt niets.
