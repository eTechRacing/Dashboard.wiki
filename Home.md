Este ECU se encuentra en el cockpit y en el volante y tiene diversos elementos como leds, botones, elementos de siete segmentos y  una LCD. Para la temporada del X se aplicará una pantalla comercial.
La dashboard es la ECU encargada de diferentes procesos como:
La comunicación entre el piloto y el vehículo
La selección de de un modo de conducción
Conocer el estado del coche o para testing
El SW de la dashboard se divide en una arquitectura por niveles:
Un menú donde configurar los modos de conducción
Muestra de posibles errores como desconexiones de sensores, desconexiones de nodos de CAN o errores para la secuencia de RTD (Ready to Drive) como no alcanzar un valor mínimo del brake.
Un modo para configurar el Vehicle Dynamics Control Algorithm
La dash contiene displays de siete segmentos incorporados, así como dos indicadores en forma de LED que muestran el estado de TS OFF LED INDICATOR y el estado de IMD y AMS. Modelo obsoleto, en la temporada X se eliminan y se deja un display a color.

El objetivo de la dashboard es simplificar la comunicación con otros ECUs.
La arquitectura de la dash está relacionada con los estados del CAR_STATE, asociando un número a los diferentes estados como “Waiting for precharge request”, “Error state” o “Standby”. La dash está pensada para mostrar las opciones o información relativa o necesaria en cada estado. 
La estructura del funcionamiento de la dash se divide en niveles:
Nivel 0 (Previous to normal functioning): En este nivel se encuentran activos los estados de “Open AIR`s” (por lo que los relés están abiertos y el ACCU (Accumulator) no alimenta los inverters) o “OpenShutdown” (Algo va mal en la cadena de shutdown), estos casos no se puede iniciar la precharge. Es resetejen totes les variables para poder reiniciar la precharge. En aquest estat s'engega els LEDS durant 2,5 segons.
Nivel 1 (Precharge request): En este nivel se encuentran los estados de “Precharge INIT” (donde se empieza a dar corriente a los inverters) y “PrechargeDONE” (Cuando llega al 95% de la carga máxima que puede ofrecer el accu) Entonces la dash espera que la Main ECU llegue al CAR_STATE == 12.
Nivel 2: En este nivel se selecciona el driver mode, que permite tener diferentes configuraciones para el Torque Vectoring. El estado del coche es “TS Active”. A partir de aquí se puede pasar al estado “Custom Mode” o al Ready to Drive”.
Nivel 3: Este nivel está relacionado con el estado “RTD”. En este estado se activa un pitido durante 2,5 segundos. Si hay algún error, la Main ECU activa el “Safe State” y vuelve al Nivel 0.

