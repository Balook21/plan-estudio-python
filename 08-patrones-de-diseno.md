# Módulo 8 — Patrones de Diseño en POO

> 📚 **Material de autoestudio completo.** Estudia a tu ritmo: teoría → ejemplos (ejecútalos tú) → ejercicios. Soluciones en la carpeta `soluciones/` (consúltalas SOLO después de intentar). Pregunta tus dudas a Claude en cualquier sesión y, cuando te sientas seguro, di "evalúame" para aprobar el módulo.

## 🎯 Objetivos
- Entender qué es un patrón de diseño y por qué existen.
- Conocer las 3 categorías: creacionales, estructurales y de comportamiento.
- Implementar en Python los 6 patrones más usados: Singleton, Factory Method, Builder, Adapter, Observer y Strategy.

## 📖 Teoría

### ¿Qué es un patrón de diseño?
Una **solución probada y con nombre** a un problema que aparece una y otra vez al diseñar software. No es código que copias: es una *idea* que adaptas. Vienen del libro "Design Patterns" (1994) de la "Gang of Four" (GoF).

¿Por qué importan? (1) No reinventas la rueda; (2) dan **vocabulario común**: decir "usa un Observer" comunica un diseño completo en dos palabras.

### Las 3 categorías

| Categoría | Resuelven... | Ejemplos |
|-----------|-------------|----------|
| **Creacionales** | CÓMO crear objetos | Singleton, Factory, Builder |
| **Estructurales** | CÓMO combinar/conectar clases | Adapter, Decorator, Facade |
| **De comportamiento** | CÓMO se comunican los objetos | Observer, Strategy, Command |

---

## 8.1 Singleton (creacional)

**Problema:** necesitas que exista UNA SOLA instancia de una clase en todo el programa (una conexión a base de datos, una configuración global).

```python
class Configuracion:
    _instancia = None

    def __new__(cls):
        if cls._instancia is None:
            cls._instancia = super().__new__(cls)
            cls._instancia.tema = "claro"
            cls._instancia.idioma = "es"
        return cls._instancia

config1 = Configuracion()
config2 = Configuracion()
config1.tema = "oscuro"
print(config2.tema)            # "oscuro" — ¡son el MISMO objeto!
print(config1 is config2)      # True
```

---

## 8.2 Factory Method (creacional)

**Problema:** el código necesita crear objetos pero no quieres llenarlo de `if tipo == "x": Clase X(...)` por todos lados. Centralizas la creación en una "fábrica".

```python
class Perro:
    def hablar(self): return "¡Guau!"

class Gato:
    def hablar(self): return "¡Miau!"

class Vaca:
    def hablar(self): return "¡Muu!"

def fabrica_animales(tipo):
    """La fábrica: un único lugar que sabe crear animales"""
    animales = {"perro": Perro, "gato": Gato, "vaca": Vaca}
    clase = animales.get(tipo)
    if clase is None:
        raise ValueError(f"Animal desconocido: {tipo}")
    return clase()

# El código cliente no sabe qué clase concreta recibe — solo la usa
animal = fabrica_animales(input("¿Qué animal quieres? "))
print(animal.hablar())
```
Si mañana agregas `Pato`, solo tocas la fábrica — el resto del programa no cambia.

---

## 8.3 Builder (creacional)

**Problema:** crear un objeto con MUCHAS opciones de configuración sin un constructor de 10 parámetros confusos. Se construye paso a paso.

```python
class Pizza:
    def __init__(self):
        self.ingredientes = []
        self.tamano = "mediana"

    def __str__(self):
        return f"Pizza {self.tamano} con: {', '.join(self.ingredientes)}"

class PizzaBuilder:
    def __init__(self):
        self.pizza = Pizza()

    def tamano(self, t):
        self.pizza.tamano = t
        return self            # devolver self permite ENCADENAR llamadas

    def con(self, ingrediente):
        self.pizza.ingredientes.append(ingrediente)
        return self

    def construir(self):
        return self.pizza

pizza = (PizzaBuilder()
         .tamano("grande")
         .con("queso")
         .con("champiñones")
         .con("pepperoni")
         .construir())
print(pizza)   # Pizza grande con: queso, champiñones, pepperoni
```

---

## 8.4 Adapter (estructural)

**Problema:** tienes una clase que funciona, pero su interfaz no encaja con lo que tu código espera. El adaptador "traduce" — como un adaptador de enchufe europeo a americano.

