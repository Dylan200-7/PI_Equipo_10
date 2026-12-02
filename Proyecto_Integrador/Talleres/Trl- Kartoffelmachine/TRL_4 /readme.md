# TRL 4 — KARTOFFELMACHINE

## Integración de subsistemas y validación experimental del prototipo de clasificación de papas Chaucha en entorno de laboratorio

**Universidad:** Universidad Peruana Cayetano Heredia (UPCH)  
**Facultad:** Ciencias e Ingeniería  
**Curso:** Proyecto Integrador 2026-II  
**Equipo:** 10  
**Proyecto:** Kartoffelmachine  
**Etapa:** TRL 4 — Validación de componentes y subsistemas integrados en laboratorio  
**Revisión del documento:** diciembre de 2026

---

## 1. Introducción

Durante las etapas anteriores del proyecto Kartoffelmachine se investigaron los fundamentos científicos de la clasificación visual de papas, se formuló una arquitectura tecnológica y se desarrollaron pruebas iniciales de sus principales subsistemas. Estos avances permitieron establecer una propuesta mecatrónica que integra alimentación individual, inspección mediante visión artificial y separación automática de papas según sus características externas.

En el TRL 1 se identificaron los principios científicos relacionados con la inspección visual, el procesamiento de imágenes y el aprendizaje automático. Posteriormente, en el TRL 2 se formuló el concepto tecnológico mediante una lista de exigencias, una caja negra, un esquema de funciones y una matriz morfológica. En el TRL 3 se avanzó hacia la prueba de concepto mediante el modelado tridimensional, la simulación estructural, el diseño electrónico y las primeras pruebas del clasificador de imágenes.

A partir de estos resultados, el TRL 4 se orienta a comprobar el comportamiento de los componentes y subsistemas cuando se integran físicamente en un entorno controlado de laboratorio. Esta etapa requiere verificar que los mecanismos de alimentación, inspección y descarga puedan operar junto con los elementos electrónicos y computacionales, siguiendo una secuencia de funcionamiento definida.

La integración representa un paso importante porque el funcionamiento individual de los componentes no garantiza que el sistema completo pueda operar correctamente. Por ejemplo, una clasificación correcta mediante inteligencia artificial debe estar acompañada de una comunicación adecuada con los actuadores, de modo que la papa sea descargada hacia la salida correspondiente.

De acuerdo con los niveles de madurez tecnológica de la NASA [1], el TRL 4 comprende la validación de componentes y sistemas integrados en laboratorio. En consecuencia, este documento establece los procedimientos experimentales, las condiciones de evaluación y los indicadores necesarios para determinar el funcionamiento de Kartoffelmachine. Los resultados cuantitativos deberán completarse con las mediciones obtenidas durante los ensayos físicos.

## 2. Objetivos

### 2.1. Objetivo general

Integrar y evaluar experimentalmente los principales subsistemas mecánicos, electrónicos y computacionales de Kartoffelmachine en un entorno de laboratorio, verificando su funcionamiento individual y coordinado como base para el desarrollo de un prototipo funcional de clasificación visual de papas Chaucha.

### 2.2. Objetivos específicos

1. Ensamblar los componentes mecánicos fabricados mediante impresión 3D y comprobar sus ajustes, uniones y condiciones de movimiento.
2. Verificar el funcionamiento de los mecanismos de alimentación, rotación de rodillos y basculación del conjunto de inspección.
3. Comprobar las conexiones eléctricas y la comunicación entre la Raspberry Pi 4B, los controladores y los actuadores.
4. Implementar la ejecución local del clasificador de imágenes en la Raspberry Pi mediante el formato NCNN.
5. Evaluar la detección de presencia, la captura de imágenes y las condiciones de iluminación durante la inspección.
6. Integrar los subsistemas para ejecutar una secuencia experimental de alimentación, inspección, clasificación y descarga.
7. Registrar los resultados de las pruebas e identificar las fallas y modificaciones necesarias para mejorar el prototipo.

## 3. Alcance y metodología

El TRL 4 comprende la integración experimental de los subsistemas que conforman Kartoffelmachine, tomando como referencia el diseño mecánico de la Revisión D y la arquitectura electrónica y computacional establecida en el TRL 3.

La evaluación se organiza en cinco áreas:

- Integración y comprobación mecánica.
- Integración electrónica y alimentación eléctrica.
- Implementación del sistema de visión artificial.
- Comunicación y coordinación de actuadores.
- Pruebas funcionales del sistema integrado.

Los ensayos deben realizarse en un entorno de laboratorio, con condiciones controladas y supervisión del equipo. Se utilizarán papas de muestra para comprobar el comportamiento del mecanismo y la correspondencia entre la decisión del clasificador y la descarga.

