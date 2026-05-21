# Código sin optimizar

En esta sección se documentan fragmentos reales del proyecto **LenguajesAutomatasFX** que presentaban oportunidades de mejora antes de aplicar la optimización.

Los problemas detectados fueron encontrados mediante:

- SonarQube for IDE
- IntelliJ IDEA
- VisualVM

Los principales problemas encontrados fueron:

- Complejidad cognitiva alta.
- Uso de estructuras poco eficientes.
- Código duplicado.
- Literales repetidos.
- Código comentado.
- Métodos con demasiadas responsabilidades.
- Operaciones pesadas en el hilo principal de JavaFX.
- Creación excesiva de objetos temporales.
- Problemas de encapsulamiento.

---

# 1. Uso de `Stack` sincronizado

## Problema detectado

SonarQube for IDE detectó el uso de la clase `Stack` dentro de los conversores de expresiones.

## Código sin optimizar

```java
Stack<String> pila = new Stack<>();
```

## Archivos donde se detectó

- `ConversorInfijaPostfija.java`
- `ConversorInfijaPrefija.java`

## Consecuencia

La clase `Stack` utiliza sincronización interna innecesaria para este proyecto.

Esto provoca:

- Mayor costo de ejecución.
- Operaciones más lentas.
- Mayor sobrecarga de memoria.
- Uso de una estructura antigua.

## Herramienta que lo detectó

- SonarQube for IDE

---

# 2. Complejidad cognitiva alta

## Problema detectado

SonarQube for IDE detectó métodos demasiado extensos y con múltiples responsabilidades dentro de `MenuController.java`.

Uno de los métodos más complejos fue `analizarLinea()`.

## Código sin optimizar

```java
if (linea.contains("abstract class")) inc(conteos, "Clases", "Clase Abstracta");
else if (linea.contains("static class")) inc(conteos, "Clases", "Clase Estática");
else if (linea.contains("interface ")) inc(conteos, "Clases", "Interfaz");
else if (linea.contains("class ")) inc(conteos, "Clases", "Clase Concreta");

if (linea.matches(".*\\bif\\b.*")) {
    inc(conteos, "Decisión", "Simple (if)");
    inc(conteos, "Control", "Selectivas");
    inc(conteos, "Control", "Selección (if/else)");
}
```

## Archivo relacionado

- `MenuController.java`

## Consecuencia

Este tipo de lógica provoca:

- Métodos difíciles de leer.
- Mayor dificultad para encontrar errores.
- Mayor complejidad cognitiva.
- Menor mantenibilidad.

## Herramienta que lo detectó

- SonarQube for IDE

---

# 3. Literales duplicados

## Problema detectado

SonarQube detectó múltiples cadenas de texto repetidas dentro de `MenuController.java`.

## Código sin optimizar

```java
{"Variables", "Locales"},
{"Variables", "Instancia (Atributos)"},
{"Variables", "Clase (Estáticas)"},
{"Variables", "Parámetros"},

{"Funciones", "Con Retorno"},
{"Funciones", "Vacío (void)"},
{"Funciones", "Con Parámetros"},
{"Funciones", "Recursivas"},
```

## Consecuencia

La duplicación de cadenas provoca:

- Código repetitivo.
- Mayor dificultad de mantenimiento.
- Posibles inconsistencias.
- Mayor dificultad para modificar categorías futuras.

## Herramienta que lo detectó

- SonarQube for IDE

---

# 4. Código comentado innecesario

## Problema detectado

El análisis detectó comentarios generados automáticamente y comentarios redundantes dentro del código.

## Código sin optimizar

```java
/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt
 * Click nbfs://nbhost/SystemFileSystem/Templates/Classes/Class.java
 */
```

## Archivo relacionado

- `ConversorInfijaPrefija.java`
- `GeneradorCuadruplos.java`

## Consecuencia

El código comentado provoca:

- Mayor ruido visual.
- Menor claridad.
- Código menos limpio.
- Dificultad de mantenimiento.

## Herramientas que lo detectaron

- SonarQube for IDE
- IntelliJ IDEA

---

# 5. Operaciones pesadas en el hilo principal

## Problema detectado

VisualVM mostró que gran parte del procesamiento ocurría dentro del hilo principal de JavaFX.

