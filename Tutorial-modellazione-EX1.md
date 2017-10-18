# Tutorial modellazione EX1

### Contenitore
Preparare la modellazione disponendo le immagini dell'oggetto secondo le tre viste.![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_1.PNG)
Partendo dal contenitore, creare un cilindro sopra la vista dall'alto (TOP) e scalare la forma lungo l'asse y (SCALE) seguendo i contorni della base.![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_2.PNG)

Dalla vista frontale (FRONT), tenendo selezionata la faccia superiore, alzare il cilindro lungo l'altezza del contenitore (MOVE), poi dalla vista dall'alto scalare la faccia proporzionalmente fino ad allinearla con il foro del contenitore.![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_3.PNG)
![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_4.PNG)
Successivamente creare attorno al contenitore i loop necessari a ricostruirne la geometria (comando SWIFTLOOP). Selezionare quindi ciascun loop, scalandolo seguendo i contorni dell'oggetto (comando SCALE). Applicando all'oggetto TURBOSMOOTH, verificare la fedeltà della forma ottenuta all'oggetto rappresentato. Per modificare ulteriormente con più precisione, selezionare e spostare i singoli vertici (comando MOVE).![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_5.PNG)

Selezionare sulla superficie del contenitore le facce speculari sui lati opposti che formeranno il foro per l'impugnatura. Per ottenere una selezione con dimensioni più precise aggiungere loop nelle zone interessate, selezionare quindi le facce e creare la foratura con il comando BRIDGE.![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_6.PNG)

Dalla vista laterale (LEFT) utilizzare i loop per modificare l'impugnatura, attivando quando necessario SHIFT+X per spostare i vertici senza alterare la superficie. ![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_7.PNG)![] Per realizzare il dislivello della superficie interna al manico, creare nuovi vertici, riposizionandoli al fine di ottenere la superficie inclinata.![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_11.PNG)

Ricreare le scanalature sulla superficie, individuando precisi vertici, ricollegandoli tra loro (INSERT VERTEX + CONNECT) ed estrudendo poi le facce interne alla forma tracciata (EXTRUDE). Dove necessario, alternando vista frontale e laterale, selezionare e spostare singoli vertici per precisare sporgenze ed insenature. ![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_8.PNG)![]![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_9.PNG)
Precisare gli spigoli affiancando due o più loop, verificando poi la forma ottenuta con TURBOSMOOTH.![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_10.PNG)

Alzare il poligono superiore per realizzare il collo del foro ed estrudere una fascia di poligoni circolare attorno ad esso per creare le insenature.![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_13.PNG)![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_14.PNG)
Eliminare metà oggetto selezionando le facce corrispondenti ed applicare la simmetria lungo l'asse y spuntando l'opzione FLIP per ottenere l'oggetto completo.![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_15.PNG)![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_16.PNG)

## Tappo
Procedere come nel passaggio iniziale con la creazione di un cilindro e scalarlo proporzionalmente dalla vista dall'alto. Selezionando il bordo inferiore, modificare la forma del tappo con il comando BEVEL, utilizzare poi MOVE per regolare la forma lungo l'altezza del tappo. Come nel caso precedente creare i loop necessari a definire la superficie inclinata del tappo. ![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_17.PNG)![](https://github.com/ElisaGazzola/labmod17_ex1/blob/master/img/tutorial/Cattura_18.PNG)


