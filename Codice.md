## Spiegazione Codice

### TCPClientV2

**`ClientTesto`**

ClientTesto.java e' il programma per connettersi ad un Server usando i socket ed inviare il testo ricevuto dalla linea di comando. Utilizza una "Thread" per l'ascolto dei messaggi provenienti dal Server.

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
In questo caso il client riceve il testo e lo scrive su terminale, nel caso in cui riceva "Bye." chiude il socket e termina il client