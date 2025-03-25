# Desarrollo de un sistema de alerta y monitoreo en tiempo real debido a las crecidas en los ríos por altas precipitaciones.

## Resumen General

Teniendo en cuenta el planteamiento base del proyecto acerca de un sistema de detección de crecidas de ríos debido a altas precipitaciones que se presentan en zonas aledañas a cuerpos hidrográficos. Ahora se introduce la monitorización y detección en tiempo real de las variables de interés por medio de un tablero de control.

Se emplea un ESP32, sensores de agua, sensor de lluvia y un buzzer para realizar la detección en tiempo real de los datos de las variables de interés y su procesamiento para determinar el umbral en el cual se encuentra la situación en la zona, teniendo en cuenta que ante un nivel alto de crecida de los ríos, se activará una alarma como notificación, asimismo el envío de datos a un tablero de control alojado en un servidor web para la monitorización en tiempo real de estas variables.

### Motivación

Así como el planteamiento anterior, la motivación recae en la necesidad de avisar con anticipación, las crecidas de los ríos debido a altas precipitaciones con el fin de evitar daños por inundación a las zonas aledañas y posteriormente a más áreas de la ciudad.  El objetivo principal se mantiene con el sistema de alerta para notificar las crecidas en base a la recopilación de datos por medio de los sensores, con el añadido de implementar un tablero de control que funja como una herramienta clave para el monitoreo constante del comportamiento de la zona y así evaluar patrones de riesgo que puedan contribuir a estrategias de mitigación.
 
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

## Configuración Experimental (Viejo)

Para evaluar el funcionamiento del prototipo de detección de lluvia, se realizaron pruebas en un entorno de laboratorio. En este apartado se detallan los componentes utilizados, el montaje del sistema y el procedimiento experimental.

### Descripción del Prototipo (Viejo)
El sistema experimental estuvo compuesto por los siguientes elementos:

- Microcontrolador: Arduino UNO, encargado de procesar la señal del sensor y controlar los dispositivos de salida.
- Sensor de lluvia YL-83: Detecta la presencia de gotas de agua sobre su superficie.
- Módulo de alarma: Buzzer que emite un sonido cuando el sensor detecta un nivel de lluvia que supera el umbral establecido.
- Pantalla LCD 16x2: Muestra en tiempo real los valores obtenidos por el sensor.
- Protoboard y cables de conexión: Facilitó la interconexión de los componentes sin necesidad de soldadura.
- Fuente de alimentación: El Arduino se alimentó directamente desde un ordenador mediante un cable USB.

### Montaje del Sistema (Viejo)
El montaje del sistema se realizó sobre una mesa de trabajo en el laboratorio, siguiendo estos pasos:

- Se conectó el sensor YL-83 a la protoboard, estableciendo las conexiones con el módulo de comparador de voltaje incluido en el sensor.
- Se enlazó el sensor con el Arduino UNO mediante cables de conexión.
- Se incorporó la pantalla LCD 16x2 y se configuró para visualizar los valores registrados por el sensor.
- Se añadió el buzzer y se programó para activarse cuando la lectura del sensor superara un umbral determinado.
- Se estableció la comunicación con el ordenador a través del cable USB, permitiendo la alimentación del sistema.

### Procedimiento Experimental (Viejo)
Dado que las pruebas se realizaron en laboratorio, se simuló la caída de lluvia aplicando gotas de agua sobre el sensor. El procedimiento seguido fue el siguiente:

- Se encendió el sistema y se verificó la correcta visualización de los valores en la pantalla LCD y en el monitor serie del ordenador.
- Se aplicaron pequeñas cantidades de agua sobre el sensor, observando la variación de los valores de salida.
- Se ajustó el umbral de activación del buzzer para detectar diferentes niveles de humedad.
- Se realizaron varias repeticiones del experimento para comprobar la estabilidad del sistema y la consistencia de las lecturas.

### Resultados y Análisis (Viejo)

