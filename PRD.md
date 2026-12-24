# PRD: Slaapkamer-launcher (fork van clean-your-tv-lg-webos)

_Eigenaar: Stefan · Opgesteld: 17-12-2026 · Status: concept_

## 1. Doel
Een opgeschoonde, snelle home-launcher voor de slaapkamer-tv met de look en feel van Apple TV: rustig, groot, weinig keuzes, en meteen bruikbaar met de Magic Remote.

## 2. Context en randvoorwaarden
- **TV:** LG 43UR78006LK (UR78, 2023), webOS 23, nieuwste firmware. Een lichte SoC, dus performance gaat boven effecten.
- **Route:** No-root via LG Developer Mode. Root valt af omdat de bekende exploits op de huidige firmware gedicht zijn.
  - Developer Mode verloopt: de timer moet worden verlengd, handmatig of via de optionele auto-renew (`renewal-service/`).
  - Systeemapps zijn zonder root niet echt te verwijderen. We verbergen ze in de launcher.
- **Basis:** fork van `Razdva122/clean-your-tv-lg-webos` (upstream v1.34.0, commit 676869aa).
  - Lokaal: `~/Git/clean-your-tv-lg-webos`. Remotes: `upstream` (origineel) en `origin` (fork van WilfredGen3e, nog toe te voegen).
- **Upstream volgen:** zo min mogelijk afwijken van upstream. Eigen wijzigingen het liefst als apart thema of config, zodat `git merge upstream/main` eenvoudig blijft.

## 3. Relevante delen van de repo
| Map | Rol |
|---|---|
| `launcher/` | webOS Home-app (de UI) |
| `themes/` | Thema's, waaronder Liquid Glass |
| `cytv/` | Python-installer/CLI (kiest No-root of Root) |
| `renewal-service/` | Verlengt Developer Mode |
| `scripts/` | Build (`build.sh`), release en tv-dev |
| `docs/` | BUILD, TV-WEB-BUILD, INSTALL, DEVELOPER-MODE-BETA, COMPATIBILITY, RECOVERY |
| `AGENTS.md` | Werkafspraken voor agents. **Lees deze eerst.** |

Niet aanraken tenzij nodig: `root-edition/`, `homebrew/`, `native/`, `android/`, `website/`, `system-updater/`.

