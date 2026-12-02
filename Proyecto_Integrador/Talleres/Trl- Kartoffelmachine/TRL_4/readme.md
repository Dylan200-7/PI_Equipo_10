# TRL 4 — KARTOFFELMACHINE

## Integración de subsistemas y validación en laboratorio del prototipo de clasificación de papas Chaucha

**Universidad:** Universidad Peruana Cayetano Heredia (UPCH)  
**Facultad:** Ciencias e Ingeniería  
**Curso:** Proyecto Integrador 2026-II  
**Equipo:** 10  
**Proyecto:** Kartoffelmachine  
**Etapa:** TRL 4 — Validación de componentes y subsistemas integrados en laboratorio  
**Revisión del documento:** diciembre de 2026

---

## 1. Introducción

En el TRL 1 se identificaron los principios científicos relacionados con la inspección visual de papas; en el TRL 2 se formuló el concepto tecnológico mediante la lista de exigencias, la caja negra, el esquema de funciones y la matriz morfológica; y en el TRL 3 se desarrolló una prueba de concepto que comprendió el modelado tridimensional del sistema, la simulación estructural de un soporte, el diseño electrónico y las primeras pruebas del clasificador de imágenes.

A partir de estos avances, el proyecto Kartoffelmachine continúa hacia el TRL 4, etapa orientada a la integración y validación de componentes y subsistemas en un entorno controlado de laboratorio. A diferencia de la etapa anterior, en la que se comprobaron funciones mediante modelos, simulaciones y pruebas computacionales preliminares, esta etapa busca verificar el comportamiento de los componentes físicos y su interacción.

El sistema propuesto está destinado a la inspección y clasificación de papas Chaucha (*Solanum phureja*), considerando características visibles de su superficie. Para ello, integra mecanismos de alimentación, rodillos de inspección, captura de imágenes, procesamiento mediante inteligencia artificial y un mecanismo de descarga que dirige el tubérculo hacia una de dos salidas.

De acuerdo con la escala de madurez tecnológica de la NASA [1], el TRL 4 corresponde a la validación de componentes y sistemas integrados en un entorno de laboratorio. Por esta razón, el presente documento desarrolla la arquitectura del prototipo, las actividades de integración, los procedimientos experimentales y los indicadores que permitirán evaluar su funcionamiento.

Los resultados experimentales deberán incorporarse una vez ejecutadas las pruebas. Por tanto, los procedimientos y criterios presentados en este informe constituyen una propuesta de validación y no deben interpretarse como resultados ya obtenidos.

## 2. Objetivos

### 2.1. Objetivo general

Integrar y evaluar los subsistemas mecánicos, electrónicos y computacionales de Kartoffelmachine en un entorno de laboratorio, verificando su funcionamiento individual y coordinado como base para un prototipo de clasificación visual de papas Chaucha.

### 2.2. Objetivos específicos

1. Ensamblar los componentes mecánicos fabricados mediante impresión 3D y comprobar sus ajustes, uniones y movimientos.
2. Verificar el funcionamiento del sistema de alimentación, la rotación de los rodillos y el mecanismo de basculación.
3. Comprobar las conexiones eléctricas y la comunicación entre la Raspberry Pi 4B, los módulos de control y los actuadores.
4. Implementar y ejecutar el modelo YOLOv8n-cls en formato NCNN directamente en la Raspberry Pi.
5. Evaluar el funcionamiento del sensor de presencia, la cámara y el sistema de iluminación.
6. Integrar la secuencia de alimentación, inspección, clasificación y descarga.
7. Registrar los resultados, errores y modificaciones identificados durante las pruebas de laboratorio.

## 3. Alcance y metodología

El TRL 4 comprende la integración progresiva de los subsistemas desarrollados durante las etapas anteriores. Se toma como base el diseño mecánico de la Revisión D [2] y la arquitectura electrónica y computacional documentada en el TRL 3 [3].

Las pruebas se plantean en un entorno controlado de laboratorio, utilizando papas de muestra y condiciones de operación supervisadas. La evaluación se divide en dos tipos:

- **Pruebas individuales:** permiten comprobar el funcionamiento de cada componente, como el giro de los motores, el movimiento de los servomotores o la detección del sensor.
- **Pruebas integradas:** permiten comprobar la coordinación entre los componentes, desde la alimentación de una papa hasta su clasificación y descarga.

La integración se realizará de manera incremental para identificar posibles fallas y determinar el subsistema al que corresponden.

