## Struttura principale - Parte 1
Come prima cosa definisco la struttura principale del mobile, la quale ha carattere modulare. Prendo in considerazione le misure fornite dal catalogo IKEA e le dimezzo per lavorare più comodamente con il programma.
Incomincio creando la parte di struttura come nell'immagine seguente:

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/ref/Struttura_principale_riferimento_1.png)

Inizio creando due parallelepipedi uguali tra loro di misure 75x1x1 con il comando Box, creo un altro parallelepipedo di misure 18x1x1 che andrò ad allineare perfettamente con gli altri due per creare la struttura

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/23.png)

Per creare un oggetto solo unendo tra loro i parallelepipedi, li seleziono tutti in contemporanea, poi seleziono Edit Poly e successivamente clicco sul comando Make Unique. In questo modo sarà possibile abilitare il comando Attach.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/24.png)

Utilizzo il comando Attach in modalità Edit Poly ed unisco tra loro 3 parallelepipedi, in questo modo darà più facile operare le modifiche su un oggetto unico.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/25.png)

Per creare i "piedini" di appoggio a terra del mobile seleziono la modifica con Edges, seleziono i bordi della faccia finale quadrata e premo Shift+3 per creare un Loop. Adesso la porzione modificabile è definita.
Successivamente utilizzo la modalità di modifica con Vertex e seleziono quelli più esterni, con il comando sposta e riduci modello la forma in base al disegno delle istruzioni.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/26.png)

Adesso mi concentro su i dettagli seguendo questa l'immagine come definizione, essi si trovano all'incrocio tra i parallelepipedi più lunghi e quelli più corti.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/ref/Struttura_principale_riferimento_2.png) 

Come prima cosa definisco con precisione lo spazio che andrà ad occupare il dettaglio ed in base alle misure vado a creare con il comando Box un parallelepipedo di altezza 1.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/27.png)
![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/28.png)

Creo un Loop con Shif+3 per controllare meglio la modellazione del dettaglio ed utilizzo i vertici ed il comando riduci per ottenere la forma dell'immagine.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/29.png)

Elimino le facce della figura che non mi servono con il tasto Cancel e poi utilizzo il comando Shell e definisco lo spessore interno di 0,06.

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/30.png)

Per creare il foro dove andrà a passare la vite, utilizzo un cilindro ed il comando Bolean. Clicco sul dettaglio del mobile, poi su Compound Objects > Bolean > Subtract > Add Operands e clicco sul cilindro.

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