Es importante diferenciar entre las pruebas individuales de los componentes y las pruebas del sistema integrado. Un motor que gira correctamente de manera independiente no demuestra necesariamente que pueda accionar los rodillos cuando estos se encuentran instalados y sometidos a carga.

Asimismo, los resultados de clasificación obtenidos anteriormente en Google Colab se consideran antecedentes del TRL 3. Para esta etapa se busca comprobar la ejecución del modelo en la plataforma computacional prevista para el prototipo.

**Nota sobre el alcance experimental:** las pruebas descritas en este documento constituyen el procedimiento de validación. Los valores medidos, porcentajes de funcionamiento y resultados de integración deben incorporarse después de realizar los ensayos; no se consideran resultados demostrados por el simple hecho de establecer el procedimiento.

## 4. Integración del sistema mecánico

### 4.1. Ensamblaje de la estructura

La estructura mecánica de Kartoffelmachine se basa en el modelo tridimensional desarrollado en FreeCAD durante el TRL 3. Para esta etapa se contempla el ensamblaje de los componentes fabricados mediante impresión 3D utilizando filamento PLA.

El conjunto comprende:

- Estructura y elementos de soporte.
- Tolva tubular de alimentación.
- Compuertas de dosificación.
- Dos rodillos paralelos de inspección.
- Ejes y elementos de transmisión.
- Engranajes y acoplamientos.
- Soportes de rodamientos.
- Mecanismo de basculación.
- Elementos de sujeción para los motores.

El ensamblaje permitirá comprobar las dimensiones reales de las piezas, la compatibilidad entre uniones y la estabilidad de los elementos de soporte.

**Figura 1.** Vista general del ensamblaje mecánico de Kartoffelmachine.  
*[Insertar fotografía del prototipo físico ensamblado.]*

**Figura 2.** Detalle de los rodillos, engranajes y soportes de transmisión.  
*[Insertar fotografía del mecanismo de inspección.]*

### 4.2. Evaluación del mecanismo de alimentación

El sistema de alimentación está compuesto por una tolva tubular inclinada y dos compuertas consecutivas accionadas mediante servomotores.

La primera compuerta permite el ingreso de una papa hacia una zona intermedia, mientras que la segunda controla su liberación hacia los rodillos de inspección.

Durante las pruebas se deberá comprobar:

1. La apertura y cierre independiente de ambas compuertas.
2. La ausencia de interferencias entre los servomotores y la estructura.
3. El desplazamiento de una papa a través de la tolva.
4. La capacidad de liberar una sola papa por ciclo.
5. La ausencia de atascos durante la alimentación.

**Figura 3.** Ensamblaje de la tolva tubular y las compuertas de dosificación.  
*[Insertar fotografía del mecanismo físico.]*

Para registrar el comportamiento del mecanismo se utilizará la siguiente tabla:

| Parámetro | Resultado experimental |
|---|---|
| Número de compuertas | 2 |
| Número de servomotores | 2 |
| Apertura de la primera compuerta | Por registrar |
| Apertura de la segunda compuerta | Por registrar |
| Papas liberadas por ciclo | Por registrar |
| Presencia de atascos | Por registrar |
| Funcionamiento del mecanismo | Por evaluar |

### 4.3. Evaluación del mecanismo de rodillos

La estación de inspección utiliza dos rodillos paralelos que permiten sostener y hacer girar la papa durante la adquisición de imágenes.

El movimiento se transmite mediante un motorreductor DC y un sistema de engranajes. La finalidad es exponer diferentes partes de la superficie del tubérculo sin desplazarlo fuera de la zona de captura.

Las pruebas deberán considerar:

- Giro individual de los rodillos.
- Transmisión del movimiento mediante los engranajes.
- Estabilidad de los ejes y rodamientos.
- Continuidad de la rotación.
- Deslizamiento de la papa sobre los rodillos.
- Capacidad de mantener el tubérculo dentro de la zona de inspección.

**Figura 4.** Estación de inspección mediante dos rodillos paralelos.  
*[Insertar fotografía del conjunto ensamblado.]*

Los parámetros experimentales se registrarán de la siguiente manera:

| Parámetro | Resultado |
|---|---|
| Motor de accionamiento | Motor DC 1 |
| Número de rodillos | 2 |
| Velocidad de giro | Por medir |
| Estabilidad de rotación | Por evaluar |
| Deslizamiento del tubérculo | Por evaluar |
| Interferencias mecánicas | Por evaluar |

### 4.4. Evaluación del mecanismo de basculación

El mecanismo de descarga utiliza un segundo motorreductor DC para inclinar el conjunto de inspección hacia una de las dos salidas.

