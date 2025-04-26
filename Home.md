# Desarrollo de un sistema de alerta y monitoreo en tiempo real de crecidas en los ríos

## Resumen General

Teniendo en cuenta el planteamiento base del proyecto de los dos challenges previos acerca de un sistema de detección de crecidas de ríos debido a altas precipitaciones que se presentan en zonas aledañas, y además se introdujo el concepto de un tablero de control, ahora, en esta instancia, se deben capturar los datos para ser almacenados en una base de datos antes de ser enviados hacia una plataforma IoT basada en la nube como tablero de control que es clave para la visualización de los datos y el registro histórico de los mismos. 

Se emplean sensores de agua, sensor de lluvia y un buzzer para realizar la detección en tiempo real de los datos de nivel de agua y lluvia para determinar el umbral en el cual se encuentra la situación en la zona, teniendo en cuenta que ante un nivel alto de crecida de los ríos se activará una alarma como notificación. Asimismo, se emplea para el montaje una ESP32 y Raspberry Pi que contribuyen a que los datos capturados por los sensores sean almacenados en una base de datos para posteriormente ser enviados a la plataforma IoT, como se mencionó anteriormente.

### Motivación

La motivación se mantiene con respecto a la necesidad de realizar un sistema IoT que contribuya a que las autoridades estén anticipadas al comportamiento del nivel de agua en el río, así como a la evaluación de la precipitación con el fin de evitar que las zonas aledañas al cuerpo hidrográfico se vean afectadas por posibles inundaciones que incluso puedan afectar a un área cada vez más extensa de la ciudad. Con el sistema de alerta y la visualización de los datos en un tablero de control mediante una plataforma IoT en la nube, contribuye a que se puedan determinar patrones de riesgos y diseñar planes de contingencia que ayuden a mitigar con anticipación posibles riesgos a la zona, siendo a fin de cuentas un modo de monitoreo bastante eficiente y práctico.
 
### Justificación 

El uso del dispositivo ESP32 junto al sensor de lluvia YL-83 y los sensores de agua permiten construir un sistema de detección y recolección de datos sobre la lluvia y el nivel del agua del río, de forma que sea sencillo enviar los datos a una página web gracias a la funcionalidad de conectividad Wi-Fi de la ESP32. Por otra parte, el sistema también presenta una funcionalidad de alerta inmediata que se enciende cuando se detecta un nivel alto del río y se apaga automáticamente cuando el nivel del río vuelve a un estado seguro.


### Estructura de la documentación
* Resumen general
* Solución Propuesta 
* Configuración Experimental
* Autoevaluación del protocolo de pruebas
* Conclusiones

## Solución Propuesta

### Restricciones de Diseño Identificadas

Después de haber analizado los requisitos solicitados por el sistema, se planteó usar nuevamente el sensor de lluvia YL-83, pero además se tuvo en cuenta las recomendaciones dadas en el anterior _Challenge_, por lo que se decidió implementar los sensores de agua para integrar una medición directa del nivel de agua del río, dejando así la medición de intensidad de lluvia como un dato adicional que podría ayudar a las autoridades locales a encontrar patrones entre la intensidad de lluvia y la altura del río. Por otra parte, se ha decidido que para el presente _Challenge_ ya no era adecuado seguir utilizando el Arduino UNO debido a que se requiere el envío de datos en tiempo real a una página web, por lo que en este caso se optó por el uso de la ESP32, la cual cuenta con la funcionalidad Wi-Fi que permite dicho envío de datos mediante una conexión inalámbrica. Para la funcionalidad de notificación inmediata se ha decidido seguir utilizando el buzzer, el cual se enciende de forma automática cuando los sensores de agua detectan un alto nivel del río. Cabe recalcar que la selección de dispositivos estuvo influenciada bajo la disponibilidad de sensores y sistemas embebidos presentes en el kit proporcionado por el laboratorio, además de ser dispositivos de bajo costo y sencillos de implementar y conectar.



### Arquitectura Propuesta  

_¿Cómo funciona el sensor de lluvia?_

Según la empresa Dualtronica, el dispositivo YL-83 "_permite detectar gotas de lluvia, es como un sensor de lluvia, y seguimiento de humedad y se puede utilizar para una variedad de condiciones climáticas. Convierte en números la señal de referencia de salida output AO. La salida analógica “AO” puede ser conectada al puerto “AD” de un microcontrolador para detectar la intensidad de la humedad y la precipitación. "[1] Con base en lo anterior, es posible establecer niveles de intensidad de lluvia a partir de distintas pruebas realizadas sobre la cantidad de agua presente y el valor dado por el sensor, por lo que teniendo en cuenta que entre más alto sea el valor, menor es la intensidad de lluvia, se ha definido el siguiente umbral bajo criterio propio:

* **Lluvia nula:** Dentro del intérvalo de 4095 a 3500.

* **Lluvia moderada:** Dentro del intérvalo de 3500 a 2000.

* **Lluvia intensa:** Dentro del intérvalo de 2000 a 800.

* **Lluvia torrencial:** Dentro del intérvalo de 800 a 0.

_¿Cómo detectan los sensores de agua el nivel del río?_

Los sensores de agua digitales se colocarían en un punto del río, ubicado uno en la parte baja y otro en la parte alta. De esta manera, el sensor inferior detectará la presencia de agua cuando el nivel del río alcance la misma altura a la que está ubicado el primer sensor y el sensor superior funcionaría de la misma forma pero en la parte elevada, de esta forma, se pueden definir tres niveles del río según las lecturas de los sensores:

