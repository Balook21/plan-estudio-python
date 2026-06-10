# 🔑 Soluciones Módulo 1 — Tipos de Datos, Variables y Memoria

> ⚠️ Consulta esto SOLO después de intentar cada ejercicio en serio. Equivocarse e intentar de nuevo es donde ocurre el aprendizaje.

## ejercicio1_1.py
```python
nombre = "Carlos"
edad = 28
estatura = 1.75
me_gusta_programar = True
segundo_apellido = None

print(nombre, type(nombre))                  # Carlos <class 'str'>
print(edad, type(edad))                      # 28 <class 'int'>
print(estatura, type(estatura))              # 1.75 <class 'float'>
print(me_gusta_programar, type(me_gusta_programar))  # True <class 'bool'>
print(segundo_apellido, type(segundo_apellido))      # None <class 'NoneType'>
```

## ejercicio1_2.py
```python
a = 10 / 2      # 5.0, float — la división SIEMPRE da float aunque sea exacta
b = "3" + "4"   # "34", str — con textos, + concatena (pega)
c = int("3") + int("4")   # 7, int — conversión primero, suma después
d = str(10) * 3  # "101010", str — repetir texto 3 veces
e = bool("")     # False, bool — el texto vacío es "falsy"

print(a, type(a))
print(b, type(b))
print(c, type(c))
print(d, type(d))
print(e, type(e))
```

## ejercicio1_3.py
```python
GRAVEDAD = 9.81          # constante: mayúsculas por convención
masa = 70

peso = masa * GRAVEDAD   # int * float → float
mensaje = "El peso es: " + str(peso) + " newtons"   # sin str() daría TypeError
print(mensaje)           # El peso es: 686.7 newtons
```

## ejercicio1_4.py
```python
# Predicción razonada:
# b = a       → b es OTRA etiqueta del MISMO cajón que a
# c = a.copy() → c es un cajón NUEVO con una copia
# b.append(30) → modifica el cajón compartido: afecta a 'a' y 'b'
# c.append(99) → modifica solo el cajón de c

a = [10, 20]
b = a
c = a.copy()
b.append(30)
c.append(99)
print(a)   # [10, 20, 30]      ← cambió por culpa de b
print(b)   # [10, 20, 30]      ← mismo cajón que a
print(c)   # [10, 20, 99]      ← independiente
```

## ejercicio1_5.py
```python
a = [1, 2, 3]
b = a          # misma referencia
c = a.copy()   # copia independiente

print(id(a))   # ej. 2104339725632
print(id(b))   # MISMO número que a → mismo cajón
print(id(c))   # número DIFERENTE → otro cajón

print(id(a) == id(b))   # True
print(id(a) == id(c))   # False
# También existe el operador 'is': a is b → True, a is c → False
```
