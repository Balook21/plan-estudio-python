# Módulo 6 — Funciones

> 📚 **Material de autoestudio completo.** Estudia a tu ritmo: teoría → ejemplos (ejecútalos tú) → ejercicios. Soluciones en la carpeta `soluciones/` (consúltalas SOLO después de intentar). Pregunta tus dudas a Claude en cualquier sesión y, cuando te sientas seguro, di "evalúame" para aprobar el módulo.

> Nota: en el Módulo 5 ya usaste funciones dentro de clases (métodos). Aquí formalizamos el concepto.

## 🎯 Objetivos
- Definir funciones con `def`, parámetros y `return`.
- Entender el alcance (scope) de las variables: locales vs globales.
- Usar parámetros por defecto, argumentos nombrados, `*args` y `**kwargs`.
- Entender la recursión.

## 📖 Teoría

### ¿Qué es una función?
Un bloque de código **con nombre y reutilizable**. En lugar de copiar y pegar el mismo código 5 veces, lo escribes una vez y lo "llamas" 5 veces.

```python
def saludar(nombre):          # def + nombre + parámetros
    """Saluda a la persona indicada."""   # docstring: documenta qué hace
    print(f"¡Hola, {nombre}!")

saludar("Ana")    # llamada — imprime: ¡Hola, Ana!
saludar("Luis")   # reutilización
```

### `return` — la función devuelve un resultado
```python
def sumar(a, b):
    return a + b      # devuelve el valor a quien llamó

resultado = sumar(3, 4)    # resultado = 7
print(sumar(10, 5) * 2)    # 30 — el valor devuelto se puede usar
```

**`print` vs `return`:** `print` solo MUESTRA en pantalla; `return` ENTREGA el valor para seguir usándolo. Una función sin `return` devuelve `None`.

```python
def f1(x): print(x * 2)     # muestra, devuelve None
def f2(x): return x * 2     # devuelve, no muestra

a = f1(5)    # imprime 10, pero a = None
b = f2(5)    # no imprime nada, pero b = 10
```

### Parámetros vs argumentos
```python
def potencia(base, exponente):   # base, exponente = PARÁMETROS (la definición)
    return base ** exponente

potencia(2, 3)                   # 2, 3 = ARGUMENTOS (los valores reales)
potencia(exponente=3, base=2)    # argumentos nombrados: el orden ya no importa
```

### Parámetros con valor por defecto
```python
def saludar(nombre, idioma="es"):
    if idioma == "es":
        return f"Hola, {nombre}"
    return f"Hello, {nombre}"

print(saludar("Ana"))            # Hola, Ana (usó el default)
print(saludar("Ana", "en"))      # Hello, Ana
```

### Alcance (scope): variables locales vs globales
```python
total = 100          # variable GLOBAL (vive fuera de funciones)

def calcular():
    impuesto = 16    # variable LOCAL: solo existe DENTRO de la función
    print(total)     # leer una global: ✅ permitido

calcular()
print(impuesto)      # ❌ ERROR: impuesto no existe aquí afuera
```
Regla práctica: las funciones deben recibir lo que necesitan por **parámetros** y entregar resultados por **return**, no manipular globales.

### `*args` y `**kwargs` — cantidad variable de argumentos
```python
def sumar_todos(*numeros):       # recibe los argumentos como tupla
    return sum(numeros)

print(sumar_todos(1, 2))         # 3
print(sumar_todos(1, 2, 3, 4))   # 10

def ficha(**datos):              # recibe argumentos nombrados como dict
    for clave, valor in datos.items():
        print(f"{clave}: {valor}")

ficha(nombre="Ana", edad=22)
```

### Recursión — una función que se llama a sí misma
Necesita SIEMPRE un **caso base** (cuándo parar) o se vuelve un "bucle infinito" de llamadas.

```python
def factorial(n):
    if n <= 1:                    # caso base: aquí se detiene
        return 1
    return n * factorial(n - 1)   # caso recursivo: se llama a sí misma

print(factorial(5))   # 120
# factorial(5) = 5 * factorial(4) = 5 * 4 * factorial(3) ... = 5*4*3*2*1
```
(¿Recuerdas la pila del Módulo 5.3? Cada llamada recursiva se apila; al llegar al caso base, se van desapilando.)

## 💻 Ejemplos completos

### Ejemplo 1: Refactorizar código repetido
```python
# ANTES: código repetido ❌
print(f"Área círculo 1: {3.1416 * 5 ** 2}")
print(f"Área círculo 2: {3.1416 * 8 ** 2}")

# DESPUÉS: con función ✅
def area_circulo(radio):
    PI = 3.1416
    return PI * radio ** 2

for r in [5, 8, 12]:
    print(f"Área con radio {r}: {area_circulo(r):.2f}")
```

### Ejemplo 2: Funciones que se ayudan entre sí
```python
def es_par(n):
    return n % 2 == 0

def filtrar_pares(numeros):
    pares = []
    for n in numeros:
        if es_par(n):
            pares.append(n)
    return pares

print(filtrar_pares([3, 8, 5, 12, 7, 6]))   # [8, 12, 6]
```

### Ejemplo 3: Devolver varios valores
```python
def estadisticas(numeros):
    return min(numeros), max(numeros), sum(numeros) / len(numeros)

minimo, maximo, promedio = estadisticas([4, 8, 15, 16, 23, 42])
print(f"Min: {minimo}, Max: {maximo}, Prom: {promedio:.1f}")
```

## ✏️ Ejercicios

1. **ejercicio6_1.py** — Función `celsius_a_fahrenheit(c)` que devuelva la conversión. Úsala en un bucle para una tabla de -10°C a 40°C de 10 en 10.
2. **ejercicio6_2.py** — Función `es_primo(n)` que devuelva True/False. Úsala para imprimir los primos del 1 al 50.
3. **ejercicio6_3.py** — Función `aplicar_descuento(precio, porcentaje=10)` con parámetro por defecto.
4. **ejercicio6_4.py** — Función recursiva `cuenta_regresiva(n)` que imprima n, n-1, ... 1, "¡Despegue!".
5. **ejercicio6_5.py** — Refactoriza tu cajero del Módulo 3 (ejercicio3_4) usando funciones: `mostrar_menu()`, `retirar(saldo, monto)`, `depositar(saldo, monto)`.

## ✅ Para aprobar este módulo
- ¿Diferencia entre `print` y `return`?
- ¿Qué es una variable local? ¿Qué pasa si la usas fuera de la función?
- ¿Qué necesita toda recursión para no ser infinita?
- Ejercicio nuevo sin ayuda.

