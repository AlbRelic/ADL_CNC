# ADL CNC

Controller per Windows dedicato alle fresatrici Makera Z1 e Z1 Pro. Riunisce collegamento Wi-Fi, preparazione del lavoro, origine del pezzo, gestione dei file e controllo della macchina. Nell’interfaccia, nel menu Start e nell’installer compare come **ADL CNC**.

È pensato per chi prepara i percorsi in un CAM e vuole accompagnare il passaggio dal file alla lavorazione con istruzioni in italiano. È utile quando si monta un nuovo pezzo, si cambia fissaggio, si cerca un’origine con la sonda o si ripete un lavoro già conservato sulla macchina. Le procedure guidate raccolgono le impostazioni necessarie e riducono la necessità di ricordare comandi da console.

**Versione: 0.1.30. Distribuzione: Solo A Pagamento.**

Compatibile con Makera Z1 e Z1 Pro. Makera e Z1 sono marchi dei rispettivi proprietari.

© 2026 Alberto DevLabs — [albertodevlabs.it](https://albertodevlabs.it)

<!-- novita:inizio -->
## Novità della versione 0.1.30 · 22/12/2026

- Lavoro guidato, nuovo riquadro «Utensile per iniziare» nel passo Avvio: mostra l'utensile montato adesso sulla macchina e la prima fresa richiesta dal file, con numero e nome, così si vede subito se coincidono.
- Cambio utensile senza uscire dal lavoro guidato: se la fresa montata non è quella con cui comincia il lavoro compare il pulsante «Cambia ora: T…». Premendolo si apre la finestra «Cambio utensile», che dice cosa togliere e cosa montare; dopo la conferma la macchina misura la fresa da sola e si resta nel lavoro guidato. Non serve più passare dalla pagina Macchina e tornare indietro.
- Il riquadro si aggiorna da solo quando la macchina segnala un utensile diverso. Quando la fresa giusta è montata lo scrive chiaramente: «La fresa giusta è già montata: puoi andare avanti».
- Con la macchina scollegata il pulsante «Cambia ora» è disattivato e il riquadro spiega che bisogna collegarla per cambiare l'utensile da lì.
- Se il file non chiede nessuna fresa il riquadro lo dice. Una nota ricorda che gli altri cambi utensile del file (altre frese, il laser) li chiede la macchina durante il lavoro, quando arrivano.
- Domanda di avvio più chiara: chiede soltanto se il pezzo è fissato. Se è montato un utensile diverso dalla prima fresa del file, per esempio la sonda dopo lo zero, la domanda dice quale utensile è montato e quale fresa verrà chiesta all'avvio dalla finestra «Cambio utensile».
- File con frese e laser insieme: un file che monta almeno una fresa e contiene anche tratti laser è trattato come fresatura, con tutti i passi (Grezzo, Origine, Sonda automatica, Opzioni, Avvio). Prima veniva scambiato per un lavoro solo laser. I file solo laser seguono come prima il lavoro guidato del laser.
- Anteprima e simulazione: il raggio laser si vede solo nei tratti in cui il file accende il laser (tra M321 e M322); nei tratti di fresatura si vede la fresa. Prima, in un file con frese e laser, il laser compariva per tutto il lavoro.
- STOP ferma anche la simulazione: premendo STOP la simulazione in corso va in pausa, oltre a fermare la macchina.
- Finestra «Trova lo zero Z»: la parte dell'avvicinamento facoltativo è impaginata in colonne ordinate, con i campi allineati, i quattro pulsanti della stessa larghezza e la destinazione ben leggibile.
- Testi nuovi nelle cinque lingue: italiano, inglese, tedesco, francese e spagnolo.

Tutte le versioni, una per una: [CHANGELOG.md](CHANGELOG.md).
<!-- novita:fine -->

<!-- inpiu:inizio -->
## Sulla macchina: cosa offre il controllo

- **Collegamento in Wi-Fi** alla Makera Z1 / Z1 Pro, collegamento rapido all'ultima macchina con ricerca di ripiego, potenza del segnale (RSSI).
- **Pagina Macchina** compatta anche sui portatili: quattro coordinate, movimento X/Y e A/Z affiancati, frese in una riga, console richiudibile.
- **Manopola della velocità di lavoro** dal 10 al 200%, collegata al valore dichiarato dalla macchina.
- **Mandrino, laser e utensile** con barre dinamiche: pilotaggio del motore, calo dei giri, temperatura del mandrino; cambio utensile con il modello 3D della fresa.
- **Allestimento in 3D** con i pezzi veri: piano sacrificale in MDF, staffa L (Anchor1) da 5 o 10 mm, morsa a basso profilo con ganasce che si chiudono sul grezzo, 4° asse, morsetti laterali e staffe dall'alto che si agganciano ai fori del piano e vanno a battuta sul pezzo, letto sottovuoto, CoinVise per monete e dischi con appoggio sotto o sopra.
- **Lavorazione guidata** passo per passo: grezzo e fissaggio, origine (anche con la sonda 3D o come nel CAM), sonda automatica, opzioni, avvio; controllo facoltativo con il laser rosso del giro attorno al lavoro.
- **Simulazione del file NC** con asportazione sul grezzo, fresa 3D che gira, barra collegata alla riga in esecuzione; archi G17, G18 e G19 e quarto asse letti correttamente.
- **Sonda 3D e sonda a filo** con avvicinamento facoltativo dal riferimento e dalle misure del pezzo, punto di partenza dentro il pezzo, riepilogo dell'ultima tastatura con i dati del firmware.
- **Diagnostica**: uscite e ingressi in tempo reale, prova guidata dei finecorsa, accessori installati.
- **Archivio file** sulla scheda della macchina, apertura dei progetti Makera tramite il loro NC, **aggiornamento del firmware**, **parametri** consultabili anche senza collegamento, **telecamera**.
- **Chiudi NC protetto**, avvisi chiari quando un progetto e il suo NC non si associano, cinque lingue e quattro stili.
<!-- inpiu:fine -->

## Funzioni principali

Il controllo aggiornamenti parte all'avvio e ogni 30 minuti. Puoi avviarlo anche con **Cerca aggiornamenti**, accanto a Informazioni. Quando trova una nuova versione, lo stesso pulsante diventa **Aggiorna** e pulsa leggermente finché non aggiorni; al passaggio del mouse mostra le novità. Un clic scarica l'installer dal canale pubblico AlbRelic, installa nella stessa cartella del programma e riavvia il programma. Durante una lavorazione o un trasferimento l’installazione resta bloccata; salva prima gli eventuali progetti CAM modificati. Le versioni precedenti con il solo collegamento alla pagina di download richiedono una prima installazione manuale del nuovo setup.

- **Dal file alla lavorazione:** apertura dal computer, anche trascinando il file nella finestra, oppure dalla scheda SD; procedura guidata per fissaggio, origine, scansione del margine, misura Z, livellamento e avvio. Un file locale viene trasferito alla macchina prima della partenza.
- **Origine del pezzo assistita:** riferimenti Anchor1, Anchor2, morsa, quarto asse o origine già impostata. Le informazioni `;@MKR` permettono di proporre l’origine del CAM e segnalare un angolo di tastatura diverso.
- **Controllo della macchina:** coordinate macchina e lavoro, spostamenti X/Y/Z/A a passi, homing, posizioni di richiamo, percentuali di avanzamento, mandrino e laser, cambio utensile, calibrazione, pausa, ripresa, arresto e console.
- **Anteprima e simulazione 3D:** percorso, grezzo, utensile e allestimento, con riproduzione regolabile e rappresentazione dell’asportazione per lavori sul piano e sul quarto asse. Durante la lavorazione la vista segue i dati della macchina.
- **Sonda 3D guidata:** angoli esterni e interni, centro di un pezzo tondo o di un foro su X, Y o entrambi, con figure e sequenze animate. È disponibile anche l’impostazione manuale dell’angolo con l’utensile.
- **Allestimento del piano:** rappresentazione di piano MDF, squadra, morsa, quarto asse, morsetti, staffe e letto sottovuoto; posizione della morsa, ganasce e corrispondenza dei fori aiutano a preparare il fissaggio.
- **Telecamera:** immagini della macchina nella vista di controllo e posizionamento visivo del lavoro nella procedura guidata. L’allineamento automatico richiede la sonda 3D montata e comporta movimenti della macchina.
- **Collegamento e archivio SD:** ricerca in rete, indirizzo IP manuale, riconnessione all’avvio e configurazione del Wi-Fi tramite Bluetooth; caricamento di più file, cartelle, ricerca, ordinamento, rinomina, eliminazione e indicazione dello spazio SD.
- **Manutenzione:** diagnostica di ingressi, uscite e temperature, parametri Base e Avanzate, ripristino dei valori predefiniti e aggiornamento firmware da file. La consultazione delle release ufficiali mostra versione e note e apre la pagina di download.
- **Cinque lingue:** italiano, inglese, tedesco, francese e spagnolo.

## Requisiti e installazione

Servono Windows 10 o 11 a 64 bit, Microsoft Edge WebView2 e una Makera Z1 o Z1 Pro raggiungibile sulla stessa rete locale. Il Bluetooth del PC serve soltanto per configurare il Wi-Fi della macchina tramite la procedura dedicata. Sonda 3D, laser, quarto asse e altri accessori sono necessari per le rispettive funzioni.

1. Procurati l’installer `ADL_CNC-Setup-<versione>.exe` distribuito dall’autore.
2. Avvialo e segui la procedura. L’installazione è per l’utente corrente e non richiede privilegi di amministratore.
3. Avvia **ADL CNC** e completa l’attivazione con la chiave di licenza. L’attivazione richiede Internet e associa la licenza al PC; successivamente il programma può essere utilizzato offline rispetto a Internet, mantenendo il collegamento locale alla macchina.
4. Accendi la macchina e collegala alla stessa rete del computer.
5. Apri **Collega la macchina**, cerca la Z1 e selezionala, oppure inserisci il suo indirizzo IP.

Se la macchina non è ancora in rete, scegli **Wi-Fi via Bluetooth**, seleziona la macchina, poi la rete e inserisci la password. Al termine torna alla ricerca della macchina sulla rete locale.

Se un altro controller occupa la porta usata dalla ricerca automatica, chiudilo oppure usa l’indirizzo IP. Una macchina già controllata da un altro client può risultare occupata.

La pagina **Macchina** mostra l’anteprima del pezzo sotto **Parametri**, nella colonna sinistra. Un clic la ingrandisce; **Esc** chiude l’ingrandimento. Nella fascia **Lavorazione**, **Apri file** e **Chiudi NC** sono accanto al nome. Le frese occupano una riga: con più frese la tendina permette di consultarne tutte le schede, con il numero T. Durante il lavoro viene mostrata la fresa dichiarata in uso dalla macchina. Progresso e tempi sono subito sotto.

## Preparare ed eseguire un lavoro

1. **Prepara il programma nel CAM.** Usa un postprocessore adatto alla macchina. Il controller non calcola percorsi da disegni o modelli CAD.
2. **Apri il file.** Sono selezionabili `.nc`, `.cnc`, `.gcode`, `.gc`, `.tap`, `.ngc` e `.nc1`. Controlla percorso, dimensioni, utensili e origine. Le informazioni disponibili dipendono da ciò che il CAM ha scritto nel file.
3. **Imposta l’allestimento.** Rappresenta gli accessori realmente montati e fissa il pezzo. Gli elementi della vista sono riferimenti grafici: la selezione di un accessorio non lo installa né lo aziona.
4. **Definisci l’origine.** Usa il riferimento appropriato, la sonda 3D oppure l’origine attuale. Se manca l’intestazione del CAM, imposta esplicitamente la corrispondenza tra zero del file e pezzo. Premi **Applica** quando vuoi trasferire alla macchina l’origine proposta.
5. **Scegli le operazioni preliminari.** Puoi eseguire la scansione del margine, misurare lo zero Z e, sul piano, impostare la griglia di livellamento. I pulsanti **Prova ora** eseguono realmente la funzione selezionata sulla macchina.
6. **Controlla il riepilogo e avvia.** Scegli aspirazione, soffio, pulizia piano, antistatico e timelapse secondo la dotazione. Un file locale viene caricato sulla SD e la lavorazione parte automaticamente dopo il trasferimento riuscito.
7. **Segui il lavoro.** Usa Pausa, Riprendi e Ferma; quando compare Cambio utensile, monta l’utensile indicato e conferma. Lo STOP software richiede un collegamento attivo e non sostituisce il pulsante fisico di emergenza.

Per il quarto asse la guidata propone fissaggio e origine dedicati; il livellamento a griglia non è disponibile. Per i file riconosciuti come laser tramite `M321`, la procedura si concentra su posizione, spessore e avvio, con misura dell’altezza se selezionata.

## File Makera e limiti dell’anteprima

Dai file con intestazione `;@MKR` vengono letti origine, grezzo, utensili, durata e miniatura quando presenti.

È selezionabile anche un progetto `.mks` o `.mkc`, ma per lavorare serve un programma macchina esportato dal CAM. Il controller cerca un file associato con lo stesso nome e lo usa soltanto se è univoco e se le dimensioni del grezzo coincidono. In assenza di questi requisiti, apri direttamente il file macchina corretto. Il lettore gestisce le scene `scene_v3` e legacy `scene`, compresi i gruppi; non trasforma il progetto in nuovo G-code.

L’anteprima interpreta movimenti lineari e archi nel piano XY, coordinate assolute o relative, millimetri o pollici e movimenti A. La simulazione dell’asportazione è una rappresentazione geometrica approssimata; non costituisce un controllo completo delle collisioni. I tempi derivano dai dati del CAM oppure da una stima del percorso.

## Sonda e telecamera

La procedura Sonda 3D guida nella scelta dello strumento, della geometria, dell’angolo o degli assi da cercare. Inserisci il diametro effettivo della punta, le distanze di ricerca e la profondità, quindi posiziona la sonda come illustrato. Per un centro su un solo asse viene impostato soltanto quell’asse; la ricerca del centro di un foro non determina lo zero Z, da acquisire separatamente.

Per usare la sovrapposizione sulla telecamera, monta la sonda 3D e avvia **Allinea telecamera**. Segui le condizioni mostrate, compresa l’assenza di oggetti alti più di 5 cm sul piano. Dopo l’allineamento controlla la corrispondenza del bordo del piano prima di trascinare il disegno sul pezzo. La qualità dell’allineamento dipende dalla visibilità del puntino rosso e del piano.

## Parametri e firmware

In **Parametri**, rileggi i valori della macchina, modifica quelli necessari e premi **Applica**. Le modifiche richiedono un Reset per avere effetto. Il ripristino richiede la parola `RESTORE`; il salvataggio dei valori attuali come predefiniti richiede `DEFAULT`.

In **Firmware**, consulta modello e versione. Per aggiornare, scegli un file `.bin` ufficiale adatto alla macchina: il pacchetto completo viene trasferito sulla SD e installato al riavvio, mentre l’immagine della scheda Wi-Fi viene inviata direttamente. Durante l’operazione non spegnere la macchina e non chiudere il programma. La ricerca online delle release non scarica e non installa automaticamente il firmware.

## Documentazione

- [Protocollo di comunicazione della Z1](docs/PROTOCOLLO_Z1.md)
- [Elenco delle funzioni](docs/FUNZIONI.md)
- [Immagini sostituibili della sonda 3D](docs/IMMAGINI.md)

Le figure personalizzate si collocano nella cartella `immagini` accanto a `ADL_CNC.exe`, usando i nomi descritti nella documentazione. Sono previsti WebP, PNG, GIF anche animate, JPG e SVG; in assenza di una sostituzione viene utilizzato il disegno incluso.

## Schermate

| Riferimento | Immagine |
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
| ![Schermata 23](images/screenshots/23.png) |  |

Nelle finestre basse la Console mostra l’ultimo messaggio. «Apri» mostra cronologia e campo comandi; «Chiudi» o Esc li richiudono. Gli errori restano evidenziati finché apri la Console. L’avviso di collegamento perso sparisce quando la macchina si ricollega. La cronologia conserva tutti i messaggi.


### Velocità di lavoro

Il trascinamento parte dalla velocità attuale e si ferma ai limiti. Un clic sul bordo non cambia la velocità. Durante il trascinamento partono al massimo dieci comandi al secondo; anche l’ultimo valore scelto viene inviato. STOP e perdita del collegamento cancellano i valori in attesa.

La manopola sotto Movimento regola l’avanzamento dal 10 al 200%, a passi di 1%. Usa il mouse, la rotella, le frecce o i pulsanti − e +. «Normale» richiede il 100%. La finestrella Avanzamento resta disponibile e mostra lo stesso valore dichiarato dalla macchina. Finché non arriva il rapporto aggiornato, resta visibile l’ultimo valore ricevuto. Senza collegamento o senza una lettura valida compare «—» e i comandi sono disattivati.

La regolazione vale per i nuovi movimenti. Quelli già preparati in coda terminano con la velocità precedente: il firmware 1.1.4 prevede 32 movimenti, salvo diversa configurazione. Non è un arresto immediato. I cicli automatici possono portare la regolazione al 10% e poi al 100%: l’interfaccia segue il valore ricevuto e non ripristina di nascosto quello precedente. Il firmware accetta anche valori oltre il 200%: se arrivano dalla macchina, il numero li mostra; la manopola e i suoi comandi restano nel campo 10–200%.

Riferimenti: firmware ufficiale [Makera Z1 v1.1.4, Robot.cpp](https://github.com/MakeraInc/MakeraZ1Firmware/blob/v1.1.4/src/modules/robot/Robot.cpp#L1004), [rapporto F in Kernel.cpp](https://github.com/MakeraInc/MakeraZ1Firmware/blob/v1.1.4/src/libs/Kernel.cpp#L412), [coda in Conveyor.cpp](https://github.com/MakeraInc/MakeraZ1Firmware/blob/v1.1.4/src/modules/robot/Conveyor.cpp#L75) e [cicli ATC](https://github.com/MakeraInc/MakeraZ1Firmware/blob/v1.1.4/src/modules/tools/atc/ATCHandler.cpp#L608).


### CoinVise

CoinVise è un fissaggio a parte per monete e dischi. Si accende in Allestimento. Come per morsetti e staffe, un clic sulle ganasce le gira di 90°, il trascinamento aggancia i fori e Maiusc consente lo spostamento libero. Ganasce e pezzo si muovono insieme. I quattro segni e il conteggio delle viti indicano se il montaggio è possibile. Le viti usano il modello M5 già presente nel programma; i due file CoinVise sono inclusi nella cartella immagini dell’installer.

Con **Pezzo sotto** il fondo del disco appoggia sul piano scelto. Con **Pezzo sopra** appoggia sul gradino a 3 mm; sopra l’MDF si aggiungono i suoi 5 mm. La mobile si chiude sul diametro dichiarato nel file. Appoggio e posa si conservano nelle impostazioni. Nella Lavorazione guidata, centro e quota seguono le ganasce. Cambiando appoggio dopo l’impostazione dello zero Z, occorre rifarlo.

Il modello originale ha fori fissi da 5 mm, asole mobili da 5,10 mm con corsa di 13 mm e incassi da 12,10 mm profondi 1,5 mm. Il controllo usa i fori reali del piano e la tolleranza già prevista di 1,5 mm. Non ogni verso o diametro è montabile. Sotto circa 29,071 mm nell’appoggio basso e 37,071 mm nell’appoggio alto le ganasce arrivano a battuta; oltre circa 51,929 e 59,929 mm il contatto esce dalle facce rettilinee delle V. Anche entro questi limiti servono quattro fori compatibili: in caso contrario il programma propone altri fori o l’altro appoggio, se disponibili.

Gli avvisi segnalano pezzo più basso delle ganasce, percorso contro ganasce o teste delle viti e taglio passante fino al piano nell’appoggio basso. La verifica del percorso considera il diametro degli utensili dichiarati e un contorno conservativo delle ganasce; senza origine o misure utensile segnala che non può verificarle. Non sostituisce il controllo del montaggio e delle dimensioni reali degli utensili e delle viti.

### Avvicinamento e pausa

Per avvicinarti piano al pezzo, imposta la manopola al 10–20% prima di Avvia. Controlla il valore dichiarato dalla macchina: i cicli automatici possono riportarlo al 100%.

Pausa aspetta che finiscano i movimenti in coda. Riprendi continua dal punto di pausa; non spostare gli assi durante la pausa. STOP annulla il lavoro. Nel firmware Z1 1.1.4 anche il feed hold blocca i movimenti nuovi, senza interrompere quelli già preparati: non garantisce un arresto immediato.
