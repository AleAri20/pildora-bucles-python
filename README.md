# 🔁 Lógica de Programación en Python II: Bucles

Este repositorio contiene el material teórico y práctico de la píldora sobre **Bucles en Python** (`for`, `while`, `range()`, `enumerate()`, `zip()`, `break` y `continue`), explicado de forma sencilla y visual a través de la historia de una **cafetería / barra de Starbucks**.

**Autora:** Alejandra

## 📂 Contenido del Repositorio

* **`Presentacion_Bucles_Cafeteria.pdf`**: Presentación con la base teórica, ejemplos de cada herramienta y la dinámica de cafetería.
* **`05_bucles_solucion.ipynb`**: Cuaderno de Google Colab / Jupyter con el código resuelto y comentado paso a paso.
* **`05_bucles_reto_TODO.ipynb`**: Cuaderno con huecos (`# TODO: Implementar aquí`) para que las compañeras y compañeros resuelvan el reto práctico.
* **`criterio_etico`** *(en la carpeta de entrega)*: Reflexión de un párrafo sobre riesgos de automatización, sesgos, excepciones y bucles infinitos en escenarios reales.

## 📚 Temario Cubierto

1. **¿Qué es un bucle?**
   * Automatizar tareas repetitivas sin duplicar código.
2. **Bucle `for`**
   * Recorrer listas (ej. fila de pedidos / vasos).
   * Recorrer rangos numéricos con `range(inicio, fin)` (entendiendo que el límite superior no se incluye).
   * Recorrer diccionarios con `.items()` (clave y valor).
3. **Herramientas útiles con `for`**
   * `enumerate(..., start=1)`: obtener número de turno/índice junto al elemento.
   * `zip(...)`: emparejar dos listas en paralelo.
   * `continue`: saltar la iteración actual y continuar con la siguiente.
   * `break`: detener y salir del bucle por completo.
4. **Bucle `while` y prevención de bucles infinitos**
   * Ejecutar mientras la condición sea verdadera (`True`).
   * Actualizar siempre la variable de control para evitar bucles infinitos (`a = a + 1` o `a += 1`).

## 🧪 Reto Práctico: *¡Sobrevive a la hora punta en Starbucks!*

En `05_bucles_reto_TODO.ipynb` se plantea un turno en la barra donde hay que:
* Combinar `enumerate(..., start=1)` y `zip()` para atender pedidos por turno.
* Usar `continue` ante pedidos imposibles/agotados y `break` ante una interrupción que obliga a detener la barra.
* Usar un bucle `while` con contador actualizado para limpiar mesas al cerrar sin caer en un bucle infinito.

## 🚀 Cómo usar este material

1. Clona o descarga el repositorio:
   ```bash
   git clone [https://github.com/tu-usuario/tu-repositorio.git](https://github.com/tu-usuario/tu-repositorio.git)
   cd tu-repositorio
Abre los cuadernos (.ipynb) en Google Colab, Jupyter Notebook o VS Code.En 05_bucles_reto_TODO.ipynb, completa los bloques marcados con # TODO: y compáralos con 05_bucles_solucion.ipynb.⚠️ Nota en Google Colab: Si pruebas un ejemplo de bucle infinito a propósito, pulsa el botón de detener (Stop) de la celda para interrumpir la ejecución.🩹 Primeros auxilios (Troubleshooting)Si ves o te pasa...Por qué ocurreCómo solucionarloLa celda no termina de ejecutarse (bucle infinito)La condición de while nunca pasa a False (falta actualizar la variable)Pulsa Stop en la celda y revisa que la variable cambie en cada vueltaIndentationError: expected an indented blockFalta sangría (espacios) dentro de for, while o ifAlinea el bloque interno con 4 espaciosValueError: too many/few values to unpackNo coinciden las variables desempaquetadas en enumerate(), zip() o .items()Revisa cuántos valores devuelve cada vuelta; en enumerate(zip(a, b), start=1) usa for idx, (x, y) in ...TypeError: 'int' object is not iterableSe pasa un número suelto a for en vez de range(...)Usa range(n) para generar una secuencia numéricaSe repite o acumula un resultado dos vecesEjecutaste la misma celda más de una vezVuelve a ejecutar desde arriba o reinicia el entorno de ejecución📋 RequisitosPython 3.x (compatible con Google Colab sin instalar librerías externas).📖 FuentesDocumentación oficial de Python — More Control Flow Tools (for, range(), break, continue).Guías y tutoriales de Python en español (while, bucles infinitos y estructuras de control).Material y prácticas trabajadas en el bootcamp.
