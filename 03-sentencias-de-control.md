# Módulo 3 — Sentencias de Control (if / elif / else)

> 📚 **Material de autoestudio completo.** Estudia a tu ritmo: teoría → ejemplos (ejecútalos tú) → ejercicios. Soluciones en la carpeta `soluciones/` (consúltalas SOLO después de intentar). Pregunta tus dudas a Claude en cualquier sesión y, cuando te sientas seguro, di "evalúame" para aprobar el módulo.

## 🎯 Objetivos
- Hacer que el programa **tome decisiones** según condiciones.
- Dominar operadores de comparación y lógicos.
- Usar `if`, `elif`, `else` y `match` (Python 3.10+).

## 📖 Teoría

Hasta ahora tus programas son una línea recta: se ejecutan de arriba a abajo. Las sentencias de control crean **bifurcaciones en el camino**: "si pasa esto, haz aquello; si no, haz otra cosa".

### Operadores de comparación (devuelven `True` o `False`)

| Operador | Significado | Ejemplo | Resultado |
|----------|-------------|---------|-----------|
| `==` | igual a | `5 == 5` | `True` |
| `!=` | diferente de | `5 != 3` | `True` |
| `>` | mayor que | `5 > 8` | `False` |
| `<` | menor que | `2 < 9` | `True` |
| `>=` | mayor o igual | `5 >= 5` | `True` |
| `<=` | menor o igual | `4 <= 3` | `False` |

⚠️ **Error clásico:** `=` asigna, `==` compara. `if x = 5:` es un error de sintaxis.

### Operadores lógicos (combinan condiciones)

| Operador | Significado | Ejemplo |
|----------|-------------|---------|
| `and` | ambas deben ser True | `edad >= 18 and tiene_id` |
| `or` | al menos una True | `es_sabado or es_domingo` |
| `not` | invierte | `not esta_lloviendo` |

### Estructura `if / elif / else`

```python
if condicion1:
    # se ejecuta si condicion1 es True
elif condicion2:
    # se ejecuta si condicion1 fue False y condicion2 es True
else:
    # se ejecuta si TODAS las anteriores fueron False
```

⚠️ **La indentación (los 4 espacios) ES OBLIGATORIA en Python.** Define qué código pertenece a cada bloque.

### `match` (Python 3.10+) — alternativa para muchos casos exactos
```python
dia = input("Día de la semana: ").lower()
match dia:
    case "sabado" | "domingo":
        print("¡Fin de semana!")
    case "viernes":
        print("Casi...")
    case _:
        print("Día laboral")
```

## 💻 Ejemplos completos

### Ejemplo 1: Mayoría de edad
```python
edad = int(input("Tu edad: "))
if edad >= 18:
    print("Eres mayor de edad")
else:
    print(f"Eres menor de edad, te faltan {18 - edad} años")
```

### Ejemplo 2: Calificaciones con elif
```python
nota = float(input("Calificación (0-100): "))
if nota >= 90:
    letra = "A"
elif nota >= 80:
    letra = "B"
elif nota >= 70:
    letra = "C"
elif nota >= 60:
    letra = "D"
else:
    letra = "F"
print(f"Tu letra es: {letra}")
```
**Nota:** los `elif` se evalúan en orden y se detienen en el primero que sea `True`. Por eso no hace falta escribir `nota >= 80 and nota < 90`.

### Ejemplo 3: Condiciones combinadas
```python
edad = int(input("Edad: "))
acompanado = input("¿Vienes con un adulto? (s/n): ") == "s"

if edad >= 13 or (edad >= 8 and acompanado):
    print("Puedes subir a la montaña rusa")
else:
    print("Lo siento, no puedes subir")
```

### Ejemplo 4: if anidados (un if dentro de otro)
```python
usuario = input("Usuario: ")
if usuario == "admin":
    clave = input("Contraseña: ")
    if clave == "1234":
        print("Acceso concedido")
    else:
        print("Contraseña incorrecta")
else:
    print("Usuario no reconocido")
```

## ✏️ Ejercicios

1. **ejercicio3_1.py** — Pide un número y di si es positivo, negativo o cero.
2. **ejercicio3_2.py** — Pide un número y di si es par o impar (pista: `numero % 2 == 0`).
3. **ejercicio3_3.py** — Pide tres números y muestra cuál es el mayor (sin usar `max()`).
4. **ejercicio3_4.py** — Cajero: pide un monto a retirar. Si es mayor al saldo (inicia en $5000), muestra error. Si es válido, muestra el nuevo saldo. Si el monto no es múltiplo de 100 (`% 100 != 0`), rechaza la operación.
5. **ejercicio3_5.py** — Pide un año y determina si es bisiesto: es bisiesto si es divisible entre 4, EXCEPTO los divisibles entre 100, A MENOS que también sean divisibles entre 400. (2000 sí, 1900 no, 2024 sí).

## ✅ Para aprobar este módulo
- ¿Diferencia entre `=` y `==`?
- ¿Cuándo se ejecuta el bloque `else`? ¿Y un `elif`?
- Evaluar expresiones con `and`/`or`/`not` mentalmente.
- Ejercicio nuevo sin ayuda.

