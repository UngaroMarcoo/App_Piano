# App Piano — bozza di design

**Stato:** BOZZA, da approvare · **Data:** 2026-12-02

## Intento
Un'app che faccia le stesse cose di SeeMusic (visualizzatore di pianoforte e creazione video), personalizzata.
**Da chiarire:** cosa significa "personalizzata" per te (stile, funzioni nuove, uso personale o prodotto da pubblicare).

## Cosa fa SeeMusic
| Area | Funzione |
|---|---|
| Ingresso | Tastiera MIDI dal vivo, file MIDI, spartiti MusicXML, audio di piano convertito in MIDI con AI |
| Visual | Note 3D/2D, luci, particelle, effetto "saber" sulla linea di tasti, colori personalizzabili |
| Spartito | Notazione sincronizzata con la riproduzione |
| Video | Ripresa delle proprie mani (file o camera), allineamento automatico della tastiera |
| Registrazione | MIDI + audio + video sincronizzati |
| Editing | Editor MIDI integrato |
| Export | Video HD/4K; versione gratuita con watermark, PRO in abbonamento |

Fonti: [seemusicapp.com](https://www.seemusicapp.com/seemusic), [App Store](https://apps.apple.com/us/app/seemusic/id1494198562).
Prezzi e dettagli variano tra le fonti.

## Flusso d'uso
1. Scegli la sorgente: suona dal vivo, importa MIDI/MusicXML/audio.
2. (Opzionale) aggiungi il video delle mani e allinealo ai tasti.
3. Personalizza colori, effetti, direzione delle note, spartito.
4. Correggi le note nell'editor.
5. Esporta il video.

## Fasi proposte
- **MVP:** tastiera 88 tasti, import MIDI, input MIDI dal vivo, note con bagliore e particelle, temi colore, export video.
- **Fase 2:** video di sfondo con allineamento manuale, registrazione, editor MIDI.
- **Fase 3:** spartito MusicXML, allineamento automatico, audio → MIDI, 3D.

## Approcci (da scegliere)
| | Pro | Contro |
|---|---|---|
| **A. Nativa Mac/iPad (Swift + Metal)** | Prestazioni migliori, CoreMIDI, export 4K con AVFoundation | Solo Apple, effetti da scrivere a mano |
| **B. Web (TypeScript + WebGL), poi eventualmente desktop con Tauri** | Prototipo veloce, multipiattaforma | Export 4K e MIDI più limitati (Safari non ha Web MIDI) |
| **C. Unity** | Particelle e 3D pronti | App pesante, interfaccia meno naturale |

**Proposta:** A se la userai solo su Mac/iPad; B se vuoi anche Windows o il browser. Scelta: _da fare_.

## Non obiettivi (proposta)
Account, cloud, abbonamenti, store di brani. Non copiare nome, icona o grafica di SeeMusic.

## Domande aperte
- Perché la vuoi: video per social, studio, altro?
- Quali funzioni di SeeMusic ti mancano o non ti piacciono?
- Piattaforma di destinazione?

## Mockup
`mockup/index.html` è usa e getta: serve solo a provare il flusso, non è la base del codice.
