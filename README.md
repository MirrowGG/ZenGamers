<div align="center">

<img src="assets/zengamers.png" alt="Logo di ZenGamers" width="120">

# ZenGamers

**La suite gratuita per gamer su Windows: overlay prestazioni, mirino, Ultra Zoom, clip dei momenti passati,
ottimizzazione del PC e libreria giochi in un'unica app.**

![Versione](https://img.shields.io/badge/versione-1.6.4-39ff14)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64%20bit)-0078d4)
![Licenza](https://img.shields.io/badge/licenza-GPL--3.0-blue)

[**⬇ Scarica**](../../releases/latest) · [Web app](https://zengamers.gamer.free/) · [Guida completa](GUIDA.md) ·
[Segnala un problema](../../issues)

</div>

---

## Cos'è

ZenGamers è un'app per Windows pensata per chi gioca: mette in un unico posto gli strumenti che di solito
richiedono cinque programmi diversi, con un'interfaccia moderna in stile gaming (tema scuro/chiaro e colore
principale a scelta). Funziona **completamente in locale e senza account**; l'account è facoltativo e serve solo
per i servizi cloud.

## Funzioni principali

| | |
|---|---|
| 📊 **Barra overlay** | FPS, frametime, 1% low, ping, jitter, CPU/GPU (uso, temperatura, frequenze), VRAM, RAM, rete, batteria. Voci riordinabili, sempre sopra il gioco e trasparente ai clic. |
| 🎯 **Mirino** | 12 forme, colori anche animati, contorno, profili condivisibili con un codice. Versione *dinamica*: cambia colore quando miri o spari e resta visibile su qualsiasi sfondo. |
| 🔍 **Ultra Zoom** | Ingrandisce il centro dello schermo con il tasto che vuoi (anche del mouse), senza limiti di zoom e con nitidezza adattiva. Il mirino non viene mai ingrandito. |
| 🎬 **Registra il passato** | Hai fatto una giocata assurda senza registrare? Premi un tasto e salvi gli ultimi secondi (da 5 s a 1 ora) in MP4, con l'audio del PC e la scheda video che lavora per te (NVENC, AMF, Quick Sync). |
| 🚀 **Ottimizzazione e Turbo** | Ottimizzazione con un clic, modalità Turbo durante il gioco, gestione energia CPU/GPU. **Tutto reversibile** con «Ripristina tutto». |
| 🎮 **Libreria giochi** | Trova da sola i giochi di Steam, Epic, GOG, Ubisoft Connect, EA app, Battle.net, Riot, Xbox/Game Pass e Rockstar, con copertine e pulsante GIOCA. |
| 🧩 **Componenti e driver** | Tutto l'hardware del PC con versioni dei driver e aggiornamenti tramite Windows Update. |
| 📈 **Statistiche** | Ore di gioco per giorno e settimana, FPS e ping di ogni partita, tempo d'uso delle app, energia consumata e costo in euro. |
| 🌐 **Rete** | Ping verso le regioni dei server di gioco, test di stabilità, benchmark e cambio DNS. |
| 🤖 **Bot a blocchi** | Automazioni stile Scratch: «se la CPU è alta… / quando apro un gioco… / quando salvo una clip…». |

E poi: Zen Score, benchmark FPS, convertitore di sensibilità tra giochi, test dei riflessi, avvisi di temperatura,
promemoria di pausa, tasti rapidi globali, supporto multi-monitor. Tutti i dettagli sono nella [guida completa](GUIDA.md).

### Con l'account (facoltativo)

- **Web app** su <https://zengamers.gamer.free/>, anche da telefono: statistiche, libreria, stato del PC, avvio dei
  giochi e altri comandi a distanza (ognuno si attiva solo se lo vuoi, dal PC).
- **Clip nel cloud** (2 GB per account, 30 giorni) da guardare ed esportare dal browser.
- **Modalità social** facoltativa: amici, stato online e gioco in corso, con privacy scelta voce per voce.

## Installazione

1. Scarica `ZenGamers-Setup-<versione>.exe` dalla pagina [**Releases**](../../releases/latest).
2. (Consigliato) Controlla che il file sia quello originale confrontando l'impronta SHA-256 con quella pubblicata
   nella release:
   ```bat
   certutil -hashfile ZenGamers-Setup-1.6.4.exe SHA256
   ```
3. Avvia l'installer. Se Windows mostra *«Windows ha protetto il PC»* è perché l'eseguibile non ha ancora una firma
   digitale a pagamento: scegli **Ulteriori informazioni → Esegui comunque**.

> **Scarica ZenGamers solo da questa pagina GitHub o dal sito ufficiale.** Copie trovate altrove potrebbero essere
> state modificate.

**Requisiti:** Windows 10 o 11 a 64 bit. Ultra Zoom richiede Windows 10 versione 2004 o successiva. Per misurare
gli FPS l'app usa RivaTuner (se presente) oppure Intel PresentMon, scaricabile con un clic dalle impostazioni.

**Disinstallazione:** da *Impostazioni di Windows → App*. Puoi scegliere se cancellare anche impostazioni e account
salvato; le clip nella cartella Video non vengono mai toccate.

## Privacy e sicurezza

- **Nessun account obbligatorio**, nessuna pubblicità, nessun sistema di tracciamento o analisi del comportamento.
- I dati che finiscono nel cloud sono **cifrati end-to-end** (AES-256-GCM) con una chiave che deriva dalla tua
  password: chi gestisce il servizio vede solo dati cifrati.
- I comandi a distanza sono firmati e controllati dal PC con un elenco chiuso di azioni consentite: nessun programma,
  file o percorso arriva mai dal cloud. Al primo comando sospetto il PC blocca la modalità remota.
- Sul PC token e chiavi sono protetti con DPAPI di Windows; la password non viene salvata.

Dettagli in [Informativa privacy](legal/privacy.md), [Termini](legal/terms.md) e
[Licenze di terze parti](legal/notices.md).

> **Uso nei giochi online:** ZenGamers non legge né modifica la memoria dei giochi e non riconosce i nemici sullo
> schermo. Alcuni giochi però vietano mirini o zoom esterni nelle partite classificate: controlla le regole del gioco
> prima di usarli online.

## Dalla sorgente

Serve **Python 3.12 o 3.13** (64 bit) con l'opzione *Add python.exe to PATH*.

```bat
git clone <url di questo repository>
cd ZenGamers
AVVIA_ZenGamers.bat
```

La prima volta crea l'ambiente e installa le librerie; poi parte subito. In alternativa:

```bat
python -m pip install -r requirements.txt
rem facoltativo: audio del PC nelle clip
python -m pip install -r requirements-opzionali.txt
python main.py
```

**Creare l'installer:** doppio clic su `CREA_INSTALLER.bat`. Crea l'eseguibile con PyInstaller, lo verifica
(moduli, OpenSSL, collegamento P2P) e produce con Inno Setup `installer\Output\ZenGamers-Setup-<versione>.exe` più
la sua impronta SHA-256. Tutti i passaggi sono spiegati nella [guida](GUIDA.md#creare-linstaller-da-pubblicare).

**Test:** `python -m pytest tests`. I test che usano anche il server di archiviazione (programma separato, non
incluso in questo repository) vengono saltati automaticamente se il server non è presente.

## Struttura

```
main.py            avvio
zengamers/         l'app (interfaccia, overlay, sensori, ottimizzazione, cloud, WebRTC nativo)
web/               web app (index.html) e regole di sicurezza di Firestore
legal/             Termini, Informativa privacy, Licenze di terze parti
installer/         script di Inno Setup e aiuti per la creazione dell'installer
tests/             test automatici
```

## Contribuire

Segnalazioni e proposte sono benvenute nella sezione [Issues](../../issues). Per una pull request: descrivi cosa
cambia, aggiungi o aggiorna i test e verifica che `python -m pytest tests` passi. Le modifiche alle regole di Firestore
devono passare anche `node web/test/rules_test.mjs`.

**Vulnerabilità di sicurezza:** non aprire una issue pubblica. Scrivi a **lollory.c@gmail.com** con i dettagli:
riceverai una risposta il prima possibile.

## Licenza

Il codice di ZenGamers è distribuito con licenza **[GNU GPL v3.0](LICENSE)**: puoi usarlo, studiarlo, modificarlo e
ridistribuirlo, a patto che anche le versioni modificate restino libere con la stessa licenza e con il codice
sorgente disponibile.

Il nome **ZenGamers**, il logo e i marchi **Babble Software** e **Babble** non sono coperti dalla licenza del codice:
se pubblichi una versione modificata, usa un nome e un logo diversi. I componenti di terze parti (Qt/PySide6, OpenSSL,
NumPy, OpenCV e altri) restano soggetti alle loro licenze, elencate in [legal/notices.md](legal/notices.md).

L'uso dei servizi cloud (account, web app, clip nel cloud) è regolato dai [Termini](legal/terms.md).

---

<div align="center">

Fatto con 💚 da **Babble Software** · <lollory.c@gmail.com>

</div>