Esta disposición permite que los rodillos participen tanto en la inspección como en la separación de las papas.

Las pruebas deberán comprobar:

1. El movimiento de inclinación hacia ambos lados.
2. La estabilidad del conjunto durante el desplazamiento.
3. La descarga completa del tubérculo.
4. El retorno del mecanismo a su posición inicial.
5. La ausencia de interferencias entre los soportes, acoplamientos y estructura.

**Figura 5.** Mecanismo de basculación del conjunto de inspección.  
*[Insertar fotografía del sistema físico.]*

| Parámetro | Resultado |
|---|---|
| Motor utilizado | Motor DC 2 |
| Movimiento hacia la primera salida | Por evaluar |
| Movimiento hacia la segunda salida | Por evaluar |
| Retorno a posición inicial | Por evaluar |
| Descarga completa de la papa | Por evaluar |
| Estabilidad mecánica | Por evaluar |

## 5. Integración electrónica y sistema de control

### 5.1. Arquitectura electrónica

El sistema electrónico de Kartoffelmachine utiliza una Raspberry Pi 4 Model B de 4 GB como unidad principal de procesamiento y coordinación.

La arquitectura contempla dos módulos de control externos: el L298N para los motores DC y el PCA9685 para los servomotores.

Los componentes principales son:

| Componente | Función dentro del sistema |
|---|---|
| Raspberry Pi 4B (4 GB) | Procesamiento de imágenes y coordinación del funcionamiento. |
| Driver L298N | Control de los motores DC. |
| Controlador PCA9685 | Generación de señales para los servomotores. |
| Sensor TCRT5000 | Detección de presencia de la papa. |
| Cámara | Captura de imágenes del tubérculo. |
| Iluminación LED | Estabilización de las condiciones de captura. |
| Motor DC 1 | Accionamiento de los rodillos. |
| Motor DC 2 | Accionamiento del mecanismo de basculación. |
| Servomotor 1 | Control de la primera compuerta. |
| Servomotor 2 | Control de la segunda compuerta. |
| Botones START y STOP | Control de inicio y detención. |

**Figura 6.** Arquitectura electrónica integrada de Kartoffelmachine.  
*[Insertar esquema actualizado de conexiones eléctricas.]*

### 5.2. Verificación de las conexiones eléctricas

Antes de ejecutar las pruebas de movimiento se deberá verificar la continuidad de las conexiones, la polaridad de alimentación y la compatibilidad de las señales eléctricas.

La Raspberry Pi trabaja con señales GPIO de 3,3 V, por lo que sus entradas y salidas deben protegerse frente a tensiones superiores a las admitidas.

Se deberá comprobar especialmente:

- La alimentación de la Raspberry Pi.
- La alimentación de los motores DC.
- La alimentación independiente o regulada de los servomotores, según sus especificaciones.
- Las conexiones de control del L298N.
- La comunicación I2C con el PCA9685.
- Las conexiones de tierra común cuando corresponda.
- La ausencia de cortocircuitos y conexiones incorrectas.

La línea de 12 V destinada a los motores no debe conectarse directamente a la Raspberry Pi.

| Verificación | Resultado |
|---|---|
| Continuidad eléctrica | Por registrar |
| Polaridad de alimentación | Por verificar |
| Tensión de alimentación de Raspberry Pi | Por medir |
| Tensión de alimentación de motores | Por medir |
| Tensión de alimentación de servos | Por medir |
| Comunicación Raspberry Pi–PCA9685 | Por verificar |
| Control Raspberry Pi–L298N | Por verificar |

### 5.3. Pruebas de los motores DC

Se realizarán pruebas individuales de los dos motores DC antes de incorporarlos a la secuencia automática.

El primer motor deberá accionar los rodillos y permitir la rotación de la papa. El segundo deberá producir el movimiento de basculación del conjunto.

Se registrarán los siguientes parámetros:

- Sentido de giro.
- Velocidad de funcionamiento.
- Consumo de corriente.
- Respuesta ante las órdenes de control.
- Estabilidad durante el funcionamiento.
- Temperatura de los motores durante los ensayos.

**Figura 7.** Prueba de accionamiento de los motores DC mediante el módulo L298N.  
*[Insertar fotografía del ensayo.]*

### 5.4. Pruebas de los servomotores

Los dos servomotores serán evaluados mediante el controlador PCA9685.

Se comprobará que puedan alcanzar las posiciones necesarias para abrir y cerrar las compuertas de la tolva.

Las pruebas deberán permitir determinar los ángulos de operación adecuados y verificar que los movimientos no generen interferencias mecánicas.

| Servomotor | Función | Posición de apertura | Posición de cierre |
|---|---|---|---|
| Servo 1 | Primera compuerta | Por determinar | Por determinar |
| Servo 2 | Segunda compuerta | Por determinar | Por determinar |

