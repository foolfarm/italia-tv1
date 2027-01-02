# Holiway · Pilota 0.10.0

Holiway (prima "Holiway") è un'app gratuita per Fire TV con Fire OS basato su Android (API 22+): TV e radio italiane, guida iniziale e una sezione con cosa fare e dove andare nella località in cui ti trovi. Vega OS non supporta questo APK. Nessun acquisto, nessun account e nessun pagamento dentro l'app. L'app richiede solo Internet.

## Installazione

**Guida passo passo, da seguire sul telefono: [INSTALLA.md](INSTALLA.md).** Indirizzo breve da scrivere in Downloader: `is.gd/ittvapp`.

1. Apri Downloader sulla Fire Stick e inserisci il link diretto al file: `https://github.com/foolfarm/italia-tv1/raw/main/ItaliaTV.apk`. Evita la pagina HTML del progetto.
2. Se richiesto, autorizza temporaneamente Downloader in Impostazioni → La mia Fire TV → Opzioni sviluppatore → Installa app sconosciute. Conferma Installa, poi Apri. Revoca il permesso dopo l’installazione.
3. Premi OK per iniziare: parte una breve guida. Per usare una lista personale prima dell’attivazione premi Menu e inserisci un URL M3U pubblico HTTPS. Non inserire password o token.
4. Si apre il primo canale della lista o l’ultimo riprodotto. La guida, se presente, si carica in seguito e usa l’ora della chiavetta.

## Telecomando

- Su e giù cambiano canale. OK apre l’elenco, le frecce scorrono e OK conferma.
- Nell’elenco usa destra per aggiungere o togliere una stella, sinistra per alternare preferiti e tutti. Lo zapping a schermo intero scorre tutti i canali.
- Destra durante la visione mostra il programma. Play/Pausa riprova la diretta. Indietro durante la visione torna all’elenco dei canali; dall’elenco iniziale, due Indietro di fila escono dall’app.
- Riavvolgi (◀◀) apre il test video locale 00, senza audio. Se la pallina si muove il player decodifica il filmato di test. Non verifica la rete.
- Menu (☰) → Nazionali ripristina la sorgente di prova. Salva ricarica l’indirizzo inserito.

## Disponibilità e dati

La sorgente iniziale [Nanobuo](https://github.com/Nanobuo/iptv-italia) è esterna. Sono letti solo indirizzi HTTPS. La guida Ora e Dopo è prevista solo per questa sorgente. Nessuna garanzia di continuità, copertura, compatibilità DRM o disponibilità all’estero. Se compare solo 00, controlla il Wi-Fi e ricarica la lista. Se un canale non si apre compare "non si vede da questa rete": lo zapping lo salta e l'elenco lo segnala. Alcuni canali, soprattutto Rai e Mediaset, sono visibili solo da connessioni italiane. Usa solo sorgenti autorizzate per il tuo territorio e uso.

Le richieste Internet arrivano ai fornitori di liste, guida e dirette. Sul dispositivo restano preferenze, URL, cache, ultimo canale e scadenza. Prima di passare la chiavetta a un’altra persona cancella solo i dati di Holiway dalle impostazioni della Fire TV e rimuovi eventuali account personali. Non serve modificare Kodi. Versione sperimentale, da collaudare su hardware reale.

SHA-256 del pacchetto
4f292af867219813352baeee9c9133d435dc3032143a06fa4497603484408981  ItaliaTV.apk