## 4. Functionele eisen
1. **Home-scherm in Apple TV-stijl**
   - Bovenaan een rij grote app-tegels: maximaal 6 tot 8 favorieten (vast: Netflix, YouTube, NPO Start, Videoland, Disney+, Jellyfin).
   - Daaronder optioneel een "Top Shelf"-achtig vlak met een achtergrond of artwork van de geselecteerde app.
   - Focusanimatie: subtiele schaal (zo'n 1,08×) met schaduw/parallax-light. Geen zware blur.
2. **Opschonen**
   - Alle niet-gebruikte apps en systeemitems (LG Channels, Sports Portal, Shop, enz.) zijn verborgen in de launcher.
   - Een aparte "Alle apps"-pagina voor wat verborgen is.
3. **Bediening**
   - Volledig te bedienen met de pijltjes, OK en Terug. De Magic Remote-pointer werkt ook.
   - Home-knop → deze launcher (voor zover No-root dat toestaat; zie de README/INSTALL).
4. **Klok en rust**
   - Klok rechtsboven. Geen advertenties of aanbevelingen.
   - Optioneel: een dimmer of donker thema voor 's avonds (het is een slaapkamer).
5. **Instellingen**
   - Favorieten en volgorde zijn op de tv aan te passen, of in een config-bestand.

## 5. Niet-functionele eisen
- **Performance op de UR78:** home binnen ±1 s zichtbaar, navigatie zonder haperingen (≥ 30 fps, doel 60).
  - Liquid Glass alleen gebruiken als het vlot is. Anders een "Glass Lite" zonder `backdrop-filter`: vaste semi-transparante lagen en vooraf gerenderde blur-afbeeldingen.
  - Animaties alleen met `transform` en `opacity`. Geen layout-thrash.
- **Compatibiliteit:** webOS 23 (Chromium-versie volgens `docs/COMPATIBILITY.md`). `npm run lint:compat` moet slagen.
- **Herstelbaar:** procedure uit `docs/RECOVERY.md` getest voordat er iets eigens op de tv gaat.
- **Onderhoud:** wijzigingen zijn klein en afgebakend, en mergen met upstream blijft triviaal.

## 6. Buiten scope
- Root, firmware-aanpassingen en het verwijderen van systeemapps.
- Android/Google TV op de tv (voor volwaardig Android: een losse box).
- Eigen streaming- of metadatadiensten.

## 7. Fases (elk past in één avond, ±1,5 tot 2 uur)
| # | Avond | Resultaat |
|---|---|---|
| 0 | Fork + `origin` toevoegen. AGENTS.md, BUILD, INSTALL, COMPATIBILITY en RECOVERY lezen. | Weet hoe bouwen, installeren en herstellen gaat. |
| 1 | Developer Mode op de tv aanzetten (LG-account, Developer Mode-app), key server/IP noteren. Upstream-release No-root installeren via de installer (volledige IPK, inclusief `renewal-service`). **Meetstap:** verleng de sessie handmatig (EXTEND) tot het maximum en noteer de teller in de Developer Mode-app. Vergelijk met de langste periode dat de tv uit staat (soms een paar weken). | Ongewijzigde launcher draait op de tv. Bekend: sessieduur van de UR78 en of auto-renew past bij het gebruik. |
| 2 | Upstream gebruiken: apps verbergen, favorieten zetten, Liquid Glass testen. Performance meten (fps, opstarttijd). | Besluit: Liquid Glass of Glass Lite. Lijst met gaten tussen dit en het Apple TV-gevoel. |
| 3 | Lokale build werkend krijgen (`scripts/build.sh`), eigen build installeren met `cytv`. | Eigen build van de fork draait op de tv. |
| 4 | Eigen thema `themes/appletv` (gebaseerd op Liquid Glass of Lite): tegels, typografie, focusanimatie. | Eerste versie van de Apple TV-look. |
| 5 | Top Shelf-vlak en avondmodus/dimmer. | Feature-compleet v1. |
| 6 | Tuning op de UR78, auto-renew van Developer Mode instellen, recovery nogmaals testen. Release taggen op de fork. | Stabiel dagelijks gebruik. |

## 8. Open vragen
- ~~Welke apps zijn de favorieten?~~ Besloten: Netflix, YouTube, NPO Start, Videoland, Disney+, Jellyfin (6 tegels).
- Staat Developer Mode op de UR78 + nieuwste firmware de Home-knopkoppeling toe zoals upstream beschrijft? Te checken in fase 1.
- Auto-renew van Developer Mode: de ingebouwde `renewal-service` (draait alleen als de tv aan staat). Past dat bij het gebruik, waarbij de tv soms weken uit staat? Beslissen na de meetstap in fase 1. Verloopt de sessie sneller dan de langste stilstand, dan kan de launcher verdwijnen (Developer Mode-expiry kan sideloaded apps verwijderen) en moet je na een lange stilstand eerst EXTEND doen of opnieuw installeren met `cytv`.

## 9. Werkafspraken voor de agent (Pane)
- Lees eerst `AGENTS.md` en de genoemde docs. Volg de bestaande code-stijl en tooling.
- Wijzigingen per fase in een eigen branch (`feat/fase-N-...`). Kleine commits.
- Na elke wijziging: `npm run lint:compat` en de relevante `npm run test:*`.
- Geen root-paden, geen wijzigingen buiten de scope van §6, en geen scripts uitvoeren die de tv aanpassen zonder akkoord van Stefan.
- Stap voor stap werken: één stap voorstellen, wachten op bevestiging, dan de volgende.
