# ADL CNC · Registro delle versioni

Tutte le novità, versione per versione, dalla più recente alla prima.

## Versione 0.1.41 · 28/12/2026

- Aspetto comune ai programmi ADL aggiornato: l'intestazione delle Impostazioni del programma si allinea a quella di ADL CAM e MillDeck.

## Versione 0.1.40 · 28/12/2026

- README e scheda del sito con le schermate aggiornate del programma.

## Versione 0.1.39 · 27/12/2026

- Impostazioni del programma (⚙): nuova voce «Dimensione interfaccia» con Automatica, 100 %, 125 % e 150 %. Automatica rimpicciolisce la finestra solo sugli schermi piccoli; con 125 % o 150 % testi e pulsanti diventano più grandi, comodo sui portatili e sui monitor da 14 pollici. La scelta si applica subito e resta anche alla riapertura.
- Riscaldamento del mandrino: il pulsante ora dice «Riscaldamento mandrino» ed è più staccato dai comandi della velocità, con una riga di separazione.

## Versione 0.1.38 · 27/12/2026

- Pulsante «Wiki Makera» per aprire la documentazione ufficiale della macchina.
- Nuova macro «Vai a X Y»: porta la macchina al punto scritto, alzando prima la fresa.
- Tolto il comando «Allinea telecamera».

## Versione 0.1.37 · 26/12/2026

- Collegamento col cavo USB: la Z1 collegata col cavo compare in «Cerca macchine» come «Z1 · USB» e si collega come in Wi-Fi. Serve il driver USB installato da Makera Studio.
- Collegamento in seriale: le porte COM del computer compaiono in «Cerca macchine» e la macchina si collega anche da lì (115200).
- Ricollegamento automatico: se la linea cade durante il lavoro il programma riprova da solo fino a 5 volte, ogni 3 secondi, e dice a che tentativo è. Si spegne con «Ricollega da solo se cade la linea».
- Uscita esterna automatica nella lavorazione guidata: l'accessorio collegato all'uscita esterna si accende e si spegne insieme al mandrino.
- Avviso di manutenzione dopo 50 ore di lavoro: le ore si leggono dalla macchina; nella finestra «Manutenzione fatta» azzera il conto, «Ricordamelo più tardi» lo rimanda.
- Nella pagina Macchina compaiono le ore di lavoro della macchina e quante ne mancano alla prossima manutenzione.
- La telecamera resta disponibile solo col collegamento Wi-Fi; col cavo USB o in seriale il programma lo dice.

## Versione 0.1.36 · 26/12/2026

- Pagina Macchina: i due cursori «Lavoro (avanzamento)» e «Mandrino (giri)» ora sono verticali, color metallo e senza riquadro attorno: rosso il lavoro, azzurro il mandrino, numero grande, pulsanti − e + e «Torna a 100».
- I cursori si muovono trascinando in su e in giù o con le frecce della tastiera, dal 10 al 200%.

## Versione 0.1.35 · 25/12/2026

- Pagina Macchina: due cursori affiancati al posto della manopola, «Lavoro (avanzamento)» e «Mandrino (giri)», dal 10 al 200%, ognuno con numero grande, pulsanti − e + e «Torna a 100».
- I cursori mostrano sempre il valore dichiarato dalla macchina, lo stesso delle finestrelle «Avanzamento» e «Mandrino»; sotto il cursore del mandrino si leggono i giri al minuto.
- Calo dei giri: l'indicatore è verde con «OK» quando il mandrino tiene i giri, giallo dal 10% e rosso dal 30%.
- Morsa a basso profilo: tre appoggi col disegno, «Pezzo sopra» (sui dentini), «Pezzo sotto» (sulla base) e «Su uno spessore».
- Morsa a basso profilo: la ganascia mobile si chiude da sola su ogni pezzo nuovo, anche dopo «A filo · apri mobile» o una regolazione a mano.
- «Correggi l'utensile indicato…» cambia solo il numero dell'utensile: la finestra ora lo dice, chiede conferma e mostra la lunghezza che resta.
- Dopo la correzione il riquadro Utensile mostra la lunghezza in rosso con «non misurata».
- Finché la lunghezza non viene misurata («Calibra» o «Cambia utensile…») il programma non avvia il lavoro, non prende lo zero Z, non fa la sonda Z e non fa il livellamento, e spiega perché.
- Il segno di lunghezza non misurata resta anche chiudendo e riaprendo il programma; si toglie quando la macchina misura.
- Fresa sul mandrino col rivestimento della fresa vera, riconosciuta dal codice di catalogo.