| Fase | Subsistemas integrados | Verificación prevista |
|---|---|---|
| F1 | Alimentación eléctrica y unidad de control | Encendido, alimentación y comunicación con los módulos |
| F2 | Raspberry Pi y servomotores | Accionamiento de las compuertas de la tolva |
| F3 | F2 y rodillos | Liberación, recepción y giro de la papa |
| F4 | F3, cámara e iluminación | Captura de imágenes durante la inspección |
| F5 | F4 y modelo de clasificación | Procesamiento local y obtención de una categoría |
| F6 | F5 y mecanismo de basculación | Descarga hacia la salida correspondiente |
| F7 | Sistema completo | Ejecución de ciclos integrados de clasificación |

La ejecución de estas fases deberá documentarse mediante fotografías, videos, registros de funcionamiento y mediciones realizadas durante los ensayos.

## 4. Sistema bajo validación

### 4.1. Descripción general del prototipo

Kartoffelmachine está compuesto por una estructura mecánica que permite alimentar, posicionar, inspeccionar y separar individualmente las papas. Su funcionamiento se basa en una tolva tubular con dos compuertas accionadas por servomotores, dos rodillos paralelos que permiten hacer girar el tubérculo y un mecanismo móvil que realiza la descarga mediante basculación.

Durante la inspección, una cámara obtiene imágenes de la superficie de la papa. Estas imágenes son procesadas por un modelo de clasificación desarrollado con YOLOv8n-cls. Según la categoría obtenida, el sistema de control determina hacia qué lado debe inclinarse el mecanismo para realizar la descarga.

**Figura 1. Vista general del diseño tridimensional de Kartoffelmachine.**

![Modelo tridimensional general de Kartoffelmachine](../../../Recursos/Imágenes/TRL4/Figura_01_Modelo_General_Kartoffelmachine.png)

*Fuente: Elaboración del Equipo 10. Incorporar una captura del modelo CAD correspondiente a la Revisión D.*

**Figura 2. Ensamblaje físico del prototipo y disposición de sus principales componentes.**

![Ensamblaje físico de Kartoffelmachine](../../../Recursos/Imágenes/TRL4/Figura_02_Ensamblaje_Fisico.png)

*Fuente: Elaboración del Equipo 10. Incorporar una fotografía del prototipo físico una vez ensamblado.*

### 4.2. Componentes principales

Los componentes considerados para la integración se organizan en los siguientes subsistemas:

| Subsistema | Componentes principales | Función |
|---|---|---|
| Mecánico | Estructura, soportes, tolva tubular, compuertas, rodillos, ejes, engranajes y rodamientos | Sostener, alimentar, posicionar y descargar las papas |
| Control | Raspberry Pi 4B de 4 GB, botones START/STOP e indicador luminoso | Coordinar las operaciones del sistema |
| Actuadores | Dos motores DC y dos servomotores | Accionar los rodillos, la basculación y las compuertas |
| Electrónico | Driver L298N y módulo PCA9685 | Controlar los motores DC y los servomotores |
| Sensado y visión | Sensor TCRT5000, cámara e iluminación LED | Detectar la presencia de la papa y obtener imágenes |
| Inteligencia artificial | Modelo YOLOv8n-cls en formato NCNN | Clasificar las imágenes en dos categorías |

### 4.3. Subsistema mecánico

El sistema mecánico comprende los elementos encargados de recibir y desplazar la papa durante el proceso de inspección. La estructura principal sostiene la tolva, los rodillos y el mecanismo de descarga.

La tolva tubular permite almacenar temporalmente las papas y conducirlas hacia la zona de inspección. Para controlar su liberación se consideran dos compuertas accionadas independientemente mediante servomotores. Esta configuración busca evitar que ingresen dos tubérculos simultáneamente.

Los dos rodillos paralelos cumplen la función de sostener y hacer girar la papa para exponer diferentes partes de su superficie ante la cámara. Su movimiento se encuentra asociado a un motor DC y a los elementos de transmisión correspondientes.

Finalmente, el mecanismo basculante permite inclinar el conjunto de inspección hacia una de las dos salidas. Este movimiento se realiza mediante un segundo motor DC y debe retornar a su posición inicial antes de comenzar el siguiente ciclo.

**Figura 3. Detalle de los rodillos, la tolva y el mecanismo de descarga.**

![Detalle de los mecanismos de Kartoffelmachine](../../../Recursos/Imágenes/TRL4/Figura_03_Detalle_Mecanismos.png)

*Fuente: Elaboración del Equipo 10. Incorporar una captura CAD o fotografías de los componentes mecánicos.*

