# 🔑 Soluciones Módulo 6 — Funciones

> ⚠️ Consulta esto SOLO después de intentar cada ejercicio en serio.

## ejercicio6_1.py
```python
def celsius_a_fahrenheit(c):
    return (c * 9 / 5) + 32

for celsius in range(-10, 41, 10):       # -10, 0, 10, 20, 30, 40
    print(f"{celsius:>4}°C = {celsius_a_fahrenheit(celsius):>6.1f}°F")
```

## ejercicio6_2.py
```python
def es_primo(n):
    if n < 2:                              # 0 y 1 no son primos
        return False
    for divisor in range(2, int(n ** 0.5) + 1):   # basta revisar hasta √n
        if n % divisor == 0:
            return False                   # encontró un divisor → no es primo
    return True

for numero in range(1, 51):
    if es_primo(numero):
        print(numero, end=" ")
# 2 3 5 7 11 13 17 19 23 29 31 37 41 43 47
```

## ejercicio6_3.py
```python
def aplicar_descuento(precio, porcentaje=10):
    return precio * (1 - porcentaje / 100)

print(aplicar_descuento(200))        # 180.0 — usó el 10% por defecto
print(aplicar_descuento(200, 25))    # 150.0
print(aplicar_descuento(precio=500, porcentaje=50))   # 250.0 — nombrados
```

## ejercicio6_4.py
```python
def cuenta_regresiva(n):
    if n == 0:                  # caso base: aquí se detiene la recursión
        print("¡Despegue! 🚀")
        return
    print(n)
    cuenta_regresiva(n - 1)     # caso recursivo: acercarse al caso base

cuenta_regresiva(5)
# 5 4 3 2 1 ¡Despegue! 🚀
```

## ejercicio6_5.py
```python
def mostrar_menu():
    print("\n1) Retirar  2) Depositar  3) Ver saldo  4) Salir")
    return input("Elige: ")

def retirar(saldo, monto):
    """Devuelve el nuevo saldo (o el mismo si la operación falla)."""
    if monto % 100 != 0:
        print("El monto debe ser múltiplo de 100")
        return saldo
    if monto > saldo:
        print("Fondos insuficientes")
        return saldo
    print(f"Retiraste ${monto:.2f}")
    return saldo - monto

def depositar(saldo, monto):
    if monto <= 0:
        print("Monto inválido")
        return saldo
    print(f"Depositaste ${monto:.2f}")
    return saldo + monto

# Programa principal
saldo = 5000.0
while True:
    opcion = mostrar_menu()
    if opcion == "1":
        saldo = retirar(saldo, float(input("Monto: $")))
    elif opcion == "2":
        saldo = depositar(saldo, float(input("Monto: $")))
    elif opcion == "3":
        print(f"Saldo actual: ${saldo:.2f}")
    elif opcion == "4":
        break

# Observa el patrón: las funciones RECIBEN el saldo y DEVUELVEN el nuevo.
# No usan variables globales — eso las hace fáciles de probar y entender.
```