```python
# Clase vieja que NO podemos modificar (quizá de otra librería)
class ImpresoraVieja:
    def imprimir_texto_plano(self, texto):
        print(f"[Impresora vieja]: {texto}")

# Lo que NUESTRO sistema espera: objetos con método .imprimir(documento)
class ImpresoraModerna:
    def imprimir(self, documento):
        print(f"[Moderna]: {documento['contenido']}")

# El ADAPTADOR: envuelve la vieja y le da la interfaz nueva
class AdaptadorImpresora:
    def __init__(self, impresora_vieja):
        self.vieja = impresora_vieja

    def imprimir(self, documento):                      # misma interfaz que la moderna
        self.vieja.imprimir_texto_plano(documento["contenido"])  # traduce

# Ahora ambas se usan IGUAL:
impresoras = [ImpresoraModerna(), AdaptadorImpresora(ImpresoraVieja())]
for imp in impresoras:
    imp.imprimir({"contenido": "Hola mundo"})
```

---

## 8.5 Observer (comportamiento)

**Problema:** cuando algo cambia en un objeto, OTROS deben enterarse automáticamente — sin que el objeto los conozca a detalle. Es el patrón detrás de "suscribirse a notificaciones" (YouTube, eventos de botones en interfaces).

```python
class Canal:                                   # el "observado" (sujeto)
    def __init__(self, nombre):
        self.nombre = nombre
        self.suscriptores = []

    def suscribir(self, suscriptor):
        self.suscriptores.append(suscriptor)

    def subir_video(self, titulo):
        print(f"\n📹 {self.nombre} subió: {titulo}")
        for s in self.suscriptores:           # notifica a TODOS
            s.notificar(self.nombre, titulo)

class Usuario:                                 # el "observador"
    def __init__(self, nombre):
        self.nombre = nombre

    def notificar(self, canal, video):
        print(f"  🔔 {self.nombre}: nuevo video de {canal}: '{video}'")

canal = Canal("PythonFácil")
canal.suscribir(Usuario("Ana"))
canal.suscribir(Usuario("Luis"))
canal.subir_video("Aprende Observer en 10 min")
```

---

## 8.6 Strategy (comportamiento)

**Problema:** una tarea se puede hacer de varias maneras (estrategias) y quieres poder **intercambiarlas** sin tocar el código que las usa. Adiós a los `if/elif` gigantes.

```python
# Cada estrategia es una clase con la MISMA interfaz
class EnvioExpress:
    def calcular(self, peso): return peso * 50 + 100

class EnvioNormal:
    def calcular(self, peso): return peso * 20

class EnvioEconomico:
    def calcular(self, peso): return peso * 8

class Pedido:
    def __init__(self, peso, estrategia_envio):
        self.peso = peso
        self.estrategia = estrategia_envio    # se INYECTA la estrategia

    def costo_envio(self):
        return self.estrategia.calcular(self.peso)   # no sabe CUÁL es, solo la usa

pedido = Pedido(3, EnvioExpress())
print(f"Express: ${pedido.costo_envio()}")    # $250

pedido.estrategia = EnvioEconomico()          # ¡cambio en caliente!
print(f"Económico: ${pedido.costo_envio()}")  # $24
```

---

## 📊 Resumen

| Patrón | Tipo | Frase clave |
|--------|------|-------------|
| Singleton | Creacional | "Solo puede existir uno" |
| Factory | Creacional | "Pides por nombre, la fábrica decide la clase" |
| Builder | Creacional | "Construir paso a paso" |
| Adapter | Estructural | "Traductor entre interfaces incompatibles" |
| Observer | Comportamiento | "Suscríbete y te aviso cuando cambie" |
| Strategy | Comportamiento | "Algoritmos intercambiables" |

⚠️ **Advertencia:** los patrones se usan cuando el problema aparece, no antes. Forzar patrones donde no hacen falta complica el código (se llama "sobre-ingeniería").

## ✏️ Ejercicios

1. **ejercicio8_1.py** — Singleton: clase `Logger` que registre mensajes en una lista compartida. Demuestra que dos "instancias" comparten la misma lista.
2. **ejercicio8_2.py** — Factory: fábrica de figuras geométricas ("circulo", "cuadrado", "triangulo"), todas con método `area()`.
3. **ejercicio8_3.py** — Builder: `HamburguesaBuilder` con métodos encadenables (`con_queso()`, `con_tocino()`, `doble_carne()`).
4. **ejercicio8_4.py** — Observer: sistema de alarma de temperatura — un `Sensor` notifica a `PantallaLCD` y `AlarmaSonora` cuando la temperatura supera 40°.
5. **ejercicio8_5.py** — Strategy: calculadora de impuestos con estrategias `IVAMexico` (16%), `IVAEspana` (21%), `SinImpuesto`.

## ✅ Para aprobar este módulo
- ¿Qué es un patrón de diseño y cuáles son las 3 categorías?
- Por cada patrón: ¿qué problema resuelve? (con tus palabras)
- Implementar uno de los patrones desde cero sin ver el material.

