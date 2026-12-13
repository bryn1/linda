# ARCHITECTURE — bryn1/linda

Statisk kundsite (typ: `static` i `hosting.yaml`), publicerad av vm106-reconcilern
(var 5:e minut, lane = repo-visibility: public → publicerat `apps/linda` → `sibbamala.com/linda`).

## Träd
- `index.html` — en sida, alla sektioner (hero, konstverken, sålda, om konsten/lager, om linda, kontakt).
- `css/` — tokens (färger/typo), base, sections, motion (scroll-byggt i målarens ordning, `prefers-reduced-motion` = statiskt slutläge).
- `js/album.js` — obtrusiv: navigation, 3D-lätt pekartilt (fin pointer, av vid reduced-motion). Ingen extern JS.
- `assets/` — foto: verk + porträtt (+ beskrivna detaljbeskäringar ur *samma* verk, srcset-varianger),
  teckensnitt Charis SIL (OFL, subset woff2), `paper-grain.svg`, attribution-filer.
- Inga CDN, inga remote calls. Kartlänk = Google Maps URL vid adressen (ägarkrav),
  Facebook/Instagram/Konstrundan-kredit = en länk vardera, samma flik.

## Publicering
`hosting.yaml` (rot) → reconciler speglar repo-trädets `/index.html`, `/css/**`, `/js/**`, `/assets/**`
(cachebust all). `robots.txt` tillåter alla. Bas-URL: `sibbamala.com/linda/` (underkatalog — samtliga
referenser är relativa).

## Integritet
Innehållet är publicerad konstnärsdata (Konstrundan i Blekinge-listningen, ägarens kundsite).
Inga hemliga värden, ingen inloggning, ingen data samlas in (inga formulär, ingen analytics).
PRIS uppges ej — "Pris lämnas efter kontakt"; "Sålda" = demoläge med synlig etikett (placeholder).
Kontakt-vägen är telefon/e-post (affärskanalen), inte kortbetalning.
