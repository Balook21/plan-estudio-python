# Módulo 7 — Programación Orientada a Objetos (POO)

> 📚 **Material de autoestudio completo.** Estudia a tu ritmo: teoría → ejemplos (ejecútalos tú) → ejercicios. Soluciones en la carpeta `soluciones/` (consúltalas SOLO después de intentar). Pregunta tus dudas a Claude en cualquier sesión y, cuando te sientas seguro, di "evalúame" para aprobar el módulo.

## 🎯 Objetivos
- Entender clase, objeto, atributo y método.
- Usar `__init__`, `self` y métodos especiales (`__str__`).
- Dominar los 4 pilares: **encapsulamiento, abstracción, herencia, polimorfismo**.

## 📖 Teoría

### Clase y objeto
- **Clase** = el molde/plano (la receta del pastel).
- **Objeto (instancia)** = lo construido con el molde (cada pastel real).

```python
class Perro:                              # la clase (molde)
    def __init__(self, nombre, edad):     # constructor: se ejecuta al crear
        self.nombre = nombre              # atributo (dato del objeto)
        self.edad = edad

    def ladrar(self):                     # método (acción del objeto)
        print(f"{self.nombre} dice: ¡Guau!")

# Crear objetos (instancias)
firulais = Perro("Firulais", 3)
luna = Perro("Luna", 1)

firulais.ladrar()        # Firulais dice: ¡Guau!
luna.ladrar()            # Luna dice: ¡Guau!
print(firulais.edad)     # 3
```

### ¿Qué es `self`?
Es la referencia al objeto **que está ejecutando el método**. Cuando llamas `firulais.ladrar()`, Python lo traduce a `Perro.ladrar(firulais)` — `self` ES firulais. Por eso `self.nombre` significa "el nombre de ESTE perro".

### `__str__` — cómo se imprime tu objeto
```python
class Perro:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad

    def __str__(self):
        return f"Perro({self.nombre}, {self.edad} años)"

print(Perro("Luna", 1))   # Perro(Luna, 1 años) — sin __str__ imprimiría <__main__.Perro object at 0x...>
```

---

## Los 4 pilares de la POO

### Pilar 1: Encapsulamiento
Proteger los datos internos: que solo se modifiquen de forma controlada. En Python, el prefijo `_` significa "privado por convención" y `__` activa protección real (name mangling).

```python
class CuentaBancaria:
    def __init__(self, titular):
        self.titular = titular
        self.__saldo = 0          # privado: no tocar desde afuera

    def depositar(self, monto):
        if monto <= 0:
            print("Monto inválido")     # ¡validación! por eso encapsulamos
            return
        self.__saldo += monto

    def retirar(self, monto):
        if monto > self.__saldo:
            print("Fondos insuficientes")
            return
        self.__saldo -= monto

    def consultar(self):
        return self.__saldo

cuenta = CuentaBancaria("Ana")
cuenta.depositar(500)
cuenta.retirar(200)
print(cuenta.consultar())    # 300
# cuenta.__saldo = 9999999   # ❌ AttributeError: no se puede directamente
```

### Pilar 2: Abstracción
Exponer QUÉ hace algo y ocultar CÓMO lo hace. Cuando usas `cuenta.depositar(500)` no necesitas saber cómo guarda el saldo por dentro — igual que manejas un auto sin saber de motores. Las clases bien diseñadas son "cajas negras" con botones claros.

### Pilar 3: Herencia
Una clase hija **hereda** atributos y métodos de la clase padre, y puede agregar o modificar.

```python
class Animal:                          # clase PADRE
    def __init__(self, nombre):
        self.nombre = nombre

    def comer(self):
        print(f"{self.nombre} está comiendo")

    def hacer_sonido(self):
        print("...")

class Perro(Animal):                   # Perro HEREDA de Animal
    def hacer_sonido(self):            # SOBREESCRIBE el método del padre
        print(f"{self.nombre}: ¡Guau!")

class Gato(Animal):
    def __init__(self, nombre, vidas=9):
        super().__init__(nombre)       # super() llama al constructor del padre
        self.vidas = vidas             # y agrega lo suyo

    def hacer_sonido(self):
        print(f"{self.nombre}: ¡Miau!")

perro = Perro("Firulais")
gato = Gato("Michi")
perro.comer()           # heredado de Animal: Firulais está comiendo
perro.hacer_sonido()    # Firulais: ¡Guau!
gato.hacer_sonido()     # Michi: ¡Miau!
print(gato.vidas)       # 9
```

### Pilar 4: Polimorfismo
"Muchas formas": el **mismo método** se comporta diferente según el objeto. El código que los usa no necesita saber qué tipo exacto es cada uno:

```python
animales = [Perro("Firulais"), Gato("Michi"), Perro("Luna")]
for animal in animales:
    animal.hacer_sonido()   # cada uno responde a SU manera
# Firulais: ¡Guau!
# Michi: ¡Miau!
# Luna: ¡Guau!
```

## 💻 Ejemplo integrador: sistema de biblioteca

```python
class Libro:
    def __init__(self, titulo, autor):
        self.titulo = titulo
        self.autor = autor
        self.prestado = False

    def __str__(self):
        estado = "Prestado" if self.prestado else "Disponible"
        return f"'{self.titulo}' de {self.autor} [{estado}]"

class Biblioteca:
    def __init__(self):
        self.libros = []

    def agregar(self, libro):
        self.libros.append(libro)

    def prestar(self, titulo):
        for libro in self.libros:
            if libro.titulo == titulo and not libro.prestado:
                libro.prestado = True
                print(f"Prestado: {titulo}")
                return
        print(f"No disponible: {titulo}")

    def inventario(self):
        for libro in self.libros:
            print(libro)        # usa __str__ automáticamente

biblio = Biblioteca()
biblio.agregar(Libro("El Quijote", "Cervantes"))
biblio.agregar(Libro("Cien años de soledad", "García Márquez"))
biblio.prestar("El Quijote")
biblio.inventario()
```

## ✏️ Ejercicios

1. **ejercicio7_1.py** — Clase `Rectangulo` con atributos base y altura, métodos `area()` y `perimetro()`.
2. **ejercicio7_2.py** — Clase `Estudiante` con nombre y lista de calificaciones. Métodos: `agregar_nota(nota)` (valida 0-100), `promedio()`, y `__str__`.
3. **ejercicio7_3.py** — Herencia: clase `Vehiculo` (marca, modelo, método `describir()`). Hijas `Auto` (agrega num_puertas) y `Moto` (agrega cilindrada). Ambas sobreescriben `describir()`. Crea una lista mixta y recórrela llamando `describir()` (polimorfismo).
4. **ejercicio7_4.py** — Encapsulamiento: clase `Termostato` con `__temperatura` privada, métodos `subir()`/`bajar()` que la mantengan entre 16 y 30 grados.
5. **ejercicio7_5.py** — Convierte tu agenda del Módulo 5.1 en una clase `Agenda` con métodos.

## ✅ Para aprobar este módulo
- ¿Diferencia entre clase y objeto? ¿Qué es `self`?
- Explica los 4 pilares con tus palabras y un ejemplo cada uno.
- ¿Qué hace `super()`?
- Ejercicio nuevo sin ayuda.

