# 🔑 Soluciones Módulo 2 — Entrada, Proceso, Salida

> ⚠️ Consulta esto SOLO después de intentar cada ejercicio en serio.

## ejercicio2_1.py
```python
# ENTRADA
nombre = input("¿Cómo te llamas? ")
comida = input("¿Cuál es tu comida favorita? ")
# SALIDA (el "proceso" aquí es solo armar el mensaje)
print(f"Hola {nombre}, a ti te gusta comer {comida}")
```

## ejercicio2_2.py
```python
# ENTRADA — float para aceptar decimales
n1 = float(input("Primer número: "))
n2 = float(input("Segundo número: "))
# PROCESO Y SALIDA
print(f"Suma: {n1 + n2}")
print(f"Resta: {n1 - n2}")
print(f"Multiplicación: {n1 * n2}")
print(f"División: {n1 / n2}")
# Nota: si n2 es 0, la división lanza ZeroDivisionError.
# En el Módulo 3 aprenderás a validarlo con if.
```

## ejercicio2_3.py
```python
PI = 3.1416
radio = float(input("Radio del círculo: "))
area = PI * radio ** 2        # ** tiene prioridad sobre *
print(f"El área es: {area:.2f}")
```

## ejercicio2_4.py
```python
minutos_totales = int(input("Minutos totales: "))

horas = minutos_totales // 60     # ¿cuántas horas COMPLETAS caben?
minutos = minutos_totales % 60    # ¿cuántos minutos SOBRAN?

print(f"{minutos_totales} minutos = {horas} horas y {minutos} minutos")
# Prueba: 130 → 130//60 = 2 horas, 130%60 = 10 minutos ✅
```
