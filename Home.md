# Kallax 103.245.13
## Modellazione degli scaffali
Il primo step è quello di suddividere questi componenti dell'oggetto in quattro elementi simili: A, B, C e D.
### A
1.	Si inizia creando una box delle dimensioni del ripiano "tipo A": 39x35x2 cm 
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/1_A_1.JPG)
2.	Attraverso la creazione di due loop separo in 4 porzioni uguali la box e ne elimino 3 porzioni, per andare a lavorare solo su ¼ e poi inserire il comando simmetry.
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/2_A_2.JPG)
3.	Inserisco 4 nuovi loop in modo da creare un quadrato di lato 1 cm.
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/3_A_3.JPG)
4.	Con il comando polygon seleziono il quadrato appena creato e lo applico il comando extrude, in modo da creare un’insenatura.
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/4_A_4.JPG)
5.	Applico il crease a 1 su gli edge del quadrato appena creato e sui lati esterni della box
6.	applico il turbosmooth con 3 iterazioni.
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/5_A_5.JPG)
### B
1.	Creo una box di dimensioni: 147x39x3 cm
2.	Elimino ¾ della box, in modo da lavorare con la simmetria.
3.	Con l’utilizzo dei loop creo un quadrato e, selezionandolo con il comando polygon lo elimino. Allo stesso modo elimino il polygon corrispondente nelle faccia sottostante. 
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/6_B_1.JPG)
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/7_B_2.JPG)
4.	Seleziono entrambi i buchi creati attraverso il comando border e applico il comando bridge, impostando il crease a 1.
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/8_B_3.JPG)
5.	Per creare le insenature utilizzo lo stesso procedimento dei punti 4 e 5 usati per creare il ripiano A.
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/9_B_4.JPG)
6.	Applico la simmetria e il turbosmooth
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/10_B_5.JPG)
### C
1.	Creo una box di dimensione: 140x39x3 cm
2.	Ripeto il processo dei punti 2, 3, 4 e 5 usati per il ripiano A
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/11_C_1.JPG)
3.	Applico il turbosmooth
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/12_C_2.JPG)
### D
1.	Creo una box di dimensione: 140x39x2 cm
2.	Ripeto il processo dei punti 2, 3, 4 e 5 usati per il ripiano A
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/13_D_1.JPG)
3.	Applico il turbosmooth
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/14_D_2.JPG)
### bastoncino
1.	Creo un cilindro di 8 lati
2.	Creo due loop in modo da poter scalare le estremità
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/15_1_bastoncino.JPG)
3.	Applico il crease a 1sui due loop e sugli edge terminali
4.	Sistemo i quads
5.	Applico il turbosmooth
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/16_bastoncino.JPG)
### vite
1.	Creo un elica con il comando helix
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/17_elica.JPG)
2.	Estrudo l’elica fino a lasciare un piccolissimo spazio
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/18_estrusione.JPG)
3.	Seleziono i poligoni e applico il comando flip
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/19_flip.JPG)
4.	Seleziono l’edge terminale dell’elica e quello soprastante e applico il bridge. Ripeto l’operazione per l’edge terminale superiore.
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/20_bridge.JPG)
5.	Seleziono con border lo spazio tra le estrusioni e deseleziono gli edge terminali
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/21_border.JPG)
6.	Applico il comando bridge
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/22_bridge.JPG)
7.	Seleziono il terzo poligono, tenendo premuto ctrl, seleziono il poligono corrispondente sul fondo e applico il comando select all loops
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/23_polygon.JPG)
8.	Applico il comando bevel/extrude in modo da estrudere all’esterno l’elica
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/24_bevel.JPG)
9.	Seleziono il bordo in alto e applico il comando align/make planar z
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/25_make%20planar.JPG)
10.	Ripeto l’operazione sul bordo del fondo
11.	Seleziono il bordo in alto e con i comandi shift+move e poi scalando, modello la parte superiore della vite
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/26_shift%20move.JPG)
12.	Applico il crease a 1 sugli edge e applico il turbosmooth
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/27_crease%20e%20turbo.JPG)
13.	Mi trasferisco sulla vista top e aggiungo dei vertici così da creare un esagono, sistemo la topologia e seleziono il poligono appena creato.
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/28_esagono.JPG)
14.	Applico il comando extrude e applico il crease a 1
![](https://github.com/soniamorosato/labmod17_ex2/blob/master/img/tutorial/29_extrude.JPG)
### fine
