# ☕ Reto de aplicación: Starbucks Express (Hora Punta)
**Bloque 3 · Reto de aplicación · Bucles `for`, `while`, `range()`, `enumerate()`, `zip()`, `break` y `continue`**

### Contexto: La hora punta en la cafetería
* Acaba de abrir la barra de **Starbucks / la cafetería** y la fila empieza a crecer.
* Hoy te toca ponerte detrás del mostrador: preparar bebidas, asignar turnos, leer precios del menú, reaccionar ante pedidos raros o imprevistos en la barra y dejarlo todo limpio al cerrar.
* En este reto vas a usar bucles (`for` y `while`) y sus herramientas (`range()`, `enumerate()`, `zip()`, `continue` y `break`) para automatizar el trabajo del turno sin perder el control ni quedarte atrapado en un bucle infinito.

### Instrucciones
* Trabaja individualmente o en parejas. Tiempo total: 15–20 minutos.
* Ejecuta las celdas en orden: algunos ejercicios usan lo que hiciste en los anteriores.
* Usa bucles (`for`, `while`) y las herramientas vistas en la sesión.
* Cada ejercicio tiene su resultado esperado para que compruebes si vas bien.
* Avanza hasta donde llegues; si no terminas todos, no pasa nada.

---

### Datos de partida
*(Ejecuta esta celda primero. No la modifiques).*

```python
bebidas = ["Latte", "Americano", "Matcha", "Cappuccino"]
clientes = ["Ana", "Luis", "Sofía", "Diego"]

menu = {
    "Latte": 4.5,
    "Americano": 3.0,
    "Matcha": 5.0
}

cola = ["Latte", "Descafeinado", "Matcha", "Americano"]
```

---

### Ejercicio 1 · Lista con `for`
* Recorre `bebidas` con un bucle `for` (usa una variable en singular, por ejemplo `bebida`).
* Imprime cada bebida precedida de `"Preparando:"`.
* 💡 **Pista:** `for bebida in bebidas:` y `print("Preparando:", bebida)`.

```python
# TODO: Implementar aquí
```

* **Resultado esperado:** `Preparando: Latte`, `Preparando: Americano`, `Preparando: Matcha`, `Preparando: Cappuccino`.

---

### Ejercicio 2 · `range()`
* Usa un bucle `for` con `range(1, 4)` para simular añadir shots de café.
* Imprime en cada vuelta `"Shot número"` seguido del número.
* 💡 **Pista:** recuerda que `range(1, 4)` genera `1`, `2` y `3` (el `4` no se incluye).

```python
# TODO: Implementar aquí
```

* **Resultado esperado:** `Shot número 1`, `Shot número 2`, `Shot número 3`.

---

### Ejercicio 3 · Diccionario con `.items()`
* Recorre `menu.items()` desempaquetando `bebida` y `precio`.
* Imprime cada línea en el formato `Latte -> 4.5 €`.
* 💡 **Pista:** `for bebida, precio in menu.items():` y `print(bebida, "->", precio, "€")`.

```python
# TODO: Implementar aquí
```

* **Resultado esperado:** `Latte -> 4.5 €`, `Americano -> 3.0 €`, `Matcha -> 5.0 €`.

---

### Ejercicio 4 · `enumerate()`
* Recorre `clientes` usando `enumerate(clientes, start=1)`.
* Imprime el número de turno y el nombre del cliente con el formato `Turno 1: Ana`.
* 💡 **Pista:** `for turno, cliente in enumerate(clientes, start=1):` y `print("Turno " + str(turno) + ": " + cliente)`.

```python
# TODO: Implementar aquí
```

* **Resultado esperado:** `Turno 1: Ana`, `Turno 2: Luis`, `Turno 3: Sofía`, `Turno 4: Diego`.

---

### Ejercicio 5 · `zip()`
* Recorre `clientes` y `bebidas` a la vez usando `zip()`.
* Imprime `Ana pide Latte` para cada pareja.
* 💡 **Pista:** `for cliente, bebida in zip(clientes, bebidas):` y `print(cliente, "pide", bebida)`.

```python
# TODO: Implementar aquí
```

* **Resultado esperado:** `Ana pide Latte`, `Luis pide Americano`, `Sofía pide Matcha`, `Diego pide Cappuccino`.

---

### Ejercicio 6 · `continue` y `break`
* Recorre `cola` con un bucle `for`.
* Si `pedido == "Descafeinado"`, imprime `"Sin descafeinado, saltamos..."` y usa `continue`.
* Si `pedido == "Matcha"`, imprime `"¡Se acabó el Matcha! Cerramos barra."` y usa `break`.
* En cualquier otro caso, imprime `"Entregado:"` seguido de `pedido`.
* 💡 **Pista:** revisa bien la sangría (4 espacios) dentro de cada `if`.

```python
# TODO: Implementar aquí
```

* **Resultado esperado:** entrega `Latte`, salta `Descafeinado` y se detiene al llegar a `Matcha` (no entrega `Americano`).

---

### Ejercicio 7 · Bucle `while` sin bucle infinito
* Crea una variable `vasos = 3`.
* Mientras `vasos > 0`, imprime `"Quedan"`, `vasos` y `"vasos por lavar"`, y resta `1` a `vasos`.
* Al terminar el bucle, imprime `"¡Barra limpia!"`.
* 💡 **Pista:** usa `vasos = vasos - 1` dentro del `while` para no caer en un bucle infinito.

```python
# TODO: Implementar aquí
```

* **Resultado esperado:** muestra los 3 pasos (`3`, `2`, `1`) y al final `¡Barra limpia!`.