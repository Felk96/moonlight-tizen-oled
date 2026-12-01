# Moonlight Tizen – tema OLED

Versione modificata di [Moonlight per Tizen](https://github.com/OneLiberty/moonlight-chrome-tizen)
(build WASM **v1.2.1** di OneLiberty), adattata a una Samsung S85F (Tizen) con host Sunshine.

`app/` è il pacchetto `.wgt` v1.2.1 estratto (senza file di firma), con queste modifiche (novembre 2026):

| File | Modifica |
|---|---|
| `app/static/css/oled.css` | Nuovo tema "moonlight on black" per OLED; i neri valgono solo fuori dallo stream (`html:not(.streaming)`), perché su Tizen il video sta sotto la pagina |
| `app/index.html` | Zoom dell'interfaccia 1.5x (disattivato durante lo stream), viewport 1920, etichette più brevi, carica `oled.css` |
| `app/platform/index.js` | Dialogo "End stream?" sul tasto Indietro durante lo stream; card del gioco selezionata in automatico; gestione dello zoom |
| `app/platform/navigation.js` | `focusDefaultGameCard()`: mette a fuoco il gioco in esecuzione o il primo |
| `app/platform/messages.js` | Ritocchi minori |

Il primo commit del repository è il pacchetto originale, il secondo contiene solo le modifiche: `git diff HEAD~1` le mostra tutte.

## Sorgente corrispondente

Il pacchetto contiene file compilati (`moonlight-wasm.wasm`, `moonlight-wasm.js`). Il loro codice sorgente è quello
del tag [`v1.2.1`](https://github.com/OneLiberty/moonlight-chrome-tizen/tree/v1.2.1) del progetto originale.
I file modificati qui sono JavaScript, HTML e CSS non compilati.

## Installazione

Serve Tizen Studio con un profilo di certificato Samsung valido per la propria TV:

```powershell
tizen package -t wgt -s <profilo> -- app
sdb connect <IP-TV>:26101
tizen install -n Moonlight.wgt -t <modello-TV>
```

## Licenza

GPL-3.0, come il progetto originale (vedi `LICENSE`).
