# 🔑 Soluciones Módulo 7 — Programación Orientada a Objetos

> ⚠️ Consulta esto SOLO después de intentar cada ejercicio en serio.

## ejercicio7_1.py
```python
class Rectangulo:
    def __init__(self, base, altura):
        self.base = base
        self.altura = altura

    def area(self):
        return self.base * self.altura

    def perimetro(self):
        return 2 * (self.base + self.altura)

r = Rectangulo(4, 3)
print(f"Área: {r.area()}")           # 12
print(f"Perímetro: {r.perimetro()}") # 14
```

## ejercicio7_2.py
```python
class Estudiante:
    def __init__(self, nombre):
        self.nombre = nombre
        self.calificaciones = []

    def agregar_nota(self, nota):
        if 0 <= nota <= 100:
            self.calificaciones.append(nota)
        else:
            print(f"Nota inválida: {nota}")

    def promedio(self):
        if not self.calificaciones:       # evitar división entre cero
            return 0
        return sum(self.calificaciones) / len(self.calificaciones)

    def __str__(self):
        return f"{self.nombre} — promedio: {self.promedio():.1f}"

ana = Estudiante("Ana")
ana.agregar_nota(90)
ana.agregar_nota(85)
ana.agregar_nota(150)    # Nota inválida: 150
print(ana)               # Ana — promedio: 87.5
```

## ejercicio7_3.py
```python
class Vehiculo:
    def __init__(self, marca, modelo):
        self.marca = marca
        self.modelo = modelo

    def describir(self):
        print(f"Vehículo {self.marca} {self.modelo}")

class Auto(Vehiculo):
    def __init__(self, marca, modelo, num_puertas):
        super().__init__(marca, modelo)      # constructor del padre
        self.num_puertas = num_puertas

    def describir(self):                     # sobreescritura
        print(f"Auto {self.marca} {self.modelo}, {self.num_puertas} puertas")

class Moto(Vehiculo):
    def __init__(self, marca, modelo, cilindrada):
        super().__init__(marca, modelo)
        self.cilindrada = cilindrada

    def describir(self):
        print(f"Moto {self.marca} {self.modelo}, {self.cilindrada}cc")

# Polimorfismo: misma llamada, comportamiento distinto
vehiculos = [
    Auto("Toyota", "Corolla", 4),
    Moto("Yamaha", "R3", 321),
    Auto("Honda", "Civic", 2),
]
for v in vehiculos:
    v.describir()
```

## ejercicio7_4.py
```python
class Termostato:
    def __init__(self):
        self.__temperatura = 22       # privada: nadie la toca directo

    def subir(self):
        if self.__temperatura < 30:
            self.__temperatura += 1
        else:
            print("Temperatura máxima alcanzada (30°)")

    def bajar(self):
        if self.__temperatura > 16:
            self.__temperatura -= 1
        else:
            print("Temperatura mínima alcanzada (16°)")

    def consultar(self):
        return self.__temperatura

t = Termostato()
for _ in range(12):
    t.subir()                 # a partir de 30 imprime el aviso
print(t.consultar())          # 30 — nunca lo rebasó: eso es encapsulamiento
```

## ejercicio7_5.py
```python
class Agenda:
    def __init__(self):
        self.__contactos = {}         # el dict queda protegido adentro

    def agregar(self, nombre, telefono):
        self.__contactos[nombre] = telefono

    def buscar(self, nombre):
        return self.__contactos.get(nombre)   # None si no existe

    def eliminar(self, nombre):
        if nombre in self.__contactos:
            del self.__contactos[nombre]
            return True
        return False

    def listar(self):
        for nombre, telefono in self.__contactos.items():
            print(f"  {nombre}: {telefono}")

agenda = Agenda()
agenda.agregar("Ana", "555-1234")
agenda.agregar("Luis", "555-9876")
agenda.listar()
print(agenda.buscar("Ana"))      # 555-1234
agenda.eliminar("Luis")
agenda.listar()

# Compara con el ejercicio 5.1: la MISMA lógica, pero ahora los datos
# y las operaciones viven juntos en una clase. Eso es encapsulamiento.
```
