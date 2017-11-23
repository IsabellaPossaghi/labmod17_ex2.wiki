## Struttura principale - Parte 1 - Dettaglio dell'asta verticale

Inizio la modellazione del dettaglio che servirà per l'incastro dei componenti, come riportato nella figura delle istruzioni:

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/ref/Struttura_principale_riferimento_2.png)

Inizio creando un Box di dimensioni 1x1x1, successivamente con il comando Edit Poly > Edges, seleziono i bordi della faccia superiore e con il comando Swift Loop divido la faccia in due come riportato in figura, per definire la porzione di solido che andrò ad inclinare.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/41.png)

Seleziono la faccia che andrò a forare creando il buco che verrà occupato dalla vite nell'assemblamento dei componenti. Seleziono dunque il comando Tesselate ed imposto dal menù una tensione pari a 0 ed un'iterazioni pari a 1: in questo modo la faccia sarà divisa ora in 4 quadrati uguali e modificabili.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/42.png)

Seleziono con il comando Vertex i vertici che voglio connettere tra loro formando una delle diagonali del quadrato più grande, poi clicco Connect. Ripeto il procedimento per la seconda diagonale.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/43.png)

Ora il mio quadrato più grande è suddiviso in 8 parti. Seleziono il vertice centrale ed utilizzo il comando Chamfer, creando un ottagono ed inserisco il valore nel menù 0,149.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/44.png)

Adesso seleziono i con il comando Edit Poly > Edges i segmenti "a coppie" (ogni coppia sarà composta da un segmento che appartiene al quadrato principale ed un altro che rappresenta uno dei lati dell'ottagono). Per ogni coppia selezionata utilizzo il comando Connect ed imposto il numero di segmenti su 6. 
Passo a Edit Poly > Vertex e seleziono i vertici appartenenti all'ottagono, poi utilizzo il comando Spherify. 
L'ottagono sarà ora un cerchio.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/45.png)

Adesso rendo il mio solido il più possibile simile all'incastro nelle istruzioni. Incomincio selezionando tutti i vertici del cerchio e lo sposto leggermente più in alto, succesivamente seleziono i vertici della parte superiore (quella NON modificata con il foro) e con il comando Ridimensiona e Sposta li faccio convergere leggermente verso l'interno. Utilizzo il comando Shell con valore 0,06.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/46.png)

## Struttura principale - Parte 2 - Dettaglio asta orizzontale

Modello un altro dettaglio del mobile, quello appartenente all'asta orizzontale:

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/ref/Struttura_principale_riferimento_5.png)

Il procedimento è praticamente uguale a quello illustrato precedentemente, perchè l'unica difficoltà è quella di ottenere il foro. Incomincio creando un Box di dimensioni variabili ma riconducibili al dettaglio. Seleziono con Edges i lati di una delle facce laterali e con Sfift Loop creo un loop che divide il solido in due. Seleziono con Edit Poly > Edges i segmenti che devono essere smussati ed applico Chamfer.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/62.png)








## Struttura principale - Parte 3
Come prima cosa definisco la struttura principale del mobile, la quale ha carattere modulare. Prendo in considerazione le misure fornite dal catalogo IKEA e le dimezzo per lavorare più comodamente con il programma.
Incomincio creando la parte di struttura come nell'immagine seguente:

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/ref/Struttura_principale_riferimento_1.png)

Inizio creando un parallelepipedo u di misure 87x1x1 con il comando Box, successivamente con il comando Swift Loop vado a creare i loop che definiranno le facce in corrispondenza dei segmenti orizzontali che creerò estrudendo. In questo modo ottengo un segmento verticale suddiviso come in figura. Seleziono Edit Poly e poi Faces, con il comando Extrude estrudo di 16 unità la faccia creata con Swift Loop, ripeto il procedimento sulla stessa faccia estrudendo di un'unità.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/23.png)

