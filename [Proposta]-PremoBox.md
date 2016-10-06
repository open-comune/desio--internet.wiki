Sulla base del lavoro già svolto sulla [PremoBoard](http://www.premoboard.com) è possibile realizzare una rete di PremoBox collegati tra di loro.

## Responsabili

- Roberto Premoli

## LISTA DELLA SPESA

L'idea e' realizzare una "stazione Wi-Fi" composta da una unita' di elaborazione (Premobox) dotata di porte Wi-Fi "locali" per dare connessione agli utenti sul posto, oltre ad almeno porta "remota" per connettere la stazione alle altre stazioni, cioe' per fare da ponte verso l'accesso ad Internet vero e proprio.

La topologia minima di rete deve prevedere ALMENO una porta "remota" e una porta "locale" (a meno che la stazione non abbia accesso ad internet tramite rete cablata: in tale caso servirebbe solo una porta cablata "remota" e una porta "locale" Wi-Fi come Access Point.

Come si vede sotto: ST1 accede ad Internet via cavo ed e' a sua volta un AccessPoint (tale attivita la si sottointende).

```
----(internet)----ST1
```

La topologia massima prevede TRE porte "remote" entrambe che vanno verso altre stazioni (per esempio la stazione ST2 qui sotto riceve la connessione da ST1 e a sua volta la consente a ST3 e ST4

```
---(internet)---ST1.....ST2....ST3
                         :
                         :
                        ST4
```

Quindi tutte le stazioni STx sono degli Access Point per i client Wi-Fi che li circondano, mentre hanno dei collegamenti remoti vesto altre stazioni (i "puntini" rappresentano la connessione Wi-Fi, i "trattini" rappresentano la connessione via cavo).

Notare che potrebbe essere solamente un ponte Wi-Fi tra le altre tre stazioni senza avere client locali, magari perché si trova in un'area dove non ci sono persone.

Le connessioni da stazione a stazione devono avvenire tramite antenne monodirezionali in modo da consentire distanze superiori.

Viceversa, la connessione locale deve avvenire tramite antenna omnidirezionale in modo da consentire la connessione ai client locali.

Notare che per i client locali si potrebbe valutare la possibilita' di due/tre antenne per coprire 180°/120° ognuna come nel disegno che segue:

```
   antenne remote,
   una che "va" e
   una che "viene"

      <---o  o--->
          |  |
         _|__|
        | box |
         -----
        _/ | \_
        /| | |\
antenna    |   antenna
locale     |   locale
           |
```

La presenza di 3 porte ethernet a bordo della Premobox consentono di veicolare la connessione via cavo la' dove la connessione wifi risulta difficoltosa (es: edifici storici con muri spessi, ecc).

## PROTEZIONE

L'elettronica deve essere protetta da una scatola a resistenza IP67, cioe' in grado di resistere ad immersioni TEMPORANEE in acqua o IP68 (protezione dall'acqua in modo continuo link).

La tensione di alimentazione e' bassa (5V) serve quindi un trasformatore in grado di erogare tale tensione e un adeguato amperaggio (più porte Wi-Fi=più amperaggio) direi che 4-5 Ampere siano più che sufficienti.

La premobox, avendo 6 porte usb (7 se consideriamo anche la OTG) permette l'aggiunta di porte Wi-Fi (2 a scelta già cablate alle porte usb interne, le altre via USB), quindi potrebbero essere configurate come si preferisce:

Access point locale
Access point per altre PremoBox remote,
client di altre PremoBox remote
La configurazione può avvenire tramite il tool già testato e di provata affidabilità sviluppato appositamente per la PremoBox, oppure usando openwrt.

Una nota sulla parte "filtri": occorre pensare a come filtrare nel caso sia necessario (e sicuramente lo sarà) traffico come bittorrent e altri tipi "consuma banda". Openwrt non e' il massimo, quindi serviranno regole iptables ad hoc.

Se la soluzione openwrt si rivelasse inconsistente, occorrera' intervenire a livello distro per ricompilare, etc etc.

## COSTI

Una premobox con 2 Wi-Fi viene € 250,00 + IVA (comprensivo del mio software)
Una scatola IP68 costa link: circa € 20,00
si noti che nella scatola ci deve entrare TUTTO (premobox, eventuali porte Wi-Fi usb aggiuntive, alimentatore, ecc) quindi ne servira' piu' capiente di quella del link.
un alimentatore 5V@4A dovrebbe stare sui € 30,00
almeno un'antenna direzionale, diciamo € 50,00 ?
due antenne omnidirezionali locali... diciamo € 20,00
Anche le antenne direzionali e omnidirezionali dovranno essere protette ip68... per le omnidirezionali basta un tubo in pvc a fondo cieco, per le altre non so. Suppongo ad ogni nodo che esistano soluzioni da esterno già pronte.

Poi la cosa costosa e' l'opera umana e le parti di carpenteria: montaggio su palo, staffa metallica etc. qui non so quantificare. Sapevo c'era una ditta a Desio che faceva antenne per esterni, magari contattandoli si potrebbe combinare qualcosa: una collaborazione, sponsorhip o qualche forma di partenariato che aiuti a limitare i costi dell'hardware.

L'opera di configurazione ed il supporto software al progetto e' quantificabile in € 2.000,00 per due mesi di impegno.

Eventuali spese accessorie (acquisto hardware di test, spostamenti che non siano sul territorio Desiano, ecc) saranno da conteggiare a parte.

Nel caso si partisse, occorre provvedere la copertura finanziaria PRIMA di iniziare, non necessariamente tutto in un colpo ma per certo all'inizio di ogni "frame" temporale (es: € 500,00 all'inizio di ogni due settimane).

La configurazione di openwrt per la Premobox e' gia "costata" una settimana di lavoro, quindi non sono possibili ulteriori attivita' "lato software" se non c'e' copertura finanziaria.