## Versione 0.1.34 · 24/12/2026

- Macro della macchina: nella pagina Macchina, dentro «Vai a…», la nuova voce «Macro» coi movimenti pronti. Ogni macro prima alza la fresa e poi si sposta, chiede conferma e parte solo a macchina collegata e ferma.
- Vai al cambio utensile: porta il mandrino al punto del cambio senza rifare gli zeri.
- Pulizia: un pulsante solo. Al primo tocco il mandrino va al centro; a ogni tocco dopo il piano va tutto da una parte e poi tutto dall'altra, per pulire davanti e dietro.
- Carico pezzo: mandrino di lato e piano verso di te, per montare il pezzo comodi. Se il piano va dal lato sbagliato c'è «Carico pezzo: cambia lato».
- Vai sopra lo zero del pezzo: la fresa sale e si ferma sopra lo zero, senza scendere.
- Giro del contorno: il mandrino fa il giro dell'ingombro del lavoro aperto, per vedere se sta nel pezzo.
- Parcheggio: manda il mandrino alla posizione di riposo.
- Pulsante tuo: scrivi tu i comandi e il nome; prima di mandarli il programma te li fa rileggere.

## Versione 0.1.33 · 24/12/2026

- Versione allineata a MillDeck e ADL CAM: i tre programmi si aggiornano insieme.
- Nessuna modifica ai comandi della macchina in questa versione.

## Versione 0.1.32 · 23/12/2026

