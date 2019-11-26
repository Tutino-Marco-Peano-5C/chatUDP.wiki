# Server
Il server è in grado di ascoltare nella porta UDP-Echo specifica, grazie a DatagramSocket che è una tipologia di socket che utilizza una connessione basata sul protocollo UDP. Ciò significa che l’invio dei dati avviene mediante il trasferimento di piccoli datagrammi, senza garantire il corretto ordine d’arrivo e la correttezza dell’informazione. Il client e il server non instaurano una vera a propria connessione, ma il client comunica direttamente con il server, quando vuole.

La classe è composta da:
* main-----> Esegue il progetto
* classe ServerS ----> Permette la connessione tra il client ed il server
* GUI----> Interfaccia Grafica

Il server è in grado di inviare messaggi, grazie a DatagramPacket. In effetti, tali pacchetti possono memorizzare il socket di ricezione (IP e porta). Pertanto, DatagramSocket sa dove inoltrare quel pacchetto.