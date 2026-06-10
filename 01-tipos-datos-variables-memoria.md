# Módulo 1 — Tipos de Datos, Variables, Constantes y Memoria

> 📚 **Material de autoestudio completo.** Estudia a tu ritmo: teoría → ejemplos (ejecútalos tú) → ejercicios. Soluciones en la carpeta `soluciones/` (consúltalas SOLO después de intentar). Pregunta tus dudas a Claude en cualquier sesión y, cuando te sientas seguro, di "evalúame" para aprobar el módulo.

## 🎯 Objetivos
- Conocer los tipos de datos básicos de Python y cuándo usar cada uno.
- Convertir entre tipos (casting) y entender los errores de conversión.
- Entender qué es una variable y cómo se guarda en la memoria RAM.
- Entender qué es una constante y la convención en Python.
- Comprender las referencias (por qué dos variables pueden "apuntar" al mismo dato).

> 💡 En este módulo usaremos `print()` solo para ver resultados en pantalla. Se estudia a fondo en el Módulo 2.

## 📖 Teoría

### ¿Qué es la memoria RAM?
Imagina la memoria como un **mueble gigante con millones de cajones numerados**. Cada cajón tiene una dirección (su número) y puede guardar un dato. Cuando tu programa corre, vive en esos cajones.

### ¿Qué es una variable?
Una variable es una **etiqueta con nombre** que apunta a un cajón de la memoria.

```python
edad = 25
```

Lo que pasa por dentro:
1. Python guarda el valor `25` en algún cajón de la memoria (ej. dirección 0x7f3a).
2. Crea la etiqueta `edad` y la "amarra" a ese cajón.
3. Cuando escribes `edad`, Python va al cajón y trae el `25`.

```
  MEMORIA RAM
  ┌──────────────┐
  │ dirección    │  valor
  │ 0x7f3a   ──→ │   25     ←── etiqueta: "edad"
  │ 0x7f3b   ──→ │  "Ana"   ←── etiqueta: "nombre"
  └──────────────┘
```

Puedes ver la dirección real con `id()`:
```python
edad = 25
print(id(edad))  # imprime algo como 140711234567890
```

---

## 🧱 Tipos de Datos

Cada dato en Python tiene un **tipo**, que define qué es y qué operaciones se pueden hacer con él. Puedes preguntarle a Python el tipo de cualquier cosa con `type()`.

### Resumen de tipos básicos

| Tipo | Nombre | Ejemplos | Para qué sirve |
|------|--------|----------|----------------|
| `int` | Entero | `42`, `-7`, `0` | Contar cosas completas |
| `float` | Decimal (punto flotante) | `3.14`, `-0.5`, `2.0` | Medidas, dinero, promedios |
| `str` | Cadena de texto | `"hola"`, `'Ana'` | Nombres, mensajes, texto |
| `bool` | Booleano | `True`, `False` | Decisiones sí/no |
| `NoneType` | Nada | `None` | "Aquí no hay valor todavía" |

### `int` — números enteros
Sin decimales, positivos o negativos. En Python pueden ser tan grandes como quieras (no hay límite).

```python
poblacion = 8000000
deuda = -1500
print(type(poblacion))    # <class 'int'>
```

Truco de legibilidad: puedes usar `_` como separador de miles: `8_000_000`.

### `float` — números con decimales
```python
precio = 19.99
temperatura = -3.5
mitad = 1 / 2          # 0.5 — la división SIEMPRE da float, aunque sea exacta
print(type(precio))    # <class 'float'>
```

⚠️ Los floats tienen **precisión limitada** (así funcionan en TODAS las computadoras, no solo Python):
```python
print(0.1 + 0.2)   # 0.30000000000000004 — ¡no exactamente 0.3!
```
Por eso para dinero serio se usan técnicas especiales; por ahora solo recuerda: no compares floats con `==` esperando exactitud.

### `str` — cadenas de texto
Cualquier texto entre comillas (simples o dobles, da igual, pero sé consistente).