**Figura 8.** Prueba de control de los servomotores mediante PCA9685.  
*[Insertar fotografía del ensayo.]*

### 5.5. Verificación de los controles de operación

Se comprobará el funcionamiento de los botones START y STOP.

El botón START deberá permitir iniciar la secuencia de trabajo cuando el sistema se encuentre en condiciones adecuadas. El botón STOP deberá permitir detener el proceso y evitar que continúe una secuencia de accionamiento no deseada.

También se evaluará el indicador luminoso previsto para comunicar el estado de funcionamiento.

## 6. Integración del sistema de visión artificial

### 6.1. Configuración del entorno computacional

En el TRL 3 se comprobó la ejecución del modelo YOLOv8n-cls exportado a NCNN mediante Google Colab.

Para el TRL 4 se contempla trasladar esta ejecución a la Raspberry Pi 4B de 4 GB, que constituye la unidad de procesamiento seleccionada para el prototipo.

La implementación local deberá incluir:

- Configuración del sistema operativo.
- Instalación de las dependencias necesarias.
- Preparación del entorno de ejecución NCNN.
- Copia y comprobación de los archivos del modelo.
- Configuración de la cámara.
- Implementación del programa de clasificación.

La comprobación permitirá determinar si la Raspberry Pi dispone de recursos suficientes para ejecutar el modelo durante el funcionamiento del prototipo.

**Figura 9.** Configuración del entorno de ejecución del modelo NCNN en Raspberry Pi.  
*[Insertar captura del entorno configurado.]*

### 6.2. Integración de la cámara y la iluminación

La cámara deberá instalarse en una posición que permita observar la superficie de la papa mientras gira sobre los rodillos.

Se utilizará iluminación LED para reducir las variaciones de exposición y mejorar la uniformidad de las imágenes.

Durante los ensayos se revisarán:

1. La detección de la papa dentro del campo de visión.
2. El enfoque y la nitidez de las imágenes.
3. La estabilidad de la iluminación.
4. La presencia de sombras y reflejos.
5. La capacidad de capturar diferentes vistas durante la rotación.

**Figura 10.** Disposición de la cámara y la iluminación LED en la estación de inspección.  
*[Insertar fotografía del montaje óptico.]*

### 6.3. Pruebas del sensor TCRT5000

El sensor TCRT5000 se contempla como elemento de detección de presencia del tubérculo en la zona de inspección.

Se deberá comprobar que su señal cambie de manera consistente cuando una papa ingrese en la región de detección.

Los ensayos considerarán diferentes posiciones del tubérculo y condiciones de iluminación para identificar posibles limitaciones de detección.

| Prueba | Resultado |
|---|---|
| Detección sin papa | Por registrar |
| Detección con papa | Por registrar |
| Respuesta ante diferentes posiciones | Por evaluar |
| Estabilidad de la señal | Por evaluar |
| Comunicación con Raspberry Pi | Por verificar |

### 6.4. Ejecución local del clasificador NCNN

El modelo YOLOv8n-cls utiliza dos categorías operativas:

- **Buen estado:** papa que cumple los criterios visuales de aceptación definidos para el conjunto de datos.
- **Defectuoso:** papa que presenta alguna de las alteraciones externas consideradas para el rechazo.

El modelo trabaja con imágenes de 224 × 224 píxeles y genera una predicción acompañada de puntuaciones de confianza.

La prueba en Raspberry Pi deberá permitir registrar:

- Carga correcta del modelo.
- Tiempo de inferencia por imagen.
- Categoría predicha.
- Confianza de la predicción.
- Uso de memoria.
- Estabilidad de ejecución.

**Figura 11.** Resultado de ejecución del clasificador NCNN en Raspberry Pi.  
*[Insertar captura de una predicción obtenida localmente.]*

Se debe diferenciar la confianza proporcionada por el modelo de la exactitud real de clasificación. Para determinar esta última se necesitará comparar las predicciones con etiquetas de referencia previamente establecidas.

## 7. Integración de los subsistemas

### 7.1. Secuencia general de funcionamiento

Una vez verificados los componentes individuales, se deberá integrar la alimentación, la inspección visual, el procesamiento computacional y la descarga.

La secuencia de operación propuesta es la siguiente:

