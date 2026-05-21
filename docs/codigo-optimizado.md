# Código optimizado

En esta sección se documentan las optimizaciones aplicadas al proyecto **LenguajesAutomatasFX** después del análisis realizado con SonarQube for IDE, IntelliJ IDEA y VisualVM.

Las optimizaciones aplicadas no cambiaron el funcionamiento del programa, sino que mejoraron su estructura interna, legibilidad y mantenibilidad.

---

# Métodos de optimización utilizados

Durante el proceso se aplicaron los siguientes métodos de optimización:

| Método de optimización | Aplicación en el proyecto |
|---|---|
| Optimización de mirilla | Eliminación de código redundante, comentarios innecesarios y literales repetidos |
| Optimización local | Mejora de métodos específicos sin modificar todo el sistema |
| Optimización global | Reorganización de métodos y reducción de duplicación |
| Reducción de costos de ejecución | Reemplazo de estructuras ineficientes y mejor manejo de objetos temporales |
| Refactorización | División de métodos grandes en métodos más pequeños |
| Encapsulamiento parcial | Reducción de acceso directo y mejor organización de responsabilidades |

---

# 1. Optimización de `GeneradorCuadruplos.java`

## Problema detectado

El archivo utilizaba un contador estático mutable:

```java
static int tempCount = 1;
```

Esto podía generar problemas si el método se ejecutaba varias veces, ya que el contador pertenecía a la clase y no a una ejecución específica.

## Código optimizado

```java
private static final class ContadorTemporal {
    private int valor = 1;

    private String siguiente() {
        return "T" + valor++;
    }
}
```

También se modificó el método `generar()`:

```java
public static List<Cuadruplo> generar(Nodo raiz) {
    List<Cuadruplo> lista = new ArrayList<>();

    if (raiz == null) {
        return lista;
    }

    ContadorTemporal contador = new ContadorTemporal();
    recorrer(raiz, lista, contador);

    return lista;
}
```

## Método de optimización utilizado

**Optimización local** y **reducción de costos de ejecución**.

## Beneficio

- Se eliminó el estado global mutable.
- Cada generación de cuádruplos usa su propio contador.
- El código es más seguro y más fácil de mantener.
- Se corrigió la indentación detectada por SonarQube.

---

# 2. Optimización de métodos repetidos en `MenuController.java`

## Problema detectado

Los métodos `generarPrefija()`, `generarInfija()` y `generarPostfija()` repetían la misma estructura de código.

## Código sin optimizar

```java
try {
    tablaPasos.setItems(FXCollections.observableArrayList(
            ConversorInfijaPostfija.convertirConPasos(obtenerExpresionValidada())
    ));
} catch (Exception e) {
    alerta("Error en postfija: " + e.getMessage());
}
```

## Código optimizado

```java
@FXML
private void generarPrefija() {
    cargarPasos(ConversorInfijaPrefija::convertirConPasos, "Error en prefija: ");
}

@FXML
private void generarInfija() {
    cargarPasos(ConversorInfija::obtenerPasos, "Error en infija: ");
}

@FXML
private void generarPostfija() {
    cargarPasos(ConversorInfijaPostfija::convertirConPasos, "Error en postfija: ");
}

private void cargarPasos(Function<String, List<PasoConversion>> conversor, String mensajeError) {
    try {
        String expresion = obtenerExpresionValidada();

        if (expresion == null) {
            return;
        }

        tablaPasos.setItems(FXCollections.observableArrayList(conversor.apply(expresion)));

    } catch (Exception e) {
        alerta(mensajeError + e.getMessage());
    }
}
```

## Método de optimización utilizado

**Optimización global** y **refactorización**.

## Beneficio

- Se eliminó código duplicado.
- Se centralizó la lógica repetida.
- Los métodos quedaron más cortos.
- Se redujo la complejidad del controlador.

---

# 3. Uso de constantes para literales repetidos

## Problema detectado

SonarQube detectó literales duplicados como:

- `"Variables"`
- `"Funciones"`
- `"Control"`
- `"Expresiones"`
- `"Decisión"`
- `"#351431"`
- `"#cddddd"`

## Código optimizado

```java
private static final String CAT_VARIABLES = "Variables";
private static final String CAT_FUNCIONES = "Funciones";
private static final String CAT_CONTROL = "Control";
private static final String CAT_EXPRESIONES = "Expresiones";
private static final String CAT_DECISION = "Decisión";

private static final String COLOR_PRINCIPAL = "#351431";
private static final String COLOR_NODO = "#cddddd";
private static final String COLOR_PUSH = "#1e3a5f";
private static final String COLOR_OPERACION = "#6b21a8";
```

## Método de optimización utilizado

**Optimización de mirilla** y **refactorización**.

## Beneficio

- Se redujo la duplicación.
- El mantenimiento es más sencillo.
- Si se cambia un texto o color, solo se modifica en un lugar.
- Mejora la legibilidad del código.

---

# 4. Reemplazo de `System.err` por `Logger`

## Problema detectado

