# Desarrollo de un sistema de alerta y monitoreo en tiempo real de crecidas en los ríos

## Resumen General

Teniendo en cuenta el planteamiento base del proyecto de los dos challenges previos acerca de un sistema de detección de crecidas de ríos debido a altas precipitaciones que se presentan en zonas aledañas, y además se introdujo el concepto de un tablero de control, ahora, en esta instancia, se deben capturar los datos para ser almacenados en una base de datos antes de ser enviados hacia una plataforma IoT basada en la nube como tablero de control que es clave para la visualización de los datos y el registro histórico de los mismos. 

Se emplean sensores de agua, sensor de lluvia y un buzzer para realizar la detección en tiempo real de los datos de nivel de agua y lluvia para determinar el umbral en el cual se encuentra la situación en la zona, teniendo en cuenta que ante un nivel alto de crecida de los ríos se activará una alarma como notificación. Asimismo, se emplea para el montaje una ESP32 y Raspberry Pi que contribuyen a que los datos capturados por los sensores sean almacenados en una base de datos para posteriormente ser enviados a la plataforma IoT, como se mencionó anteriormente.

### Motivación

La motivación se mantiene con respecto a la necesidad de realizar un sistema IoT que contribuya a que las autoridades estén anticipadas al comportamiento del nivel de agua en el río, así como a la evaluación de la precipitación con el fin de evitar que las zonas aledañas al cuerpo hidrográfico se vean afectadas por posibles inundaciones que incluso puedan afectar a un área cada vez más extensa de la ciudad. Con el sistema de alerta y la visualización de los datos en un tablero de control mediante una plataforma IoT en la nube, contribuye a que se puedan determinar patrones de riesgos y diseñar planes de contingencia que ayuden a mitigar con anticipación posibles riesgos a la zona, siendo a fin de cuentas un modo de monitoreo bastante eficiente y práctico.
 
### Justificación 

El uso del dispositivo ESP32 junto al sensor de lluvia YL-83 y los sensores de agua permiten construir un sistema de detección y recolección de datos sobre la lluvia y el nivel del agua del río, esto junto a la implementación de la raspberry pi 5 que cumple el papel de ser el "puente" de datos entre el sistema y la plataforma IoT, es decir, que este actúa como el _Gateway IoT_ del sistema.



### Estructura de la documentación
* Resumen general
* Solución Propuesta 
* Configuración Experimental
* Autoevaluación del protocolo de pruebas
* Conclusiones

## Solución Propuesta

### Restricciones de Diseño Identificadas

Después de haber analizado los requisitos solicitados por el presente _Challenge #3_, se ha encontrado que a nivel de implementación física no era necesario aplicar ningún cambio sobre lo realizado en el pasado _Challenge #2_, esto se debe a que los presentes requisitos se enfocan en implementar la totalidad del ecosistema IoT, de forma que para agregar el dispositivo que actuaría como el _Gateway IoT_ se decidió utilizar la Raspberry Pi 5 proporcionada por el kit de laboratorio. Por otra parte, la selección de una plataforma IoT que permita la comunicación de datos con el Gateway IoT estuvo influenciada por la recomendación dada por el _Challenge #3_, por lo que se escogió _Ubidots_ como la plataforma IoT.


## Arquitectura Propuesta  

### Recolección de datos de los sensores

Teniendo en cuenta que los datos a recolectar son los mismos requeridos en el pasado _Challenge_, no fue necesario aplicar ningún cambio sobre el sistema físico, de forma que la ESP32 sigue siendo la única encargada de recolectar los datos de los sensores con la única adición de que ahora también debe enviar los datos a la Raspberry Pi mediante el protocolo MQTT, además de recibir una señal que indique el apagado de la alarma.

Cabe recalcar que los criterios sobre la intensidad de lluvia y el nivel del río se mantienen para el presente _Challenge_.

### Conexión entre los dispositivos del ecosistema IoT

En primer lugar fue necesario asegurarse que la ESP32 y la Raspberry Pi estén conectadas a la misma red, pues sin esto no sería posible la comunicación de datos dentro del sistema IoT. Una vez que se han conectado a la misma red, se procedió a configurar la Raspberry Pi mediante la conexión ssh al dispositivo, a continuación se observa el proceso detallado de esta configuracion:

