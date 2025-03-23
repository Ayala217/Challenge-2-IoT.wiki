# Desarrollo de un sistema de alerta y monitoreo en tiempo real debido a las crecidas en los ríos por altas precipitaciones.

## Resumen General

Teniendo en cuenta el planteamiento base del proyecto acerca de un sistema de detección de crecidas de ríos debido a altas precipitaciones que se presentan en zonas aledañas a cuerpos hidrográficos. Ahora se introduce la monitorización y detección en tiempo real de las variables de interés por medio de un tablero de control.

Se emplea un ESP32, sensores de agua, sensor de lluvia y un buzzer para realizar la detección en tiempo real de los datos de las variables de interés y su procesamiento para determinar el umbral en el cual se encuentra la situación en la zona, teniendo en cuenta que ante un nivel alto de crecida de los ríos, se activará una alarma como notificación, asimismo el envío de datos a un tablero de control alojado en un servidor web para la monitorización en tiempo real de estas variables.

### Motivación

Así como el planteamiento anterior, la motivación recae en la necesidad de avisar con anticipación, las crecidas de los ríos debido a altas precipitaciones con el fin de evitar daños por inundación a las zonas aledañas y posteriormente a más áreas de la ciudad.  El objetivo principal se mantiene con el sistema de alerta para notificar las crecidas en base a la recopilación de datos por medio de los sensores, con el añadido de implementar un tablero de control que funja como una herramienta clave para el monitoreo constante del comportamiento de la zona y así evaluar patrones de riesgo que puedan contribuir a estrategias de mitigación.
 
### Justificación (Viejo)

El uso del Arduino Uno junto al sensor de lluvia YL-83 permite una implementación sencilla debido a que no presenta un sistema complejo de conexiones, por otra parte, el total del sistema no utiliza componentes de alto costo, por lo que la implementación del mismo no debería presentar limitaciones por presupuesto. Además, al integrar el actuador buzzer, se dispone de un sistema capaz de generar una notificación inmediata mediante la emisión de un sonido de alerta ante la presencia de una posible crecida de río. En último lugar, la pantalla LCD 16x2 permite la visualización de datos en tiempo real sobre lo detectado por el sensor de lluvia, permitiendo así tener datos precisos sobre los niveles de lluvia.


### Estructura de la documentación
* Resumen general
** HUSIS
* Solución Propuesta 
* Configuración Experimental
* Autoevaluación del protocolo de pruebas
* Conclusiones

## Solución Propuesta (Viejo)

### Restricciones de Diseño Identificadas (Viejo)

Para poder empezar a crear el sistema de detección de niveles de lluvia, fue necesario analizar la situación presentada y los materiales disponibles en el área de laboratorio, con base en esto, el grupo del desarrollo propuso utilizar el Arduino UNO debido a que se tenía la limitación de no crear una red de comunicación inalámbrica, por lo que se decidió utilizar un dispositivo con el que se estuviera familiarizado hasta el momento. Una vez decidido el sistema embebido sobre el que se iba a trabajar, había que implementar un dispositivo que permitiera detectar la crecida de ríos. Tras analizar las principales causas de las crecidas, se determinó que las altas precipitaciones son un factor clave en la generación de inundaciones. Con base en esto, se optó por utilizar el sensor de lluvia YL-83, ampliamente empleado en sistemas de monitoreo climático. Con el dispositivo Arduino y el sensor de lluvia definidos, hacía falta el sistema automático de alarma y la visualización en tiempo real de los datos sobre la precipitación, por lo que se propuso implementar un buzzer para la alarma, pues este emitiría un pitido en caso de que el sensor detecte un valor de precipitación que represente un riesgo, además, la inclusión de la pantalla LCD 16x2 permitiría visualizar datos específicos sobre la precipitación en tiempo real.

### Arquitectura Propuesta - ¿Cómo funciona el sensor de lluvia? (Viejo)

Según la empresa Dualtronica, el dispositivo "_permite detectar gotas de lluvia, es como un sensor de lluvia, y seguimiento de humedad y se puede utilizar para una variedad de condiciones climáticas. Convierte en números la señal de referencia de salida output AO. La salida analógica “AO” puede ser conectada al puerto “AD” de un microcontrolador para detectar la intensidad de la humedad y la precipitación. "[1] Con base en lo anterior, es posible establecer niveles de intensidad de lluvia a partir de los valores proporcionados por el sensor. Esto permite identificar diferentes grados de intensidad de lluvia y, en consecuencia, emitir alertas tempranas sobre el riesgo de inundación, facilitando la toma de medidas preventivas.

### Arquitectura propuesta: (Viejo)

