# Análisis realizado

El análisis del proyecto **LenguajesAutomatasFX** se realizó utilizando herramientas de inspección estática y monitoreo en tiempo de ejecución. El objetivo fue identificar problemas relacionados con:

- complejidad cognitiva
- rendimiento
- mantenibilidad
- consumo de memoria
- redundancia
- costos de ejecución

Las herramientas utilizadas fueron:

- SonarQube for IDE
- IntelliJ IDEA Inspect Code
- VisualVM

---

# Análisis con SonarQube for IDE

SonarQube for IDE permitió detectar problemas relacionados con complejidad cognitiva, duplicación de código y estructuras poco eficientes.

## Captura del análisis de SonarQube

![Análisis SonarQube](img/cognitive.png)
![Análisis SonarQube](img/stack.png)
![Análisis SonarQube](img/duplicated.png)

---

## Problemas detectados

### Complejidad cognitiva alta

SonarQube detectó métodos con complejidad cognitiva superior al límite recomendado.

Por ejemplo:

- `MenuController.java`
- `ArbolAExpresionController.java`
- `ConversorInfijaPostfija.java`

Esto indica que algunos métodos realizaban demasiadas responsabilidades dentro de una sola función.

---

### Uso ineficiente de `Stack`

Se detectó el uso de la clase `Stack` en:

- `ConversorInfija.java`
- `ConversorInfijaPostfija.java`
- `ConversorInfijaPrefija.java`

SonarQube recomendó reemplazar `Stack` por `ArrayDeque` para reducir sincronización innecesaria y mejorar el rendimiento.

---

### Literales duplicados

Dentro de `MenuController.java` se detectaron múltiples cadenas duplicadas:

- `"Variables"`
- `"Control"`
- `"Funciones"`
- `"Expresiones"`
- `"Decisión"`

Esto provocaba redundancia y dificultaba el mantenimiento.

---

### Código comentado

SonarQube detectó fragmentos comentados dentro de:

- `GeneradorCodigoP.java`
- `ConversorInfijaPrefija.java`

Este tipo de código genera confusión y aumenta el tamaño innecesario del proyecto.

---

### Uso de `System.err`

SonarQube detectó el uso de:

```java
System.err.println(...)
```

Este tipo de manejo de errores dificulta la escalabilidad y monitoreo del sistema.

---

# Análisis con IntelliJ IDEA

El analizador de IntelliJ IDEA permitió detectar advertencias relacionadas con limpieza y estructura del código.

## Captura del análisis de IntelliJ IDEA

![Análisis IntelliJ](img/intel-commented.png)
![Análisis IntelliJ](img/intel-unused.png)

---

## Problemas detectados

### Variables no utilizadas

Se detectaron variables innecesarias en distintas clases del proyecto.

Estas variables ocupaban memoria y reducían la claridad del código.

---

### Imports innecesarios

IntelliJ IDEA encontró imports que no eran utilizados, especialmente relacionados con colecciones y estructuras antiguas.

---

### Métodos simplificables

Se detectaron métodos demasiado largos y con responsabilidades mezcladas.

---

### Código muerto

Se encontraron fragmentos comentados y estructuras que nunca eran utilizadas.

---

### Problemas de encapsulamiento

IntelliJ IDEA detectó acceso directo a atributos internos de estructuras como nodos y árboles.

---

# Análisis con VisualVM

VisualVM se utilizó para monitorear el comportamiento del proyecto durante la generación de árboles sintácticos y conversión de expresiones.

---

# Monitor de CPU y Memoria

## Captura del monitor de VisualVM

![Monitor VisualVM](img/visualvm.png)

---

## Resultados obtenidos

### Uso de CPU

Durante la generación del árbol sintáctico el uso de CPU permaneció entre 2% y 8%.

Esto indica que no existen ciclos infinitos ni sobrecarga excesiva del procesador.

---

### Uso de memoria

El Heap osciló entre 24 MB y 42 MB aproximadamente.

El Garbage Collector liberó correctamente la memoria utilizada, por lo que no se detectaron fugas graves de memoria.

---

### Hilos activos

La aplicación mantuvo aproximadamente 20 hilos activos, comportamiento normal para aplicaciones JavaFX.

---

# CPU Sampler

## Captura del CPU Sampler

![CPU Sampler](img/cpu-sampler.png)

---

## Resultados obtenidos

El CPU Sampler mostró que gran parte del procesamiento ocurre dentro del hilo principal de JavaFX.

Esto significa que algunas operaciones relacionadas con:

- generación de árboles
- recorridos
- generación de cuádruplos
- generación de triplos
- conversiones de expresiones

se ejecutaban directamente sobre el hilo de interfaz gráfica.

Esto puede provocar:

- congelamientos temporales
- baja fluidez
- retrasos visuales

---

# Problemas críticos encontrados

## Métodos demasiado complejos

Se detectaron métodos con alta complejidad cognitiva dentro de:

- `MenuController.java`
- `ArbolAExpresionController.java`
- `ConversorInfijaPostfija.java`

Esto dificultaba:

- mantenimiento
- pruebas
- detección de errores

---

## Uso ineficiente de estructuras

El proyecto utilizaba `Stack` en múltiples clases.

Esto aumentaba costos de ejecución debido a sincronización innecesaria.

---

## Código duplicado

Se encontraron múltiples literales repetidos y lógica redundante dentro de `MenuController.java`.

---

## Código muerto

El análisis detectó:

- variables sin uso
- imports innecesarios
- código comentado

---

## Operaciones en el hilo principal

VisualVM mostró que operaciones relacionadas con generación de árboles y conversión de expresiones se ejecutaban en el hilo principal de JavaFX.

Esto puede provocar bloqueos temporales de la interfaz.

---

# Relación con la teoría de optimización

Las mejoras detectadas se relacionan directamente con conceptos vistos en optimización de código.

---

## Optimización de mirilla

Se identificaron:

- operaciones redundantes
- código muerto
- simplificación de estructuras
- eliminación de lógica innecesaria

Estas optimizaciones permiten reducir instrucciones innecesarias y mejorar la eficiencia local del código.

---

## Optimización global

La reorganización de métodos y eliminación de lógica duplicada ayudó a mejorar la estructura general del sistema.

---

## Costos de ejecución

El reemplazo de estructuras ineficientes y reducción de objetos temporales contribuyó a disminuir:

- consumo de memoria
- uso del procesador
- carga del Garbage Collector

---

# Interpretación general

El análisis permitió comprobar que la optimización no solo consiste en hacer que el programa funcione correctamente, sino en mejorar:

- legibilidad
- rendimiento
- mantenibilidad
- costos de ejecución

Las herramientas utilizadas permitieron detectar problemas reales relacionados con:

- complejidad cognitiva
- redundancia
- uso ineficiente de estructuras
- operaciones ejecutadas sobre el hilo principal
- creación excesiva de objetos temporales

Estos resultados sirvieron como base para aplicar las optimizaciones documentadas posteriormente.
