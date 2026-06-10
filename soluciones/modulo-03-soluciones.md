# 🔑 Soluciones Módulo 3 — Sentencias de Control

> ⚠️ Consulta esto SOLO después de intentar cada ejercicio en serio.

## ejercicio3_1.py
```python
numero = float(input("Escribe un número: "))

if numero > 0:
    print("Es positivo")
elif numero < 0:
    print("Es negativo")
else:
    print("Es cero")
```

## ejercicio3_2.py
```python
numero = int(input("Escribe un número entero: "))

if numero % 2 == 0:       # si el residuo de dividir entre 2 es 0 → par
    print(f"{numero} es PAR")
else:
    print(f"{numero} es IMPAR")
```

## ejercicio3_3.py
```python
a = float(input("Primer número: "))
b = float(input("Segundo número: "))
c = float(input("Tercer número: "))

if a >= b and a >= c:
    mayor = a
elif b >= a and b >= c:
    mayor = b
else:
    mayor = c

print(f"El mayor es: {mayor}")
```

## ejercicio3_4.py
```python
SALDO_INICIAL = 5000
monto = float(input("Monto a retirar: $"))

if monto % 100 != 0:
    print("Error: el monto debe ser múltiplo de 100")
elif monto > SALDO_INICIAL:
    print("Error: fondos insuficientes")
else:
    nuevo_saldo = SALDO_INICIAL - monto
    print(f"Retiro exitoso. Nuevo saldo: ${nuevo_saldo:.2f}")

# Orden de validaciones: primero formato (múltiplo de 100),
# luego fondos. El orden de los elif define la prioridad de los errores.
```

## ejercicio3_5.py
```python
anio = int(input("Año: "))

# Regla: divisible entre 4, EXCEPTO los divisibles entre 100,
# A MENOS que también sean divisibles entre 400.
if (anio % 4 == 0 and anio % 100 != 0) or (anio % 400 == 0):
    print(f"{anio} ES bisiesto")
else:
    print(f"{anio} NO es bisiesto")

# Pruebas: 2000 → sí (divisible entre 400)
#          1900 → no (divisible entre 100 pero no entre 400)
#          2024 → sí (divisible entre 4, no entre 100)
```