## Código sin optimizar

```java
btnGenerar.setOnAction(e -> {
    generarArbol();
    generarRecorrido();
    generarCuadruplos();
    generarTriplo();
});
```

## Archivo relacionado

- `MenuController.java`

## Consecuencia

Las operaciones pesadas ejecutadas en el hilo principal pueden provocar:

- Congelamientos temporales.
- Baja fluidez en la interfaz.
- Retrasos al generar resultados.
- Mala experiencia para el usuario.

## Evidencia obtenida

Durante la prueba realizada en VisualVM, al generar el árbol sintáctico se observó que el procesamiento se concentraba principalmente en el hilo principal de la aplicación.

## Herramienta que lo detectó

- VisualVM

---

# 6. Uso de `System.err`

## Problema detectado

SonarQube detectó el uso de `System.err` para mostrar errores dentro del sistema.

## Código sin optimizar

```java
System.err.println("Error al leer: " + archivo.getName());
```

## Archivo relacionado

- `MenuController.java`

## Consecuencia

El uso de `System.err` provoca:

- Manejo poco profesional de errores.
- Dificultad para monitorear eventos.
- Menor escalabilidad.
- Poca flexibilidad para registrar logs.

## Herramienta que lo detectó

- SonarQube for IDE

---

# 7. Modificación manual del índice de un ciclo

## Problema detectado

SonarQube detectó modificación manual del contador dentro de ciclos.

## Código sin optimizar

```java
while (i < expresion.length()
        && (Character.isDigit(expresion.charAt(i)) || expresion.charAt(i) == '.')) {

    numero.append(expresion.charAt(i));
    i++;
}

tokens.add(numero.toString());
i--;
```

## Archivos relacionados

- `ConversorInfijaPostfija.java`
- `ConversorInfijaPrefija.java`

## Consecuencia

Modificar manualmente el contador del ciclo provoca:

- Código menos claro.
- Mayor riesgo de errores.
- Mayor dificultad para depurar.
- Posibles errores de índice.

## Herramienta que lo detectó

- SonarQube for IDE

---

# 8. Métodos con demasiadas responsabilidades

## Problema detectado

Se detectaron métodos que realizaban demasiadas tareas simultáneamente.

Uno de los más extensos fue `animarCodigoP()`.

## Código sin optimizar

```java
private void animarCodigoP(List<InstruccionP> instrucciones) {

    SequentialTransition secuencia = new SequentialTransition();

    final int[] indexInstruccion = {0};
    final int[] indexDato = {0};

    int altoNecesario = Math.max(360, instrucciones.size() * 38 + 30);

    panelInstruccionesCodigoP.setPrefHeight(altoNecesario);

    for (InstruccionP instruccion : instrucciones) {

        String texto = instruccion.instruccion;

        StackPane bloqueInstruccion = crearBloque(texto, "#351431");

        TranslateTransition moverInst =
                new TranslateTransition(Duration.millis(300), bloqueInstruccion);

        secuencia.getChildren().add(moverInst);
    }

    secuencia.play();
}
```

## Archivo relacionado

- `MenuController.java`

## Consecuencia

Los métodos con demasiadas responsabilidades provocan:

- Mayor complejidad cognitiva.
- Menor reutilización.
- Mayor dificultad para mantener el código.
- Mayor dificultad para hacer pruebas.

## Herramientas que lo detectaron

- SonarQube for IDE
- IntelliJ IDEA

---

# 9. Creación excesiva de objetos temporales

## Problema detectado

VisualVM mostró picos de memoria durante generación de árboles y conversiones de expresiones.

## Código sin optimizar

```java
List<ConteoFila> filas = new ArrayList<>();

for (String[] c : categorias) {
    String key = c[0] + "|" + c[1];

    filas.add(
        new ConteoFila(
            c[0],
            c[1],
            String.valueOf(conteos.getOrDefault(key, 0))
        )
    );
}
```

## Archivo relacionado

- `MenuController.java`

## Consecuencia

La creación excesiva de objetos provoca:

- Mayor uso del Heap.
- Mayor trabajo del Garbage Collector.
- Picos de memoria.
- Menor eficiencia durante la ejecución.

