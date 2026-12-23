<p align="center"><img src="pictures/icon.png" width="112" alt="Het pictogram van Sitewick"></p>
<h1 align="center">Sitewick</h1>

<p align="center"><strong>Je website nagekeken. Duidelijk uitgelegd. Praktisch advies.</strong><br>
Een app die nagaat hoe een website is ingesteld en in gewone taal uitlegt wat dat betekent.</p>

<p align="center"><a href="README.md">English</a> · <strong>Nederlands</strong></p>

<p align="center"><a href="#download">Download</a> · <a href="#wat-sitewick-controleert">Wat Sitewick controleert</a> · <a href="#een-kijkje-in-de-app">Een kijkje in de app</a> · <a href="#je-scans-blijven-van-jou">Privacy</a> · <a href="#goed-om-te-weten">Goed om te weten</a> · <a href="#vragen-en-problemen">Vragen</a></p>

Vul het adres van een pagina in. Sitewick laat zien wat de server terugstuurt, wat dat betekent en wat je eraan kunt doen. Je hoeft geen webbouwer te zijn om het resultaat te begrijpen. Je webbouwer vindt er de gemeten gegevens en voorbeelden bij.

![De uitslag van een scan in Sitewick: de letter C en drie punten om mee te beginnen](pictures/nl/result.webp)

## Voor wie

- **Eigenaren van een website** zien met welke punten ze kunnen beginnen.
- **Freelancers en bureaus** houden de pagina's van elke klant bij elkaar, vergelijken scans en delen een rapport in hun eigen huisstijl.
- **Webbouwers en beheerders** zien wat er is gemeten en welke regel erbij hoort.

## Wat Sitewick controleert

De beveiliging krijgt een score en een letter. Acht modules die je zelf aanzet, bekijken dezelfde pagina: technische SEO, HTTP-prestaties, bronnen, links, livegang, toegankelijkheid, privacy en vindbaarheid. Die laten zien wat opvalt, zonder letter.

Een rapport bewaar je als PDF, HTML, Markdown, JSON of CSV. De app en de rapporten zijn er in het Nederlands en Engels.

## Een kijkje in de app

| Uitleg bij elke bevinding | Zien wat er veranderd is |
|---|---|
| ![Een geopende bevinding met wat het betekent en wat je kunt doen](pictures/nl/explained.webp) | ![Twee scans van dezelfde pagina naast elkaar, van C naar A+](pictures/nl/compare.webp) |

| Een rapport voor je klant | Al je websites bij elkaar |
|---|---|
| ![Het voorbeeld van een klantrapport](pictures/nl/report.webp) | ![Vier opgeslagen websites met hun laatste letter](pictures/nl/websites.webp) |

Er is een lichte en een donkere weergave:

