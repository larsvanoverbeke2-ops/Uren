# Urenoverzicht

Een eenvoudige webpagina die je gewerkte uren uit je urenapp omzet in een duidelijk overzicht: totaal aantal uren, overuren, aantal gewerkte dagen, geschat verdiend bedrag en grafieken per maand.

Er is geen server, account of installatie nodig. Alles draait in je browser, en je gegevens verlaten je toestel niet.

## Wat zie je

- **Totaal uren** en **uren per dag** (gemiddeld)
- **Overuren**: alle uren boven de normale uren per dag (standaard 8 uur)
- **Aantal dagen** gewerkt
- **Geschat verdiend bedrag**, zodra je je uurloon invult
- **Grafiek per maand** met normale uren en overuren apart
- **Grafiek per maand** met het verdiende bedrag
- **Tabel per maand** met dagen, uren, overuren en bedrag, plus een totaalrij
- **Jaarkeuze** om één jaar te bekijken

## Bestanden in deze repo

| Bestand | Wat het is |
| --- | --- |
| `index.html` | Het overzicht zelf. Dit is de pagina die online staat. |
| `README.md` | Deze uitleg. |

> Let op: er bestaan twee versies van de pagina. De gewone versie is leeg en je laadt er zelf je export in. De versie "met mijn uren" bevat je uren al ingebouwd. Zet die **niet** in een publieke repo, want dan kan iedereen je uren zien. Gebruik in een publieke repo de lege versie.

## Gebruik

1. Open de pagina (zie "Online zetten" hieronder, of dubbelklik het bestand op je pc).
2. Kies je export uit de urenapp (CSV of Excel) of sleep het bestand op het vak bovenaan.
3. De pagina herkent zelf de kolommen. Je ziet hoeveel dagen gelezen zijn. Klopt iets niet, dan kies je de juiste kolom in de lijstjes.
4. Klik op **Importeren**.
5. Vul bovenaan je **uurloon** in om het verdiende bedrag te zien.

### Instellingen

- **Normale uren per dag**: alles daarboven telt als overuren. Standaard 8.
- **Uurloon**: zonder uurloon wordt er geen bedrag getoond.
- **Overuren betaald als (%)**: 100 betekent hetzelfde uurloon, 150 betekent anderhalf keer zoveel.
- **Jaar**: kies één jaar of alle jaren.

## Nieuwe uren toevoegen

Je kunt zo vaak nieuwe bestanden toevoegen als je wilt, bijvoorbeeld elke maand.

- Exporteer opnieuw uit je urenapp en laad het bestand in dezelfde pagina.
- De pagina onthoudt wat je eerder geladen hebt. Nieuwe dagen worden **toegevoegd**.
- Een dag die al bestond wordt **vervangen** door de nieuwe gegevens. Je kunt dus gerust steeds de hele export van het jaar uploaden, er komt niets dubbel in.
- Meerdere diensten op één dag worden samengeteld. De overuren worden berekend op het totaal van die dag.
- Met de knop **Alle gegevens wissen** onderaan begin je helemaal opnieuw.

### Waar staan mijn gegevens?

In de opslag van je browser, op het toestel en de link waarmee je de pagina opent. Dat betekent:

- Op je telefoon en je computer staan je uren los van elkaar. Laad je export op elk toestel apart.
- Wissen van browsergegevens wist ook je uren. Je export blijft gewoon bestaan, dus je kunt hem opnieuw laden.
- Bewaar daarom je exports ergens, bijvoorbeeld in een map op je pc.

## Online zetten met GitHub Pages

1. Zet het bestand in je repo en hernoem het naar `index.html`.
2. Commit en push de wijziging.
3. Ga in je repo naar **Settings**, dan **Pages**.
4. Kies bij Source "Deploy from a branch", dan je hoofdbranch (meestal `main`) en de map `/ (root)`. Klik op **Save**.
5. Na een paar minuten staat de pagina op `https://jouwnaam.github.io/reponaam/`.

Zet de link op het startscherm van je telefoon om hem altijd bij de hand te hebben.

GitHub Pages is gratis voor publieke repo's. Voor een privé-repo heb je een betaald abonnement nodig.

## Een wijziging op GitHub zetten (commit)

Via de website:

1. Open je repo, klik op **Add file**, dan **Upload files**.
2. Sleep het bestand erin.
3. Schrijf een korte omschrijving en klik op **Commit changes**.

Via de terminal of een Codespace:

```
git add index.html
git commit -m "uren overzicht bijgewerkt"
git push
```

## Welke exports worden gelezen

- CSV en tekstbestanden met scheidingstekens (`;`, `,` of tab)
- Excel-bestanden (`.xlsx` en `.xls`). Hiervoor laadt de pagina een kleine leesbibliotheek van het internet.
- De export van de Timesheet-app (Robin Dijkhof) wordt in één keer herkend: de pagina neemt de datum uit de kolom Start en gebruikt de kolom Aantal uur.
- Andere apps kunnen werken als er een datumkolom is, met daarbij gewerkte uren of een begin- en eindtijd. Herkent de pagina je kolommen niet, dan kies je ze zelf.

PDF- en HTML-exports kunnen niet gelezen worden.

## Beperkingen

- Het bedrag is een schatting op basis van je uurloon en overuren-percentage. Toeslagen, belastingen en reiskosten zitten er niet in.
- Overuren zijn per dag berekend. Telt jouw werkgever overuren per week, dan komt het totaal anders uit.