![diagrama de bloques drawio](https://github.com/user-attachments/assets/db6c17bb-6529-4b1a-9863-8a8ddefc85cd)

#### Fig. 1. Diagrama de bloques del sistema detector de lluvia

### Criterios de diseño establecidos (Viejo)

La selección de componenentes y la estructuración del sistema fueron realizados bajo los siguientes parámetros:

* **Familiaridad con los componentes**: Teniendo en cuenta que el grupo del proyecto poseía experiencia con el Arduino y la pantalla LCD, se optó por escoger dichos dispositivos debido a la facilidad a la hora de utilizarlos por cualquiera de los integrantes.

* **Interfaz de usuario intuitiva**:  La elección de la pantalla LCD 16x2 y el buzzer fue una estrategia óptima para brindar un sistema de alerta de crecida de ríos sencillo de entender, pues la pantalla muestra con precisión los datos de intensidad de lluvia y el buzzer se activa de forma automática en caso de riesgo extremo.

* **Implementación sencilla**: Para el desarrollo y montaje del sistema se tuvo en cuenta la facilidad de implementación, asegurando que el sistema fuera accesible y de rápida integración, para lograr esto, se evitó utilizar componentes de gran complejidad y se priorizó el uso de dispositivos ampliamente conocidos y utilizados.

![fty drawio](https://github.com/user-attachments/assets/702d4ea3-5de1-46a8-9251-6c7333eb7990)

#### _Fig. 2. Diagrama UML del sistema_ 

![image](https://github.com/user-attachments/assets/86075f69-4e20-47cd-a96e-24a0278f55fc)


#### _Fig. 3. Diagrama UML del código aplicado en el Arduino_

### Esquemático del hardware diseñado (Viejo)

![image](https://github.com/user-attachments/assets/e742ef33-820c-4c8e-ba2d-3f36790ee71b)

#### _Fig. 4. Esquema del hardware realizado en Tinkercad_

Cabe recalcar que en el esquema no se observa el sensor de lluvia YL-83 debido a que el editor Tinkercad no posee el dispositivo, de igual forma, se conecta el Pin A0 como referencia del pin al que se va a conectar el sensor para la transmisión de datos.

### Estándares de ingeniería en el desarrollo (Viejo)

1. **Protocolo de comunicación I2C:** El protocolo I2C, "[...]_conocido como Inter-Integrated Circuit, es un protocolo que permite la comunicación entre múltiples dispositivos mediante solo dos hilos: uno para los datos (SDA) y otro para el reloj (SCL). Es ampliamente utilizado en sistemas embebidos por su simplicidad y eficacia para conectar componentes como sensores, memorias y otros periféricos._"[2].  Se ha utilizado en el Arduino para permitir la comunicación con la pantalla LCD 16x2 a través de la libreria _LiquidCrystal_I2C_ para configurar la dirección de comunicación de la pantalla, que en este caso se utilizó la dirección 0x27.
2. **Estándar de Usabilidad y Ergonomía en Interfaces Humanas ISO 9241:** El diseño del sistema cumple con el estándar ISO 9241 gracias a la facilidad de lectura de datos en la pantalla LCD 16x2, para la cual se consideró configurar el nivel de contraste, brillo...etc. 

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
- Hilo diferente para la medición: (Depende si lo logramos)
- Código: Uno de los puntos más discutidos a lo largo del desarrollo experiencial, debido a que retrasó mucho el continuar con el desarrollo, debido a que se registraba en todo momento un nivel de agua alto. Se revisó con pruebas a los sensores si era un fallo físico del componente hasta que se determinó que era la lógica de programación, debido a que cuando se aplicaba una cantidad considerable de agua, este nivel se registraba como bajo; por lo tanto, al modificar la línea de código, el funcionamiento se corrigió.

### Trabajo Futuro

Este prototipo supone un avance que antes no se había contemplado, pero contribuye a fijar un plan a largo plazo para ofrecer una mayor cantidad de funcionalidades para el tablero de control, no solo incluyendo una tabla de registro histórico, sino también agregando gráficas, patrones de riesgo e incluso cálculos para contemplar diferentes escenarios con sus posibles estrategias de mitigación para la anticipación de alguna situación de riesgo que pueda comprometer a la sociedad en cuestión.

## Referencias

[1] Dualtronica. Sensor de lluvia YL-83. Disponible en : https://dualtronica.com/sensores/107-sensor-de-lluvia.html?srsltid=AfmBOor2iZzRlKRdJLE9DSA9sLlAPVfNJaVny35pRBVcNoJ4CgMIr1xa

[2] Control Automático Educación. Comunicación I2C en Microcontroladores PIC: Guía Completa con Ejemplos. Disponible en: https://controlautomaticoeducacion.com/sistemas-embebidos/microcontroladores-pic/comunicacion-i2c/