### 4.4. Subsistema electrónico y de control

La unidad principal de procesamiento considerada es una Raspberry Pi 4 Model B con 4 GB de memoria RAM [4]. Esta placa coordina las señales de entrada y salida, procesa las imágenes y envía las órdenes necesarias para controlar los actuadores.

Para el accionamiento se consideran dos módulos externos:

- **L298N:** destinado al control de los dos motores DC.
- **PCA9685:** destinado a generar las señales PWM para los dos servomotores.

El sensor TCRT5000 permite detectar la presencia del tubérculo en la zona de inspección. La cámara obtiene las imágenes que posteriormente serán procesadas por el modelo de clasificación, mientras que la iluminación LED busca mantener condiciones visuales más estables.

| Elemento | Función prevista |
|---|---|
| Raspberry Pi 4B | Procesamiento de imágenes y coordinación del sistema |
| Driver L298N | Control de los motores DC |
| Módulo PCA9685 | Control de los servomotores |
| Motor DC 1 | Accionamiento de los rodillos |
| Motor DC 2 | Accionamiento del mecanismo basculante |
| Servo 1 | Accionamiento de la primera compuerta |
| Servo 2 | Accionamiento de la segunda compuerta |
| Sensor TCRT5000 | Detección de presencia de la papa |
| Cámara | Captura de imágenes |
| Iluminación LED | Iluminación de la zona de inspección |
| Botones START/STOP | Inicio y detención del proceso |

**Figura 4. Esquema de conexiones de los componentes electrónicos.**

![Esquema de conexiones electrónicas](../../../Recursos/Imágenes/TRL4/Figura_04_Conexiones_Electronicas.png)

*Fuente: Elaboración del Equipo 10. Incorporar el esquema actualizado de conexiones elaborado en EasyEDA o el diagrama de cableado utilizado durante el montaje.*

La alimentación deberá distribuirse de acuerdo con los requerimientos eléctricos de cada componente. La Raspberry Pi utiliza una alimentación regulada compatible con sus especificaciones, mientras que los motores y servomotores requieren una fuente capaz de suministrar la corriente necesaria. Las tierras deberán conectarse de manera común cuando corresponda, respetando las condiciones de cada módulo.

No se debe conectar directamente la línea de 12 V de los motores a los pines GPIO de la Raspberry Pi, debido a que estos trabajan con señales de 3,3 V [4].

### 4.5. Subsistema de visión artificial

El sistema de visión artificial utiliza un modelo YOLOv8n-cls desarrollado para clasificar imágenes en dos categorías:

- **Buen estado:** papa que cumple con los criterios visuales establecidos para su aceptación.
- **Defectuoso:** papa que presenta alteraciones externas consideradas como motivo de rechazo.

En el TRL 3 se realizaron pruebas preliminares del modelo en Google Colab. Para esta etapa se plantea ejecutar el modelo exportado en formato NCNN directamente en la Raspberry Pi 4B [8], [9], [10].

Las imágenes consideradas para la inferencia tienen una resolución de entrada de 224 × 224 píxeles. Durante la integración se deberá comprobar que la cámara permita obtener imágenes enfocadas, con iluminación suficiente y con una cobertura adecuada de la superficie del tubérculo.

La confianza entregada por el modelo no debe confundirse con la exactitud real de clasificación. Esta última deberá determinarse comparando las predicciones con las etiquetas de referencia de un conjunto de papas que no haya sido utilizado durante el entrenamiento.

**Figura 5. Flujo de captura y procesamiento de imágenes.**

![Proceso de captura y clasificación](../../../Recursos/Imágenes/TRL4/Figura_05_Flujo_Vision_Artificial.png)

*Fuente: Elaboración del Equipo 10. Incorporar una captura del proceso de inferencia o una representación del flujo de procesamiento.*

## 5. Integración de los subsistemas

### 5.1. Integración mecánica

La integración mecánica comprende el ensamblaje de las piezas diseñadas en CAD y la instalación de los elementos de transmisión y accionamiento.

Las piezas fabricadas mediante impresión 3D en PLA deberán revisarse antes del montaje para identificar deformaciones, defectos de impresión o variaciones dimensionales que puedan afectar su ajuste. Posteriormente, se realizará el acoplamiento de los soportes, ejes, rodamientos, engranajes y demás componentes.

Durante esta actividad se deberá verificar:

