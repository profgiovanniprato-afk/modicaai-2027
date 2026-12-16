# ModicaAi 2027

Sito completo in preparazione, **non pubblicato** sul dominio. Sito online intatto.

## Contenuto
- 174 pagine HTML originali copiate integralmente dal repo `modicaai-frontend` (testi, meta, canonical, hreflang, JSON-LD, script) e trasformate nel formato 2027: stesso template, stessa header, stesso footer (`assets/modicaai-2027.css`), colori/logo originali, URL preservati.
- Homepage con città in grafica: mappa espansa 13 punti toccabili, linee animate = traffico/flussi, più contenuti originali sotto.
- 8 pagine evento 2027: eventi-2027, Pasqua (28/3/2027), San Giorgio (fine aprile, da confermare), Corpus Domini, Sant'Antonio (13/6), San Pietro (29/6), ChocoModica e Natale (date da annunciare).
- `pagine.html`: indice navigabile di tutte le 184 pagine.
- **Tour virtuale di Modica** (`tour-virtuale-modica.html`, approvato da Giovanni il 16/12/2026): 9 tappe Piazza Matteotti → Belvedere del Pizzo, panoramiche Street View Google Maps, mappa grafica con pin numerati, 3 percorsi (completo, barocco e belvedere, cioccolato e centro), audio italiano via sintesi vocale del browser, schede con «Apri in Google Maps» e «Come arrivare a piedi», SEO meta/JSON-LD TouristTrip+Breadcrumb. Collegato da home, eventi, eventi-2027, cosa-vedere, cioccolato, mappa, tour-guidati, sitemap-it e llms.txt. Chiave API Google Maps da inserire in `assets/maps-config.js` (istruzioni in `ISTRUZIONI-CHIAVE-GOOGLE-MAPS.md`); senza chiave fallback mappa incorporata + link panoramica. Tappe con copertura Street View probabilmente debole (pedonali/vicoli): Casa Quasimodo, Santa Maria di Betlem, Belvedere del Pizzo; media: Castello dei Conti, scalinata San Giorgio.
- Gallery: 61 foto originali copiate; asset, sitemap, robots, llms.txt, manifest copiati. `CNAME` rimosso di proposito per non rivendicare il dominio finché non si pubblica.

## Verifiche 15/12/2026
- 184 HTML totali (183 + tour virtuale), header/footer 2027 su tutte, 13 pin in home.
- JSON-LD validi 232/232. Zero riferimenti farmacie.
- Link locali rotti solo preesistenti: icone/splash PWA mancanti già nel frontend originale.
- `ispica.html` nell'originale era tronca (solo head/stili): ricostruita il 16/12/2026 dai contenuti già presenti in `dintorni.html` e nelle FAQ della pagina stessa, con footer 2027.

## Blocco GitHub
Creazione repo `modicaai-2027` tentata: GitHub App risponde 403 Resource not accessible by integration. Giovanni deve creare la repo vuota `modicaai-2027` (privata) e selezionarla per Muse; poi questo pacchetto va caricato lì.
