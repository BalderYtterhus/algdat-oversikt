# Algdat – algoritmeoversikt og flashcards

En selvstendig nettside på norsk for å repetere algoritmer og datastrukturer. Bla gjennom emner, søk etter algoritmer, les pseudokode og øv med flashcards.

## Bruk nettsiden på nett

Åpne [algdat-oversikt.vercel.app](https://algdat-oversikt.vercel.app). Nettsiden hostes på Vercel. Push til `main` i dette GitHub-repoet publiseres automatisk.

## Kom i gang

Du trenger Git for å klone repoet, en nettleser og Python 3 for den lokale serveren.

```sh
git clone https://github.com/BalderYtterhus/algdat-oversikt.git
cd algdat-oversikt
python3 -m http.server 8000 --bind 127.0.0.1
```

Åpne [http://localhost:8000](http://localhost:8000) i nettleseren. Stopp serveren med `Ctrl+C`.

På Windows kan du bruke `py -m http.server 8000 --bind 127.0.0.1` hvis `python3` ikke finnes. Er porten opptatt, bruk for eksempel `8001` både i kommandoen og nettadressen.

Du kan også åpne `index.html` direkte i nettleseren uten Python. En lokal server gir en fast adresse for lagring av fremgangen din.

## Hent oppdateringer

Kjør dette i repo-mappen:

```sh
git pull --ff-only
```

Last deretter siden på nytt i nettleseren. Hvis du vil endre nettsiden selv, kan du forke repoet først og klone din egen fork.

## Gå tilbake i oversikten

Bruk `← Tilbake` på kategori- og algoritmesidene for å gå tilbake til visningen du kom fra. Tidligere kategori, søk, prioriteringsfilter og rulleposisjon gjenopprettes. Knappene «Forrige» og «Neste» blar fortsatt mellom oppføringer; «Tilbake» følger visningshistorikken. Historikken gjelder samme sideøkt og tømmes ved omlasting.

## Lokal fremgang og personvern

Flashcard-statistikk lagres i nettleserens `localStorage`, separat for hver bruker, nettleser og nettadresse. Den sendes ikke til en server og følger ikke med ved `git pull`. Bruk samme adresse og port for å beholde tilgangen til statistikken. Du kan nullstille den fra Flashcards-fanen. Sletting av nettleserdata kan også slette fremgangen.

## Pseudokode og kilder

CLRS-listingene følger 4. utgave med bokas parametere, indeksering og linjenummer. Pensumheftets egne algoritmer og punkter uten trykt CLRS-listing er merket med kilde og type. Se [full kildeoversikt](PSEUDOKODE_KILDER.md).

## Filstruktur og tilpasning

- `index.html` inneholder hele nettsiden: innhold, stil og JavaScript.
- Algoritmedata ligger i JSON-blokken med `id="dataset"` i HTML-filen.
- Ingen pakkebehandler, eksterne biblioteker, API-nøkler eller byggetrinn er nødvendig. Nettsiden fungerer uten internett når den er lastet ned.

Repoet inneholder nettsiden. PDF-er, forelesningsfiler og annet separat kursmateriell er ikke inkludert.
