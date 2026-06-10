# 🔑 Soluciones Módulo 4 — Sentencias Repetitivas

> ⚠️ Consulta esto SOLO después de intentar cada ejercicio en serio.

## ejercicio4_1.py — FizzBuzz
```python
for n in range(1, 101):
    if n % 3 == 0 and n % 5 == 0:    # ⚠️ esta condición va PRIMERO
        print("FizzBuzz")
    elif n % 3 == 0:
        print("Fizz")
    elif n % 5 == 0:
        print("Buzz")
    else:
        print(n)

# ¿Por qué "ambos" va primero? Porque si revisas %3 primero,
# el 15 imprimiría "Fizz" y nunca llegaría a "FizzBuzz".
```

## ejercicio4_2.py — Promedio
```python
suma = 0                         # acumulador
for i in range(1, 6):            # 5 vueltas: 1,2,3,4,5
    nota = float(input(f"Calificación {i}: "))
    suma += nota

promedio = suma / 5
print(f"Promedio: {promedio:.2f}")
```

## ejercicio4_3.py — Factorial
```python
n = int(input("Número: "))

factorial = 1                    # acumulador multiplicativo (¡inicia en 1, no 0!)
for i in range(1, n + 1):        # n+1 porque range excluye el final
    factorial *= i

print(f"{n}! = {factorial}")
# 5! = 120
```

## ejercicio4_4.py — Menú
```python
while True:
    print("\n1) Saludar")
    print("2) Hora")
    print("3) Salir")
    opcion = input("Elige: ")

    if opcion == "1":
        nombre = input("¿Tu nombre? ")
        print(f"¡Hola, {nombre}!")
    elif opcion == "2":
        import datetime
        print(f"Son las {datetime.datetime.now().strftime('%H:%M')}")
    elif opcion == "3":
        print("¡Adiós!")
        break                    # única salida del while True
    else:
        print("Opción inválida")
```

## ejercicio4_5.py — Triángulo
```python
altura = int(input("Altura: "))

for fila in range(1, altura + 1):
    print("*" * fila)            # versión pythónica

# Versión con bucles anidados (la idea "clásica"):
for fila in range(1, altura + 1):
    linea = ""
    for col in range(fila):      # la fila N tiene N asteriscos
        linea += "*"
    print(linea)
```

## ejercicio4_6.py — Centinela
```python
suma = 0
cantidad = 0

while True:
    dato = input("Número (o 'fin'): ")
    if dato == "fin":
        break
    suma += float(dato)
    cantidad += 1

if cantidad > 0:                     # evitar división entre cero
    print(f"Suma: {suma}")
    print(f"Cantidad: {cantidad}")
    print(f"Promedio: {suma / cantidad:.2f}")
else:
    print("No ingresaste números")
```
