# Minesweeper Idle — openbaar privacybeleid (doorverwijzing)

> **Status van deze branch (`redirect/coppercompile-privacy`):** voorbereide doorverwijzing,
> **nog niet actief**. Zolang deze branch niet in `main` is gemerged, blijft de bestaande
> beleidstekst op https://davidvdw02.github.io/puzzle-idle-privacy/ gewoon online.
>
> Nieuwe canonieke URL: **https://coppercompile.com/products/minesweeper-idle/privacy**
>
> Alle al gepubliceerde game-versies (elke build van vóór de URL-wissel in de game) openen
> nog deze GitHub Pages-URL. Deze site moet daarom **bereikbaar blijven**: niet verwijderen,
> Pages niet uitzetten en de repository niet privé maken of hernoemen.
>
> ### Activeren (pas na publicatie van het nieuwe beleid)
>
> 1. Controleer dat https://coppercompile.com/products/minesweeper-idle/privacy **HTTP 200**
>    geeft en de door de eigenaar goedgekeurde tekst toont (privévenster, desktop en telefoon).
> 2. Werk Google Play Console (App content → Privacy policy) en AdMob (Privacy & messaging)
>    bij naar de nieuwe URL.
> 3. Merge deze branch naar `main`. GitHub Pages publiceert automatisch (legacy build vanaf
>    `main` / root).
> 4. Controleer daarna: `https://davidvdw02.github.io/puzzle-idle-privacy/`,
>    `...?lang=nl` en een willekeurig subpad (404.html) sturen alle drie door naar de nieuwe URL;
>    de pagina bevat een canonical-link en een zichtbare link voor browsers zonder JavaScript.
> 5. Terugdraaien: revert de merge-commit op `main`; de oude beleidstekst staat in de Git-geschiedenis.
>
> De oude, tweetalige beleidstekst hieronder beschrijft de situatie vóór de doorverwijzing.


Dit is de **statische, tweetalige privacywebsite** voor de Android-game
**Minesweeper Idle** van Copper Compile Programming.

**Publieke URL:** https://davidvdw02.github.io/puzzle-idle-privacy/

- **Standaardtaal:** Engels.
- **Taalwissel:** EN / NL met toegankelijke schuifschakelaar bovenaan.
- **Directe Nederlandse link:** https://davidvdw02.github.io/puzzle-idle-privacy/?lang=nl
- **Contact:** puzzleidlegame@gmail.com (bestaande openbare supportmail).
- **Bestanden:** `index.html` en `styles.css`; er is geen tracking,
  cookieopslag, Google Analytics of extern script aan de website toegevoegd.
- **Hosting:** GitHub Pages vanaf `main` / `(root)` van deze publieke repo.

## Publiceren

De website is een GitHub Pages-site, niet de privé Godot-game-repository.

1. Controleer op GitHub onder **Settings → Pages** of **Deploy from a branch,
   main / (root)** ingesteld is.
2. Publiceer gewijzigde bestanden op `main`. GitHub Pages maakt de website
   automatisch beschikbaar; er is **geen zelfgemaakte GitHub Actions-workflow
   of game-playtest** nodig.
3. Open de publieke URL in een privévenster. Controleer de Engelse standaard,
   de NL-schuifschakelaar en de directe `?lang=nl` link.
4. Gebruik **exact** de publieke URL in:
   - Google AdMob → Privacy & messaging → European regulations;
   - Google Play Console → App content → Privacy policy;
   - een duidelijk bereikbare privacybeleid-link **binnen de Android-app**
     (deze ontbreekt nog en moet in de spelcode toegevoegd worden).
5. Controleer of de bedrijfsnaam `Copper Compile Programming` overeenkomt
   met de ontwikkelaarsnaam in Google Play Console en of het openbare
   supportadres bereikbaar is.

## Belangrijke inhoudelijke controle

Lees [CONTENT_AUDIT_NL.md](CONTENT_AUDIT_NL.md) voor de vergelijking met
de actuele Godot-code, de bewust gecorrigeerde fouten en de nog openstaande
releaseverplichtingen. **De privacytekst is niet automatisch juridisch
goedgekeurd.** Wanneer AdMob-liveadvertenties worden aangezet of een andere
analytics-/betalingssdk wordt toegevoegd, moet de pagina opnieuw worden
bijgewerkt en afgestemd met de Google Play Data safety-verklaring.

De privacywebsite laat bezoekers niet inloggen en vraagt geen persoonlijke
gegevens via formulieren. Een verzoek aan de ontwikkelaar kan rechtstreeks
naar het openbare supportadres worden gemaild.