| Etapa | Operación | Elementos involucrados |
|---|---|---|
| 1. Inicio | Activación mediante START y comprobación del estado inicial. | Raspberry Pi y botones. |
| 2. Dosificación | Ingreso de una papa a la zona intermedia. | Tolva y servomotor 1. |
| 3. Liberación | Descarga de la papa sobre los rodillos. | Servomotor 2. |
| 4. Detección | Confirmación de presencia del tubérculo. | TCRT5000. |
| 5. Inspección | Rotación de la papa y captura de diferentes vistas. | Rodillos, motor DC 1, cámara e iluminación. |
| 6. Procesamiento | Análisis de imágenes y determinación de la categoría. | Raspberry Pi y modelo NCNN. |
| 7. Decisión | Selección de la salida correspondiente. | Programa de control. |
| 8. Descarga | Inclinación del conjunto hacia la salida seleccionada. | Motor DC 2. |
| 9. Retorno | Recuperación de la posición inicial. | Motor DC 2 y mecanismo basculante. |
| 10. Repetición | Preparación para el siguiente ciclo. | Sistema completo. |

**Figura 12.** Diagrama de flujo de la secuencia integrada de Kartoffelmachine.  
*[Insertar diagrama actualizado del programa de control.]*

### 7.2. Coordinación entre procesamiento y accionamiento

Uno de los aspectos más importantes de la integración es la correspondencia entre la decisión del clasificador y el movimiento del mecanismo de descarga.

La Raspberry Pi deberá recibir la información de la cámara, ejecutar la clasificación y conservar el resultado asociado con la papa que se encuentra en la estación de inspección.

Después de obtener la decisión, el programa enviará la orden correspondiente al controlador del motor de basculación.

La coordinación deberá impedir que el mecanismo descargue una papa antes de finalizar el análisis de sus imágenes.

Asimismo, el sistema deberá evitar el ingreso de una nueva papa mientras el mecanismo de inspección se encuentre inclinado o realizando el retorno a su posición inicial.

### 7.3. Estados del sistema

Para organizar el programa de control se propone utilizar los siguientes estados:

| Estado | Descripción |
|---|---|
| Reposo | El equipo espera la orden de inicio. |
| Alimentación | Las compuertas permiten el ingreso de una papa. |
| Detección | Se comprueba la presencia del tubérculo. |
| Inspección | Los rodillos hacen girar la papa y se capturan imágenes. |
| Clasificación | El modelo procesa las imágenes y genera una decisión. |
| Descarga aceptada | El conjunto bascula hacia la salida de papas aceptadas. |
| Descarga rechazada | El conjunto bascula hacia la salida de papas rechazadas. |
| Retorno | El mecanismo recupera su posición inicial. |
| Detención | El sistema interrumpe la secuencia de operación. |

Esta organización permitirá identificar errores durante la ejecución y evitar órdenes incompatibles entre los actuadores.

## 8. Protocolo de pruebas experimentales

### 8.1. Condiciones generales

Las pruebas se realizarán en un ambiente de laboratorio, con el prototipo supervisado y utilizando papas de muestra.

Antes de cada ensayo se deberá verificar:

- La correcta sujeción de los componentes mecánicos.
- La ausencia de conexiones eléctricas expuestas.
- La estabilidad de la alimentación.
- La libertad de movimiento de los mecanismos.
- La correcta inicialización de la Raspberry Pi.
- La disponibilidad del modelo de clasificación.

Las pruebas deberán documentarse mediante fotografías, videos y tablas de resultados.

### 8.2. Prueba de alimentación individual

**Objetivo:** comprobar que el mecanismo de dosificación permita liberar una sola papa por ciclo.

**Procedimiento:**

1. Colocar varias papas en la tolva.
2. Activar el mecanismo de alimentación.
3. Registrar el movimiento de la primera compuerta.
4. Comprobar el ingreso de una papa a la zona intermedia.
5. Activar la segunda compuerta.
6. Registrar la caída del tubérculo hacia los rodillos.
7. Repetir el procedimiento con diferentes muestras.

**Indicadores:**

- Número de ciclos realizados.
- Número de papas liberadas correctamente.
- Casos de doble alimentación.
- Casos de atasco.

La proporción de ciclos con alimentación correcta podrá calcularse mediante:

\[
P_a=\frac{N_a}{N_t}\times100
\]

Donde:

- \(P_a\): porcentaje de alimentación correcta.
- \(N_a\): número de ciclos con alimentación correcta.
- \(N_t\): número total de ciclos realizados.

### 8.3. Prueba de rotación e inspección

**Objetivo:** comprobar que los rodillos permitan hacer girar el tubérculo de manera estable.

**Procedimiento:**

1. Colocar una papa sobre los dos rodillos.
2. Activar el motor DC encargado de la rotación.
3. Observar el desplazamiento angular del tubérculo.
4. Comprobar que permanezca dentro de la zona de inspección.
5. Capturar imágenes durante el movimiento.
6. Registrar los casos de deslizamiento o pérdida de estabilidad.

**Indicadores:**

