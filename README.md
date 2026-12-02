# 07. Fundamentos de la programación: Paradigma Imperativo vs. Paradigma Declarativo
**Impartido por:** Nayibeth  
**Módulo:** Python Core

## Descripción y Objetivos
En esta píldora comparamos el enfoque paso a paso (**imperativo**: *cómo hacerlo*) frente al enfoque expresivo (**declarativo**: *qué resultado queremos*), aplicando herramientas declarativas en Python y conectándolo con el diseño de *prompts* e Inteligencia Artificial:
1. Diferencias conceptuales entre programación imperativa y declarativa.
2. Transformación de bucles tradicionales en *List* y *Dict Comprehensions*.
3. Introducción a funciones de orden superior como `map()`, `filter()` y expresiones generadoras.

## Estructura de la sesión (60 min)
* **Bloque 1 — Contextualización e intuición (15 min):** Presentación visual, analogías cotidianas y tabla comparativa.
* **Bloque 2 — Live Coding (15 min):** Ejecución paso a paso en Google Colab (`02_Notebook_Solucion.ipynb`).
* **Bloque 3 — Reto de aplicación (15 min):** Resolución en parejas de los ejercicios `# TODO` en `03_Notebook_Coder_TODO.ipynb`.
* **Bloque 4 — Code Review y cierre ético (15 min):** Puesta en común, debate sobre el efecto «caja negra» y conclusiones.

## Guía de "Primeros auxilios" (Troubleshooting)
* **`NameError: name 'notas' is not defined` (o `'nums'` / `'alumnos'`):** Si al ejecutar una celda de reto aparece este error, ejecuta primero la **Celda 1** o la cabecera de la **Celda 5** donde se definen las listas base.
* **`SyntaxError` en *List* o *Dict Comprehensions*:** Comprueba el orden de los elementos: `[expresion for item in lista if condicion]`. Cuando hay filtro (`if`), este va al final; en diccionarios recuerda usar dos puntos (`{clave: valor for ...}`).
* **El generador imprime `<generator object ...>` en lugar de los números:** Las expresiones generadoras con paréntesis `( )` evalúan los datos bajo demanda (*lazy evaluation*). Para ver todos sus valores de golpe en pantalla, envuélvelo en `list(tu_generador)`.
* **`map()` o `filter()` devuelven `<map object>`:** En Python 3 ambas funciones devuelven iteradores. Usa `list(map(...))` o `list(filter(...))` para visualizar la lista resultante.