1. Que las piezas encajen sin generar esfuerzos excesivos.
2. Que los rodillos se encuentren alineados y puedan girar libremente.
3. Que los engranajes y elementos de transmisión no presenten interferencias.
4. Que las compuertas puedan abrirse y cerrarse sin bloquearse.
5. Que el mecanismo basculante pueda inclinarse hacia ambos lados.
6. Que el conjunto pueda retornar a su posición inicial.

**Figura 6. Proceso de fabricación y ensamblaje de las piezas impresas en PLA.**

![Fabricación y ensamblaje de piezas](../../../Recursos/Imágenes/TRL4/Figura_06_Fabricacion_Ensamblaje_PLA.png)

*Fuente: Elaboración del Equipo 10. Incorporar fotografías de las piezas impresas y del proceso de ensamblaje.*

### 5.2. Integración electrónica

La integración electrónica se realizará conectando la Raspberry Pi con los módulos de accionamiento, el sensor y los elementos de entrada y salida.

Antes de energizar el sistema se deberá comprobar la continuidad de las conexiones, la polaridad de las fuentes y la ausencia de cortocircuitos. También se verificará la comunicación I2C con el PCA9685 y la respuesta del driver L298N.

Las conexiones deberán organizarse de forma que los motores y servomotores no afecten el suministro eléctrico de la unidad de procesamiento. Se deberá comprobar el comportamiento de los componentes tanto individualmente como durante su funcionamiento simultáneo.

**Figura 7. Montaje de los módulos electrónicos y conexiones con la Raspberry Pi.**

![Montaje electrónico del prototipo](../../../Recursos/Imágenes/TRL4/Figura_07_Montaje_Electronico.png)

*Fuente: Elaboración del Equipo 10. Incorporar una fotografía real del montaje electrónico.*

### 5.3. Integración del software

La integración del software comprende la configuración de la Raspberry Pi, la instalación de las dependencias necesarias y la ejecución local del modelo de clasificación en formato NCNN.

El programa de control deberá coordinar las señales del sensor, la captura de imágenes, la inferencia del modelo y el accionamiento de los motores y servomotores.

La secuencia de control deberá evitar que se ejecute una descarga antes de obtener el resultado de clasificación. Asimismo, deberá impedir que una nueva papa ingrese mientras el mecanismo se encuentre inclinado o retornando a su posición inicial.

Los parámetros que deberán registrarse durante esta etapa son:

| Parámetro | Resultado |
|---|---|
| Carga correcta del modelo NCNN | Por verificar |
| Ejecución local en Raspberry Pi 4B | Por verificar |
| Tiempo de inferencia por imagen | Por medir |
| Uso de memoria | Por medir |
| Captura correcta de imágenes | Por verificar |
| Estabilidad durante la ejecución | Por evaluar |

## 6. Secuencia de funcionamiento integrada

El proceso de clasificación se desarrolla mediante una secuencia de operaciones coordinadas. Cada papa debe ingresar individualmente, permanecer en la zona de inspección durante la captura de imágenes y ser descargada según el resultado obtenido.

### 6.1. Diagrama de funcionamiento

```mermaid
flowchart TD
    A["Inicio: sistema en reposo"] --> B["Accionamiento de primera compuerta"]
    B --> C["Ingreso de una papa a la zona intermedia"]
    C --> D["Cierre de primera compuerta"]
    D --> E["Apertura de segunda compuerta"]
    E --> F["Liberación de la papa hacia los rodillos"]
    F --> G["Detección de presencia"]
    G --> H["Giro de rodillos"]
    H --> I["Captura de imágenes"]
    I --> J["Procesamiento con YOLOv8n-cls"]
    J --> K{"Resultado de clasificación"}
    K -->|"Buen estado"| L["Basculación hacia salida de aceptadas"]
    K -->|"Defectuoso"| M["Basculación hacia salida de rechazadas"]
    L --> N["Retorno a posición inicial"]
    M --> N
    N --> O["Preparación del siguiente ciclo"]
    O --> B
```

*Figura 8. Secuencia integrada de funcionamiento de Kartoffelmachine. Elaboración del Equipo 10.*

### 6.2. Descripción de las etapas