```python
nombre = "Ana"
apellido = 'García'
vacio = ""                      # cadena vacía: válida, longitud 0

# Operaciones con cadenas:
completo = nombre + " " + apellido   # concatenar (pegar): "Ana García"
risa = "ja" * 3                      # repetir: "jajaja"
print(len(completo))                 # longitud: 10 caracteres

# Acceder a caracteres por posición (¡empieza en 0!):
print(nombre[0])    # 'A'  — primer carácter
print(nombre[-1])   # 'a'  — último carácter

# Métodos útiles (no modifican el original, devuelven uno nuevo):
print(nombre.upper())        # "ANA"
print(nombre.lower())        # "ana"
print("  hola  ".strip())    # "hola" — quita espacios de los bordes
print("a,b,c".split(","))    # ['a', 'b', 'c'] — corta en pedazos
```

⚠️ `"25"` es TEXTO, no número. `"25" + "5"` da `"255"` (los pega), no `30`.

### `bool` — verdadero o falso
Solo dos valores posibles: `True` y `False` (con mayúscula inicial). Son la base de las decisiones (Módulo 3).

```python
es_mayor = True
tiene_descuento = False
print(10 > 3)      # True — las comparaciones producen bools
print(type(True))  # <class 'bool'>
```

### `None` — la ausencia de valor
Representa "nada" o "todavía no hay dato". No es cero, no es texto vacío: es la ausencia misma.

```python
ganador = None      # aún no sabemos quién ganó
print(ganador)      # None
```

---

## 🔄 Conversión de tipos (casting)

Convertir un dato de un tipo a otro. Cada tipo tiene su función conversora:

| Función | Convierte a | Ejemplo | Resultado |
|---------|------------|---------|-----------|
| `int(x)` | entero | `int("25")` | `25` |
| | | `int(3.9)` | `3` ⚠️ trunca, NO redondea |
| `float(x)` | decimal | `float("3.14")` | `3.14` |
| | | `float(5)` | `5.0` |
| `str(x)` | texto | `str(42)` | `"42"` |
| `bool(x)` | booleano | `bool(0)`, `bool("")` | `False` |
| | | `bool(7)`, `bool("hola")` | `True` |

```python
# El caso más común: texto → número para hacer matemáticas
texto = "100"
numero = int(texto)
print(numero + 50)        # 150 ✅

# Y al revés: número → texto para concatenar
edad = 25
mensaje = "Tengo " + str(edad) + " años"   # sin str() daría error
```

⚠️ **Conversiones imposibles lanzan error:**
```python
int("hola")     # 💥 ValueError: no es un número
int("3.14")     # 💥 ValueError: int() no entiende el punto (usa float primero)
float("3.14")   # ✅ 3.14
```

Regla de `bool()`: el cero, el texto vacío `""` y `None` son `False`; **todo lo demás** es `True`.

---

### Reasignación: la etiqueta se puede mover
```python
x = 10      # x apunta al cajón con 10
x = "hola"  # ahora x apunta a OTRO cajón con "hola"; el 10 queda huérfano
```
Una variable puede cambiar de tipo al reasignarla (Python es de "tipado dinámico"). Cuando un valor se queda sin etiquetas, el **recolector de basura** (garbage collector) libera ese cajón automáticamente.

### Constantes
Una constante es un valor que **no debe cambiar** durante el programa. Python NO tiene constantes reales: es una **convención** escribirlas en MAYÚSCULAS, y los programadores acuerdan no modificarlas.

```python
PI = 3.14159
IVA = 0.16
DIAS_SEMANA = 7
```

### Referencias: dos etiquetas, un cajón
```python
a = [1, 2, 3]
b = a          # b NO es una copia: es OTRA etiqueta al MISMO cajón
b.append(4)
print(a)       # [1, 2, 3, 4]  ← ¡a también cambió!
```
Esto pasa con tipos **mutables** (listas, diccionarios — los verás a fondo en el Módulo 5). Con tipos **inmutables** (int, str, float, bool) no hay problema porque no se pueden modificar, solo reemplazar.

