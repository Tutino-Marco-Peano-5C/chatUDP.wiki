# Chat UDP Wiki

###  Concetto della chat UDP

I concetti principali che vengono introdotti nella realizzazione della chat UDP sono:
* Il client si connette al server e rimane in ascolto nel caso il server inviasse messaggi di un altro utente, cosa che potrebbe accadere in qualsiasi momento.
* Il server, dopo aver ricevuto il messaggio da un client, lo inoltra a tutti gli altri client connessi ed in ascolto nella chat.

***

## Client

Il client riceve le modifiche del codice più sostanziali e viene realizzato con l'architettura che segue:
* **MAIN THREAD** ----> Stabilisce la connessione e la gestisce:
1. THREAD -----> utilizzato per l'invio del messaggio digitato da parte dell'utente
2. THREAD -----> utilizzato per la ricezione dei messaggi inviati da parte del server 

Il totale è quindi 3 **Thread** 

## Server 

Il server rimane quasi totalmente invariato rispetto a quello dell' esercizio [Server Echo](https://github.com/Tutino-Marco-Peano-5C/ServerEcho).

Le differenze sono nell'utilizzo di una struttura dati per memorizzare i client connessi al server, usata per poi implementare il broadcast dei messaggi ricevuti a tutti i client connessi

_NOTA_ La struttura dati usata per tale scopo e' la HashMap per la semplicita' e velocita' della ricerca.

[PROF](https://github.com/Lorenzo-Bafunno-Peano-5C/chatUDP)