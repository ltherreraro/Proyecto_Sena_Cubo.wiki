

### 1 Lisseth Tatiana Herrera Rosero ltherrera61@misena.edu.co

## Funcion general del sistema:
- Por medio de la cámara OV2640 se tomara las 6 caras del cubo rubik, con estas imágenes se determinara el color y ubicación de cada una de las piezas del cubo.

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/cubeclean.gif)

- La información llegará a un computador y se ingresará a el programa Cube explorer 5.13, este programa arrojará un algoritmo (archivo de texto) para resolver el cubo. Se enviaría esta información de regreso a al sistema por comandos UART.

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/Memoria.PNG)

- Finalmente esta información se enviara a los servo motores que realizarán los movimientos correspondientes.

## Descripción de perifericos del sistema
- Servomotor: Se escogió un servomotor SG90 de continua rotación (180°). Los servos se controlan aplicando una señal PWM por su cable de control. Para posicionar el servo hay que aplicar una señal periódica, de 50Hz (20ms de periodo). La anchura del pulso determina la posición del servo. Si la anchura es de 2.3ms, el servo se sitúa en un extremo y si la anchura es de 0.3ms se sitúa en el opuesto.
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/controlservo.jpg)

<img width="259" alt="screenshot 2018-06-07 at 12 15 45" src="https://user-images.githubusercontent.com/24497588/41115319-c1612b3e-6a4c-11e8-97ab-3ea0186c84c5.png">

* Referencia: SG90
* Protocolo de comunicación: PWM
* Datasheet: http://www.mactronica.com.co/servomotor-micro-servo-sg90-trower-pro-12882802xJM
* Precio (unidad): COP 7,000
* Enlace de compra: http://www.mactronica.com.co/servomotor-micro-servo-sg90-trower-pro-12882802xJM

### CAMARA OV7670DS

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/CAMARA%20OV7670DS.jpg)

La cámara se encarga de la captura de imagen inicial de las 6 caras del cubo en su estado inicial para el posterior análisis de la posición de los colores.  

Las fotografías serán tomadas en formato YUV y resolución 640x480 para un total de 307.200 pixeles; su velocidad de funcionamiento estara determinado por la frecuencia de la señal de reloj XCLK, la cual determinara la frecuencia de la señal PCLK, HREF, VSYN.

Esta cámara no cuenta con memoria FIFO, por lo cual esta será implementada y diseñada con la ayuda de un computador.
 
La camara OV7670DS es un sensor de imagen CMOS de bajo voltaje que ofrece la funcionalidad completa de una cámara VGA de un solo chip y un procesador de imágenes en un paquete de tamaño pequeño.

la cámara proporciona imágenes de 8 bits de fotograma completo, submuestreados o en ventana en una amplia gama de formatos, controlados a través de la interfaz de bus de cámara en serie (SCCB).

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/especificaciones%20camara.png)
### CAMARA OV7670DS

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/CAMARA%20OV7670DS.jpg)

La cámara se encarga de la captura de imagen inicial de las 6 caras del cubo en su estado inicial para el posterior análisis de la posición de los colores.  

Las fotografías serán tomadas en formato YUV y resolución 640x480 para un total de 307.200 pixeles; su velocidad de funcionamiento estara determinado por la frecuencia de la señal de reloj XCLK, la cual determinara la frecuencia de la señal PCLK, HREF, VSYN.

Esta cámara no cuenta con memoria FIFO, por lo cual esta será implementada y diseñada con la ayuda de un computador.
 
La camara OV7670DS es un sensor de imagen CMOS de bajo voltaje que ofrece la funcionalidad completa de una cámara VGA de un solo chip y un procesador de imágenes en un paquete de tamaño pequeño.

la cámara proporciona imágenes de 8 bits de fotograma completo, submuestreados o en ventana en una amplia gama de formatos, controlados a través de la interfaz de bus de cámara en serie (SCCB).

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/especificaciones%20camara.png)
### CAMARA OV7670DS

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/CAMARA%20OV7670DS.jpg)

- Camara: Se escogió una camara OV7670 una camara de 2MP que provee una salida de 8 bits en 6 diferentes formatos (UXGA, SVGA,CIF, RAW, RGB 565/555 ) y  se comunica a través de puerto serial siendo una Serial Camera Control Bus (SCCB). Las fotografías serán tomadas en formato YUV y resolución 640x480 para un total de 307.200 pixeles; su velocidad de funcionamiento estara determinado por la frecuencia de la señal de reloj XCLK, la cual determinara la frecuencia de la señal PCLK, HREF, VSYN.

Esta cámara no cuenta con memoria FIFO, por lo cual esta será implementada y diseñada con la ayuda de un computador o comprar una que tiene memoria FIFO.
 
La camara OV7670DS es un sensor de imagen CMOS de bajo voltaje que ofrece la funcionalidad completa de una cámara VGA de un solo chip y un procesador de imágenes en un paquete de tamaño pequeño.

la cámara proporciona imágenes de 8 bits de fotograma completo, submuestreados o en ventana en una amplia gama de formatos, controlados a través de la interfaz de bus de cámara en serie (SCCB).
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/03GRUPO3/03document/especificaciones%20camara.png)
## Descripción Diagrama estructural  (in/out)
SERVOMOTOR SG90

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/bloqueservos.jpg)

CAMARA 

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/Funcionalcamara.png)

FIFO

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/fifo.png)

## Descripción de la caja Funcional  (in/out)

SERVOMOTOR SG90

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/servo.png)

CAMARA OV7670

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/camara.png)


Camara


![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/MEMORIAC.png)

Servo Motores

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/MEMOP.png)


Conexion mediante puente Wishbone
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/wishbourne.png)


## Cronograma De Trabajo
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/cronograma.JPG)

