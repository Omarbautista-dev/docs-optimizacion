# Comparativa antes y después

Esta sección presenta la comparación entre el estado inicial del proyecto y el estado posterior a las optimizaciones aplicadas.

---

# Comparativa general

| Aspecto | Antes de optimizar | Después de optimizar |
|---|---|---|
| Generación de cuádruplos | Usaba contador estático mutable | Usa contador interno por ejecución |
| Métodos de conversión | Código repetido en prefija, infija y postfija | Método común `cargarPasos()` |
| Literales | Textos y colores repetidos | Constantes reutilizables |
| Manejo de errores | Uso de `System.err` | Uso de `Logger` |
| Conteo de datos | Método `analizarLinea()` muy largo | Métodos separados por categoría |
| Dibujo del árbol | Dibujo y lógica mezclados | Métodos separados para conexiones y nodos |
| Código P | Método de animación extenso | Métodos separados para cada animación |
| Mantenibilidad | Más difícil de modificar | Más fácil de mantener |
| Legibilidad | Código más cargado | Código más organizado |

---

# Comparativa de código

## 1. Contador de temporales

### Antes

```java
static int tempCount = 1;
```

### Después

```java
private static final class ContadorTemporal {
    private int valor = 1;

    private String siguiente() {
        return "T" + valor++;
    }
}
```

## Mejora aplicada

Se aplicó **optimización local** eliminando estado global mutable.

---

# 2. Métodos repetidos de conversión

### Antes

```java
try {
    tablaPasos.setItems(FXCollections.observableArrayList(
            ConversorInfijaPostfija.convertirConPasos(obtenerExpresionValidada())
    ));
} catch (Exception e) {
    alerta("Error en postfija: " + e.getMessage());
}
```

### Después

```java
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

## Mejora aplicada

Se aplicó **optimización global** mediante reutilización de lógica común.

---

# 3. Literales duplicados

### Antes

```java
"Variables"
"Funciones"
"Control"
"#351431"
"#cddddd"
```

### Después

```java
private static final String CAT_VARIABLES = "Variables";
private static final String CAT_FUNCIONES = "Funciones";
private static final String CAT_CONTROL = "Control";

private static final String COLOR_PRINCIPAL = "#351431";
private static final String COLOR_NODO = "#cddddd";
```

## Mejora aplicada

Se aplicó **optimización de mirilla**, eliminando repeticiones locales.

---

# 4. Manejo de errores

### Antes

```java
System.err.println("Error al leer: " + archivo.getName());
```

### Después

```java
LOGGER.log(Level.WARNING, "Error al leer: {0}", archivo.getName());
```

## Mejora aplicada

Se aplicó **refactorización** para mejorar el manejo de errores.

---

# Resultados del nuevo análisis

Después de aplicar las optimizaciones, SonarQube for IDE reportó:

```text
Found 62 issues in 19 files
```

Esto indica que todavía existen advertencias pendientes, pero ya se aplicaron mejoras importantes en los archivos principales optimizados.

---

# Capturas comparativas

## Antes de optimizar

![SonarQube antes](img/antes.png)

## Después de optimizar

![SonarQube después](img/despues.png)

---

# Interpretación

La optimización no eliminó todos los problemas del proyecto, pero sí permitió mejorar partes importantes del código.

Las mejoras aplicadas se enfocaron en:

- eliminar duplicación
- reducir complejidad
- mejorar legibilidad
- eliminar estado mutable global
- mejorar manejo de errores
- organizar mejor el código

---

# Conclusión de la comparativa

El proyecto mantiene el mismo funcionamiento, pero internamente el código quedó más limpio, modular y fácil de mantener.

Esto demuestra que la optimización no siempre significa cambiar por completo un programa, sino mejorar gradualmente las partes que afectan su calidad y mantenimiento.
