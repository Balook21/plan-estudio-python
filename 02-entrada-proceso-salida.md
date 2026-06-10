# Módulo 2 — Entrada, Proceso, Salida (E-P-S)

> 📚 **Material de autoestudio completo.** Estudia a tu ritmo: teoría → ejemplos (ejecútalos tú) → ejercicios. Soluciones en la carpeta `soluciones/` (consúltalas SOLO después de intentar). Pregunta tus dudas a Claude en cualquier sesión y, cuando te sientas seguro, di "evalúame" para aprobar el módulo.

## 🎯 Objetivos
- Entender que TODO programa sigue el modelo: recibe datos → los transforma → muestra resultados.
- Usar `input()` para entrada y `print()` para salida en Python.
- Convertir tipos de datos de entrada (`int()`, `float()`) — aplica lo aprendido en el Módulo 1.

## 📖 Teoría

Un programa de computadora es como una receta de cocina:

| Concepto | Analogía cocina | En Python |
|----------|----------------|-----------|
| **Entrada** | Los ingredientes | `input()` |
| **Proceso** | Mezclar, hornear | Cálculos, operaciones |
| **Salida** | El pastel terminado | `print()` |

### Entrada: `input()`
`input()` detiene el programa y espera que el usuario escriba algo y presione Enter.
**MUY IMPORTANTE:** `input()` SIEMPRE devuelve texto (tipo `str` — Módulo 1), aunque el usuario escriba un número.

```python
nombre = input("¿Cómo te llamas? ")  # nombre es texto
edad = input("¿Cuántos años tienes? ")  # ¡edad también es TEXTO, no número!
```

Para usar números hay que **convertir** (el casting del Módulo 1):

```python
edad = int(input("¿Cuántos años tienes? "))      # int = número entero
altura = float(input("¿Cuánto mides en m? "))    # float = número con decimales
```

### Proceso
Es donde el programa "piensa": operaciones matemáticas, comparaciones, transformaciones.

```python
# Operadores básicos
suma = 5 + 3        # 8
resta = 10 - 4      # 6
multiplicacion = 6 * 7   # 42
division = 10 / 3   # 3.3333... (siempre da float)
division_entera = 10 // 3  # 3 (descarta decimales)
residuo = 10 % 3    # 1 (el resto de la división)
potencia = 2 ** 3   # 8 (2 elevado a 3)
```

Los dos raros son `//` y `%`, y son más útiles de lo que parecen:
- **`//` responde "¿cuántas veces cabe?"** — ¿130 minutos cuántas horas completas son? `130 // 60` = `2`.
- **`%` responde "¿cuánto sobra?"** — `130 % 60` = `10` minutos sobrantes.

### Salida: `print()`
Muestra resultados en pantalla. La forma moderna de combinar texto y variables son los **f-strings**:

```python
nombre = "Ana"
edad = 25
print(f"Hola {nombre}, tienes {edad} años")  # Hola Ana, tienes 25 años
print(f"En 10 años tendrás {edad + 10}")     # Puedes hacer cálculos adentro
```

## 💻 Ejemplos completos

### Ejemplo 1: Saludo personalizado
```python
# ENTRADA
nombre = input("Escribe tu nombre: ")
# PROCESO
saludo = f"¡Bienvenido/a, {nombre}!"
# SALIDA
print(saludo)
```

### Ejemplo 2: Calculadora de propina
```python
# ENTRADA
cuenta = float(input("Total de la cuenta: $"))
porcentaje = float(input("% de propina (ej. 15): "))
# PROCESO
propina = cuenta * (porcentaje / 100)
total = cuenta + propina
# SALIDA
print(f"Propina: ${propina:.2f}")   # :.2f = mostrar 2 decimales
print(f"Total a pagar: ${total:.2f}")
```

### Ejemplo 3: Convertidor de temperatura
```python
celsius = float(input("Temperatura en °C: "))
fahrenheit = (celsius * 9 / 5) + 32
print(f"{celsius}°C equivale a {fahrenheit}°F")
```

## ✏️ Ejercicios (resuélvelos en archivos .py)

1. **ejercicio2_1.py** — Pide al usuario su nombre y su comida favorita. Imprime: "Hola [nombre], a ti te gusta comer [comida]".
2. **ejercicio2_2.py** — Pide dos números y muestra su suma, resta, multiplicación y división.
3. **ejercicio2_3.py** — Pide el radio de un círculo y calcula su área (área = 3.1416 × radio²).
4. **ejercicio2_4.py** — Pide minutos totales y conviértelos a horas y minutos (pista: usa `//` y `%`). Ej: 130 minutos → 2 horas y 10 minutos.

## ✅ Para aprobar este módulo
Claude te preguntará:
- ¿Qué tipo de dato devuelve `input()` y por qué importa?
- ¿Cuál es la diferencia entre `/`, `//` y `%`?
- Un ejercicio nuevo de E-P-S para resolver sin ayuda.