L'estrusione di valore 1 mi servirà per creare il segmento verticale uguale a quello iniziale, ma dall'altra parte.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/24.png)

Incomincio a modellare il "piedino" d'appoggio a terra del mobile: seleziono la modifica con Edges, seleziono i bordi della faccia finale quadrata e premo Shift+3 per creare un Loop. Adesso la porzione modificabile è definita.
Successivamente utilizzo la modalità di modifica con Vertex e seleziono quelli più esterni, con il comando sposta e riduci modello la forma in base al disegno delle istruzioni. Per completare il segmento orizzontale seleziono le facce dell'estrusione (a coppie, ognuna da un segmento orizzontale diverso) per poi creare una parte del segmento verticale con il comando Bridge.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/25.png)

Per creare l'ultima porzione di segmento verticale uso il comando Extrude. Poi lo modifico creando il secondo piedino, come sopra.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/26.png)

Ora do spessore al tutto: seleziono il comando Shell e come valore inserisco 0,06.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/27.png)

Ora sistemo il dettaglio dell'asta che ho creato prima al centro di ogni faccia quadrata creata precedentemente, procedendo come nell'immagine delle istruzioni, poi la unisco con il comando Attach (per far si che questo funzioni i due oggetti devono essere indipendenti, per far si che ci sia questa condizione bisogna selezionarli entrambi e renderli modificabili con Edit Poly, poi cliccare il tasto Make Unique).

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/28.png)

Per creare la bucatura per la vite nell'asta utilizzo lo stesso procedimento usato per bucare il dettaglio. Parto selezionando la faccia che mi interessa con Edit Poly > Faces, poi seleziono il comando Tessellate ed applico una modifica con tesione = 0 e con una sola iterazione.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/29.png)

Ora collego i vertici diagonalmente con Edit Poly > Vertex > Seleziono vertici > Connect.
Seleziono il vertice centrale ed applico Chamfer.
Ora seleziono i segmenti (sempre della faccia interessata) paralleli tra loro a coppie ed applico Connect con numero di segmenti pari a 6.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/30.png)

Utilizzo il comando Extrude per applicare alla faccia dello spessore.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/31.png)

## Struttura principale - Parte 2
Ora inizio la seconda parte della struttura del mobile, come rappresentato nelle istruzioni del prodotto IKEA:
![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/ref/Struttura_principale_riverimento_3.png)
Inizio la modellazione creando con lo strumento Box un parallelepipedo di misure 50x1x1

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/32.png)

Con il comando Edit Poly > Edges seleziono i lati del parallelepipedo che con il comando  Shift+3 (assegnato a Swift Loop) andranno a creare dei loop che definiranno la bucatura del componente. Le bucature avranno una profondità di 0,6 ed una larghezza e lunghezza pari a 1.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/33.png)

Utilizzo il comando Shell per dare spessore, pari a 0,06.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/34.png)

Come nel componente precedente modifico la forma della faccia per creare un "piedino d'appoggio", utilizzando sempre Swift Loop e modificando la forma con il comando muovi e ridimensiona. 

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/35.png)

Adesso devo creare i dettagli del componente che sono degli agganci con delle bucature per le viti.
Incomincio con un Box di misura casuale, che andrò a ridimensionare alla fine in base alla struttura precedente.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/38.png)

Seleziono Edit Poly > Edges e con il comando Chamfer smusso gli angoli per renderli arrotondati. Creo una smussatura di 0,456 avente 5 loop (valori da inserire nel piccolo menù del comando).

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/37.png)

Per creare il buco interno creo un cilindro e lo interseco alla figura appena creata (tenendo conto delle proporzioni osservando l'immagine delle istruzioni), seleziono la figura in verde, seleziono dal menu di modifica principale Compound objects > Bolean > Subtract > Add operands e seleziono il cilindro.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/36.png)

Ora con il comando Edit poly > Vertex modifico la figura per renderla più realistica e la ridimensiono:

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/39.png)