- Continuidad de la rotación.
- Estabilidad del tubérculo.
- Calidad de las imágenes.
- Presencia de deslizamiento.
- Tiempo necesario para completar la inspección.

### 8.4. Prueba de clasificación computacional

**Objetivo:** evaluar la ejecución del modelo de clasificación con imágenes capturadas durante las pruebas.

**Procedimiento:**

1. Preparar un conjunto de papas con etiquetas de referencia.
2. Capturar imágenes mediante la cámara instalada.
3. Procesar las fotografías utilizando el modelo NCNN.
4. Registrar la categoría predicha.
5. Comparar la predicción con la etiqueta de referencia.
6. Identificar los errores de clasificación.

Se podrá construir una matriz de confusión:

| Clasificación real / Predicción | Buen estado | Defectuoso |
|---|---:|---:|
| Buen estado | Verdaderos positivos de la clase | Falsos negativos de la clase |
| Defectuoso | Falsos positivos de la clase | Verdaderos positivos de la clase |

Para evitar ambigüedades, los resultados también deberán analizarse mediante métricas específicas para cada categoría, como precisión, sensibilidad y F1-score.

La exactitud global se calculará mediante:

\[
Accuracy=\frac{N_{\text{aciertos}}}{N_{\text{muestras}}}\times100
\]

Los resultados deberán calcularse con muestras identificadas y etiquetas de referencia, evitando utilizar las mismas imágenes de entrenamiento como única evidencia de validación.

### 8.5. Prueba de descarga por basculación

**Objetivo:** verificar que el conjunto de rodillos permita descargar la papa hacia la salida seleccionada.

**Procedimiento:**

1. Colocar una papa en la estación de inspección.
2. Generar una decisión de clasificación.
3. Enviar la orden correspondiente al motor de basculación.
4. Registrar la inclinación del conjunto.
5. Comprobar la descarga completa.
6. Verificar el retorno a la posición inicial.

Se deberá repetir la prueba para ambas salidas.

### 8.6. Prueba del ciclo integrado

**Objetivo:** comprobar que los subsistemas puedan ejecutar de manera coordinada la secuencia completa.

**Procedimiento:**

1. Activar el sistema mediante START.
2. Alimentar una papa mediante las dos compuertas.
3. Detectar su presencia en los rodillos.
4. Activar la rotación.
5. Capturar las imágenes necesarias.
6. Ejecutar el modelo de clasificación.
7. Determinar la salida correspondiente.
8. Accionar el mecanismo de basculación.
9. Comprobar la descarga y el retorno.
10. Registrar el resultado del ciclo.

El ensayo permitirá identificar fallas relacionadas con la sincronización, los tiempos de respuesta y la comunicación entre los subsistemas.

| Indicador | Resultado |
|---|---|
| Ciclos totales ejecutados | Por registrar |
| Ciclos completados correctamente | Por registrar |
| Errores de alimentación | Por registrar |
| Errores de clasificación | Por registrar |
| Errores de descarga | Por registrar |
| Tiempo promedio por ciclo | Por medir |
| Interrupciones del sistema | Por registrar |

## 9. Evaluación de resultados y criterios de aceptación

La evaluación del TRL 4 deberá considerar tanto el funcionamiento individual de los componentes como la respuesta del sistema integrado.

Se propone utilizar los siguientes criterios para determinar si las pruebas se completaron satisfactoriamente:

| Subsistema | Criterio de evaluación | Evidencia requerida |
|---|---|---|
| Alimentación | Liberación individual de papas sin atascos durante los ensayos. | Videos y registro de ciclos. |
| Rodillos | Rotación continua y estabilidad del tubérculo. | Videos y mediciones de velocidad. |
| Basculación | Descarga hacia ambas salidas y retorno del mecanismo. | Videos de funcionamiento. |
| Electrónica | Comunicación y accionamiento sin conexiones incorrectas. | Mediciones eléctricas y pruebas funcionales. |
| Cámara e iluminación | Captura de imágenes enfocadas y utilizables. | Fotografías de las pruebas. |
| Sensor TCRT5000 | Detección consistente de presencia. | Registro de señales. |
| Clasificador NCNN | Ejecución local y generación de predicciones. | Capturas, registros y tiempos de inferencia. |
| Sistema integrado | Ejecución coordinada de un ciclo de clasificación. | Registro audiovisual y tabla de resultados. |

Los criterios son propuestas de evaluación y deberán ajustarse a las condiciones reales del prototipo. No representan resultados ya obtenidos.

## 10. Seguridad y consideraciones experimentales

Durante las pruebas se deberán considerar las condiciones de seguridad asociadas con el movimiento de motores, engranajes y mecanismos de basculación.

Las principales precauciones serán:

