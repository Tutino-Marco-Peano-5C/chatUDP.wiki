# Client
Un client utilizza un DatagramSocket che è una tipologia di socket che utilizza una connessione basata sul protocollo UDP. Ciò significa che l’invio dei dati avviene mediante il trasferimento di piccoli datagrammi, senza garantire il corretto ordine d’arrivo e la correttezza dell’informazione. Il client e il server non instaurano una vera a propria connessione, ma il client comunica direttamente con il server, quando vuole.

La classe client viene composta da.
* un main----> Esegue il progetto 
* una classe Send ----> Invia
* una classe Receive ----> Riceve
* una GUI----> Interfaccia Grafica

Tutto ciò viene utilizzato nelle due situazioni facente parti della chatUDP, ossia quando il client:
* parla