SonarQube detectó el uso de `System.err` dentro de `MenuController.java`.

## Código sin optimizar

```java
System.err.println("Error al leer: " + archivo.getName());
```

## Código optimizado

```java
private static final Logger LOGGER = Logger.getLogger(MenuController.class.getName());
```

```java
LOGGER.log(Level.WARNING, "Error al leer: {0}", archivo.getName());
```

## Método de optimización utilizado

**Refactorización** y **mejora de mantenibilidad**.

## Beneficio

- Mejor manejo de errores.
- Mayor control sobre mensajes.
- Código más profesional.
- Mejor preparación para futuras mejoras.

---

# 5. División del método `analizarLinea()`

## Problema detectado

El método `analizarLinea()` concentraba demasiadas validaciones en un solo bloque.

## Código optimizado

```java
private void analizarLinea(String linea, Map<String, Integer> conteos) {
    if (debeIgnorarse(linea)) {
        return;
    }

    analizarClases(linea, conteos);
    analizarVariables(linea, conteos);
    analizarConstantes(linea, conteos);
    analizarExpresiones(linea, conteos);
    analizarAsignaciones(linea, conteos);
    analizarDecisionYControl(linea, conteos);
    analizarIterativas(linea, conteos);
    analizarFunciones(linea, conteos);
    analizarEstructuras(linea, conteos);
    analizarSecuenciales(linea, conteos);
}
```

## Método de optimización utilizado

**Optimización global** y **refactorización por separación de responsabilidades**.

## Beneficio

- Se redujo la complejidad cognitiva.
- Cada método tiene una responsabilidad específica.
- El código es más fácil de probar.
- La función de conteo quedó más ordenada.

---

# 6. División de la lógica de dibujo del árbol

## Problema detectado

El dibujo del árbol mezclaba lógica de cálculo, líneas, nodos y estilos dentro del mismo método.

## Código optimizado

```java
private void dibujarNodoMejorado(Nodo nodo, double x, double y, double separacion) {
    if (nodo == null) {
        return;
    }

    double nuevaSeparacion = Math.max(separacion / 1.7, 45);

    dibujarConexionIzquierda(nodo, x, y, separacion, nuevaSeparacion);
    dibujarConexionDerecha(nodo, x, y, separacion, nuevaSeparacion);
    dibujarNodoVisual(nodo, x, y);
}
```

## Método de optimización utilizado

**Refactorización** y **optimización global**.

## Beneficio

- Se separó la lógica de dibujo.
- El código es más claro.
- Se reutilizan colores definidos como constantes.
- Es más fácil modificar la apariencia del árbol.

---

# 7. División de la animación de Código P

## Problema detectado

El método `animarCodigoP()` realizaba varias tareas: calcular altura, crear bloques, animar instrucciones, animar datos y procesar operaciones.

## Código optimizado

```java
private void animarCodigoP(List<InstruccionP> instrucciones) {
    SequentialTransition secuencia = new SequentialTransition();

    final int[] indexInstruccion = {0};
    final int[] indexDato = {0};

    int altoNecesario = calcularAltoPanelCodigoP(instrucciones.size());
    ajustarPanelesCodigoP(altoNecesario);

    for (InstruccionP instruccion : instrucciones) {
        agregarAnimacionInstruccion(secuencia, instruccion, indexInstruccion);

        if (instruccion.instruccion.startsWith("PUSH")) {
            agregarAnimacionPush(secuencia, instruccion, indexDato, altoNecesario);
        }

        if (esOperacionCodigoP(instruccion.instruccion)) {
            secuencia.getChildren().add(
                    crearPausaOperacion(instruccion.instruccion, indexDato, altoNecesario)
            );
        }

        indexInstruccion[0]++;
    }

    secuencia.play();
}
```

## Método de optimización utilizado

**Refactorización** y **reducción de complejidad cognitiva**.

## Beneficio

- El método principal quedó más legible.
- La lógica se dividió en métodos específicos.
- Se facilita el mantenimiento.
- Se redujo la complejidad visual del código.

---

# Evidencia después de la optimización

## Captura de SonarQube después de optimizar

![SonarQube después de optimizar](img/dp1.png)
![SonarQube después de optimizar](img/dp2.png)
![SonarQube después de optimizar](img/dp3.png)
![SonarQube después de optimizar](img/dp4.png)


## Interpretación

Después de aplicar las optimizaciones, SonarQube mostró **62 issues en 19 archivos**.

Aunque todavía existen advertencias pendientes, el proyecto ya presenta mejoras en:

- reducción de duplicación en `MenuController.java`
- mejor organización de métodos
- eliminación de estado global mutable en `GeneradorCuadruplos.java`
- uso de constantes
- mejor manejo de errores con `Logger`

---

# Resultado general

Las optimizaciones aplicadas mejoraron la estructura interna del proyecto sin alterar su funcionamiento principal.

El programa conserva sus funciones, pero ahora el código es:

- más ordenado
- más mantenible
- más fácil de leer
- menos repetitivo
- mejor preparado para futuras mejoras