1. Evitar el contacto directo con engranajes y ejes en movimiento.
2. Desconectar la alimentación antes de modificar las conexiones eléctricas.
3. Verificar la polaridad y los niveles de tensión antes de energizar los módulos.
4. Evitar sobrecargar los servomotores y motores DC.
5. Supervisar la temperatura de los componentes durante los ensayos.
6. Mantener despejada la trayectoria de movimiento del mecanismo basculante.
7. Utilizar el botón STOP ante comportamientos inesperados.
8. Evitar que las manos ingresen en las zonas de atrapamiento durante el funcionamiento.

También se deberá considerar que el PLA puede presentar deformaciones o fallas ante esfuerzos excesivos, temperaturas elevadas o uniones sometidas a cargas repetitivas.

Las pruebas deberán realizarse con supervisión y sin introducir condiciones de operación que superen las capacidades conocidas de los componentes.

## 11. Resultados esperados y evidencias de validación

La integración experimental de Kartoffelmachine permitirá obtener evidencias sobre el comportamiento de los subsistemas en condiciones controladas.

Los principales resultados que se busca documentar son:

1. Ensamblaje físico de la estructura y los mecanismos fabricados mediante impresión 3D.
2. Funcionamiento de las dos compuertas de alimentación.
3. Rotación de la papa sobre los dos rodillos de inspección.
4. Movimiento de basculación y descarga hacia ambas salidas.
5. Accionamiento de los motores DC y servomotores mediante sus respectivos controladores.
6. Detección de presencia mediante el sensor TCRT5000.
7. Captura de imágenes mediante la cámara y la iluminación LED.
8. Ejecución local del modelo NCNN en la Raspberry Pi 4B.
9. Correspondencia entre las predicciones y las órdenes de descarga.
10. Ejecución coordinada de ciclos experimentales de clasificación.

Para respaldar estos resultados se deberá conservar:

- Fotografías del ensamblaje.
- Videos de los mecanismos en funcionamiento.
- Capturas de la ejecución del programa.
- Mediciones de tensión y corriente.
- Registros de velocidad y tiempos de operación.
- Resultados de clasificación.
- Tabla de incidencias y modificaciones realizadas.

## 12. Limitaciones y actividades pendientes

Aunque la integración en laboratorio permitirá avanzar hacia una validación más completa, existirán aspectos que deberán seguir evaluándose.

### 12.1. Limitaciones mecánicas

El comportamiento de las piezas impresas dependerá de sus dimensiones reales, tolerancias, orientación de impresión y porcentaje de relleno. También será necesario estudiar el desgaste de las uniones y la estabilidad del sistema después de varios ciclos.

### 12.2. Limitaciones electrónicas

La operación simultánea de los motores y servomotores puede producir variaciones en el consumo eléctrico. Por ello, será necesario comprobar que las fuentes de alimentación puedan suministrar la corriente requerida sin afectar la estabilidad de la Raspberry Pi.

### 12.3. Limitaciones computacionales

La ejecución local del modelo NCNN deberá evaluarse considerando el tiempo de inferencia, la memoria disponible y la estabilidad del procesamiento. Las condiciones reales de captura pueden producir imágenes diferentes de las utilizadas durante las pruebas iniciales en Google Colab.

### 12.4. Limitaciones de clasificación

El modelo reconoce dos categorías de apariencia externa. Sin embargo, su desempeño dependerá de la diversidad de las muestras, los criterios de etiquetado, la iluminación y las condiciones de captura.

Las predicciones no permiten determinar defectos internos ni garantizar la inocuidad de las papas.

### 12.5. Limitaciones de integración

La coordinación entre alimentación, captura, clasificación y descarga puede generar errores de sincronización. Será necesario comprobar que cada orden corresponda a la papa que se encuentra en la estación de inspección.

La validación en laboratorio tampoco equivale a demostrar un funcionamiento continuo bajo condiciones reales de procesamiento poscosecha.

## 13. Relación entre TRL 3 y TRL 4

El avance hacia TRL 4 representa la transición desde la comprobación analítica y experimental de funciones individuales hacia la integración de los componentes en un sistema físico.

| Aspecto | TRL 3 | TRL 4 |
|---|---|---|
| Diseño mecánico | Modelo CAD y animación del funcionamiento. | Ensamblaje y comprobación de mecanismos físicos. |
| Estructura | Simulación estática del soporte. | Evaluación experimental de soportes y uniones. |
| Electrónica | Esquemático, PCB y verificación DRC. | Comprobación de conexiones y accionamiento de componentes. |
| Inteligencia artificial | Pruebas del modelo NCNN en Google Colab. | Ejecución local y evaluación con imágenes capturadas por el sistema. |
| Alimentación | Diseño de tolva y compuertas. | Pruebas físicas de dosificación. |
| Inspección | Diseño de rodillos y cámara. | Pruebas de rotación y adquisición de imágenes. |
| Clasificación física | Descarga representada mediante animación CAD. | Pruebas de descarga mediante basculación. |
| Integración | Funciones desarrolladas por separado. | Validación de subsistemas integrados en laboratorio. |

