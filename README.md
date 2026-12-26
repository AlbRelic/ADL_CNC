# ADL CNC

Prepara e controlla le lavorazioni su **Makera Z1 e Z1 Pro**: collega la macchina via Wi-Fi, apri il programma del CAM, imposta il pezzo e l’origine, segui la procedura di avvio e controlla il lavoro dalla stessa finestra.

ADL CNC è un controller per Windows rivolto a chi dispone già di percorsi macchina preparati in un CAM. È utile quando si monta un nuovo pezzo, si cambia fissaggio, si cerca uno zero con la sonda o si ripete un programma conservato sulla macchina. Le procedure guidate riuniscono impostazioni e comandi che altrimenti andrebbero richiamati separatamente, aiutando a mantenere coerenti file, utensile e posizione del pezzo.

**Versione: 0.1.37 · Distribuzione: Solo A Pagamento.**

Il programma non genera percorsi da disegni o modelli CAD. Richiede un programma macchina compatibile con la Z1 e gli accessori necessari alle operazioni scelte.

© 2026 Alberto DevLabs — [albertodevlabs.it](https://albertodevlabs.it). Makera e Z1 sono marchi dei rispettivi proprietari.

<!-- novita:inizio -->
## Novità della versione 0.1.37 · 26/12/2026

- Collegamento col cavo USB: la Z1 collegata col cavo compare in «Cerca macchine» come «Z1 · USB» e si collega come in Wi-Fi. Serve il driver USB installato da Makera Studio.
- Collegamento in seriale: le porte COM del computer compaiono in «Cerca macchine» e la macchina si collega anche da lì (115200).
- Ricollegamento automatico: se la linea cade durante il lavoro il programma riprova da solo fino a 5 volte, ogni 3 secondi, e dice a che tentativo è. Si spegne con «Ricollega da solo se cade la linea».
- Uscita esterna automatica nella lavorazione guidata: l'accessorio collegato all'uscita esterna si accende e si spegne insieme al mandrino.
- Avviso di manutenzione dopo 50 ore di lavoro: le ore si leggono dalla macchina; nella finestra «Manutenzione fatta» azzera il conto, «Ricordamelo più tardi» lo rimanda.
- Nella pagina Macchina compaiono le ore di lavoro della macchina e quante ne mancano alla prossima manutenzione.
- La telecamera resta disponibile solo col collegamento Wi-Fi; col cavo USB o in seriale il programma lo dice.

Tutte le versioni, una per una: [CHANGELOG.md](CHANGELOG.md).
<!-- novita:fine -->

## Funzioni principali

1. **Preparazione guidata del lavoro.** Dal grezzo all’avvio, raccoglie fissaggio, origine, scansione del margine, misura Z, livellamento sul piano e accessori. L’uscita esterna automatica accende e spegne col mandrino l’accessorio collegato all’uscita esterna. Trasferisce il file locale sulla SD prima di avviarlo. Prevede percorsi dedicati al quarto asse e ai lavori solo laser; i file misti fresa/laser mantengono la preparazione per fresatura.
2. **Controllo della macchina.** Coordinate macchina e lavoro, movimenti X/Y/Z/A a passi, homing, richiami di posizione, origine, pausa, ripresa, arresto, sblocco, Reset e console. Due cursori verticali regolano dal 10 al 200% l’avanzamento («Lavoro») e i giri del mandrino («Mandrino») e mostrano il valore dichiarato dalla macchina. Macro della macchina: cambio utensile, pulizia, carico del pezzo, carico di lato, zero, contorno, parcheggio e «Pulsante tuo».
3. **Origine e sonde.** Riferimenti Anchor1, Anchor2, morsa, quarto asse o origine attuale; proposta dell’origine CAM quando presente nel file. La sonda guidata cerca angoli e centri, mentre la sonda a filo acquisisce lo zero Z. Sono disponibili avvicinamento facoltativo e riepilogo dell’ultima tastatura.
4. **Anteprima e simulazione 3D.** Percorso, grezzo, utensile e fissaggi, riproduzione regolabile e asportazione approssimata sul piano e sul quarto asse. Legge archi nei piani G17, G18 e G19. Durante il lavoro segue posizione e avanzamento comunicati dalla macchina; non sostituisce il controllo del montaggio e delle collisioni.
5. **Allestimento del piano.** MDF, squadra Anchor1 da 5 o 10 mm, morsa bassa, quarto asse, morsetti laterali, staffe superiori, letto sottovuoto e CoinVise per dischi. Aggancio ai fori, ganasce e quote aiutano a rappresentare il fissaggio reale; gli elementi grafici non rilevano né azionano gli accessori.
6. **Utensili e mandrino.** Schede e modelli 3D dalle quote disponibili, cambio guidato, calibrazione e dichiarazione dell’utensile. Nel passo Avvio compare il confronto tra utensile montato e prima fresa richiesta, con **Cambia ora**. Il mandrino dispone di avvio manuale e riscaldamento in tre gradini configurabili.
7. **File locali e archivio SD.** Apertura anche tramite trascinamento, cartelle, ricerca, ordinamento, caricamento multiplo, rinomina, eliminazione e spazio disponibile. I progetti Makera `.mks` e `.mkc` richiedono un programma macchina associato valido: non vengono convertiti in nuovo G-code.
8. **Collegamento e telecamera.** Collegamento in Wi-Fi, col cavo USB o in seriale (porte COM); ricerca in rete e dei cavi collegati, IP manuale, ultimo collegamento ricordato, ricollegamento automatico se la linea cade (fino a 5 tentativi, si può spegnere) e configurazione del Wi-Fi tramite Bluetooth. La telecamera funziona solo in Wi-Fi. La telecamera mostra il pezzo e permette il posizionamento visivo nella guidata dopo l’allineamento con la sonda 3D.
9. **Manutenzione.** Avviso dopo 50 ore di lavoro della macchina, lette dalla macchina, con «Manutenzione fatta» e «Ricordamelo più tardi». Ingressi, uscite, temperature, segnale Wi-Fi e procedura guidata dei finecorsa; parametri Base e Avanzate, ripristino e valori predefiniti. Aggiornamento firmware da file e consultazione delle release ufficiali.
10. **Aggiornamenti e personalizzazione.** Ricerca degli aggiornamenti del programma all’avvio e ogni 30 minuti, download e installazione con riavvio. Cinque lingue e sei stili: Petrolio, Chiaro, Scuro, Schiarito, Artico e Mocha. Le figure previste possono essere sostituite con immagini proprie.

## Requisiti e installazione

Servono Windows 10 o 11 a 64 bit, Microsoft Edge WebView2, una licenza valida e una Makera Z1 o Z1 Pro raggiungibile sulla stessa rete locale. La scheda SD della macchina serve per trasferire e conservare i programmi. Il Bluetooth del PC è necessario soltanto per configurare il Wi-Fi tramite la procedura dedicata. Sonda 3D, sonda a filo, laser, quarto asse e altri accessori servono per le rispettive funzioni.

1. Procurati dall’autore l’installer `ADL_CNC-Setup-<versione>.exe`.
2. Avvialo e segui la procedura. L’installazione è per l’utente corrente e non richiede privilegi di amministratore. La cartella predefinita è `%LOCALAPPDATA%\Programs\ADL CNC`.
3. Avvia **ADL CNC**, inserisci la chiave di licenza e premi **Attiva**. L’attivazione richiede Internet e associa la licenza al PC.
4. Accendi la macchina e collegala alla stessa rete del computer.
5. Apri **Collega la macchina**, cerca la Z1 e selezionala, oppure inserisci il suo indirizzo IP.

Dopo l’attivazione il controllo può essere usato senza Internet, mantenendo la rete locale verso la macchina. Internet serve anche per gli aggiornamenti del programma e la consultazione delle release firmware.

Se la macchina non è ancora in rete, scegli **Wi-Fi via Bluetooth**, seleziona la macchina, poi la rete e inserisci la password. Torna quindi alla ricerca sulla rete locale. Il Bluetooth non è il collegamento operativo per la lavorazione; questa interfaccia non offre un controllo USB.

La ricerca usa UDP 3333 e il controllo TCP 2222. Se un altro controller occupa la porta di ricerca, chiudilo oppure usa l’IP. Una macchina già controllata da un altro client resta occupata anche usando l’indirizzo manuale.

## Preparare ed eseguire un lavoro

1. **Prepara il programma nel CAM.** Usa un postprocessore adatto alla Z1.
2. **Apri il file.** Premi **Apri file** o trascinalo nella finestra. Sono selezionabili `.nc`, `.cnc`, `.gcode`, `.gc`, `.tap`, `.ngc` e `.nc1`. Controlla percorso, dimensioni, utensili e origine: l’apertura non avvia la macchina.
3. **Imposta l’allestimento.** Rappresenta gli accessori montati e fissa il pezzo. Le scelte nella vista sono riferimenti grafici.
4. **Definisci l’origine.** Scegli il riferimento appropriato, usa la sonda oppure conserva l’origine attuale. Se disponibili, i dati `;@MKR` permettono la proposta **come nel CAM**. Premi **Applica** per trasferire l’origine proposta alla macchina.
5. **Scegli le operazioni preliminari.** Scansione del margine, misura Z e griglia di livellamento sul piano. I pulsanti **Prova ora** eseguono realmente l’operazione sulla macchina. Per file già compensati riconosciuti tramite `;@ADL|SURFACE_MAP|`, la sequenza di avvio esclude ulteriore misura Z e livellamento automatici.
6. **Prepara l’utensile.** Nel passo Avvio, **Utensile per iniziare** confronta quello montato con la prima fresa del file. Se necessario, premi **Cambia ora**, monta quanto richiesto e conferma; la macchina esegue la misura prevista.
7. **Controlla le opzioni e avvia.** Scegli aspirazione, soffio, pulizia piano, antistatico e timelapse secondo la dotazione. Un file locale viene caricato in `/sd/gcodes/` e parte automaticamente dopo il trasferimento riuscito, senza una seconda conferma.
8. **Segui il lavoro.** Controlla avanzamento, utensile e messaggi. Usa **Pausa**, **Riprendi** e **Ferma**; segui le richieste di cambio utensile. **STOP** interrompe anche la simulazione, ma l’arresto della macchina dipende dal collegamento e non sostituisce il pulsante fisico di emergenza.

Sul quarto asse sono disponibili fissaggio e origine dedicati; il livellamento a griglia non è previsto. Nei programmi solo laser riconosciuti tramite `M321`, la guidata si concentra su posizione, spessore e avvio, con misura dell’altezza facoltativa. Un file con frese e tratti laser usa la guidata di fresatura; nell’anteprima il laser compare nei tratti attivati da `M321` e disattivati da `M322`.

### Pagina Macchina e console

L’anteprima del pezzo è sotto **Parametri**, nella colonna sinistra: un clic la ingrandisce e **Esc** chiude l’ingrandimento. Nella fascia **Lavorazione**, **Apri file** e **Chiudi NC** sono accanto al nome. Le frese sono raccolte in una riga; la tendina permette di consultare le schede con il numero T. Durante il lavoro compare l’utensile dichiarato dalla macchina.

Nelle finestre basse la console mostra l’ultimo messaggio. **Apri** espande cronologia e campo comandi; **Chiudi** o **Esc** li richiudono. Gli errori restano evidenziati finché apri la console; l’avviso di collegamento perso scompare alla riconnessione. I comandi digitati possono muovere la macchina o attivare uscite.

### Avanzamento, avvicinamento e pausa

Il cursore verticale «Lavoro (avanzamento)» regola l’avanzamento dal 10 al 200%, a passi di 1%, trascinando in su e in giù, con le frecce o coi pulsanti − e +; accanto, il cursore «Mandrino (giri)» regola allo stesso modo i giri del mandrino e sotto mostra i giri al minuto. «Torna a 100» riporta il valore al 100%. **Normale** richiede il 100%. Un clic sul bordo non cambia la velocità. La finestrella Avanzamento e il cursore mostrano il valore dichiarato dalla macchina; senza collegamento o lettura valida compare un trattino e i comandi sono disattivati.

La regolazione vale per i nuovi movimenti. Quelli già in coda terminano con la velocità precedente: il firmware 1.1.4 prevede una coda di 32 movimenti, salvo diversa configurazione. Per avvicinarti lentamente, puoi richiedere il 10–20% prima dell’avvio, controllando poi il valore effettivo: i cicli automatici possono riportarlo al 100%. L’interfaccia segue quel valore senza ripristinare quello precedente.

Durante il trascinamento vengono inviati al massimo dieci comandi al secondo, compreso l’ultimo valore scelto; STOP e perdita del collegamento cancellano quelli in attesa. Se il firmware dichiara una percentuale oltre il 200%, il numero la mostra, mentre i comandi del cursore restano nel campo 10–200%.

**Pausa** attende i movimenti in coda. Aspetta lo stato effettivo e non spostare gli assi durante la pausa; **Riprendi** continua il lavoro. Anche il feed hold del firmware Z1 1.1.4 blocca i movimenti nuovi senza interrompere quelli già preparati: non garantisce un arresto immediato. **STOP** annulla il lavoro.

Riferimenti firmware: [Robot.cpp](https://github.com/MakeraInc/MakeraZ1Firmware/blob/v1.1.4/src/modules/robot/Robot.cpp#L1004), [rapporto F](https://github.com/MakeraInc/MakeraZ1Firmware/blob/v1.1.4/src/libs/Kernel.cpp#L412), [coda dei movimenti](https://github.com/MakeraInc/MakeraZ1Firmware/blob/v1.1.4/src/modules/robot/Conveyor.cpp#L75) e [cicli ATC](https://github.com/MakeraInc/MakeraZ1Firmware/blob/v1.1.4/src/modules/tools/atc/ATCHandler.cpp#L608).

### Mandrino e utensili

**Cambia** avvia il cambio guidato; **Calibra** misura l’utensile sul tastatore; **Imposta** modifica l’identificativo dichiarato senza effettuare misure. Le schede 3D utilizzano le dimensioni disponibili e distinguono le quote mancanti.

Il pannello mandrino comprende avvio, arresto e riscaldamento in tre gradini. I valori iniziali sono 4.000, 8.000 e 12.000 giri/min per due minuti ciascuno; ogni gradino permette 1.000–13.000 giri/min e 1–30 minuti. Le scelte vengono ricordate. L’avvio richiede macchina pronta, fresa dichiarata, assenza di lavorazioni e trasferimenti e modalità laser disattivata. La percentuale mandrino influisce sui giri richiesti: scegli impostazioni appropriate alla macchina e all’utensile.

## File Makera e limiti dell’anteprima

Dai commenti `;@MKR` vengono letti origine, grezzo, utensili, durata e miniatura quando presenti. Senza questi dati occorre definire esplicitamente la corrispondenza tra zero del file e pezzo.

Aprendo un progetto `.mks` o `.mkc`, il controller cerca un programma macchina con lo stesso nome base, nella cartella del progetto, in quella superiore e nelle relative cartelle `Percorsi macchina`, `Machine Code`, `Machine code`, `G-code`, `GCode` o `NC`. L’associazione deve essere univoca e le dimensioni `;@MKR|STOCK|` devono coincidere con il grezzo del progetto. In caso contrario viene mostrato il motivo e resta conservato il programma già aperto: esporta dal CAM e apri direttamente l’NC corretto.

Il lettore supporta scene `scene_v3` e legacy `scene`, compresi i gruppi, ma non è un editor Makera e non ricalcola percorsi. L’anteprima interpreta movimenti lineari, archi nei piani XY, ZX e YZ, coordinate assolute o relative, millimetri o pollici e movimenti A. Non riproduce ogni comportamento del firmware. L’asportazione è approssimata e le durate provengono dal CAM o da una stima del percorso.

## Sonde e telecamera

La procedura **Sonda 3D** guida nella scelta dello strumento, della geometria, dell’angolo o degli assi. Inserisci diametro effettivo della punta, distanze di ricerca e profondità e posiziona la sonda come illustrato. L’avvicinamento facoltativo usa riferimento, misure del grezzo e quota libera dichiarata; controlla la destinazione e rifinisci manualmente la posizione prima della tastatura.

Per un centro su un solo asse viene impostato soltanto quell’asse; la ricerca del centro di un foro non determina Z. **Trova lo zero Z** misura con la sonda a filo nel punto corrente. Con l’utensile manuale, i pulsanti X e Y compensano il raggio dichiarato, mentre Z imposta zero nella posizione corrente senza rilevare il contatto.

Per la sovrapposizione sulla telecamera, monta la sonda 3D e avvia **Allinea telecamera** nella guidata. La procedura muove testa e piatto: mantieni visibile il piano e rispetta la condizione di assenza di oggetti alti più di 5 cm. Al termine controlla la corrispondenza del bordo del piano prima di trascinare il percorso sul pezzo e applicare l’origine. L’allineamento dipende dalla visibilità del puntino rosso e non sostituisce la tastatura.

## Allestimento e CoinVise

In **Allestimento**, trascina gli elementi mobili o inserisci le quote. La morsa si aggancia alle posizioni compatibili con i fori; **Maiusc** consente lo spostamento libero. Gli indicatori mostrano la corrispondenza dei fori. Trascina fuori dagli elementi mobili per ruotare la vista, usa la rotella per lo zoom e il doppio clic per ripristinarla.

**CoinVise** è un fissaggio per monete e dischi. Un clic sulle ganasce le ruota di 90°; il trascinamento aggancia i fori e Maiusc permette lo spostamento libero. Ganasce e pezzo si muovono insieme. I quattro segni e il conteggio delle viti indicano la compatibilità del montaggio.

Con **Pezzo sotto**, il disco appoggia sul piano scelto; con **Pezzo sopra**, sul gradino a 3 mm. L’MDF aggiunge i suoi 5 mm. La ganascia mobile segue il diametro dichiarato, e appoggio e posa vengono ricordati. Centro e quota alimentano la guidata: cambiando appoggio dopo lo zero Z, occorre acquisirlo di nuovo.

Il modello prevede fori fissi da 5 mm, asole mobili da 5,10 mm con corsa di 13 mm e incassi da 12,10 mm profondi 1,5 mm. Il controllo dei fori usa una tolleranza di 1,5 mm. Sotto circa 29,071 mm nell’appoggio basso e 37,071 mm nell’alto, le ganasce arrivano a battuta; oltre circa 51,929 e 59,929 mm il contatto esce dalle facce rettilinee delle V. Anche entro questi intervalli occorrono quattro fori compatibili: il programma propone altri fori o l’altro appoggio quando disponibili.

Gli avvisi riguardano pezzo più basso delle ganasce, percorso contro ganasce o teste delle viti e taglio fino al piano nell’appoggio basso. Usano il diametro degli utensili dichiarati e un contorno conservativo delle ganasce. Senza origine o quote utensile segnalano i dati mancanti. Non sostituiscono il controllo di fissaggio, utensili e viti reali.

## Parametri, firmware e aggiornamenti

In **Parametri**, consulta le schede Base e Avanzate; per leggere i valori effettivi usa **Rileggi dalla macchina**. Modifica i valori necessari e premi **Applica**. Le modifiche richiedono un Reset. Il ripristino richiede `RESTORE`; il salvataggio dei valori attuali come predefiniti richiede `DEFAULT`.

In **Firmware**, consulta modello e versione. Per aggiornare scegli un file `.bin` ufficiale adatto alla macchina: il pacchetto completo viene trasferito in `/sd/firmware.bin` e installato al riavvio; l’immagine della scheda Wi-Fi viene inviata direttamente. Durante l’operazione non spegnere la macchina e non chiudere il programma. La ricerca delle release mostra note e collegamento, ma non scarica né installa automaticamente il firmware.

Gli aggiornamenti di **ADL CNC** sono separati dal firmware. La ricerca parte all’avvio e ogni 30 minuti, oppure con **Cerca aggiornamenti**. Quando è disponibile una versione nuova, il pulsante diventa **Aggiorna** e mostra le novità al passaggio del mouse. Scarica l’installer dal canale pubblico AlbRelic, installa nella stessa cartella e riavvia il programma. L’installazione è bloccata durante lavorazioni e trasferimenti. Le vecchie versioni con il solo collegamento alla pagina di download richiedono una prima installazione manuale del nuovo setup.

## Lingue e documentazione

Sono disponibili italiano, inglese, tedesco, francese e spagnolo. Le Impostazioni offrono sei stili persistenti: Petrolio, Chiaro, Scuro, Schiarito, Artico e Mocha.

- [Protocollo di comunicazione della Z1](docs/PROTOCOLLO_Z1.md)
- [Elenco delle funzioni](docs/FUNZIONI.md)
- [Figure sostituibili](docs/IMMAGINI.md)

Le figure personalizzate si collocano in `immagini` accanto a `ADL_CNC.exe`, con i nomi documentati. Sono previsti WebP, PNG, GIF anche animate, JPG e SVG; quando manca una sostituzione viene usato il disegno incluso. Uno sfondo del piano con inquadratura diversa richiede anche la corretta corrispondenza tra immagine e coordinate.

## Schermate

| Schermata | Schermata |
|---|---|
| ![Schermata 01](images/screenshots/01.png) | ![Schermata 02](images/screenshots/02.png) |
| ![Schermata 03](images/screenshots/03.png) | ![Schermata 04](images/screenshots/04.png) |
| ![Schermata 05](images/screenshots/05.png) | ![Schermata 06](images/screenshots/06.png) |
| ![Schermata 07](images/screenshots/07.png) | ![Schermata 08](images/screenshots/08.png) |
| ![Schermata 09](images/screenshots/09.png) | ![Schermata 10](images/screenshots/10.png) |
| ![Schermata 11](images/screenshots/11.png) | ![Schermata 12](images/screenshots/12.png) |
| ![Schermata 13](images/screenshots/13.png) | ![Schermata 14](images/screenshots/14.png) |
| ![Schermata 15](images/screenshots/15.png) | ![Schermata 16](images/screenshots/16.png) |
| ![Schermata 17](images/screenshots/17.png) | ![Schermata 18](images/screenshots/18.png) |
| ![Schermata 19](images/screenshots/19.png) | ![Schermata 20](images/screenshots/20.png) |
| ![Schermata 21](images/screenshots/21.png) | ![Schermata 22](images/screenshots/22.png) |
| ![Schermata 23](images/screenshots/23.png) | ![Schermata 24](images/screenshots/24.png) |
| ![Schermata 25](images/screenshots/25.png) | ![Schermata 26](images/screenshots/26.png) |
| ![Schermata 27](images/screenshots/27.png) | ![Schermata 28](images/screenshots/28.png) |
| ![Schermata 29](images/screenshots/29.png) | ![Schermata 30](images/screenshots/30.png) |
| ![Schermata 31](images/screenshots/31.png) | |
