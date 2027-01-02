# Sideral Bridge Beta

Guida integrata per N.I.N.A. 3.2 x64 su Windows. **Sideral Guide** è il nome da scegliere in Attrezzatura. Il pannello in Imaging si chiama **Sideral Bridge Beta**.

[Scarica Sideral Bridge Beta 0.2.0-beta.10](https://github.com/AdaptiveAgentStudio/guida-nina-updates/releases/download/v0.2.0-beta.10/GuidaNinaBeta_Diagnostica.exe) · [Novità](https://github.com/AdaptiveAgentStudio/guida-nina-updates/releases/tag/v0.2.0-beta.10) · [Sideral Focus per la camera principale](https://github.com/AdaptiveAgentStudio/updates)

L'eseguibile mantiene il nome delle versioni precedenti per gli aggiornamenti automatici. Usalo solo con la sequenza ferma. Per una nuova installazione scegli separatamente i due plug-in. Chi ha già il pacchetto combinato 4.x deve caricare prima Bridge 0.2.0.10. Con gli aggiornamenti automatici attivi e una copia riconosciuta, Bridge prepara Focus 5. Attendi la notifica, riavvia ancora N.I.N.A. e controlla le versioni prima della prima notte.

## Continuità delle pose nella beta.10

La guida verifica la geometria delle stelle già agganciate prima di aggiornarla fra le pose. Durante un recupero parziale attende la maggioranza dei riferimenti originali con impulsi sospesi. Se la conferma manca, conserva il blocco di protezione.

Con deriva attiva e campo verificabile, dopo il fuoco il dither da profilo può attendere una LIGHT protetta da 120 s. Il dither viene recuperato alla successiva occasione utile, con controllo del meridiano e attesa della guida stabile. La durata da 600 s resta subordinata alla forma delle stelle e alla copertura della compensazione.

I sensori Bayer usano una misura sui pixel nativi, con rapporto degli assi e FWHM. La diagnostica aggrega gli errori ToupTek sulla modalità di lettura e indica eventuali incompatibilità con il master della camera guida.

## Continuità della guida nella beta.9

Con la guida stabile il rinnovo del riferimento non interrompe più il flusso della camera. Prima della calibrazione automatica il plugin controlla se il precedente ritorno DEC è compatibile con la verifica rapida. Le LIGHT protette attendono la misura dello scatto. Dopo un autofocus con guida continua, una breve posa di controllo può riconfermare il campo e il livello da 600 s già raggiunto.

La nuova opzione per le notti senza apertura richiede una sequenza abilitata, la conferma continua di tetto chiuso e montatura inattiva, il coperchio chiuso e l’attesa di un’ora. Dopo l’avvio della fase montatura serve sempre la conferma Home.

## Caricamento delle LIGHT adattive

Ogni istruzione mantiene una copia indipendente del binning. Se N.I.N.A. mostra **Unknown Instruction** sulle LIGHT adattive successive alla prima, aggiorna a sequenza ferma, riavvia N.I.N.A. e riapri il JSON originale. Se hai già salvato le righe sconosciute, usa una copia integra.

## Protezione della deriva

Con **Protezione deriva** in **LIGHT adattiva** la durata impostata è il massimo. Il sequenziatore lo usa per calcolare la finestra del flip. La camera inizia a 120 s e sale a 300 s con due brevi buone e una compensazione confermata. Per 600 s richiede due 300 s buone già compensate. Una prova a 900 s richiede anche una 600 s recente con rapporto assi fino a 1,18 e margine sufficiente. In assenza di misure affidabili la modalità protetta rimane a 120 s.

Configura prima la guida automatica con compensazione della deriva, DEC Auto, almeno tre stelle e dither sui due assi ogni due pose. Nel ciclo sequenziale di produzione inserisci **Rinnova riferimento deriva** subito prima di **Inizia autoguida**. A 9,8 px o con poco margine si controllano la LIGHT precedente, il campo e tre nuove misure stabili senza fermare la guida. Il percorso è limitato a 12 px guida per riferimento verificato. Il rinnovo si rinvia con misure incerte o in prossimità del flip. Al raggiungimento del limite la correzione si sospende fino al rinnovo e alla raccolta di nuove misure.

## Assestamento automatico

In **Profilo → Assestamento** imposta tolleranza in pixel guida, durata e timeout. I valori iniziali sono 0,5 px, 5 s e 90 s. Le impostazioni esistenti rimangono attive. Per le pose a durata fissa nel sequenziatore avanzato usa **Sideral Guide · LIGHT dopo assestamento**. Per la produzione puoi anche usare **LIGHT adattiva**. Le LIGHT standard di una sequenza già salvata mantengono il comportamento precedente.

Le due istruzioni Sideral verificano la stabilità dopo i trigger di fuoco, flip e dither. Una misura fuori soglia o un movimento azzera il conteggio. L’autofocus segnalato a N.I.N.A. blocca il dither e le LIGHT Sideral. Restano attive le correzioni della guida. Dopo il successo servono almeno 10 secondi consecutivi in tolleranza. Se non arriva la conferma, ripeti l’autofocus. Usa una sequenza senza operazioni di ripresa in parallelo e controlla il primo avvio.

## Meridiano e qualità

Nel sequenziatore avanzato usa **Sideral Guide · Flip con margine** in sostituzione del trigger di flip standard. Inserisci un solo flip per gruppo di riprese. Riserva almeno due minuti prima del transito e conserva pause più lunghe. N.I.N.A. attende il momento della manovra secondo il profilo. La montatura mantiene i suoi limiti. Controlla il primo cambio lato e la ripartenza della guida.

La deriva conserva le misure valide dopo una pausa di autofocus fino a dieci minuti quando guida e campo risultano continui. Restano le verifiche sulla direzione, sulla durata delle misure e sul percorso massimo. Dopo un flip la stima riparte.

Senza la nuova opzione, **Sideral Guide · LIGHT adattiva** mantiene il comportamento precedente. Richiede Sideral Guide attiva e tre misure stabili dopo i trigger. Due pose lunghe con stelle allungate nella stessa direzione possono ridurre la durata a 300 s finché la forma torna regolare. Se mancano misure recenti, riparte da 600 s. Le istruzioni standard restano a durata fissa.

SHA-256 del pacchetto verificato · 9c9f0e352918f2f9537d21ff03a4ea94259e86a710f108b50a614af66aadde53

## Profilo e guida

Apri **Profilo → Verifica profilo** per controllare i valori sullo schermo senza salvare né inviare impulsi. Per salvare modifiche scollega Sideral Guide e premi **Salva profilo**. Le modifiche si applicano alla prossima connessione al profilo attivo.

In **Dither e pose lunghe** puoi mantenere ampiezza e assi di N.I.N.A. oppure specificarli per Sideral Guide. Per la frequenza nel sequenziatore avanzato inserisci **Sideral Guide · Dither da profilo** al posto del trigger nativo. Il valore iniziale è 2 LIGHT, da 1 a 100 per personalizzare, 0 per disattivare il trigger Sideral. Le sequenze con il trigger nativo e quelle semplici conservano la propria frequenza.

In **Prepara guida in sequenza** le richieste di deriva e recupero DEC valgono se il profilo indica **Da sequenza**. Le eccezioni in **Personalizza solo questa sequenza** prevalgono sul profilo per una sola esecuzione. La preparazione controlla i valori prima di abilitare la guida.

La compensazione della deriva sulle LIGHT è sperimentale. Richiede una sequenza autorizzata, almeno tre stelle di guida, DEC automatica e dither su due assi. Per le prime prove usa tre coppie di LIGHT uguali e due dither non paralleli. Dopo il flip riparte la raccolta delle misure.

Il recupero automatico del gioco DEC richiede una calibrazione recente e una risposta insufficiente dopo una vera inversione. Se usi il recupero manuale e vuoi passare alla modalità automatica, azzera prima il valore manuale. Evita di sommare le compensazioni. Durante il dither resta la verifica del rientro della beta.3.

## Avvio dal sequenziatore semplice

Connetti Sideral Guide e la montatura. A guida ferma scegli **Guida → Avvio automatico da N.I.N.A. → Autorizza profilo e dispositivi**. Attiva l’autoguida sul soggetto. Il consenso è facoltativo, locale e valido solo per la combinazione salvata. La ricalibrazione segue il profilo. Con **Revoca** annulli il consenso e fermi la guida eventualmente avviata con questo metodo.

Nell’editor avanzato puoi usare lo stesso avvio standard dopo il centraggio. L’istruzione esplicita di preparazione, quando usata prima dell’avvio, ha la precedenza.

## Crea un modello nel sequenziatore avanzato

Nel pannello **Notte** trovi le indicazioni per l'editor. Cerca la categoria **Guida NINA** o il prefisso **Sideral Guide**. Le istruzioni si inseriscono e modificano in N.I.N.A.

| Quando | Istruzione | Uso |
| --- | --- | --- |
| Dopo la connessione | Prepara guida in sequenza | Conferma il profilo e l'eventuale autorizzazione alla ricalibrazione per questa esecuzione. |
| Dopo il centraggio | Verifica sul campo | Diagnostica facoltativa, con una ripetizione se resta tempo. Inserisci un secondo centraggio dopo la prova. |
| Dopo la preparazione, a guida ferma | Imposta parametri di guida | Facoltativo. Scegli aggressività e movimento minimo AR e DEC per la sola sequenza o ripristina il profilo. |
| A guida ferma | Calibra e avvia guida | Scegli Automatica intelligente, Rapida, Completa, Avanzata o Dopo il flip. |
| Prima delle pose | Attendi guida stabile | Imposta misure consecutive e attesa massima. Per un limite RMS facoltativo usa almeno tre misure. Zero disattiva il limite. Riprendi la guida dopo le sospensioni con i comandi nativi. |
| Dopo le pose | Verifica ripresa e calibrazione | Lascia disattivata la richiesta di stabilità per il solo rapporto. |
| Alla chiusura | Ferma e disabilita guida | Termina la guida e disabilita gli impulsi. Per una pausa usa lo stop normale. |

Completa il modello con le istruzioni di acquisizione, dither, autofocus, flip e fermata. Evita trigger duplicati. Adatta sempre rientro e protezioni alle caratteristiche della postazione. Non rimuovere i controlli di sicurezza per forzare l'avvio. Un test facoltativo saltato permette di proseguire. Una guida priva di calibrazione valida o un arresto di sicurezza richiedono un controllo.

## Controlli della guida

Un’interruzione ottica breve può recuperare sullo stesso campo. Dopo una perdita persistente durante guida automatica stabilizzata, il recupero è possibile solo con un nuovo flip verificato, autorizzazione alla ricalibrazione e un nuovo avvio. Rimangono attive le protezioni della postazione e della montatura.

La misura di spostamento tra LIGHT usa la camera principale ed esclude le coppie separate da dither, flip o arresto. La diagnostica resta disponibile con la compensazione disattivata. Il rapporto esclude dal riepilogo RMS le pose con copertura insufficiente.

## Funzioni assistite

In **Calibra** sono disponibili lo storico per profilo, il confronto degli assi, una misura passiva di 180 secondi e strumenti di allineamento al polo. Il metodo statico richiede centri risolti. In **Analisi** è possibile conservare localmente i ritagli FITS della stella persa. Sono esclusi dagli ZIP.

Le funzioni di guida diretta operano anche in assenza della guida esterna. Il monitor virtuale delle condizioni del cielo e l'istruzione di recupero esterno richiedono il servizio configurato. Per le vecchie sequenze con Recovery probe sostituisci quel blocco con **Recupero assistito · guida esterna** solo se usi ancora quel servizio.

Questa è una beta. Verifica gli interblocchi e segui le prime pose prima di affidarle una sessione remota.

AnonymouS
