# PARTE PRIMA: PICCOLI COMPONENTI
Inizio modellazione di uno dei piccoli componenti dello scaffale: la seconda vite riportata sulle istruzioni del mobile:
![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/ref/Componenti%20oggetto.png)
## Corpo della vite
Questo oggetto farà parte della modellazione sia della vite 122158_143131, sia della vite 107615_107616. 
Come base per la sua modellazione ho optato per una spirale (Helix) selezionandola dal menu degli Object Type. 
Importante è mantenere lo stesso parametro nelle caselle riferite a Radius 1 e Radius 2.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/1.png)

Successivamente si estrude la spirale con il comando Extrude scelto tra le opzioni nella Modifier List. Ho calcolato la cifra da inserire nell'amount in base all'immagine di riferimento, infatti lo spessore dei filetti della vite che voglio ottenere sarà dato dagli spazi che ora son vuoti.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/2.png)

Ora seleziono Edit Poly come modalità di modifica e poi Edges, vado a selezionare i bordi (come in figura) delle facce che andrò ad unire con il comando Bridge, che si trova nel menu Edges in alto a sinistra.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/3.png)

Ora seleziono la spirale "più interna" della figura con il comando Border, per poi deselezionare le facce create precedentemente con Bridge:

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/4.png)
![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/5.png)

Così facendo è possibile riutilizzare nuovamente il comando Bridge ed ottenere questo risultato, rendendo la spirale priva di spazi vuoti per creare così i filetti della vite

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/6.png)

Seleziono l'intera figura con Edit Poly e poi Element e seleziono dalla barra dei menu in alto a destra, sotto Elements, il comando Flip: in questo modo la successiva estrusione avverrà in modo corretto

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/7.png)

Ora uso Polygon come metodo di selezione e per rendere il processo più veloce utilizzo il comando Step Mode in alto a destra

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/8.png)

Evitare di selezionare gli ultimi 2 tasselli e i primi 2. Sempre dal menu a destra, sotto Polygons, selezionare il comando Bevel, che farà apparire a sua volta un piccolo menu:

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/9.png)

Dal piccolo menu ho sistemato i parametri per avere un'estrusione corretta, per la prima opzione ho scelto Local Normal, mentre per gli altri due parametri ho inserito le cifre più corrette per una rappresentazione che rispecchiasse il più possibile l'oggetto.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/10.png)

Seleziono Border e utilizzo il comando Align riferito all'asse Z per allineare correttamente la figura nella parte superiore ed inferiore

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/11.png)![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/12.png)

## Testa della vite 122158_143131

Per iniziare la modellazione parto da un cilindro con molte Sides per ottenere la scanalatura dell'immagine di riferimento, io ne ho create 40 (il numero deve essere pari).

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/48.png) 

Ora seleziono il comando Edit Poly > Polygon e seleziono le faccia superiore ed inferiore, poi applico il comando Inset con valore 2.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/49.png)

Adesso seleziono con Vertex un vertice si ed uno no, sia nella parte superiore che inferiore (i punti selezionati nella parte superiore ed inferiore devono essere sullo stesso Edge), poi con il comando Scale riduco fino ad ottenere la scanalatura.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/50.png)

Utilizzando Scale e riducendo, i vertici purtroppo sono spostati verso l'interno della figura, quindi utilizzo il comando Move per sistemarli.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/51.png)

Adesso con la selezione Polygon vado ad utilizzare il comando Bevel con un valore di estrusione pari a 3 sulla faccia circolare superiore ed inferiore.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/52.png)

Cambio la visuale e con la Selezione Vertex ed il comando Scale muovo i vertici delle facce appena estruse verso l'interno, ottenendo una situazione come in figura:

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/53.png)
![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/54.png)

Adesso seleziono con Polygon solamente la faccia circolare superiore ed inserisco al centro di essa un vertice con Insert Vertex (per questa operazione ho attivano gli Snap Pivot ed Edndpoint), automaticamente si creeranno degli Edges che uniscono i "lati" del cerchio con il centro.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/55.png)

Adesso elimino gli Edges che non mi servono (per facilitare le operazioni successive) con Remove, mantenendone solo 4, formando una croce.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/56.png)

