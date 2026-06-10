# Módulo 4 — Sentencias Repetitivas (Bucles / Loops)

> 📚 **Material de autoestudio completo.** Estudia a tu ritmo: teoría → ejemplos (ejecútalos tú) → ejercicios. Soluciones en la carpeta `soluciones/` (consúltalas SOLO después de intentar). Pregunta tus dudas a Claude en cualquier sesión y, cuando te sientas seguro, di "evalúame" para aprobar el módulo.

## 🎯 Objetivos
- Repetir código sin copiarlo y pegarlo: `while` y `for`.
- Usar `range()`, `break`, `continue`.
- Reconocer y evitar bucles infinitos.
- Usar acumuladores y contadores (patrón fundamental).

## 📖 Teoría

### `while` — repite MIENTRAS la condición sea True
Úsalo cuando **no sabes cuántas veces** se repetirá (depende del usuario o de los datos).

```python
contador = 1
while contador <= 5:
    print(f"Vuelta {contador}")
    contador = contador + 1   # ⚠️ si olvidas esto → BUCLE INFINITO
print("Fin")
```

**Bucle infinito:** si la condición nunca se vuelve `False`, el programa nunca termina. (Se detiene con Ctrl+C).

### `for` — repite un número conocido de veces o recorre una colección
```python
# Recorrer un rango de números
for i in range(5):        # i toma valores 0, 1, 2, 3, 4
    print(i)

# Recorrer una lista
frutas = ["manzana", "pera", "uva"]
for fruta in frutas:
    print(f"Me gusta la {fruta}")

# Recorrer las letras de un texto
for letra in "hola":
    print(letra)
```

### `range()` — generador de secuencias
| Llamada | Genera |
|---------|--------|
| `range(5)` | 0, 1, 2, 3, 4 |
| `range(2, 6)` | 2, 3, 4, 5 |
| `range(0, 10, 2)` | 0, 2, 4, 6, 8 (de 2 en 2) |
| `range(10, 0, -1)` | 10, 9, 8, ... 1 (cuenta regresiva) |

⚠️ `range(a, b)` incluye `a` pero **NO incluye** `b`.

### `break` y `continue`
```python
for i in range(10):
    if i == 5:
        break      # rompe el bucle por completo
    print(i)       # imprime 0,1,2,3,4

for i in range(5):
    if i == 2:
        continue   # salta a la SIGUIENTE vuelta
    print(i)       # imprime 0,1,3,4 (se saltó el 2)
```

### Patrones fundamentales

**Contador** (cuenta cuántas veces pasa algo):
```python
pares = 0
for n in [3, 8, 5, 12, 7, 6]:
    if n % 2 == 0:
        pares = pares + 1
print(f"Hay {pares} números pares")
```

**Acumulador** (va sumando valores):
```python
total = 0
for n in [10, 25, 5]:
    total += n     # += es atajo de: total = total + n
print(f"Suma: {total}")
```

**Bucle centinela** (repite hasta que el usuario diga basta):
```python
total = 0
while True:
    dato = input("Número (o 'fin' para terminar): ")
    if dato == "fin":
        break
    total += float(dato)
print(f"Suma total: {total}")
```

## 💻 Ejemplos completos

### Ejemplo 1: Tabla de multiplicar
```python
numero = int(input("¿Tabla del...? "))
for i in range(1, 11):
    print(f"{numero} x {i} = {numero * i}")
```

### Ejemplo 2: Adivina el número
```python
secreto = 7
intentos = 0
adivinado = False

while not adivinado:
    intento = int(input("Adivina (1-10): "))
    intentos += 1
    if intento == secreto:
        adivinado = True
        print(f"¡Correcto! Lo lograste en {intentos} intentos")
    elif intento < secreto:
        print("Más alto...")
    else:
        print("Más bajo...")
```

### Ejemplo 3: Bucles anidados (un bucle dentro de otro)
```python
for fila in range(1, 4):
    for columna in range(1, 4):
        print(f"({fila},{columna})", end=" ")
    print()  # salto de línea al terminar cada fila
# (1,1) (1,2) (1,3)
# (2,1) (2,2) (2,3)
# (3,1) (3,2) (3,3)
```

### Ejemplo 4: Validación de entrada (patrón muy usado)
```python
while True:
    edad = int(input("Edad (0-120): "))
    if 0 <= edad <= 120:
        break
    print("Edad inválida, intenta de nuevo")
print(f"Edad registrada: {edad}")
```

## ✏️ Ejercicios

1. **ejercicio4_1.py** — Imprime los números del 1 al 100, pero los múltiplos de 3 se reemplazan por "Fizz", los de 5 por "Buzz" y los de ambos por "FizzBuzz". (¡Clásico de entrevistas!)
2. **ejercicio4_2.py** — Pide 5 calificaciones con un `for` y muestra el promedio (usa acumulador).
3. **ejercicio4_3.py** — Calcula el factorial de un número (5! = 5×4×3×2×1 = 120).
4. **ejercicio4_4.py** — Menú que se repite: muestra "1) Saludar 2) Hora 3) Salir" y ejecuta la opción elegida hasta que el usuario elija 3.
5. **ejercicio4_5.py** — Dibuja un triángulo de asteriscos de altura N usando bucles anidados:
   ```
   *
   **
   ***
   ```
6. **ejercicio4_6.py** — Suma números que ingresa el usuario hasta que escriba "fin" (bucle centinela). Muestra suma, cantidad y promedio.

## ✅ Para aprobar este módulo
- ¿Cuándo usar `while` y cuándo `for`?
- ¿Qué genera `range(3, 12, 3)`?
- ¿Diferencia entre `break` y `continue`?
- ¿Qué es un bucle infinito y cómo se evita?
- Ejercicio nuevo sin ayuda.

