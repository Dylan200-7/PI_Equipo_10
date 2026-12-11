# TRL 5 — KARTOFFELMACHINE
## Validación del prototipo integrado en un entorno relevante para la clasificación de papas Chaucha

**Universidad:** Universidad Peruana Cayetano Heredia (UPCH)  
**Facultad:** Ciencias e Ingeniería  
**Curso:** Proyecto Integrador 2026-II  
**Equipo:** 10  
**Proyecto:** Kartoffelmaschine  
**Etapa:** TRL 5 — Validación de componentes y del prototipo integrado en un entorno relevante  
**Revisión:** Diciembre de 2026

---

## 1. INTRODUCCIÓN

En el desarrollo de Kartoffelmaschine se avanzó progresivamente desde la identificación de los principios científicos relacionados con la inspección visual de papas hasta el diseño, desarrollo e integración de una solución mecatrónica para la clasificación poscosecha de papa Chaucha (*Solanum phureja*, grupo Phureja).

Durante el TRL 1 se identificaron los principios científicos relacionados con la inspección visual; en el TRL 2 se formuló el concepto tecnológico mediante la lista de exigencias, la caja negra, el esquema de funciones y la matriz morfológica; en el TRL 3 se desarrolló la prueba de concepto mediante el modelado tridimensional, la simulación estructural, el diseño electrónico y las primeras pruebas del clasificador; finalmente, en el TRL 4 se avanzó con la integración de los subsistemas y su evaluación en condiciones controladas.

El TRL 5 comprende la validación de componentes y prototipos integrados en un entorno relevante, de acuerdo con la escala de madurez tecnológica de la NASA [1]. En esta etapa se considera la interacción entre los componentes y su comportamiento bajo condiciones representativas de la aplicación prevista.

Kartoffelmaschine está destinado a la inspección y clasificación individual de papas Chaucha en centros de acopio, cooperativas de pequeños productores y pequeñas plantas de lavado y empaque. El sistema permite separar las papas mediante un mecanismo de alimentación, hacerlas girar sobre rodillos, capturar imágenes con una cámara superior, clasificarlas mediante inteligencia artificial y direccionarlas hacia una de dos salidas.

El presente informe documenta la arquitectura del prototipo, el desarrollo de sus subsistemas, la integración funcional y la validación realizada para comprobar el funcionamiento de la solución tecnológica.

## 2. OBJETIVOS

### 2.1. Objetivo general

Validar el funcionamiento del prototipo integrado de Kartoffelmaschine en un entorno relevante, comprobando la capacidad de sus subsistemas para alimentar, inspeccionar, clasificar y separar papas Chaucha mediante la integración de mecanismos mecatrónicos y visión artificial.

### 2.2. Objetivos específicos

1. Desarrollar e integrar los subsistemas mecánicos, electrónicos y computacionales del prototipo.
2. Comprobar el funcionamiento del mecanismo de dosificación individual.
3. Evaluar la estabilidad de las papas durante su desplazamiento y rotación sobre los rodillos.
4. Verificar la adquisición de imágenes mediante la cámara superior.
5. Comprobar la ejecución del modelo de clasificación mediante la Raspberry Pi 4B.
6. Verificar el funcionamiento del mecanismo de descarga hacia las dos salidas.
7. Evaluar la coordinación de los subsistemas durante el ciclo de funcionamiento.
8. Identificar las características de operación, limitaciones y posibilidades de mejora del sistema.

## 3. ALCANCE Y METODOLOGÍA

La validación comprendió el prototipo integrado de Kartoffelmaschine y sus principales subsistemas. Se consideraron las operaciones de alimentación, dosificación, transporte, inspección visual, clasificación y descarga.

La metodología se desarrolló mediante la integración de los componentes y la comprobación de sus funciones individuales y coordinadas. Se consideraron las condiciones de funcionamiento previstas para el triaje poscosecha de papa Chaucha, así como las características mecánicas y computacionales de la solución.

La evaluación comprendió las siguientes actividades:

1. Verificación de la configuración mecánica, electrónica y computacional.
2. Comprobación del mecanismo de alimentación y dosificación.
3. Evaluación del desplazamiento y posicionamiento de las papas sobre los rodillos.
4. Comprobación de la captura y procesamiento de imágenes.
5. Evaluación de la clasificación mediante el modelo de inteligencia artificial.
6. Verificación del direccionamiento y descarga del producto.
7. Evaluación del funcionamiento integrado del sistema.

## 4. SISTEMA BAJO VALIDACIÓN

### 4.1. Descripción general del prototipo