## Herramienta que lo detectó

- VisualVM

---

# 10. Código duplicado

## Problema detectado

El análisis detectó lógica repetida en múltiples métodos relacionados con generación de conversiones.

## Código sin optimizar

```java
try {
    tablaPasos.setItems(FXCollections.observableArrayList(
            ConversorInfijaPrefija.convertirConPasos(obtenerExpresionValidada())
    ));
} catch (Exception e) {
    alerta("Error en prefija: " + e.getMessage());
}
```

```java
try {
    tablaPasos.setItems(FXCollections.observableArrayList(
            ConversorInfija.obtenerPasos(obtenerExpresionValidada())
    ));
} catch (Exception e) {
    alerta("Error en infija: " + e.getMessage());
}
```

```java
try {
    tablaPasos.setItems(FXCollections.observableArrayList(
            ConversorInfijaPostfija.convertirConPasos(obtenerExpresionValidada())
    ));
} catch (Exception e) {
    alerta("Error en postfija: " + e.getMessage());
}
```

## Archivo relacionado

- `MenuController.java`

## Consecuencia

El código duplicado provoca:

- Mayor tamaño del proyecto.
- Más líneas innecesarias.
- Mayor dificultad de mantenimiento.
- Mayor probabilidad de errores.

## Herramientas que lo detectaron

- SonarQube for IDE
- IntelliJ IDEA

---

# 11. Problemas de encapsulamiento

## Problema detectado

El código utilizaba acceso directo a atributos internos de los nodos del árbol.

## Código sin optimizar

```java
if (nodo.izquierda != null) {

    Line linea = new Line(x, y, x - separacion, y + 80);

    panelArbol.getChildren().add(linea);

    dibujarNodo(
        nodo.izquierda,
        x - separacion,
        y + 80,
        separacion / 1.6
    );
}
```

## Archivo relacionado

- `MenuController.java`

## Consecuencia

El acceso directo a atributos internos provoca:

- Menor encapsulamiento.
- Mayor acoplamiento entre clases.
- Menor control sobre el estado interno de los objetos.
- Mayor dificultad para modificar estructuras internas.

## Herramientas que lo detectaron

- SonarQube for IDE
- IntelliJ IDEA

---

# 12. Indentación poco clara

## Problema detectado

SonarQube detectó estructuras cuya indentación dificultaba la lectura del flujo lógico.

## Código sin optimizar

```java
private static String recorrer(Nodo n, List<Cuadruplo> lista) {
if (n == null) return "";
```

## Archivo relacionado

- `GeneradorCuadruplos.java`

## Consecuencia

La indentación incorrecta provoca:

- Código menos legible.
- Confusión visual.
- Mayor dificultad para mantener el método.
- Riesgo de errores durante modificaciones futuras.

## Herramienta que lo detectó

- SonarQube for IDE

---

# 13. Validaciones extensas

## Problema detectado

El método `obtenerExpresionValidada()` contenía múltiples validaciones consecutivas.

## Código sin optimizar

```java
if (!expresionValida(expresion)) {
    alerta("La expresión contiene caracteres inválidos.");
    return null;
}

if (!parentesisBalanceados(expresion)) {
    alerta("Los paréntesis no están balanceados.");
    return null;
}

if (contieneDivisionEntreCero(expresion)) {
    alerta("La expresión contiene una división entre cero.");
    return null;
}
```

## Archivo relacionado

- `MenuController.java`

## Consecuencia

Las validaciones extensas provocan:

- Mayor complejidad cognitiva.
- Métodos largos.
- Dificultad para reutilizar validaciones.
- Código menos modular.

## Herramientas que lo detectaron

- SonarQube for IDE
- IntelliJ IDEA

---

# Conclusión

El análisis del código sin optimizar permitió identificar múltiples problemas relacionados con:

- complejidad cognitiva
- duplicación
- estructuras ineficientes
- manejo de memoria
- encapsulamiento
- organización del sistema

Aunque el programa funcionaba correctamente, estos problemas afectaban:

- legibilidad
- mantenibilidad
- eficiencia
- costos de ejecución

Por esta razón, estos fragmentos fueron seleccionados como base para aplicar las optimizaciones documentadas posteriormente.