- Due stili nuovi nelle Impostazioni del programma (pulsante con l'ingranaggio, in alto): ora gli stili sono sei.
- Stile Artico: grigio-blu freddo e riposante, con testi chiari e selezioni azzurre.
- Stile Mocha: blu-viola scuro e morbido, con testi color lavanda chiaro e selezioni viola.
- I due stili nuovi valgono per tutto il programma, compresa la pagina CAM, e restano scelti anche dopo la chiusura.
- I nomi dei due stili sono tradotti in italiano, inglese, tedesco, spagnolo e francese.
- I quattro stili di prima (Petrolio, Chiaro, Scuro, Schiarito) restano identici.

## Versione 0.1.31 · 22/12/2026

- Anteprima durante la lavorazione, movimento fluido: la fresa nell'anteprima segue la posizione vera della macchina anche dentro una riga lunga. Prima restava ferma fino alla riga successiva e poi saltava, soprattutto nei tratti dritti lunghi.
- Anteprima durante la lavorazione: il disegno si aggiorna in modo continuo invece che a scatti, circa tre volte al secondo com'era prima.
- Il materiale tolto e la barra di avanzamento seguono lo stesso punto della fresa, senza anticipare né restare indietro.
- Se la posizione letta dalla macchina è lontana dal percorso, l'anteprima torna a seguire le righe del file come prima, senza mostrare posizioni inventate.
- Con il quarto asse l'inseguimento tiene conto anche della rotazione.

## Versione 0.1.30 · 22/12/2026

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

## Versione 0.1.29 · 21/12/2026

- Pagina Macchina più compatta e leggibile anche sui portatili, con frese in una sola riga e Console richiudibile.
- Manopola della velocità dal 10 al 200%, collegata al valore dichiarato dalla macchina, con trascinamento protetto ai limiti.
- Nuovo fissaggio CoinVise per pezzi tondi, con appoggio sotto o sopra e posizionamento sui fori del piano.
- Ridotti i ridisegni inutili delle anteprime 3D.
- Guide in cinque lingue e avanzamento visibile durante il download degli aggiornamenti.

## Versione 0.1.28 · 20/12/2026

- Allestendo il pezzo del CAM non si vedono più scavi e linee del file NC aperto.
- Numeri del passo centrati nel selettore.

## Versione 0.1.27 · 17/12/2026

- Miniature e figure degli utensili aggiornate; lunghezze delle frese a spirale corrette.
- Indicatori ridisegnati e più compatti; controlli più stretti e ordinati.
- Parametri della macchina consultabili anche senza collegamento.
- Archi G18 e G19 letti nel piano giusto nell'anteprima del percorso.

## Versione 0.1.26 · 15/12/2026

- Corretta l'anteprima durante la lavorazione: punta, percorso e asportazione sono allineati al grezzo e la barra segue la riga NC in esecuzione. Il cambio utensile mostra il modello 3D dalle quote disponibili e distingue le quote di montaggio mancanti. Pilotaggio motore, calo dei giri e temperatura mandrino sono rappresentati con barre dinamiche, valori e scale.

## Versione 0.1.25 · 15/12/2026

- Fresa simulata completa con tagliente 3D colorato, gambo argentato, attacco nero e rotazione lenta visibile.
- I motivi che impediscono l'apertura di un progetto Makera tramite NC associato compaiono nell'avviso e restano nella console. Il programma precedentemente caricato viene conservato.
- Avvisi sulle anteprime rotative parziali e sui limiti delle stime di durata nelle cinque lingue dell'interfaccia.

## Versione 0.1.24 · 13/12/2026

- Migliorata la simulazione: avanzamento coerente con la velocità scelta, geometria 3D della fresa basata sulle quote note e maggiore risoluzione dei bordi del pezzo.

## Versione 0.1.23 · 13/12/2026

- Correzione della lettura dei modelli Makera Studio scene_v3 e degli identificativi delle facce STEP.

## Versione 0.1.22 · 13/12/2026

- Correzioni e preparazione della distribuzione.

## Versione 0.1.21 · 13/12/2026

- Aggiornato il componente condiviso di visualizzazione 3D degli utensili, mantenendo le geometrie esistenti e i comandi di consultazione.

## Versione 0.1.20 · 13/12/2026

- Collegamento rapido all'ultima macchina con ricerca automatica di ripiego, annullamento dei tentativi e indicazione delle macchine occupate.
- Diagnostica riorganizzata con telemetria compatta, gruppi delle uscite, livelli numerici degli ingressi e procedura finecorsa piu leggibile.
- Associazioni tra slot T e schede utensile anche senza NC, nomi e provenienza riconoscibili, modelli 3D ruotabili e dichiarazione manuale delle quote.

## Versione 0.1.19 · 13/12/2026

- Allestimento: disattivazione degli altri fissaggi con la morsa bassa, selezione precisa delle ganasce e conservazione del contesto del pezzo.
- Diagnostica: attesa dei campioni finali di homing e indicazioni distinte per comandi richiesti, stato del controller e accessori installati.
- Gestione distinta degli errori di lettura NC e confronto completo delle versioni firmware.
- Avvicinamento della sonda legato al riferimento scelto, alle distanze del grezzo e all'angolo selezionato; controlli aggiornati dopo la conferma.
- Migliorati tema Schiarito, console, aiuti di Allestimento, selettori di movimento e indicazione di pausa.
- Pannelli Sonda 3D piu compatti e adattabili, con proporzioni delle animazioni conservate.
- Disegni degli utensili basati sui dati associati, con indicazione delle geometrie incomplete.
- Note di versione separate dall'esito della ricerca aggiornamenti.

## Versione 0.1.18 · 12/12/2026

- Miglioramenti a controllo macchina, sonde e interfaccia.
- Avvicinamento facoltativo delle sonde da riferimenti e dimensioni del pezzo, con quota libera dichiarata, conferma e regolazione manuale finale.
- Preparazione della tastatura piu chiara, verifica delle distanze di uscita e punto iniziale interno al pezzo; riepilogo Ultima tastatura con contatti e origine restituiti dal firmware.
- Diagnostica degli ingressi con fasi osservate persistenti e conferme preliminari per accessori e laser.
- Correzioni a geometria della morsa, allestimento, riconoscimento file senza percorso e indicazione delle versioni firmware.
- Quattro stili persistenti, sonde in finestre compatte, immagini piu grandi, console e menu piu leggibili, avanzamento e avvisi meglio visibili.
- Utensili 3D rappresentati con i dati dimensionali disponibili, senza associazioni inventate.
- Ricerca aggiornamenti con stato ed esito espliciti.

## Versione 0.1.17 · 10/12/2026

- Corregge il punto iniziale dell'anteprima NC. Mantiene coerenti quarto asse, morsa e interruttori di Allestimento al caricamento dei lavori e durante la preparazione.

## Versione 0.1.16 · 10/12/2026

- Ripristina il riquadro Lavorazione compatto e rende leggibili le tendine. Allinea i montaggi scelti nella guidata agli interruttori di Allestimento. Chiudi NC rimuove anche il grezzo residuo. Mostra la fresa 3D a eliche adattata ai dati dell'utensile.

## Versione 0.1.15 · 10/12/2026

- Corregge la base vincolata della morsa, Anchor1 da 5/10 mm, materiali e fissaggi del letto sottovuoto e utensile 3D montato. Aggiunge diagnostica guidata dei finecorsa e RSSI Wi-Fi; completa la gestione firmware. Riorganizza Lavorazione e Sonda 3D, introduce Chiudi NC con protezioni e contiene i controlli di Allestimento.

## Versione 0.1.14 · 10/12/2026

- Corregge il blocco delle viste 3D al caricamento dei file NC, conserva l’Allestimento e separa lo scaricamento da SD dall’apertura dei programmi. Conserva i dati originali dei progetti Makera.

## Versione 0.1.13 · 10/12/2026

- Aggiorna il lettore Makera condiviso, conservando i dati originali delle operazioni multiutensile.

## Versione 0.1.12 · 10/12/2026

- Migliora allestimento, posizione del grezzo, appoggi e anteprima 3D dell'utensile.
- Aggiorna grafica e icone del programma.

## Versione 0.1.11 · 08/12/2026

- Estesa la lettura delle scene dei progetti Makera con attributi aggiuntivi dei nodi, mantenendo il riconoscimento dei layout precedenti.

## Versione 0.1.10 · 08/12/2026

- Migliorata la lettura dei contenitori Makera storici con manifesto e scena denominati come il progetto.
- Aggiornate icona e copertina di ADL CNC.

## Versione 0.1.9 · 08/12/2026

- Integra controllo aggiornamenti automatico ogni 30 minuti, pulsante Aggiorna persistente con novità, download interno, installazione e riavvio; estende i limiti al contatto oltre il bordo dei modelli nelle finiture CAM supportate.

## Versione 0.1.8 · 08/12/2026

- Rende visibile il controllo aggiornamenti nei tre programmi, con nuova versione e accesso al download; completa le riprese 3D con limite al contatto nei CAM.

## Versione 0.1.7 · 08/12/2026

- Aggiorna i tre prodotti e integra preparazione immagini AI locale, dati utensili e passate 3D nei programmi CAM.
- Aggiunge profili NC modificabili e compatibilita scene Makera; corregge nome e sottotitolo ADL CAM
- Corregge nome ADL CNC, versione e metadati per importazione sul sito
- Collega mappe superficiali PCB per faccia e impedisce la doppia compensazione nel controller
- Corregge apertura e salvataggio dei progetti Makera MKS e MKC
- Allinea gli aggiornamenti di ADL CNC e il supporto del grezzo nella morsa

## Versione 0.1.6 · 07/12/2026

- Correzioni e preparazione della distribuzione.

## Versione 0.1.5 · 07/12/2026

- Progetti Makera, griffe adattive e interfaccia leggibile
- Uniforma pulsanti e firma ADL nel piede pagina
- Include nel controller il catalogo delle licenze
- Corregge anteprima, piè di pagina e accesso a Informazioni e Licenze