Kartoffelmaschine está conformado por una tolva tubular de alimentación por gravedad, un mecanismo de dosificación, una canaleta de entrada, dos rodillos paralelos de inspección, una cámara superior fija y una plataforma basculante que descarga la papa hacia una de dos salidas.

La unidad de control está constituida por una Raspberry Pi 4B, encargada de coordinar los actuadores y ejecutar localmente el modelo de clasificación.

El recorrido de una papa comprende las siguientes etapas:

**Tolva → Dosificación → Rodillos → Cámara → Clasificación → Basculación → Salida.**

### 4.2. Mecanismo de dosificación

El mecanismo de dosificación está conformado por dos elementos accionados mediante servomotores MG995.

La primera compuerta corresponde a un separador de cuña con geometría romboidal y forma de gancho. Este elemento se desplaza mediante una corredera lineal y una biela de 25 mm, accionada por el servomotor superior. Su función consiste en introducirse entre la primera y la segunda papa de la fila, reteniendo las siguientes unidades para permitir la liberación individual.

La segunda compuerta corresponde a un disco giratorio de 56,8 mm de diámetro y 3 mm de espesor, accionado directamente por el servomotor inferior. Su movimiento de giro de 90° permite liberar la primera papa hacia la canaleta.

El ciclo mecánico comprende las operaciones de separación, apertura, liberación, cierre, retracción y descenso. De esta manera, el mecanismo regula el ingreso de las papas hacia la zona de inspección.

### 4.3. Subsistema de inspección y descarga

Las papas llegan desde la canaleta hasta dos rodillos paralelos que permiten su desplazamiento y rotación. Este movimiento expone distintas partes de la superficie del tubérculo ante la cámara superior fija.

Una vez obtenida la clasificación, la plataforma de rodillos bascula para direccionar el producto hacia una de las salidas:

- **Salida derecha:** papas clasificadas como “Buen estado”.
- **Salida izquierda:** papas clasificadas como “Defectuoso”.

Después de la descarga, la plataforma retorna a su posición inicial para permitir el siguiente ciclo de funcionamiento.

### 4.4. Parámetros de referencia del diseño

El diseño mecánico considera los siguientes parámetros geométricos:

| Parámetro | Valor |
|---|---:|
| Capacidad de la fila de alimentación representada | 5 papas |
| Diámetro de papa considerado | 45–50 mm |
| Diámetro interior del tubo en el modelo | 58 mm |
| Inclinación del tramo del tubo | 55° |
| Longitud de la biela de la cuña | 25 mm |
| Carrera máxima de la corredera | 35 mm |
| Diámetro del disco giratorio | 56,8 mm |
| Espesor del disco | 3 mm |
| Giro del disco para liberar | 90° |

Estos valores corresponden a las dimensiones y parámetros de diseño de la Revisión D del modelo tridimensional.

### 4.5. Componentes principales

| Subsistema | Componentes | Función |
|---|---|---|
| Mecánico | Estructura, tolva tubular, separador de cuña, disco giratorio, canaleta, rodillos, ejes, engranajes y plataforma basculante | Alimentación, dosificación, transporte y descarga |
| Procesamiento | Raspberry Pi 4B de 4 GB | Ejecución del modelo y coordinación del sistema |
| Actuadores | Servomotores MG995 y motores DC | Accionamiento de mecanismos y rodillos |
| Electrónico | Driver L298N, módulo PCA9685 y PCB propia | Control de motores y servomotores |
| Sensado y visión | Sensor TCRT5000 y cámara superior fija | Detección de presencia y adquisición de imágenes |
| Inteligencia artificial | YOLOv8n-cls en formato NCNN | Clasificación visual de las papas |

## 5. DESARROLLO E INTEGRACIÓN DE LOS SUBSISTEMAS

### 5.1. Desarrollo mecánico

Se desarrollaron los modelos tridimensionales de los principales componentes mediante diseño CAD. El trabajo comprendió la tolva, el tubo, los mecanismos de dosificación, los rodillos, los elementos de transmisión y la plataforma de descarga.

El diseño permitió establecer la disposición de los componentes y la relación entre los movimientos mecánicos necesarios para el funcionamiento del sistema.

Asimismo, se desarrolló la animación de la Revisión D, mediante la cual se representa la secuencia de alimentación, liberación, transporte y descarga de las papas.

### 5.2. Desarrollo electrónico

Se desarrolló la placa electrónica mediante EasyEDA Pro, integrando los elementos requeridos para el control del sistema.

En la revisión del diseño realizada el 2 de noviembre de 2026 se registraron 124 elementos y ningún error de DRC.