* **Nivel alto:** Cuando ambos sensores están detectando la presencia de agua, indicando así que el río puede estar a punto de desbordarse.

* **Nivel normal:** Cuando sólo el sensor inferior está detectando agua, lo que indica un nivel estable para la altura del río.

* **Nivel bajo:** Cuando ningún sensor está detectando agua, lo que indica la ausencia de riesgo de inundación.

_¿Cómo se envían y se muestran los datos en una página web?_

En primer lugar, se utiliza la librería _WiFi.h_ en el código de la ESP32 para activar la conexión inalámbrica del dispositivo, seguido de conectar el dispositivo a una red WiFi deseada para así poder enviar la información a una base de datos en la nube creada en la plataforma _Supabase_, de esta forma, los datos enviados por la ESP32 se van almacenando en una única tabla para su posterior visualización en el tablero de control. Una vez realizada la conexión y configuración de almacenamiento de información en una nube, se planteó utilizar el estilo de arquitectura REST basado en peticiones HTTP debido a la familiaridad de los integrantes del grupo con este estilo de desarrollo, además de presentar experiencia con la conexión de bases de datos en Supabase, de esta manera, el siguiente paso fue utilizar el framework de _Spring Boot_ en Java para implementar la arquitectura REST. La estructura de este componente quedó conformada por un único _Endpoint<sup>1</sup>_ encargado de obtener toda la información de la base de datos. Después de haber finalizado y comprobado el funcionamiento de la obtención de datos mediante el "endpoint", hacía falta tener una interfaz para visualizar los datos de forma cómoda, por lo que se decidió utilizar JavaScript junto a la biblioteca React para diseñar la interfaz y obtener los datos a través del endpoint creado anteriormente.

##### **Endpoint<sup>1</sup>**: Se define como "_[...] una ubicación digital donde una interfaz de programación de aplicaciones (API) recibe llamadas de API, también conocidas como solicitudes de API, para recursos en su servidor. Los endpoints de API son componentes de éstas y suelen adoptar la forma de URL, o localizadores uniformes de recursos._ [2]

![image](https://github.com/user-attachments/assets/bf191c19-1cc9-4ce9-b10a-445b90434234)
 
#### Fig. 1. Página web del tablero de control

### Arquitectura propuesta: 

![Diagrama sin título drawio (1)](https://github.com/user-attachments/assets/fe94365d-f8f9-4b6e-974c-1249c944b324)


#### Fig. 2. Diagrama de bloques del sistema detector de nivel del río

### Criterios de diseño establecidos

La selección de componenentes y la estructuración del sistema fueron realizados bajo los siguientes parámetros:

* **Disponibilidad de conexión inalámbrica**: La elección del sistema embebido ESP32 fue influenciada por su funcionalidad WiFi, pues el sistema requería la transmisión de información a una base de datos en la nube, por lo que fue vital contar con dicha funcionalidad. 

* **Interfaz de usuario accesible**: El diseño del tablero de control fue realizado teniendo en cuenta todos los patrones posibles (colores que resalten información, datos presentados en formato de tabla...etc.) para que cualquier persona pueda entender los datos visualizados.   

* **Implementación sencilla**: Para el montaje del sistema se ha tenido en cuenta la facilidad al momento de integrar todos los componentes físicos del sistema, a esto se debe la elección dada de sensores, pues ninguno presenta mayor complicación en sus conexiones.

![UML drawio](https://github.com/user-attachments/assets/9d253f9c-4d5c-4147-bf45-e5f64c83631e)


#### _Fig. 3. Diagrama UML del sistema_ 

![image](https://github.com/user-attachments/assets/60c38498-428c-40d7-8988-0754a68d05f8)

#### _Fig. 4. Diagrama UML del código aplicado en la ESP32_

Cabe recalcar que para el funcionamiento del sistema se ha dividido la ejecución del código en dos hilos: leer los sensores y enviar los datos, en los que se captura la información proporcionada por los sensores y se activa la conexión WiFi para enviar la información a la base de datos respectivamente.




### Esquemático del hardware diseñado

Teniendo en cuenta que el presente _Challenge_ toma como base lo desarrollado anteriormente, es decir, que también presenta como objetivo realizar la medición del nivel de altura de un río, se ha decidido tomar la misma estructura usada en el primer _Challenge_, pero con la adición de los sensores de agua y cambiando el Arduino UNO por la ESP32.

### Estándares de ingeniería en el desarrollo 

1. **IEEE 802.11 (WiFi Standard):** Fue utilizado en el desarrollo del sistema para realizar la conexión inalámbrica mediante la librería _WiFi.h_. La ESP32 realiza la conexión con la banda de frecuencia de 2.4 GHz debido a su mayor alcance y eficiencia energética para el sistema embebido.

2. **HTTP/1.1 (RFC 2616):** Es el protocolo de comunicación que define la comunicación entre cliente y servidor mediante solicitudes y respuestas HTTP. Es utilizado en el sistema para enviar los datos desde la ESP32 a la base de datos mediante una petición **POST**.

3. **CORS (Cross-Origin Resource Sharing):** Se define como "[...] _un mecanismo de seguridad implementado por los navegadores web para permitir que los recursos de una página web sean solicitados desde otro dominio que no sea el dominio desde el cual se originó la propia página._"[3]. Es utilizado en el componente Backend para que el Frontend pueda acceder a los datos obtenidos por el Endpoint definido.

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





