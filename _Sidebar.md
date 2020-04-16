# General purpose input/output (GPIO)

Son pines genéricos que pueden ser configurados como una entrada o una salida para ser usados en el tiempo de ejecución.Para la configuración de estos pines se deben seguir los siguientes pasos:

## AHB2 peripheral clock enable register (RCC_AHB2ENR)
Primero se deben activar los bancos que van a ser usados, para esto es necesario mirar en el esquemático de la tarjeta (está ubicado en la carpeta compartida de diseño digital, en la carpeta documentos) a qué banco pertenece el pin que va a ser usado. Para activar un banco se debe poner un 1 en la casilla correspondiente y posteriormente convertir este valor a hexadecimal.