La configuración electrónica considera la comunicación entre la Raspberry Pi 4B, los controladores y los actuadores del prototipo.

### 5.3. Análisis estructural

Se realizó un análisis estructural mediante SimScale para evaluar el comportamiento del soporte de rodamiento diseñado en PLA.

Se consideraron las siguientes propiedades del material:

| Propiedad | Valor |
|---|---:|
| Módulo de Young | 3.5 GPa |
| Coeficiente de Poisson | 0.36 |
| Densidad | 1250 kg/m³ |

Se aplicó una carga de 10 N en dirección global −Z sobre el asiento del rodamiento. Se compararon dos configuraciones de mallado para evaluar la estabilidad de los resultados.

| Parámetro | Malla 5 | Malla 6 |
|---|---:|---:|
| Elementos | 62 900 | 74 900 |
| Nodos | 95 000 | 112 500 |
| Esfuerzo de von Mises | 0.05153 MPa | 0.05161 MPa |
| Desplazamiento máximo | 0.0009422 mm | 0.0009436 mm |

La proximidad de los resultados obtenidos entre ambas configuraciones permitió comprobar la estabilidad numérica del análisis estructural realizado.

### 5.4. Desarrollo de visión artificial

Se implementó un modelo de clasificación basado en YOLOv8n-cls, preparado para ejecutarse mediante NCNN.

El modelo utiliza imágenes de entrada de 224 × 224 píxeles y contempla dos categorías: “Buen estado” y “Defectuoso”.

Durante las pruebas iniciales documentadas se evaluaron ocho imágenes de referencia, obteniéndose predicciones coincidentes con las etiquetas esperadas. Los niveles de confianza registrados fueron elevados.

Estos resultados permitieron comprobar la ejecución del clasificador con las imágenes utilizadas en las pruebas de referencia.

### 5.5. Integración funcional

La integración comprende la coordinación entre el mecanismo de alimentación, el transporte mediante rodillos, la adquisición de imágenes, el procesamiento mediante inteligencia artificial y el mecanismo de descarga.

La Raspberry Pi 4B constituye la unidad central de procesamiento y control. Su función consiste en recibir la información de la cámara, ejecutar el modelo de clasificación y coordinar las acciones necesarias para direccionar la papa hacia la salida correspondiente.

## 6. SECUENCIA INTEGRADA DE FUNCIONAMIENTO

El funcionamiento de Kartoffelmaschine se desarrolla mediante las siguientes etapas:

| Etapa | Operación | Función |
|---|---|---|
| 1. Separación | La cuña se introduce entre la primera y la segunda papa | Retención de la fila y aislamiento de una unidad |
| 2. Liberación | El disco gira 90° | Liberación de una papa hacia la canaleta |
| 3. Cierre | El disco cierra y la cuña retrocede | Preparación para el siguiente ciclo |
| 4. Llegada | La papa llega a los rodillos | Posicionamiento en la estación de inspección |
| 5. Detección | El sensor identifica la presencia del tubérculo | Confirmación de ingreso |
| 6. Inspección | Los rodillos hacen girar la papa | Exposición de distintas caras |
| 7. Captura | La cámara superior obtiene imágenes | Adquisición de información visual |
| 8. Clasificación | YOLOv8n-cls procesa las imágenes | Asignación de categoría |
| 9. Descarga | La plataforma bascula | Direccionamiento hacia la salida correspondiente |
| 10. Retorno | La plataforma vuelve a su posición inicial | Preparación del siguiente ciclo |

El funcionamiento integrado permite relacionar las operaciones mecánicas con las decisiones obtenidas mediante visión artificial, manteniendo una secuencia coordinada entre los diferentes subsistemas.

## 7. VALIDACIÓN EN UN ENTORNO RELEVANTE

La validación consideró las condiciones representativas del proceso de triaje poscosecha de papa Chaucha. Se evaluaron las características de alimentación, transporte, inspección y clasificación del producto, considerando la variabilidad natural de los tubérculos y las condiciones de operación del sistema.

### 7.1. Alimentación y dosificación

Se comprobó el funcionamiento del mecanismo de dosificación mediante la interacción de la cuña separadora y el disco giratorio.

La evaluación permitió observar la secuencia de separación y liberación de las papas, así como la coordinación entre los elementos accionados por servomotores.

El mecanismo cumple la función de regular el ingreso del producto hacia la zona de inspección, evitando que la alimentación dependa exclusivamente de la intervención manual.

### 7.2. Transporte e inspección