1. **Instalación de Mosquitto: ** Definido como "_[...] un Broker de mensajería de código abierto (licencia EPL/EDL) que utiliza el protocolo de comunicación MQTT (en su versión 5.0, 3.1.1 y 3.1). Una de sus ventajas es su bajo consumo de datos y su compatibilidad de uso desde computadoras de baja gama hasta servidores industriales. El método de mensajería que usa MQTT (suscripción y publicación) permite su uso con facilidad en aplicaciones como el internet de las cosas, sensores, móviles, microcontroladores, entre otros._" [1]. Dentro de la Raspberry este se ejecuta como el broker MQTT local, permitiendo la suscripción de los dispositivos y la publicación de datos en los tópicos.

2. **Definición de los tópicos del sistema: ** Después de haber analizado los requisitos y el funcionamiento del sistema, se propusieron tres tópicos clave para la comunicación dentro del ecosistema, los cuales son: 

* **river/monitoring** como el tópico en el que la ESP32 se conecta para publicar los datos de los niveles de agua, de lluvia y al que la Raspberry se suscribe para recibir esos mismos datos.

* **river/buzzer** es el tópico que maneja la señal para apagar la alarma desde la plataforma IoT, de forma que la raspberry publica los datos de apagado en el tópico y la ESP32 recibe ese dato para apagar la alarma.

* **/v1.6/devices/monitor/buzzer** es el tópico encargado de enviar la señal de apagado del buzzer desde Ubidots a la Raspberry, de forma que esta última reenvíe esa información al tópico de river/buzzer.

3. **Aplicación del script de Python en la Raspberry: ** Teniendo en cuenta que la Raspberry Pi tiene un sistema operativo en Linux, fue necesario crear el archivo donde estaría el script de python e instalar las librerías necesarias para el código, una vez cumplido con lo anterior, se escribió el código en el archivo, este cumple con la función de suscribirse a los tópicos mencionados para gestionar la comunicación, además de incluir la configuración de Ubidots para conexión con el mismo.

4. **Configuración de la plataforma IoT y creación del dashboard: ** Para la recepción de datos desde la raspberry fue necesario crear unas variables dentro de la plataforma que serían las encargadas de recibir la información, como por ejemplo: la variable nivel recibiría el nivel del río indicado por los sensores de agua, la variable lluvia recibiría la intensidad de lluvia marcada por el sensor YL-83 y la variable buzzer recibiría el estado de la alarma. Una vez definido lo anterior, se diseñó el dashboard para la visualización de los datos en tiempo real.

