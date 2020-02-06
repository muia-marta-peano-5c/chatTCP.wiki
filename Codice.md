## Spiegazione Codice

### TCPClientV2

**`ClientTesto`**

ClientTesto.java e' il programma per connettersi ad un Server usando i socket ed inviare il testo ricevuto dalla linea di comando. Utilizza una "Thread" per l'ascolto dei messaggi provenienti dal Server.
PASSAGGI:

* prendi l'indirizzo IP del server dalla linea di comando
* creazione socket 
* visualizza istruzioni
* connessione concorrente al socket per ricevere i dati da Server
* connessione al socket (in uscita client --> server)
* richiedo che venga digitato il nickname
* chiedo al server di inviami l'elenco di tutti i clients
* attualmente connessi
* chiedo al server di inviami l'elenco degli ultimi messaggi
* connessione allo StdIn per inserire il testo dalla linea di comando
* leggi da linea di comando il testo da spedire al Server
* scrittura del messaggio da spedire nel socket 
* solo se c'è qualcosa di valorizzato
* chiusura socket

**`Listener`**

Listener e' una classe "runnable" che serve ad agire quando il Client riceve testo dal Server.
In questo caso il client riceve il testo e lo scrive su terminale, nel caso in cui riceva "Bye." chiude il socket e termina il client.

PASSAGGI:

*Creo un costruttore
*Connetti al socket per poter leggere i dati che arrivano al Client
*Scrivi su terminale il testo ricevuto
*Nel caso il testo ricevuto dal Server contiene "Bye." termina il Client

**`ServerTCP`**

ServerTCP MultiThreaded java Server che attende per richieste di connessioni da Clients e li gestisce in modo contemporaneo generando un socket "worker" per ogni connessione.

PASSAGGI:

*Metto il server in ascolto alla porta desiderata
*Socket Worker e' l'oggetto che si occupa di servire il client che si e' connesso, ne verra' generato un Worker per ogni client e verra' eseguito in un suo Thread personale
*server.accept returns a client connection
*aggiungo il nuovo Worker nella lista dei Workers
*genero il Thread per l'esecuzione del nuovo Worker
*Avvio l'esecuzione del nuovo worker nel Thread

*L'ultimo messaggio ricevuto e' la risorsa comune condivisa tra i vari Threads Con questa Classe ricevo l'ultimo messaggio inviato dai Clients e richiedo l'invio a tutti i workers di inviare il messaggio al proprio client
*Array che contiene gli ultimi 10 messaggi ricevuti sul server
*variabile usata per memorizzare il nome del client che ha inviato il messaggio
*ultimo messaggio inviato dai Clients
*lista dei workers che vengono creati, uno per ogni Client connesso
*aggiungo il client alla lista
*rimuovo il client dalla lista

*chiamata dai vari Threads quando ricevono un messaggio da client questo metodo e' sycronized per evitare conflitti tra workers che desiderano accedere alla stessa risorsa (cioe' nel caso in cui vengono ricevuti simultaneamente i messaggi da piu' clients)
*se il client invia la stringa "lista" vuol dire che deve ricevere gli ultimi 10 messaggi
*aggiorna l'ultimo messaggio
*compongo la stringa degli ultimi 10 messaggi inserendo i fine riga per avere una formattazione leggibile
*Controllo che se il contenute della posizione dell'array è vuoto o null non valorizzo la stringa degli ultimi 10 messaggi in modo da non avere righe vuoteù
*mando il messaggio ricevuto al client che ha inviato il messaggio di lista
*compongo la stringa dei client che sono collegati al server
*sposto i messaggi di una posizione dell'array e salvo il messaggio che è arrivato nella posizione [0]
*mando il messaggio ricevuto a tutti i clients tranne al client che ha inviato il messaggio

**`SocketWorker`**

socketWorker.java ha il compito di gestire la connessione di un Client al Server Elabora il testo ricevuto che in questo caso viene semplicemente inoltrato a tutti i Clients connessi al Server. Questo avviene accedendo alla risorsa comune messa a disposizone dalla classe EventReceiver

PASSAGGI:
*Constructor: inizializza le variabili
*this.nickName = "nomeclient";
*Questo metodo e' invocato dal metodo setNewMessaggio nella classe EventReceiver e rappresenta la richiesta di inviare il messaggio che e' stato appena ricevuto da uno dei client connessi
*Invia lo stesso messaggio appena ricevuto 
*Questa e' la funzione che viene lanciata quando il nuovo "Thread" viene generato
*connessione con il socket per ricevere (in) e mandare(out) il testo
*il "nome" del mittente (client)
*il nuovo messaggio e' stato ricevuto e lo andiamo ad inserire nella variabile "messaggio" della classe EventReceiver il quale aggiornera' la variabile e richiedera' l'invio a ogni Worker, ognuno al proprio client
*scrivi messaggio ricevuto su terminale