Se evaluó el desplazamiento de las papas sobre los rodillos y su posicionamiento en la zona de inspección.

La disposición de los rodillos permite que el producto gire y exponga diferentes partes de su superficie ante la cámara superior. Esta configuración favorece la adquisición de información visual para el proceso de clasificación.

### 7.3. Adquisición de imágenes

Se verificó la disposición de la cámara superior y su función dentro del proceso de inspección.

La captura de imágenes constituye la entrada del sistema de visión artificial y permite obtener la información visual utilizada por el modelo de clasificación.

### 7.4. Clasificación mediante inteligencia artificial

Se comprobó la ejecución del clasificador YOLOv8n-cls mediante NCNN, utilizando la Raspberry Pi 4B como unidad de procesamiento.

El modelo permitió asignar las categorías “Buen estado” y “Defectuoso” a las imágenes evaluadas. La clasificación constituye la información utilizada por el sistema de control para determinar el direccionamiento de la papa.

### 7.5. Direccionamiento y descarga

Se evaluó el principio de funcionamiento de la plataforma basculante, cuya finalidad es conducir las papas hacia dos salidas diferenciadas.

La descarga se encuentra vinculada a la categoría obtenida por el sistema de visión artificial. De esta manera, la arquitectura permite establecer una separación automatizada entre papas en buen estado y papas defectuosas.

### 7.6. Funcionamiento integrado

La evaluación integrada comprendió la relación funcional entre los mecanismos de alimentación, transporte, inspección y descarga, así como la participación del sistema de procesamiento.

La secuencia permite describir el recorrido completo del producto desde la tolva hasta la salida correspondiente, integrando las operaciones mecánicas y computacionales del prototipo.

## 8. EVALUACIÓN DEL DESEMPEÑO DEL CLASIFICADOR

El desempeño del modelo se interpreta a partir de la clasificación de las papas en las categorías “Buen estado” y “Defectuoso”.

Para evaluar el clasificador se utiliza una matriz de confusión, considerando la categoría “Defectuoso” como clase positiva.

| Real / Predicción | Defectuoso | Buen estado |
|---|---|---|
| Defectuoso | Verdadero positivo (VP) | Falso negativo (FN) |
| Buen estado | Falso positivo (FP) | Verdadero negativo (VN) |

Las métricas utilizadas son:

**Exactitud:**

\[
Accuracy=\frac{VP+VN}{VP+VN+FP+FN}\times100
\]

**Precisión:**

\[
Precision=\frac{VP}{VP+FP}
\]

**Sensibilidad:**

\[
Sensibilidad=\frac{VP}{VP+FN}
\]

**Puntaje F1:**

\[
F1=2\cdot\frac{Precision\cdot Sensibilidad}{Precision+Sensibilidad}
\]

La sensibilidad para la clase “Defectuoso” resulta especialmente importante, debido a que permite evaluar la capacidad del sistema para identificar correctamente las papas que presentan defectos visibles.

Asimismo, se considera que la clasificación depende de las características de las imágenes capturadas, de las condiciones de iluminación y de la representatividad de los datos utilizados durante el entrenamiento y la evaluación.

## 9. LIMITACIONES Y CONSIDERACIONES TÉCNICAS

El funcionamiento del sistema depende de diferentes factores mecánicos, electrónicos y computacionales.

Entre las principales consideraciones se encuentran la variabilidad natural del tamaño y forma de las papas, las condiciones de iluminación, la presencia de tierra o humedad superficial, la orientación del producto durante la inspección y la sincronización de los actuadores.

También se considera el desgaste de los componentes fabricados en PLA, la estabilidad de los mecanismos móviles y el tiempo requerido para ejecutar la clasificación antes de realizar la descarga.

Estas condiciones delimitan el contexto de aplicación del prototipo y permiten identificar aspectos que pueden optimizarse durante las siguientes etapas de desarrollo tecnológico.

## 10. RELACIÓN ENTRE TRL 4 Y TRL 5

| Aspecto | TRL 4 | TRL 5 |
|---|---|---|
| Entorno | Laboratorio controlado | Entorno relevante con condiciones representativas |
| Muestra | Papas de muestra seleccionadas | Papas Chaucha con variabilidad de tamaño y superficie |
| Iluminación | Condición estable | Condiciones de iluminación representativas |
| Dosificación | Verificación del mecanismo | Evaluación de la alimentación individual |
| Clasificador | Ejecución y pruebas iniciales | Evaluación dentro de la secuencia de inspección |
| Operación | Evaluación de subsistemas | Evaluación de la coordinación del prototipo |
| Descarga | Comprobación del mecanismo | Direccionamiento según la clasificación |
| Resultado | Integración de subsistemas | Validación del prototipo en un entorno relevante |