| Etapa | Operación | Resultado esperado |
|---|---|---|
| 1. Inicio | Se acciona el botón START | Sistema habilitado para operar |
| 2. Dosificación | La primera compuerta permite el ingreso de una papa | Ingreso individual |
| 3. Liberación | La segunda compuerta libera la papa | Tubérculo sobre los rodillos |
| 4. Detección | El sensor identifica la presencia del tubérculo | Confirmación de papa en la estación |
| 5. Inspección | Los rodillos hacen girar la papa | Exposición de distintas partes de la superficie |
| 6. Captura | La cámara obtiene imágenes | Imágenes disponibles para el procesamiento |
| 7. Clasificación | El modelo analiza las imágenes | Categoría asignada |
| 8. Descarga | El mecanismo bascula hacia una salida | Separación según la clasificación |
| 9. Retorno | El mecanismo vuelve a su posición inicial | Sistema preparado para otro ciclo |

El botón STOP deberá permitir detener el proceso de manera segura. El programa de control deberá contemplar las condiciones necesarias para evitar movimientos incompatibles entre los mecanismos.

## 7. Procedimiento experimental y validación en laboratorio

La validación se realizará mediante pruebas individuales y pruebas integradas. Cada ensayo deberá contar con un registro que permita identificar las condiciones de ejecución, el número de repeticiones, los resultados y las observaciones.

Los criterios de aceptación presentados son propuestas iniciales que deberán revisarse con el equipo y el docente antes de ejecutar los ensayos.

### 7.1. Prueba de alimentación y dosificación

**Objetivo:** comprobar que la tolva y sus dos compuertas permitan liberar una papa por ciclo.

**Procedimiento:**

1. Colocar varias papas en la tolva.
2. Activar el mecanismo de dosificación.
3. Observar la apertura y cierre de la primera compuerta.
4. Verificar el ingreso de una papa a la zona intermedia.
5. Comprobar que la segunda compuerta libere el tubérculo hacia los rodillos.
6. Registrar las alimentaciones correctas, las dobles alimentaciones y los atascos.

| Indicador | Registro |
|---|---|
| Número de ciclos realizados | Por registrar |
| Papas liberadas correctamente | Por registrar |
| Dobles alimentaciones | Por registrar |
| Atascos | Por registrar |
| Tiempo promedio de alimentación | Por medir |

**Criterio propuesto:** obtener al menos 95 % de ciclos con alimentación individual correcta en una muestra mínima de 50 ciclos, sin atascos que requieran intervención manual.

### 7.2. Prueba de rotación de los rodillos

**Objetivo:** verificar que los rodillos puedan sostener y hacer girar la papa durante la inspección.

**Procedimiento:**

1. Colocar una papa sobre los rodillos.
2. Activar el motor DC encargado del movimiento.
3. Observar la estabilidad del tubérculo.
4. Registrar deslizamientos, caídas o interferencias.
5. Comprobar que se puedan obtener diferentes vistas de la superficie.

| Indicador | Registro |
|---|---|
| Número de papas evaluadas | Por registrar |
| Rotación estable | Por verificar |
| Deslizamientos | Por registrar |
| Caídas | Por registrar |
| Tiempo de inspección | Por medir |

**Criterio propuesto:** conseguir que al menos el 95 % de las pruebas mantenga la papa en la zona de inspección, permitiendo obtener imágenes útiles sin caídas.

### 7.3. Prueba de captura de imágenes

**Objetivo:** verificar que la cámara y la iluminación permitan obtener imágenes adecuadas para la clasificación.

**Procedimiento:**

1. Ubicar una papa en la estación de inspección.
2. Encender la iluminación LED.
3. Activar la captura de imágenes.
4. Comprobar el enfoque y el encuadre.
5. Registrar la calidad de las imágenes obtenidas desde diferentes posiciones.

| Indicador | Registro |
|---|---|
| Número de imágenes capturadas | Por registrar |
| Imágenes enfocadas | Por registrar |
| Imágenes con iluminación adecuada | Por registrar |
| Imágenes descartadas | Por registrar |
| Cobertura visual de la superficie | Por evaluar |

**Criterio propuesto:** obtener al menos 90 % de imágenes enfocadas y utilizables para el procesamiento.

### 7.4. Prueba del clasificador en Raspberry Pi

**Objetivo:** comprobar que el modelo YOLOv8n-cls en formato NCNN pueda ejecutarse directamente en la Raspberry Pi 4B.

**Procedimiento:**

1. Configurar el entorno de ejecución en la Raspberry Pi.
2. Instalar las dependencias necesarias.
3. Copiar el modelo exportado en formato NCNN.
4. Ejecutar el modelo utilizando imágenes capturadas por la cámara.
5. Registrar las categorías y los niveles de confianza obtenidos.
6. Medir el tiempo de inferencia y observar la estabilidad de ejecución.