Tras la realización de las pruebas en laboratorio, el prototipo demostró ser funcional y adecuado para la detección de niveles de lluvia. A través del sensor YL-83, se lograron identificar tres niveles de agua: bajo (no hay lluvia), medio (llueve), alto (aguacero) y crítico (emergencia!), lo que permitió una clasificación efectiva de la intensidad de la precipitación simulada.

Los principales resultados obtenidos fueron los siguientes:

- Precisión en la detección: El sensor respondió correctamente a la aplicación de gotas de agua, mostrando variaciones en la lectura en función de la cantidad de líquido acumulado en su superficie.
- Respuesta del activador: La activación del buzzer se produjo casi de manera instantánea cuando el sensor alcanzó el umbral de "nivel alto".
- Visualización en tiempo real: La pantalla LCD mostró los valores registrados de manera clara y en concordancia con los datos visualizados en el monitor serie del ordenador.
- Estabilidad del sistema: Las mediciones fueron consistentes a lo largo de las diferentes pruebas, sin presentar fluctuaciones erráticas o falsas detecciones.

En términos generales, el sistema cumplió con el propósito de detectar lluvia y clasificarla en distintos niveles. Estos resultados indican que el prototipo tiene potencial para ser utilizado en aplicaciones de monitoreo de lluvias y prevención de inundaciones, con posibles mejoras en la calibración del sensor y la integración con otros sistemas de alerta.

## Autoevaluación del protocolo de pruebas

Para evaluar un correcto funcionamiento e identificación de posibles errores en el montaje del circuito, se realizaron las pruebas pertinentes para la construcción de un sistema óptimo y que cumpla con su función principal.

- Prueba de componentes del sistema: Se verificó que componentes como el buzzer, sensor de agua y sensor de lluvia tengan un funcionamiento correcto con el fin de descartar fallos provenientes directamente de estos.

- Prueba de detección de lluvia: Una vez montado el circuito, se verificó que el sensor arrojara en el tablero de control y la terminal de la IDE los valores correctamente, variando la cantidad de agua aplicada a este mismo, analizando los valores arrojados y evaluando si posee un correcto funcionamiento.

- Prueba de detección de nivel de agua: Protocolo similar al aplicado con el sensor de lluvia: realizar pruebas con cantidades de agua variadas para evaluar si se cumple correctamente con los niveles bajo, normal y alto a partir de lo detectado por los sensores.

- Prueba de la alarma: Verificación de que, al momento de llegar a un nivel alto de agua, se verifique que se arroje el nivel correcto en el tablero de control y la correcta activación de la alarma en dicho nivel, asimismo evaluando que ante un nivel normal o bajo, esta no se active.

- Prueba de visualización de valores en el tablero de control: Que todo valor detectado por los sensores sea procesado y visualizado correctamente en el tablero de control, teniendo en cuenta las pruebas antes mencionadas para los sensores, analizando si existen inconvenientes en la fecha, valor de precipitación, nivel de agua y el identificador para realizar los ajustes pertinentes.

Estas pruebas contribuyeron con la verificación de que cada componente funcionara sin inconvenientes para así asegurar que el montaje completo cumpliese con su funcionamiento principal; asimismo, se revisaron detalles adicionales como la mala conexión de cables o conexión incorrecta de los pines configurados previamente que posiblemente estuviesen causando fallos en el funcionamiento del sistema. Para la parte lógica del código, se realizaban las pruebas antes mencionadas para descartar fallos físicos y analizar qué apartado lógico del código causaba fallos.  

## Conclusiones 
El desarrollo del montaje al ser una continuación directa de lo ya construido anteriormente, supuso un reto debido a los ajustes que se le realizó para corregir su funcionamiento y que garantizara correctamente la implementación de un tablero de control alojado en un servidor web para el monitoreo en tiempo real de las variables de interés. Para los ajustes fueron vitales las correcciones dadas por el docente para el reto anterior para realizar precisamente los ajustes pertinentes y así dar con un montaje que cumpla con mayor profundidad y exactitud los requisitos de éxito del montaje establecidos previamente y dar con un funcionamiento óptimo y claro.

