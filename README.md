# Sideral Bridge Beta

Guida integrata per N.I.N.A. 3.2 x64 su Windows. **Sideral Guide** è il nome da scegliere in Attrezzatura. Il pannello in Imaging si chiama **Sideral Bridge Beta**.

[Scarica Sideral Bridge Beta 0.2.0-beta.1](https://github.com/AdaptiveAgentStudio/guida-nina-updates/releases/download/v0.2.0-beta.1/GuidaNinaBeta_Diagnostica.exe) · [Novità](https://github.com/AdaptiveAgentStudio/guida-nina-updates/releases/tag/v0.2.0-beta.1) · [Sideral Focus per la camera principale](https://github.com/AdaptiveAgentStudio/updates)

L'eseguibile mantiene il nome delle versioni precedenti per gli aggiornamenti automatici. Usalo solo con la sequenza ferma. Per una nuova installazione scegli separatamente i due plug-in. Chi ha già il pacchetto combinato 4.x deve caricare prima Bridge 0.2.0.1. Con gli aggiornamenti automatici attivi e una copia riconosciuta, Bridge prepara Focus 5. Attendi la notifica, riavvia ancora N.I.N.A. e controlla le versioni prima della prima notte.

## Crea un modello nel sequenziatore avanzato

Nel pannello **Notte** trovi le indicazioni per l'editor. Cerca la categoria **Guida NINA** o il prefisso **Sideral Guide**. Le istruzioni si inseriscono e modificano in N.I.N.A.

| Quando | Istruzione | Uso |
| --- | --- | --- |
| Dopo la connessione | Prepara guida in sequenza | Conferma il profilo e l'eventuale autorizzazione alla ricalibrazione per questa esecuzione. |
| Dopo il centraggio | Verifica sul campo | Diagnostica facoltativa, con una ripetizione se resta tempo. Inserisci un secondo centraggio dopo la prova. |
| A guida ferma | Calibra e avvia guida | Scegli Automatica intelligente, Rapida, Completa, Avanzata o Dopo il flip. |
| Prima delle pose | Attendi guida stabile | Imposta misure consecutive e attesa massima. Riprendi la guida dopo le sospensioni con i comandi nativi. |
| Dopo le pose | Verifica ripresa e calibrazione | Lascia disattivata la richiesta di stabilità per il solo rapporto. |

Completa il modello con le istruzioni native per pose, dither, autofocus, flip e fermata. Adatta sempre rientro e protezioni alle caratteristiche della postazione. Non rimuovere i controlli di sicurezza per forzare l'avvio. Un test facoltativo saltato permette di proseguire. Una guida priva di calibrazione valida o un arresto di sicurezza richiedono un controllo.

## Funzioni assistite

In **Calibra** sono disponibili lo storico per profilo, il confronto degli assi, una misura passiva di 180 secondi e strumenti di allineamento al polo. Il metodo statico richiede centri risolti. In **Analisi** è possibile conservare localmente i ritagli FITS della stella persa. Sono esclusi dagli ZIP.

Le funzioni di guida diretta operano anche in assenza della guida esterna. Il monitor virtuale delle condizioni del cielo e l'istruzione di recupero esterno richiedono il servizio configurato. Per le vecchie sequenze con Recovery probe sostituisci quel blocco con **Recupero assistito · guida esterna** solo se usi ancora quel servizio.

Questa è una beta. Verifica gli interblocchi e segui le prime pose prima di affidarle una sessione remota.

AnonymouS
