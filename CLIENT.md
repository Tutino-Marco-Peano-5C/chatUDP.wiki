# Client
Un client utilizza un DatagramSocket che è una tipologia di socket che utilizza una connessione basata sul protocollo UDP. Ciò significa che l’invio dei dati avviene mediante il trasferimento di piccoli datagrammi, senza garantire il corretto ordine d’arrivo e la correttezza dell’informazione. Il client e il server non instaurano una vera a propria connessione, ma il client comunica direttamente con il server, quando vuole.

La classe client viene composta da.
* un main----> Esegue il progetto 
* una classe Send ----> Invia
* una classe Receive ----> Riceve
* una GUI----> Interfaccia Grafica

Tutto ciò viene utilizzato nelle due situazioni facente parti della chatUDP, ossia quando il client:
* **Parla**: quando l'utente desidera inviare un messaggio utilizza il pulsante "Invia". Il pulsante Invia chiama il metodo di invio del client che consente a DatagramSocket di inviare un DatagramPacket al socket specificato (indirizzo IP e porta). In altre parole, questo pulsante chiama un metodo che recupera semplicemente il messaggio scritto dall'utente nel campo di input e lo invia al server.
* **Ascolta**: non appena un client si connetterà ad un server, inizierà ad attendere di ricevere messaggi dal server. Una volta ricevuto uno, il messaggio verrà visualizzato nella sezione di output.