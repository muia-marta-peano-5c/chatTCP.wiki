> ### OBBIETTIVI

Per svolgere l'esercitazione ho preso il mio codice UDP e prendendo spunto dal codice del professore ho modificato il codice trasformandolo in codice TCP.

* Modificare Client per richiedre all'utente un "user name" affinche' possa essere inviato al server insieme ai messaggi
* Modificare il Client per dare una interfaccia grafica all'utente (vedi WhatsApp)
* Modificare il Server per inviare gli utlimi 10 messaggi della CHAT e quindi la lista degli utenti collegati alla chat quando un nuovo utente si collega per la prima volta

> ### CONCETTI REALIZZAZIONE CHAT

I concetti per realizzare la chat sono:
1. Il client una volta connesso al server deve rimanere in ascolto perché il server potrebbe inviare messaggi di qualche altro utente in qualsiasi momento;
2. Il server una volta ricevuto un messaggio da un client/utente deve quindi inoltrarlo a tutti gli utenti connessi alla CHAT;

> ### COMPOSIZIONE CHAT

Per svolgere l'esercitazione ho creato 2 progetti utilizzando 2 classi per il client (ClientTesto, Listener) e 2 per il server (ServerTCP, SocketWorker)

* ClientTesto: si occupa di connettersi al server usando i socket 
* Listener: si occupa di ricevere tutti i dati che il server invia
* ServerTCP: si occupa di attenere le richieste di connessione dei client
* SocketWorker: si occupa di gestire la connessione di un Client al Server

> ### TEORIA

_**PROTOCOLLO TCP**_
In telecomunicazioni e informatica il Transmission Control Protocol (TCP) è un protocollo di rete a pacchetto di livello di trasporto, appartenente alla suite di protocolli Internet, che si occupa di controllo della trasmissione ovvero rendere affidabile la comunicazione dati in rete tra mittente e destinatario.
E' un protocollo affidabile: garantisce la consegna dei segmenti a destinazione attraverso il meccanismo degli acknowledgements.

**_SOCKET TCP_**
Un Socket è formato dalla coppia indirizzo IP e numero della porta; è un punto di accesso/uscita:
un processo che vuole inviare un messaggio lo fa uscire dal socket del client sapendo che un'infrastruttura esterna trasporterà i dati fino al socket del server.