![image](https://github.com/user-attachments/assets/6f82b32e-0823-4db6-94e2-140788a3a46b)


#### Fig 1. Dashboard creado en Ubidots

Cabe recalcar que en la imagen el nivel del río se representa de fomra numérica, siendo el 2 el estado alto del río, 1 el nivel normal y 0 el nivel bajo, esto se debe a que por problemas de configuración la plataforma Ubidots no recibía correctamente los datos de tipo String, pues no los mostraba aunque se comprobara que se estaban enviando efectivamente, debido a la limitación del tiempo de uso de la Raspberry Pi no se logró corregir este dato, por lo que se optó por asignar colores a los números (rojo para nivel alto, amarillo para nivel normal y verde para nivel bajo) para dar más apoyo visual sobre el estado del río.


### Arquitectura propuesta: 

![Diagrama sin título drawio](https://github.com/user-attachments/assets/96a13b79-df49-4209-ae8b-ba8260754e9b)

#### Fig. 2. Diagrama de bloques del sistema detector de nivel del río

### Criterios de diseño establecidos

La selección de componenentes y la estructuración del sistema fueron realizados bajo los siguientes parámetros:

* **Disponibilidad de conexión inalámbrica**: La elección del dispositivo Raspberry Pi 5 fue influenciada por su capacidad para poder ejecutar el broker MQTT Mosquitto, permitiendo así la comunicación con el protocolo MQTT dentro del ecosistema IoT, además de poder conectarse con la plataforma IoT Ubidots.

* **Interfaz de usuario accesible**: El diseño del dashboard fue realizado teniendo en cuenta todos los patrones posibles (colores que resalten información, datos presentados en formato de tabla...etc.) para que cualquier persona pueda entender los datos visualizados.   

* **Implementación sencilla**: Para el montaje del sistema se ha tenido en cuenta la facilidad al momento de integrar todos los componentes físicos del sistema, a esto se debe la elección dada de sensores, pues ninguno presenta mayor complicación en sus conexiones. Adicionalmente con la Raspberry Pi, es importante tener en cuenta que tanto la ESP32 como la Raspberry deben estar conectadas a la misma red, permitiendo la comunicación inalámbrica de forma que no se debe incluir una conexión física entre la ESP32 y el Gateway IoT.


![dos drawio](https://github.com/user-attachments/assets/77cb71b5-6a14-469d-85d2-824319ad1d26)

#### _Fig. 3. Diagrama UML del sistema_ 

![fLJDRXCz5DtxAUxNLKPAzQb8R6OKQAY8L9Gsq4HYxN5k1XUF7VadGDw95G-0H5-CE-Cu4xS2XCWc7jzpZyyvrpENpdFhGwjOls2ilDPIIAxadbjOegLbnSehepUo2PRsjbAZWv53xOn5DuOwxFTeYuhrC1IUG1pUo_EPhDYd3r8XZ7vyxvz16n0HipOl2v0TqSFNWW6KhzqM](https://github.com/user-attachments/assets/f0cd9f92-9e6c-4c60-90c0-d9a8882b5110)

#### _Fig. 4. Diagrama UML del código aplicado en la ESP32_

![dLJDJWD73BxlKrYS4YbA29Kg18g0Kb11XAIGdYFlh1C6PcTMyvC2RzCZXvxw09MQ5wjtPwTB6mfLBzcCvxFz-RCzfywZzQ5KMVCdouwkj1GIbNn52q99qfuSJ7zSBBAUCW8LlC1FkIoCT_rZXfyRlPBhO6iqAfMZU79Pp-Xb0ruAepK9Fu2_B2KvXsiQP6m9CL27wcm9bvBm](https://github.com/user-attachments/assets/9f7c4199-889a-461b-8ff9-45137855c9d9)

#### _Fig. 5. Diagrama UML del código aplicado en la Raspberry Pi 5_

### Esquemático del hardware diseñado

Teniendo en cuenta que el presente _Challenge_ no requiere cambios físicos en el sistema, se ha utilizado la misma estructura con los mismos sensores y dispositivos para la recolección de datos, con la adición de la Raspberry Pi 5, sin embargo, este no presenta ninguna conexión física con el resto del sistema, sino que utiliza la comunicación inalámbrica.

### Estándares de ingeniería en el desarrollo 

1. **IEEE 802.11 (WiFi Standard):** Fue utilizado en el desarrollo del sistema para realizar la conexión inalámbrica mediante la librería _WiFi.h_. La ESP32 realiza la conexión con la banda de frecuencia de 2.4 GHz debido a su mayor alcance y eficiencia energética para el sistema embebido.

2. **HTTP/1.1 (RFC 2616):** Es el protocolo de comunicación que define la comunicación entre cliente y servidor mediante solicitudes y respuestas HTTP. Es utilizado en el sistema para enviar los datos desde la ESP32 a la base de datos mediante una petición **POST**. Utilizado para 

3. **CORS (Cross-Origin Resource Sharing):** Se define como "[...] _un mecanismo de seguridad implementado por los navegadores web para permitir que los recursos de una página web sean solicitados desde otro dominio que no sea el dominio desde el cual se originó la propia página._"[3]. Es utilizado en el componente Backend para que el Frontend pueda acceder a los datos obtenidos por el Endpoint definido.

4. **MQTT (ISO/IEC 20922:2016):** Es el protocolo de mensajería que define el modelo de suscripción y publicación basado en tópicos.

5. **ECMA-404 (JSON):** Es un estándar para el intercambio de mensajes, es usado para estructurar mensajes, se usa en el código python de la Raspberry para enviar los datos como un objeto JSON.

## Configuración Experimental

Para validar el funcionamiento del prototipo IoT desarrollado, se llevaron a cabo pruebas experimentales en un entorno de laboratorio. Estas pruebas estuvieron orientadas a verificar la respuesta de los sensores de lluvia y agua, la activación del sistema de alerta y la transmisión de datos a la plataforma web para la monitorización en tiempo real.

### Descripción del Prototipo

El sistema experimental estuvo compuesto por los siguientes elementos:

- Microcontrolador: ESP32 con conectividad Wi-Fi.
- Un sensor de lluvia YL-83
- Dos sensores de nivel de agua digitales.
- Módulo de Alerta: Buzzer que emite un sonido cuando se llega a un nivel alto.
- Protoboard y cables de conexión: Facilitó la interconexión de los componentes sin necesidad de soldadura.
- Plataforma de visualización: Base de datos en Supabase y dashboard en React.
- Red Wi-Fi estable: Para el envío de datos en tiempo real.

### Montaje del Sistema
 
El montaje del sistema se realizó sobre una base estable dentro del laboratorio. El ESP32 se conectó a los sensores y al buzzer a través de un protoboard, utilizando cables de conexión para facilitar modificaciones y ajustes durante las pruebas. Los sensores de agua y de lluvia fueron colocados sobre una mesa de trabajo en el laboratorio. Sobre los sensores se vertió agua cuidadosamente para evaluar su respuesta. Esta configuración permitió una evaluación precisa de su desempeño en condiciones controladas.

### Procedimiento Experimental

**Sensor de Lluvia:** Se vertieron diferentes cantidades de agua sobre el sensor YL-83 y se registraron los valores de salida analógica para verificar que se correspondieran con los umbrales definidos anteriormente.

**Sensores de Agua:** Se vertió agua sobre los sensores de nivel de agua en diferentes cantidades:
- Ningún sensor detectando agua: Nivel bajo.
- Solo el sensor inferior detectando agua: Nivel normal.
- Ambos sensores detectando agua: Nivel alto (alarma activada).

**Activación del Sistema de Alerta:** Se verificó que el buzzer se activara automáticamente cuando ambos sensores de agua detectaban un nivel alto del río.

**Envío y Visualización de Datos:** Se comprobó que los datos capturados por los sensores fueran enviados correctamente a la base de datos en Supabase y visualizados en la interfaz web desarrollada en React.

### Resultados y Análisis

Tras la realización de las pruebas experimentales, se confirmó que el sistema responde adecuadamente a las variaciones en las condiciones simuladas. El sensor de lluvia YL-83 permitió categorizar la intensidad de la lluvia de acuerdo con los umbrales predefinidos, mientras que los sensores de agua detectaron eficazmente los diferentes niveles del río, activando la alerta cuando era necesario.

La transmisión de datos a la base de datos en Supabase se llevó a cabo sin inconvenientes, y la interfaz de usuario en React presentó los datos de manera clara y en tiempo real. El sistema de alerta con el buzzer funcionó según lo esperado, permitiendo una notificación inmediata en caso de niveles de agua peligrosos.

En general, los resultados obtenidos indican que el sistema tiene un buen desempeño en condiciones controladas. Para futuras mejoras, es sugerido realizar pruebas en un entorno real para evaluar la robustez del sistema ante condiciones ambientales variables y posibles interferencias en la transmisión de datos.

## Autoevaluación del protocolo de pruebas

Para evaluar un correcto funcionamiento e identificación de posibles errores en el montaje del circuito, almacenamiento y transmisión de datos, se realizó lo siguiente para mitigar posibles errores.

- Prueba de componentes del sistema: Se verificó que sensores y actuadores como el buzzer, el sensor de agua y el sensor de lluvia tengan un funcionamiento correcto con el fin de descartar posibles fallos de cada uno de estos con respecto a la recolección de los datos o su activación en base a la programación.

- Prueba de detección de lluvia: Una vez montado el circuito, se verificó que el sensor arrojara en el tablero de control y la terminal de la IDE los valores con precisión y sin errores variando la cantidad de agua aplicada con el fin de confirmar su buen funcionamiento.

- Prueba de detección de nivel de agua: Similar con el sensor de lluvia, se realizaron pruebas para cada nivel (BAJO, NORMAL y ALTO). Para ello, se tuvo en cuenta que el nivel es BAJO si ninguno de los dos sensores detecta agua, nivel NORMAL si el sensor inferior detecta agua, y nivel ALTO si ambos sensores detectan agua.

- Prueba de la alarma: Al momento de que se alcance un nivel ALTO de agua, la alarma debe activarse y se debe verificar que no lo haga en el nivel BAJO y NORMAL. Se apoya en las pruebas de detección de nivel de agua previamente enunciadas para evaluar el funcionamiento de la alarma.

- Prueba de visualización de valores en el tablero de control (Plataforma IoT): Que todo valor detectado por los sensores sea procesado y visualizado correctamente en el tablero de control, teniendo en cuenta las pruebas antes mencionadas para los sensores, verificando errores como retrasos, fallas en la transmisión, envío de datos incorrectos o mal visualizados.

- Prueba de transmisión y almacenamiento: Esta parte fue vital debido a que los datos capturados debían ser almacenados y luego transmitidos a la plataforma IoT. Para ello, en primer lugar, se realizó en el CMD como administrador mediante SSH pruebas de conexión e instalación correcta de paquetes. Para ello, también se revisó en todo momento que variables como la URL, el token o la red fuesen correctos para descartar fallos de este tipo; asimismo, se hicieron pruebas de que, al momento de almacenar y posteriormente transmitir los datos, estos sí llegarían consistentemente a la plataforma, siempre comparando los valores arrojados por los sensores en la terminal con los visualizados en la plataforma, garantizando así un correcto funcionamiento, teniendo en cuenta muy de cerca los protocolos mencionados anteriormente.

Estos protocolos de pruebas fungieron como la base para evaluar un correcto funcionamiento y descartar posibles errores, para así asegurar que el montaje completo cumpliese con su funcionamiento principal ; asimismo, revisando en todo momento la correcta conexión de cada componente y el análisis del código de programación para poder corregir las líneas que daban un funcionamiento erróneo.

## Conclusiones 
El desarrollo de este tercer challenge fue el más desafiante de todos debido a que para esta instancia se debía emplear el sistema de alerta y captura de datos previamente realizado, con un tablero de control. Este enfoque estaba dirigido a un almacenamiento de datos para que de ahí se transmitieran a una plataforma IoT basada en la nube. Con esto se daba consigo un medio por el cual las autoridades podían visualizar los datos capturados de una forma clara y concisa, asimismo la posibilidad de acceder a un registro histórico, dando consigo un seguimiento efectivo de lo que sucede en la zona y la forma para desarrollar planes de contingencia que contribuyan a mitigar posibles riesgos.

Teniendo en cuenta la complejidad que a simple vista puede significar un sistema como el planteado, fue fundamental ingeniar un diseño lo más claro y sencillo posible que garantice comprensión para que, en caso de que lo requiera, se puedan realizar ajustes en caso de un mal funcionamiento o incluso tenga la capacidad de que se le puedan añadir muchas funcionalidades que aporten al monitoreo constante de la zona y así actuar con mayor eficiencia ante una situación que suponga un riesgo para la sociedad.

Como cierre, todo el camino realizado a través de los tres challenges será fundamental para el eventual desarrollo del proyecto final, debido a que los conocimientos, montaje, correcciones por el docente y los errores identificados servirán como la preparación necesaria para desarrollar un producto eficiente y con un funcionamiento óptimo, teniendo estos challenges como guía, con el fin de garantizar el mejoramiento continuo de las fortalezas adquiridas e identificar las debilidades persistentes para ahora saber mitigarlas hacia el final del curso.

### Retos Presentados
- Desactivación de alarma: Nuevamente no se logró integrar la desactivación de la alarma de forma inalámbrica desde el tablero de control. Luego de realizar muchas pruebas con el código y montaje, no fue posible llegar a esta función.

- Código de programación: Este punto trajo consigo inconvenientes y, durante el desarrollo del sistema IoT, se presentaron muchos errores de compilación para los cuales se identificó la línea que daba problemas para así dar solución al error, debido a que esto ralentizaba mucho llegar a la meta de completar el sistema de la manera más eficiente posible.

- Transmisión de datos: El punto central del challenge, debido a que siempre, en el momento cumbre de realizar el envío de datos a la plataforma IoT, existían errores directamente que impedían el envío. Los datos se enviaban, pero no se visualizaban, o simplemente todo el montaje dejaba de funcionar repentinamente, por lo cual se tomó mucho más tiempo del debido para poder solucionar la transmisión, ya que, a fin de cuentas, era lo que alimentaba al tablero de control por medio de la plataforma IoT para su visualización.

### Trabajo Futuro

Este sistema IoT con la plataforma IoT usada para la visualización del tablero de control contribuye a la integración de un montón de funcionalidades y métricas de evaluación frente al comportamiento ambiental de la zona, para así tener una herramienta de monitoreo que contribuya a la elaboración de estrategias de mitigación frente a posibles riesgos que puedan presentarse, teniendo gráficos, un registro histórico con más variables, informes estadísticos, entre otras funciones. Para el montaje incluso se pueden incluir más sensores ambientales para tener en cuenta más condiciones que puedan incidir en los cambios que pueda presentar la zona y estar anticipados con un sistema de alerta más sofisticado. La idea es que el producto sea escalable y garantice un fácil mantenimiento para siempre tener un mejoramiento continuo.

## Acta de Responsabilidad
- Lugar: Chía, Cundinamarca
- Fecha: 27 de abril de 2025

### Integrantes del grupo
- Juan Sebastián Ayala Silva
- Ricardo Andrés Cortés Coronell
- Julián Mauricio Zafra Moreno 

### Obligaciones de los integrantes
- Asistencia a cada día de desarrollo del sistema IoT.
- Cuidado, organización y devolución de los kits disponibles en el laboratorio.
- Reporte instantáneo ante algún inconveniente con el desarrollo.
- Responsabilidad con el montaje físico y digital del sistema IoT.
- Revisión de cada aporte registrado en la documentación de cada integrante.

### Compromiso
Los integrantes aceptan recibir la responsabilidad de desarrollar el sistema IoT planteado con el docente con la entrega prevista para el domingo 26 de abril de 2025, así como el cuidado y devolución de los kits prestados por el laboratorio. Se realizan los entregables con las indicaciones dadas previamente con el fin de presentar el mejor producto posible.

### Fechas de trabajo
- 23 de abril: Clase de la asignatura Internet de las Cosas para desarrollar el sistema IoT
- 24 de abril: Asistencia a laboratorio por 2 horas para continuar con el desarrollo.
- 25 de abril: Segunda asistencia al laboratorio por 2 horas para la finalización del sistema IoT.
- 26 de abril: Inicio de la construcción de la documentación y bases del video explicativo.
- 27 de abril: Finalización de la documentación y vídeo explicativo para la entrega antes de la hora de vencimiento.

Todos los integrantes se involucraron de lleno en el desarrollo del tercer challenge para así completarlo antes de la fecha y hora de vencimiento del mismo, cumpliendo con las indicaciones del profesor y documentando las funciones que no se lograron implementar.

## Referencias

[1] Dualtronica. Sensor de lluvia YL-83. Disponible en : https://dualtronica.com/sensores/107-sensor-de-lluvia.html?srsltid=AfmBOor2iZzRlKRdJLE9DSA9sLlAPVfNJaVny35pRBVcNoJ4CgMIr1xa

[2] IBM. ¿Qué es un endpoint de API?. Disponible en: https://www.ibm.com/es-es/topics/api-endpoint

[3] okITup. CORS: Qué es y cómo funciona el Cross-Origin Resource Sharing. Disponible en: https://okitup.com/blog/que-es-y-como-funciona-el-cors/