Fue vital diseñar un montaje que garantizara simplicidad y claridad en su construcción, puesto que resulta ventajoso a la hora de realizar ajustes, mantenimiento e integración de nuevas funcionalidades que aporten a un sistema más completo y útil. Un diseño simple evita las ambigüedades o confusiones a la hora de realizar algún tipo de acción en el mismo, teniendo en cuenta que ayuda a un desarrollo mucho más continuo y sin dar lugar a interpretaciones erróneas.

### Retos Presentados
- Hilo diferente para la medición: Se presentaron inconvenientes al momento de realizar la compilación con el código que incluía un hilo diferente para la medición, lo cual llevó a que se llevaran a cabo pruebas con un solo hilo para descartar errores y verificar que todas las demás funcionalidades operaran correctamente.
- Desactivación de alarma: No se logró integrar la desactivación de alarma de forma inalámbrica desde el tablero de control debido a errores de compilación que luego de muchas pruebas no se llegó a algo concreto.
- Código: Uno de los puntos más discutidos a lo largo del desarrollo experiencial, debido a que retrasó mucho el continuar con el desarrollo, debido a que se registraba en todo momento un nivel de agua alto. Se revisó con pruebas a los sensores si era un fallo físico del componente hasta que se determinó que era la lógica de programación, debido a que cuando se aplicaba una cantidad considerable de agua, este nivel se registraba como bajo; por lo tanto, al modificar la línea de código, el funcionamiento se corrigió.

### Trabajo Futuro

Este prototipo supone un avance que antes no se había contemplado, pero contribuye a fijar un plan a largo plazo para ofrecer una mayor cantidad de funcionalidades para el tablero de control, no solo incluyendo una tabla de registro histórico, sino también agregando gráficas, patrones de riesgo e incluso cálculos para contemplar diferentes escenarios con sus posibles estrategias de mitigación para la anticipación de alguna situación de riesgo que pueda comprometer a la sociedad en cuestión.

## Acta de Responsabilidad

Para el Challenge, en primera instancia, entre los miembros del grupo se tuvo en cuenta las recomendaciones dadas por el docente hacia el montaje para así llevar a cabo los ajustes pertinentes y continuar con las nuevas implementaciones solicitadas dentro del marco de contexto de este nuevo reto.

- Los miembros del equipo a la hora de realizar el montaje el día 19 de marzo con el kit de componentes para su construcción constaron de un estudiante encargado de manejar el código para el funcionamiento, mientras los otros dos se encargaron de la conexión del montaje físico. 
- Se presentaron ciertos inconvenientes que fueron ajustados por los miembros del equipo, teniendo en cuenta que uno probó cada componente físico, uno revisó el comportamiento de la información en la base de datos y el otro analizó el código para identificar el origen del error presentado.
- Luego de su construcción, se dispuso de los días 29, 30 y 31 de marzo para la elaboración de la documentación, vídeo e incluso corrección de errores del montaje. Cada miembro del equipo se encargó de revisar cada apartado de la documentación, mientras que uno se encargó de la edición y organización del vídeo explicativo para que todos en conjunto realizaran las revisiones y ajustes finales previo a la entrega de todo el material solicitado.
- Como última parte, se presentó el Challenge el día 26 de marzo con la respectiva explicación y demostración del montaje, recibiendo la retroalimentación del docente.

## Referencias

[1] Dualtronica. Sensor de lluvia YL-83. Disponible en : https://dualtronica.com/sensores/107-sensor-de-lluvia.html?srsltid=AfmBOor2iZzRlKRdJLE9DSA9sLlAPVfNJaVny35pRBVcNoJ4CgMIr1xa

[2] IBM. ¿Qué es un endpoint de API?. Disponible en: https://www.ibm.com/es-es/topics/api-endpoint

[3] okITup. CORS: Qué es y cómo funciona el Cross-Origin Resource Sharing. Disponible en: https://okitup.com/blog/que-es-y-como-funciona-el-cors/