| Indicador | Registro |
|---|---|
| Modelo cargado correctamente | Por verificar |
| Imágenes procesadas | Por registrar |
| Tiempo promedio de inferencia | Por medir |
| Uso de memoria | Por medir |
| Errores de ejecución | Por registrar |

La evaluación de clasificación deberá realizarse con muestras etiquetadas previamente. Se recomienda utilizar papas distintas de las empleadas durante el entrenamiento para evitar una estimación demasiado optimista del desempeño.

### 7.5. Prueba del mecanismo de basculación

**Objetivo:** comprobar que el mecanismo pueda descargar la papa hacia ambas salidas y retornar a su posición inicial.

**Procedimiento:**

1. Colocar una papa sobre los rodillos.
2. Accionar el motor DC encargado de la basculación.
3. Verificar la inclinación hacia la primera salida.
4. Comprobar que la papa se descargue completamente.
5. Repetir el procedimiento hacia la segunda salida.
6. Verificar el retorno del mecanismo a su posición inicial.

| Indicador | Registro |
|---|---|
| Descargas hacia salida de aceptadas | Por registrar |
| Descargas hacia salida de rechazadas | Por registrar |
| Retornos correctos | Por registrar |
| Interferencias mecánicas | Por registrar |
| Tiempo de descarga y retorno | Por medir |

**Criterio propuesto:** conseguir al menos 95 % de descargas hacia la salida indicada, sin bloqueos ni daños visibles ocasionados por el mecanismo.

### 7.6. Prueba del ciclo integrado

**Objetivo:** verificar el funcionamiento coordinado de todos los subsistemas durante el proceso completo de clasificación.

**Procedimiento:**

1. Colocar un conjunto de papas previamente identificadas.
2. Iniciar el sistema mediante el botón START.
3. Verificar la dosificación individual.
4. Comprobar la detección y rotación del tubérculo.
5. Registrar la captura y el procesamiento de las imágenes.
6. Comprobar que la decisión de clasificación corresponda con la orden de descarga.
7. Verificar el retorno del mecanismo.
8. Registrar los errores y las interrupciones durante el proceso.

**Criterio propuesto:** completar una serie inicial de 10 ciclos integrados sin acciones incompatibles entre los mecanismos. Posteriormente, ampliar el número de repeticiones para obtener una evaluación más representativa.

| Indicador | Registro |
|---|---|
| Ciclos totales ejecutados | Por registrar |
| Ciclos completados correctamente | Por registrar |
| Errores de alimentación | Por registrar |
| Errores de captura o clasificación | Por registrar |
| Errores de descarga | Por registrar |
| Interrupciones del sistema | Por registrar |
| Tiempo promedio por ciclo | Por medir |

### 7.7. Matriz de resultados experimentales

Los resultados deberán completarse después de realizar las pruebas. No se asignarán valores hasta contar con mediciones y evidencias.

| Prueba | Número de ensayos | Resultado obtenido | Evidencia | Estado |
|---|---:|---|---|---|
| Alimentación y dosificación | Por registrar | Por registrar | Fotografía/video | Pendiente |
| Rotación de rodillos | Por registrar | Por registrar | Fotografía/video | Pendiente |
| Captura de imágenes | Por registrar | Por registrar | Imágenes obtenidas | Pendiente |
| Clasificación en Raspberry Pi | Por registrar | Por registrar | Registro de ejecución | Pendiente |
| Basculación | Por registrar | Por registrar | Fotografía/video | Pendiente |
| Ciclo integrado | Por registrar | Por registrar | Video del ciclo | Pendiente |

## 8. Evaluación del desempeño del clasificador

Para evaluar el modelo de clasificación se utilizará una matriz de confusión, considerando la categoría **defectuoso** como clase positiva.

| Real / Predicción | Defectuoso | Buen estado |
|---|---:|---:|
| Defectuoso | Verdadero positivo (VP) | Falso negativo (FN) |
| Buen estado | Falso positivo (FP) | Verdadero negativo (VN) |

A partir de estos valores se podrán calcular los indicadores:

**Exactitud (Accuracy):**

$$
Accuracy=\frac{VP+VN}{VP+VN+FP+FN}\times100
$$

**Precisión:**

$$
Precision=\frac{VP}{VP+FP}
$$

**Sensibilidad:**

$$
Sensibilidad=\frac{VP}{VP+FN}
$$

**Puntaje F1:**

$$
F1=2\cdot\frac{Precision\cdot Sensibilidad}{Precision+Sensibilidad}
$$

La sensibilidad es especialmente importante para identificar papas defectuosas, debido a que un falso negativo representa una papa defectuosa clasificada como apta.

