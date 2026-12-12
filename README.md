# Sportas

Telefono programėlė sporto dienoms žymėti. Veikia per GitHub Pages, be serverio.

## Įkėlimas į GitHub

1. GitHub'e sukurk naują viešą repozitoriją, pvz. `sportas`.
2. Spausk **Add file → Upload files** ir įkelk visus failus: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
3. **Settings → Pages**: Source = `Deploy from a branch`, Branch = `main`, aplankas `/ (root)`, spausk **Save**.
4. Po 1–2 min. programėlė bus adresu `https://<tavo-vardas>.github.io/sportas/`.

## Įsidiegimas telefone

- **iPhone (Safari):** atidaryk adresą → Bendrinti → *Pridėti prie pradžios ekrano*.
- **Android (Chrome):** atidaryk adresą → ⋮ → *Įdiegti programą*.

## Naudojimas

- Paspausk dieną ir pažymėk, ką sportavai (galima kelias spalvas vienai dienai, ir pastabą).
- Sporto pavadinimą įrašyk tiesiai sąraše „Sportai“.
- Mygtukas „Spalvos“: keisk spalvas, pridėk ar ištrink sportus.
- Braukimas per kalendorių keičia mėnesį, paspaudus mėnesio pavadinimą grįžtama į šiandieną.

## Duomenys

Duomenys saugomi tik telefone (naršyklės atmintyje). Skiltyje „Duomenys“ gali eksportuoti duomenis į Excel (CSV), pasidaryti atsarginę kopiją (.json) ir ją atkurti.

## Atnaujinimas

Pakeitęs failus, `sw.js` faile padidink `CACHE` versiją (pvz. `sportas-v2`), kad telefonas tikrai pasiimtų naują versiją.