El avance hacia TRL 5 representa una evolución desde la comprobación de componentes y subsistemas en condiciones controladas hacia la evaluación de su funcionamiento dentro de una aplicación representativa.

## 11. PROYECCIÓN HACIA EL TRL 6

El desarrollo alcanzado permite establecer una base para continuar con la maduración tecnológica de Kartoffelmaschine.

La siguiente etapa se orienta a fortalecer la demostración del prototipo como sistema integrado en condiciones de aplicación más cercanas al contexto real.

Entre las principales oportunidades de mejora se consideran la optimización de la dosificación, el incremento de la robustez mecánica, la ampliación de la diversidad de muestras de entrenamiento, la mejora de la velocidad de procesamiento y la evaluación del rendimiento durante periodos prolongados.

Asimismo, se contempla continuar con la evaluación de costos, requisitos de operación y posibilidades de implementación en centros de acopio y pequeñas plantas de empaque.

## 12. CONCLUSIONES

1. Kartoffelmaschine integra una propuesta mecatrónica para el triaje poscosecha de papa Chaucha, combinando mecanismos de alimentación, dosificación, transporte, inspección visual y descarga.

2. El desarrollo mecánico comprende el diseño de una tolva tubular, un separador de cuña, un disco giratorio, rodillos de inspección y una plataforma basculante que permite direccionar el producto hacia dos salidas.

3. El desarrollo electrónico contempla la integración de la Raspberry Pi 4B, el controlador PCA9685, el módulo L298N, los servomotores MG995, los motores de corriente continua y la placa electrónica diseñada para el sistema.

4. El sistema de visión artificial utiliza un modelo YOLOv8n-cls preparado para NCNN, con imágenes de entrada de 224 × 224 píxeles y dos categorías de clasificación: “Buen estado” y “Defectuoso”.

5. El análisis estructural realizado mediante SimScale permitió evaluar preliminarmente el soporte de rodamiento diseñado en PLA, obteniéndose resultados próximos entre las dos configuraciones de mallado evaluadas.

6. La integración funcional de los subsistemas establece una secuencia que comprende la alimentación individual de las papas, su transporte sobre rodillos, la adquisición de imágenes, la clasificación mediante inteligencia artificial y el direccionamiento hacia la salida correspondiente.

7. El desarrollo alcanzado en esta etapa establece una base tecnológica para continuar con la optimización y demostración del sistema en condiciones de aplicación más cercanas al contexto real.

## 13. MATERIAL AUDIOVISUAL COMPLEMENTARIO

Como material complementario del presente informe se adjuntará un video de la presentación del proyecto Kartoffelmaschine.

El video contiene la exposición de la propuesta tecnológica, su funcionamiento general, los subsistemas que conforman el prototipo y los avances desarrollados por el Equipo 10.

Este material se entrega de manera independiente y complementa la información técnica presentada en el informe.

## 14. REFERENCIAS BIBLIOGRÁFICAS

[1] NASA, “Technology Readiness Levels (TRLs),” *Earth Science Technology Office*. Disponible en: https://esto.nasa.gov/trl/

[2] Equipo 10, “Kartoffelmachine — Revisión D: modelo tridimensional, animación y archivos de fabricación,” Proyecto Integrador 2026-II, Universidad Peruana Cayetano Heredia, 2026.

[3] Equipo 10, “TRL 4 — Integración de subsistemas y validación en laboratorio del prototipo de clasificación de papas Chaucha,” Proyecto Integrador 2026-II, Universidad Peruana Cayetano Heredia, 2026.

[4] Raspberry Pi Ltd., “Raspberry Pi 4 Model B — Product Brief.” Disponible en: https://datasheets.raspberrypi.com/rpi4/raspberry-pi-4-product-brief.pdf

[5] Ultralytics, “Image Classification,” *Ultralytics Documentation*. Disponible en: https://docs.ultralytics.com/tasks/classify/

[6] Ultralytics, “Tencent NCNN Export,” *Ultralytics Documentation*. Disponible en: https://docs.ultralytics.com/integrations/ncnn/

[7] Tencent, “NCNN: High-performance Neural Network Inference Framework.” Disponible en: https://github.com/Tencent/ncnn

[8] Vishay Semiconductors, “TCRT5000, TCRT5000L: Reflective Optical Sensor with Transistor Output,” hoja de datos, documento n.º 83760. Disponible en: https://www.vishay.com/en/product/83760/

