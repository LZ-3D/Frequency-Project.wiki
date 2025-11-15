Frequency Antenna Track è un sistema avanzato di tracciamento automatico per antenne direzionali progettato per inseguire in tempo reale droni o veicoli aerei dotati di telemetria MAVLink.
Il sistema si basa su un’unità di controllo ESP32-S3, che gestisce due assi motorizzati PAN e TILT tramite driver MKS SERVO42C a chiusura d’anello, garantendo movimenti fluidi, precisi e con rampa di accelerazione/decelerazione controllata.

Questa è la struttura 3D dell'antenna track per il sistema digitale FPV walksnail VRX,
la struttura è modulare quindi supporta anche antenne singole ad alto guadagno
o il modulo per il tracciamento di un sistema analogico.

***
![alt](https://github.com/LZ-3D/Frequency-Project/blob/main/Screenshot%202025-11-15%20112703.png)
***

L’homing viene eseguito mediante sensori magnetici GL-8H, che forniscono riferimenti assoluti per entrambi gli assi. Il firmware misura i rapporti meccanici effettivi (≈25060 passi per 360° sul PAN e ≈6119 passi per 180° sul TILT) e converte automaticamente i passi in gradi antenna, sincronizzando la posizione reale con i valori telemetrici.
Gli encoder integrati assicurano che ogni spostamento corrisponda esattamente all’angolo fisico dell’antenna.

***


La modalità automatica è basata su un sistema di localizzazione incrociato:
il GPS BN-180 connesso all’ESP fornisce le coordinate geografiche della stazione di terra (antenna), mentre il modulo mLRS collegato al radiocomando trasmette, tramite collegamento seriale, i dati telemetrici del veicolo in volo (latitudine, longitudine, altitudine e velocità).
Attraverso l’elaborazione di queste informazioni, l’ESP calcola costantemente il vettore di direzione verso il velivolo e orienta automaticamente i motori PAN e TILT, mantenendo l’antenna puntata verso il bersaglio per garantire la migliore ricezione possibile del segnale video FPV HD.
Questo rappresenta l’obiettivo principale del sistema di tracciamento.

***


Sul lato software, il controllo operativo è affidato a una GUI sviluppata in Python (PyQt6) eseguita su Raspberry Pi 5, che offre una completa interfaccia utente a tema “military radar”, con indicatori circolari, stato motori, telemetria live e log di comunicazione seriale.
Il menu FPV Video consente di visualizzare in tempo reale il flusso video HD ricevuto, con possibilità di impostare OSD personalizzati.
Il menu Veivolo su mappa mostra la posizione del drone in tempo reale su una mappa interattiva, basandosi su coordinate geografiche locali e su un motore di mappatura sviluppato internamente.
Infine, il menu Radar Aerei, grazie al collegamento con un ricevitore RTL-SDR v4 USB, consente di visualizzare la mappa dei velivoli reali in volo nella zona operativa, fornendo una rappresentazione completa dello spazio aereo circostante.

***


Con la sua architettura modulare, Frequency Antenna Track unisce meccanica di precisione, telemetria avanzata, e interfaccia utente professionale, diventando una piattaforma completa per il tracciamento automatizzato, la ricezione video e il monitoraggio aereo in tempo reale.

***

![alt](https://github.com/LZ-3D/Frequency-Project/blob/main/IMG20251115112848.jpg)

***
![alt](https://github.com/LZ-3D/Frequency-Project/blob/main/Screenshot%202025-11-15%20120028.png)

***
![alt](https://github.com/LZ-3D/Frequency-Project/blob/main/Screenshot%202025-11-15%20120042.png)

***
![alt](https://github.com/LZ-3D/Frequency-Project/blob/main/Screenshot%202025-11-15%20120100.png)


***