Además de las métricas de clasificación, se deberá registrar el tiempo de inferencia en la Raspberry Pi, ya que el procesamiento debe completarse antes de que el mecanismo realice la descarga.

## 9. Limitaciones y riesgos técnicos

Durante la integración pueden presentarse dificultades relacionadas con el comportamiento mecánico, la alimentación eléctrica, la captura de imágenes y la coordinación del software.

| Riesgo identificado | Posible consecuencia | Medida de evaluación o prevención |
|---|---|---|
| Atasco en la tolva | Interrupción de la alimentación | Revisar geometría y apertura de compuertas |
| Ingreso de dos papas | Error de inspección | Verificar la dosificación individual |
| Deslizamiento en los rodillos | Inspección incompleta | Revisar separación, alineación y velocidad |
| Vibraciones mecánicas | Imágenes poco nítidas | Revisar fijaciones y estabilidad |
| Iluminación irregular | Clasificación inconsistente | Ajustar posición e intensidad de iluminación |
| Tiempo elevado de inferencia | Retraso en la descarga | Medir el procesamiento local |
| Corriente insuficiente | Reinicio o falla de componentes | Verificar las fuentes de alimentación |
| Error de sincronización | Descarga incorrecta | Implementar estados y condiciones de control |
| Desgaste de piezas PLA | Pérdida de ajuste o resistencia | Inspeccionar las piezas durante los ciclos |

La utilización de piezas impresas en PLA requiere considerar las condiciones de carga, temperatura y desgaste. Asimismo, las pruebas en laboratorio no permiten asegurar por sí solas el comportamiento del prototipo en condiciones reales de poscosecha.

## 10. Relación entre TRL 3 y TRL 4

La transición del TRL 3 al TRL 4 representa el paso de una prueba de concepto basada en diseños, simulaciones y pruebas computacionales preliminares hacia la integración y evaluación experimental de los componentes.

| Aspecto | TRL 3 | TRL 4 |
|---|---|---|
| Diseño mecánico | Modelo CAD, animación y simulación estructural del soporte | Ensamblaje físico y evaluación de los mecanismos |
| Fabricación | Preparación de archivos y parámetros de impresión 3D | Fabricación, inspección y montaje de piezas |
| Electrónica | Diseño de PCB y verificación DRC | Conexiones y accionamiento de componentes reales |
| Inteligencia artificial | Pruebas preliminares del modelo NCNN en Google Colab | Ejecución local en Raspberry Pi y evaluación con imágenes capturadas |
| Sensado | Selección del sensor TCRT5000 | Verificación de detección de presencia |
| Alimentación | Diseño del mecanismo de tolva y compuertas | Comprobación de dosificación individual |
| Inspección | Diseño de rodillos y sistema de visión | Pruebas de rotación y captura de imágenes |
| Descarga | Representación del mecanismo en el diseño | Comprobación física de la basculación |
| Integración | Desarrollo de funciones por separado | Coordinación de los subsistemas en laboratorio |

La evidencia obtenida durante las pruebas permitirá determinar qué funciones se encuentran operativas y cuáles requieren modificaciones antes de avanzar hacia una etapa de validación en condiciones más representativas.

## 11. Conclusiones

1. El TRL 4 representa una etapa de integración y validación experimental de los subsistemas mecánicos, electrónicos y computacionales de Kartoffelmachine, tomando como base los diseños y pruebas preliminares desarrollados durante el TRL 3.

2. La integración del sistema permitirá evaluar el funcionamiento de la tolva, las compuertas, los rodillos y el mecanismo de basculación, verificando que las operaciones mecánicas puedan ejecutarse de manera coordinada.

3. La ejecución local del modelo YOLOv8n-cls en formato NCNN permitirá determinar si la Raspberry Pi 4B cuenta con las condiciones necesarias para procesar las imágenes y generar una decisión dentro del ciclo de funcionamiento. **[Completar con los resultados experimentales.]**

4. Las pruebas de alimentación, captura de imágenes, clasificación y descarga permitirán identificar fallas de integración y establecer las modificaciones necesarias para mejorar el funcionamiento del prototipo. **[Completar con los resultados experimentales.]**

5. El nivel TRL 4 solo podrá considerarse alcanzado cuando los componentes y subsistemas integrados hayan sido validados en laboratorio y exista evidencia experimental suficiente que respalde el cumplimiento de los criterios de aceptación establecidos. Si las pruebas no se completan o los criterios no se cumplen, el avance deberá reportarse como parcial.