La diferencia fundamental es que el TRL 3 permitió demostrar determinadas funciones mediante simulaciones y pruebas parciales, mientras que el TRL 4 busca comprobar experimentalmente su comportamiento conjunto.

## 14. Conclusiones

1. El TRL 4 representa una etapa de integración experimental para Kartoffelmachine, en la que se busca comprobar el funcionamiento coordinado de los subsistemas mecánicos, electrónicos y computacionales desarrollados durante las etapas anteriores.

2. El ensamblaje de las piezas fabricadas mediante impresión 3D permitirá evaluar las dimensiones, uniones, soportes y condiciones de movimiento que fueron definidas previamente en el modelo CAD.

3. Las pruebas de los motores DC y servomotores permitirán verificar el accionamiento de los rodillos, la basculación del conjunto y la dosificación individual de las papas.

4. La integración de la Raspberry Pi 4B, la cámara, el sensor TCRT5000 y los controladores L298N y PCA9685 permitirá comprobar la comunicación entre los elementos de adquisición, procesamiento y actuación.

5. La ejecución local del modelo YOLOv8n-cls en formato NCNN permitirá evaluar su funcionamiento en la plataforma computacional seleccionada para el prototipo, considerando los tiempos de inferencia y la estabilidad de ejecución.

6. Las pruebas del sistema integrado permitirán determinar si existe correspondencia entre la detección de presencia, la captura de imágenes, la decisión del clasificador y la descarga hacia la salida correspondiente.

7. La validación en laboratorio permitirá identificar limitaciones mecánicas, eléctricas y computacionales que deberán corregirse antes de evaluar el prototipo en condiciones de operación más cercanas a las reales.

En conjunto, el TRL 4 busca establecer evidencia experimental de que los principales componentes de Kartoffelmachine pueden integrarse y operar de manera coordinada bajo condiciones controladas. La finalización de esta etapa dependerá de la ejecución satisfactoria de los ensayos y de la documentación de sus resultados, constituyendo la base para avanzar hacia pruebas posteriores del prototipo en condiciones de funcionamiento más representativas.

---

## 15. Referencias bibliográficas (IEEE)

[1] NASA, “Technology Readiness Levels (TRLs),” *Earth Science Technology Office*. [En línea]. Disponible: https://esto.nasa.gov/trl/

[2] SimScale GmbH, “Static Analysis,” *SimScale Documentation*. [En línea]. Disponible: https://www.simscale.com/docs/analysis-types/static/

[3] Ultralytics, “Image Classification,” *Ultralytics Documentation*. [En línea]. Disponible: https://docs.ultralytics.com/tasks/classify/

[4] Ultralytics, “NCNN Export,” *Ultralytics Documentation*. [En línea]. Disponible: https://docs.ultralytics.com/integrations/ncnn/

[5] Raspberry Pi Ltd., “Raspberry Pi 4 Model B — Product Brief.” [En línea]. Disponible: https://datasheets.raspberrypi.com/rpi4/raspberry-pi-4-product-brief.pdf

[6] EasyEDA, “Design Rule Check (DRC),” *EasyEDA Documentation*. [En línea]. Disponible: https://docs.easyeda.com/

[7] Equipo 10, “Kartoffelmachine — Revisión D: modelo tridimensional, animación y archivos de fabricación,” Proyecto Integrador, Universidad Peruana Cayetano Heredia, 2026.

[8] Equipo 10, “Evaluación estructural del soporte C14 en SimScale, diseño de PCB en EasyEDA Pro y pruebas del clasificador NCNN,” Proyecto Integrador, Universidad Peruana Cayetano Heredia, 2026.

[9] Equipo 10, “TRL 1 — Identificación y documentación de los principios científicos y tecnológicos de Kartoffelmachine,” Proyecto Integrador 2026-II, Universidad Peruana Cayetano Heredia, 2026.

[10] Equipo 10, “TRL 2 — Formulación del concepto tecnológico y diseño conceptual del sistema de clasificación de papas Chaucha,” Proyecto Integrador 2026-II, Universidad Peruana Cayetano Heredia, 2026.

[11] Equipo 10, “TRL 3 — Prueba de concepto y evaluación preliminar de los subsistemas de clasificación de papas Chaucha,” Proyecto Integrador 2026-II, Universidad Peruana Cayetano Heredia, 2026.