Uso come metodo di selezione Vertex e creo con il comando Connect gli Edges che uniranno le mie diagonali del quadrato.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/57.png)

Ora creo un nuovo solido con Box, di dimensioni in Lunghezza e Larghezza simili alla bucatura superiore della vite. Con il comando Edit Poly elimino le facce che non mi servono, mantenendo solo quella superiore. Ora la figura è bidimensionale, in questo modo potremo usare successivamente il comando Bridge, altrimenti impossibile perchè ad ogni Edge è possibile connettere solo due facce.

Adesso posiziono la figura sopra il solido utilizzando sempre gli Snap.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/58.png)

Ruoto la figura di 45° gradi secondo l'asse Z.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/59.png)

Adesso con il comando Attach rendo la figura bidimensionale e il solido un unico oggetto. Successivamente utilizzo il comando Bridge per connettere "a coppie" gli Edges del rettangolo e del solido, creando delle facce.
Seleziono la faccia centrale rettangolare e con il comando Extrude la modifico ottenendo la concavità.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/60.png)

Con il comando Attach unisco il corpo della vite ed il solido appena ottenuto.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/61.png)

## Testa della vite 107615_107616 (Metodo Senza Boleane)

Inizio creando un cilindro con 20 Sides e di altezza variabile (non mi interessa al momento)

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/65.png)

Seleziono con Edit Poly > Edges i segmenti che definiscono la faccia superiore ed applico Chamfer smussando così l'angolo.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/66.png)

Con la selezione Vertex vado a modificare la forma del solido fino ad ottenerne una simile alla figura presente nelle istruzioni

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/67.png)

Adesso inizio il procedimento che ho adottato anche per il componente precedente e credo una croce con due rettangoli, la quale andrà a definire la bucatura della testa della vite. Poi incomincio ad unire i vertici tra loro con Connect per avere lo stesso numero di Edges (12) tra la croce e la faccia alla quale verrà sovrapposta.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/68.png)

Sempre come per il componente precedente, posiziono con l'aiuto degli Snap la croce al centro dell'oggetto ed elimino la faccia sottostante che non mi interessa più. Ora rendo il solido e la croce un unico oggetto con Attach. Adesso sarà possibile utilizzare il comando Bridge per collegare "le coppie" di Edges, creando delle facce.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/69.png)

Seleziono la croce e la estrudo verso il basso per ottenere la concavità e modifico con Scale e Move e con la selezione Vertex per ottenere una forma più proporzionata. Unisco La testa con la base con Attach.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/70.png)
![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/71.png)
![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/72.png)






## Testa della vite 107615_107616 (Metodo con Boleane)
Come prima cosa seleziono una sfera e ne il numero lati che la compongono (8 segments), elimino i segmenti che non mi servono per evitare facce triangolari e N-gons ed elimino la parte inferiore del solido creando una semisfera

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/13.png)  
![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/14.png)

Ammorbidisco la figura usando Turbosmooth ed elimino le eventuali facce triangolare che verranno a formarsi

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/15.png)

Per modellare la figura sulla base della vite utilizzo maggiormente Edit Poly > Vertex. Mantengo una sorta di "cupola" molto bassa e creo una base rettilinea, l'unione tra queste due parti la ho smorzata con l'aggiunta di un loop, per evitare che l'angolo sia troppo smussato quando utilizzerò nuovamente Turbosmooth, per fare ciò ho selezionato i segmenti della base ed ho cliccato Shift+3.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/16.png)

Per creare le scanalature all'interno creo due solidi uguali con il comando Box, adattando la loro forma alla figura della vite, le posiziono sopra la "testa", formando una croce.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/17.png) ![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/18.png)

Per sottrarre la croce alla testa utilizzo il comando Bolean, nella categoria Compound Objects. Seleziono la testa, poi Bolean, poi scelgo l'opzione Subtract e poi clicco Add Operands e seleziono le due Box.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/19.png)

Utilizzo il comando Shell per dare spessore all'oggetto

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/20.png)

Elimino le facce triangolari ed aggiusto la maglia attraverso lo spostamento dei Vertex

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/21.png)

## Risultato:
![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/22.png)








