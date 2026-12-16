# Chiave Google Maps per il tour virtuale — passi per Giovanni

Il tour virtuale (`tour-virtuale-modica.html`) è pronto. Per mostrare le panoramiche
Street View incorporate in modo ufficiale serve una chiave API Google Maps Platform.
La **Maps Embed API è gratuita con uso illimitato**, ma Google richiede comunque
una chiave valida e un account di fatturazione collegato al progetto (nessun addebito
per l'uso Embed tipico; verificare sempre le condizioni vigenti in console).

## Passi minimi (una volta sola, ~10 minuti)
1. Vai su Google Cloud Console con l'account del sito (infomodicaai@gmail.com):
   https://console.cloud.google.com/
2. Crea un progetto, es. **ModicaAI** (o usa un progetto esistente).
3. Collega un account di fatturazione al progetto (richiesto da Google anche per Embed gratuito).
4. Menu **Google Maps Platform → Libreria**: attiva **Maps Embed API**.
5. Menu **Google Maps Platform → Chiavi e credenziali → Crea credenziali → Chiave API**.
6. **Limita subito la chiave** (importante, sarà visibile nel codice del sito):
   - Restrizioni applicazione: **Siti web**, aggiungi `www.modicaai.it/*` e `modicaai.it/*`
   - Restrizioni API: solo **Maps Embed API**
7. Copia la chiave e incollala in `assets/maps-config.js`, tra le virgolette:
   `window.MODICAAI_GOOGLE_MAPS_API_KEY = "LA-TUA-CHIAVE";`
8. Ricarica la pagina del tour: le tappe devono aprirsi in panoramica Street View.

## Senza chiave (stato attuale)
Il tour funziona comunque in fallback: mappa Google incorporata della tappa +
pulsanti «Apri in Google Maps» (panoramica Street View) e «Come arrivare a piedi».
Nessuna chiave è stata inventata o inserita nel pacchetto.

## Note
- Le immagini Street View restano di Google/contributori: non scaricarle né riusarle come foto proprie.
- L'attribuzione Google resta visibile nella panoramica: non coprirla.
- Se in futuro servisse il controllo avanzato (pin personalizzati dentro Street View),
  si valuta la Maps JavaScript API / Dynamic Street View, che ha quote gratuite limitate e costi oltre soglia.
