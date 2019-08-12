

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

- Camara: Se escogió una camara OV7670 una camara de 2MP que provee una salida de 8 bits en 6 diferentes formatos (UXGA, SVGA,CIF, RAW, RGB 565/555 ) y  se comunica a través de puerto serial siendo una Serial Camera Control Bus (SCCB)
## Descripción Diagrama estructural  (in/out)
SERVOMOTOR SG90

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/bloqueservos.jpg)

CAMARA MOSFET OV2640

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/Funcionalcamara.png)

FIFO

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/fifo.png)

## Descripción de la caja Funcional  (in/out)

SERVOMOTOR SG90

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/servo.png)

CAMARA MOSFET OV2640

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/camara.png)


Camara


![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/MEMORIAC.png)

Servo Motores

![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/MEMOP.png)


Conexion mediante puente Wishbone
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/wishbourne.png)


## Cronograma De Trabajo
![](https://github.com/ltherreraro/CubeRubik/blob/master/HW/01GRUPO1/03document/cronograma.JPG)

