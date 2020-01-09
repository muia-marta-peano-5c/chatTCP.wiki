> OBBIETTIVI

* Gli obiettivi di questa esercitazione erano la completa comprensione del codice fornito dal professore. 
* Una Chat TCP che ha la funzione di far comunicare due o piu' Client tra di loro attraverso un Server.

> CONCETTI REALIZZAZIONE CHAT

I concetti per realizzare la chat sono:
1. Il client una volta connesso al server deve rimanere in ascolto perché il server potrebbe inviare messaggi di qualche altro utente in qualsiasi momento;
2. Il server una volta ricevuto un messaggio da un client/utente deve quindi inoltrarlo a tutti gli utenti connessi alla CHAT;

> COMPOSIZIONE CHAT

Per svolgere l'esercitazione ho utilizzato _**TOT**_ classi di cui  **_TOT_** per il client (.....)  e  _**TOT**_ per il server (.....)

* 
* 
* 
* 

> TEORIA

_**PROTOCOLLO TCP**_
In telecomunicazioni e informatica il Transmission Control Protocol (TCP) è un protocollo di rete a pacchetto di livello di trasporto, appartenente alla suite di protocolli Internet, che si occupa di controllo della trasmissione ovvero rendere affidabile la comunicazione dati in rete tra mittente e destinatario.
E' un protocollo affidabile: garantisce la consegna dei segmenti a destinazione attraverso il meccanismo degli acknowledgements.

**_SOCKET TCP_**
Un Socket è formato dalla coppia indirizzo IP e numero della porta; è un punto di accesso/uscita:
un processo che vuole inviare un messaggio lo fa uscire dal socket del client sapendo che un'infrastruttura esterna trasporterà i dati fino al socket del server.