# PARTE PRIMA: PICCOLI COMPONENTI
Inizio modellazione di uno dei piccoli componenti dello scaffale: la seconda vite riportata sulle istruzioni del mobile:
![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/ref/Componenti%20oggetto.png)
## Corpo della vite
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

![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/11.png) ![](https://github.com/IsabellaPossaghi/labmod17_ex2/blob/master/img/tutorial/12.png)