![Het overzicht in de donkere weergave, met de pagina's die aandacht nodig hebben](pictures/nl/overview.webp)

*De websites op deze beelden zijn verzonnen.*

## Je scans blijven van jou

- **Op je eigen computer.** Je hebt geen account nodig, je wordt niet gevolgd en er is geen clouddienst.
- **Weinig verzoeken.** Voor een scan vraagt Sitewick de pagina één keer anoniem op en volgt het omleidingen op dezelfde host. Het voert geen scripts uit, verstuurt geen formulieren en opent geen links die het vindt. Voor extra verzoeken, zoals robots.txt, geef je eerst toestemming.

Scan alleen websites die van jou zijn of waarvoor je toestemming hebt.

## Download

**[Download de nieuwste versie](../../releases/latest)** en kies het bestand voor jouw computer:

| Jouw computer | Bestand |
|---|---|
| Mac met Apple Silicon of Intel, met macOS 15 of nieuwer | `Sitewick-…-macOS.zip` |
| Gewone pc met Windows 10 of 11 | `Sitewick-…-Windows-x64-setup.exe` |
| Windows 11 met een ARM-processor, zoals Snapdragon | `Sitewick-…-Windows-ARM64-setup.exe` |
| Gewone pc met Ubuntu 22.04 of 24.04 | `Sitewick-…-Linux-x64.deb` |
| Ubuntu 24.04 met een ARM-processor | `Sitewick-…-Linux-ARM64.deb` |

De handleiding staat in de app, onder **Uitleg**.

### Op een Mac

Open het ZIP-bestand en zet *Sitewick* in je map *Apps*. Elke Mac-versie op deze pagina is ondertekend met een Developer ID en gecontroleerd door Apple.

### Op Windows

De Windows-versie is **niet ondertekend**. Windows kan je daarom niet vertellen wie de maker is en waarschuwt als je het bestand opent. Controleer eerst of je echt het bestand van deze pagina hebt. Open PowerShell in de map met je download en typ:

```powershell
Get-FileHash .\Sitewick-*-setup.exe
```

Vergelijk de uitkomst met de SHA-256 op de downloadpagina. Hoofdletters maken geen verschil.

- **Hetzelfde?** Open het bestand. Meldt Windows dat het je pc heeft beschermd, kies dan **Meer info** en daarna **Toch uitvoeren**.
- **Anders?** Gooi het bestand weg en open het niet.

Op sommige computers met Windows 11 staat Smart App Control aan. Dat kan Sitewick helemaal blokkeren, en [Windows laat geen uitzondering toe voor één app](https://support.microsoft.com/nl-nl/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions). Laat die beveiliging aan staan. Sitewick werkt dan niet op die computer.

Sitewick gebruikt WebView2 van Microsoft, een vast onderdeel van Windows 11. Ontbreekt het, dan haalt het installatieprogramma het op bij Microsoft.

### Op Linux

Open een terminal in de map met je download en vergelijk de SHA-256 met die op de downloadpagina:

```bash
sha256sum Sitewick-*.deb
```

Is die hetzelfde? Installeer dan het bestand. Zo niet, gooi het weg.

```bash
sudo apt install ./Sitewick-*.deb
```

Open Sitewick daarna vanuit je programma's. Ook de Linux-versie is niet ondertekend.

### Nieuwe versies

Sitewick kijkt niet zelf of er een nieuwe versie is. Wil je bericht krijgen, kies dan bovenaan deze pagina **Watch → Custom → Releases**. Bijwerken doe je zo: sluit Sitewick af. Zet op een Mac de nieuwe versie over de oude. Installeer op Windows en Linux het nieuwe bestand. Je websites en scans blijven bewaard.

## Goed om te weten

- Een goed resultaat bewijst niet dat een website veilig is. Sitewick leest wat de server terugstuurt en probeert niet in te breken.
- Je websites en scans staan in een map met de naam `app.sitewick.desktop`. Op een Mac vind je die in `~/Library/Application Support`, op Windows in `%APPDATA%` en op Linux in `~/.local/share`. Ze zijn niet versleuteld. Laat je bij het verwijderen van Sitewick ook de bijbehorende bestanden of app-gegevens wissen, dan ben je ze kwijt. Wil je ze houden, maak dan eerst een back-up onder **Instellingen**.
- De Mac-versie is getest op macOS 15 en macOS 27.
- De Windows- en Linux-versies zijn automatisch getest op Windows 11 voor ARM, Windows Server, Ubuntu 22.04 en Ubuntu 24.04. De Windows-versie is ook met de hand geprobeerd op een pc met Windows 10 en werkte zonder fouten. Nog niet geprobeerd: een gewone pc met Windows 11, en de Linux-versie op een gewone pc.

## Vragen en problemen

- **Heb je een vraag of werkt er iets niet?** [Maak een melding](../../issues/new), in het Nederlands of Engels. Je hebt een gratis GitHub-account nodig. Zet erbij welke versie van Sitewick en welk systeem je gebruikt. Iedereen kan je melding lezen. Laat namen van klanten, besloten adressen, rapporten en back-ups dus weg.
- **Is er een beveiligingsprobleem in Sitewick zelf?** Maak dan geen gewone melding, maar [meld het besloten](../../security/advisories/new). Dan kan alleen de maker het lezen.

Er is geen vaste termijn voor een antwoord.

## Licentie

Je mag Sitewick gratis gebruiken, thuis en op je werk, ook voor betaald werk voor klanten. Het is geen open source. Op deze pagina staan de downloads, niet de broncode. In [License.txt](License.txt) lees je wat wel en niet mag. Die tekst is in het Engels en alleen die versie geldt. De rapporten die je maakt, zijn van jou.

In Sitewick zitten onderdelen van anderen. Die staan met hun licenties in [Third-Party Notices.txt](<Third-Party Notices.txt>). Je vindt beide teksten ook in de app, onder **Uitleg → Licentie**. In de Windows- en Linux-versies zitten nog een paar onderdelen, die staan in [Package Notices.txt](<Package Notices.txt>).