## 12. Trabajo pendiente y actividades posteriores

Para completar la validación propuesta se deberán realizar las siguientes actividades:

1. Finalizar la fabricación de las piezas mecánicas y verificar sus dimensiones.
2. Completar el ensamblaje de la estructura, la tolva, los rodillos y el mecanismo basculante.
3. Instalar los motores DC, los servomotores y los módulos de control.
4. Verificar las conexiones eléctricas y la estabilidad de la alimentación.
5. Configurar la Raspberry Pi y ejecutar el modelo NCNN localmente.
6. Comprobar el funcionamiento del sensor TCRT5000 y de la cámara.
7. Ejecutar las pruebas individuales y posteriormente los ciclos integrados.
8. Registrar los resultados, fallas, correcciones y evidencias experimentales.
9. Actualizar el diseño y el programa de control según los resultados obtenidos.

Una vez completada la validación en laboratorio, el proyecto podrá considerar las actividades correspondientes a niveles posteriores de madurez tecnológica, orientadas a evaluar el prototipo en condiciones más representativas de su aplicación.

## 13. Evidencias y anexos

Para respaldar el desarrollo del TRL 4 se deberán incorporar las siguientes evidencias:

| Anexo | Evidencia requerida |
|---|---|
| Anexo A | Fotografías de las piezas fabricadas mediante impresión 3D |
| Anexo B | Fotografías del ensamblaje mecánico |
| Anexo C | Fotografías del montaje electrónico y conexiones |
| Anexo D | Capturas de la Raspberry Pi ejecutando el modelo NCNN |
| Anexo E | Imágenes capturadas durante la inspección |
| Anexo F | Videos de las pruebas individuales de actuadores |
| Anexo G | Videos de la secuencia integrada de clasificación |
| Anexo H | Tablas de mediciones y resultados experimentales |

Las fotografías y videos deberán corresponder a las pruebas realmente realizadas por el equipo. Cada evidencia deberá incluir una descripción breve y, cuando sea posible, la fecha de ejecución.

---

## 14. Referencias bibliográficas (IEEE)

[1] NASA, “Technology Readiness Levels (TRLs),” *Earth Science Technology Office*. [En línea]. Disponible: https://esto.nasa.gov/trl/

[2] Equipo 10, “Kartoffelmachine — Revisión D: modelo tridimensional, animación y archivos de fabricación,” Proyecto Integrador 2026-II, Universidad Peruana Cayetano Heredia, 2026.

[3] Equipo 10, “Evaluación estructural del soporte C14 en SimScale, diseño de PCB en EasyEDA Pro y pruebas del clasificador NCNN,” Proyecto Integrador 2026-II, Universidad Peruana Cayetano Heredia, 2026.

[4] Raspberry Pi Ltd., “Raspberry Pi 4 Model B — Product Brief.” [En línea]. Disponible: https://datasheets.raspberrypi.com/rpi4/raspberry-pi-4-product-brief.pdf

[5] STMicroelectronics, “L298: Dual full-bridge driver,” hoja de datos DS0218, rev. 5, oct. 2023. [En línea]. Disponible: https://www.st.com/en/product/L298

[6] NXP Semiconductors, “PCA9685: 16-channel, 12-bit PWM Fm+ I²C-bus LED controller,” hoja de datos, rev. 4, abr. 2015. [En línea]. Disponible: https://www.nxp.com/products/PCA9685

[7] Vishay Semiconductors, “TCRT5000, TCRT5000L: Reflective optical sensor with transistor output,” hoja de datos, doc. n.º 83760. [En línea]. Disponible: https://www.vishay.com/en/product/83760/

[8] Ultralytics, “Image Classification,” *Ultralytics Documentation*. [En línea]. Disponible: https://docs.ultralytics.com/tasks/classify/

[9] Ultralytics, “Tencent NCNN Export,” *Ultralytics Documentation*. [En línea]. Disponible: https://docs.ultralytics.com/integrations/ncnn/

[10] Tencent, “NCNN: high-performance neural network inference framework,” repositorio GitHub. [En línea]. Disponible: https://github.com/Tencent/ncnn

[11] SimScale GmbH, “Static Analysis,” *SimScale Documentation*. [En línea]. Disponible: https://www.simscale.com/docs/analysis-types/static/

[12] EasyEDA, “Check DRC,” *EasyEDA Pro Documentation*. [En línea]. Disponible: https://prodocs.easyeda.com/en/pcb/design-check-drc/