### Reglas para nombrar variables
- ✅ `nombre_usuario`, `total2`, `_temporal` (snake_case es el estilo de Python)
- ❌ `2total` (no puede empezar con número), `mi-variable` (sin guiones), `class` (palabra reservada)

## 💻 Ejemplos completos

### Ejemplo 1: Ficha de datos con todos los tipos
```python
nombre = "Ana"            # str
edad = 22                 # int
estatura = 1.65           # float
estudia = True            # bool
mascota = None            # NoneType — aún no tiene

print(nombre, type(nombre))
print(edad, type(edad))
print(estatura, type(estatura))
print(estudia, type(estudia))
print(mascota, type(mascota))
```

### Ejemplo 2: Constantes y conversiones en acción
```python
PRECIO_BOLETO = 150.0     # constante (convención: mayúsculas)
IVA = 0.16

cantidad = 4                            # int
subtotal = PRECIO_BOLETO * cantidad     # float * int → float
total = subtotal * (1 + IVA)
ticket = "Total: $" + str(total)        # número → texto para concatenar
print(ticket)
```

### Ejemplo 3: Intercambio de valores
```python
a = "agua"
b = "aceite"
print(f"a={a}, b={b}")
a, b = b, a   # ¡Python permite intercambiar en una línea!
print(f"a={a}, b={b}")
```

### Ejemplo 4: Mutables vs inmutables
```python
# Inmutable (int): no se afectan entre sí
x = 5
y = x
y = y + 1
print(x, y)   # 5 6

# Mutable (lista): ¡cuidado!
lista1 = [1, 2]
lista2 = lista1
lista2.append(3)
print(lista1, lista2)   # [1, 2, 3] [1, 2, 3]

# Para copiar de verdad:
lista3 = lista1.copy()
lista3.append(99)
print(lista1, lista3)   # [1, 2, 3] [1, 2, 3, 99]
```

## ✏️ Ejercicios

1. **ejercicio1_1.py** — Crea variables para tu nombre (str), edad (int), estatura (float), si te gusta programar (bool) y tu segundo apellido como `None`. Imprime cada una con su tipo usando `type()`.
2. **ejercicio1_2.py** — Sin ejecutar, predice el tipo y valor del resultado de cada línea (escríbelo en comentarios), luego verifica con `print()` y `type()`:
   ```python
   a = 10 / 2
   b = "3" + "4"
   c = int("3") + int("4")
   d = str(10) * 3
   e = bool("")
   ```
3. **ejercicio1_3.py** — Define la constante `GRAVEDAD = 9.81` y una variable `masa = 70`. Calcula el peso (peso = masa × gravedad) y construye el texto `"El peso es: X newtons"` usando `str()`.
4. **ejercicio1_4.py** — Sin ejecutarlo primero, predice qué imprime este código y escribe tu predicción en un comentario. Luego ejecútalo y verifica:
   ```python
   a = [10, 20]
   b = a
   c = a.copy()
   b.append(30)
   c.append(99)
   print(a)
   print(b)
   print(c)
   ```
5. **ejercicio1_5.py** — Usa `id()` para demostrar que después de `b = a` (con una lista), `a` y `b` apuntan al mismo lugar de memoria, pero `c = a.copy()` apunta a otro.

## ✅ Para aprobar este módulo
- Identificar el tipo de cualquier valor (`42`, `"42"`, `4.2`, `True`, `None`).
- ¿Qué hace `int("3.5")`? ¿Y `int(3.9)`? ¿Y `"5" + "5"`?
- ¿Qué relación hay entre una variable y la memoria RAM?
- ¿Python tiene constantes verdaderas? ¿Cuál es la convención?
- ¿Qué imprime un código con listas compartidas (mutables)?
- Ejercicio nuevo sin ayuda.
