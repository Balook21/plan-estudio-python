# 🔑 Soluciones Módulo 8 — Patrones de Diseño

> ⚠️ Consulta esto SOLO después de intentar cada ejercicio en serio.

## ejercicio8_1.py — Singleton: Logger
```python
class Logger:
    _instancia = None

    def __new__(cls):
        if cls._instancia is None:
            cls._instancia = super().__new__(cls)
            cls._instancia.mensajes = []     # se inicializa UNA sola vez
        return cls._instancia

    def registrar(self, mensaje):
        self.mensajes.append(mensaje)

    def mostrar(self):
        for m in self.mensajes:
            print(f"[LOG] {m}")

log1 = Logger()
log2 = Logger()
log1.registrar("Inicio del programa")
log2.registrar("Usuario conectado")          # registrado "desde otra variable"

log1.mostrar()      # ¡muestra AMBOS mensajes!
print(log1 is log2) # True — son el mismo objeto
```

## ejercicio8_2.py — Factory: figuras
```python
class Circulo:
    def __init__(self):
        self.radio = 5
    def area(self):
        return 3.1416 * self.radio ** 2

class Cuadrado:
    def __init__(self):
        self.lado = 4
    def area(self):
        return self.lado ** 2

class Triangulo:
    def __init__(self):
        self.base, self.altura = 6, 3
    def area(self):
        return self.base * self.altura / 2

def fabrica_figuras(tipo):
    figuras = {"circulo": Circulo, "cuadrado": Cuadrado, "triangulo": Triangulo}
    clase = figuras.get(tipo)
    if clase is None:
        raise ValueError(f"Figura desconocida: {tipo}")
    return clase()

for tipo in ["circulo", "cuadrado", "triangulo"]:
    figura = fabrica_figuras(tipo)
    print(f"Área del {tipo}: {figura.area():.2f}")
```

## ejercicio8_3.py — Builder: hamburguesa
```python
class Hamburguesa:
    def __init__(self):
        self.extras = []
        self.carnes = 1

    def __str__(self):
        desc = f"Hamburguesa con {self.carnes} carne(s)"
        if self.extras:
            desc += " + " + ", ".join(self.extras)
        return desc

class HamburguesaBuilder:
    def __init__(self):
        self.hamburguesa = Hamburguesa()

    def con_queso(self):
        self.hamburguesa.extras.append("queso")
        return self                      # devolver self permite encadenar

    def con_tocino(self):
        self.hamburguesa.extras.append("tocino")
        return self

    def doble_carne(self):
        self.hamburguesa.carnes = 2
        return self

    def construir(self):
        return self.hamburguesa

pedido = (HamburguesaBuilder()
          .doble_carne()
          .con_queso()
          .con_tocino()
          .construir())
print(pedido)   # Hamburguesa con 2 carne(s) + queso, tocino
```

## ejercicio8_4.py — Observer: alarma de temperatura
```python
class Sensor:
    def __init__(self):
        self.observadores = []
        self.temperatura = 20

    def suscribir(self, observador):
        self.observadores.append(observador)

    def medir(self, temperatura):
        self.temperatura = temperatura
        print(f"\n🌡️ Sensor mide: {temperatura}°C")
        if temperatura > 40:
            for obs in self.observadores:    # notificar a TODOS
                obs.alerta(temperatura)

class PantallaLCD:
    def alerta(self, temp):
        print(f"  📺 LCD muestra: ¡PELIGRO! {temp}°C")

class AlarmaSonora:
    def alerta(self, temp):
        print(f"  🔊 BEEP BEEP BEEP ({temp}°C)")

sensor = Sensor()
sensor.suscribir(PantallaLCD())
sensor.suscribir(AlarmaSonora())

sensor.medir(35)    # nada: no supera 40
sensor.medir(45)    # ambos observadores reaccionan
```

## ejercicio8_5.py — Strategy: impuestos
```python
class IVAMexico:
    def calcular(self, monto):
        return monto * 0.16

class IVAEspana:
    def calcular(self, monto):
        return monto * 0.21

class SinImpuesto:
    def calcular(self, monto):
        return 0

class Venta:
    def __init__(self, monto, estrategia_impuesto):
        self.monto = monto
        self.estrategia = estrategia_impuesto

    def total(self):
        return self.monto + self.estrategia.calcular(self.monto)

venta = Venta(1000, IVAMexico())
print(f"México: ${venta.total():.2f}")     # $1160.00

venta.estrategia = IVAEspana()             # cambio de estrategia en caliente
print(f"España: ${venta.total():.2f}")     # $1210.00

venta.estrategia = SinImpuesto()
print(f"Exento: ${venta.total():.2f}")     # $1000.00

# Agregar un país nuevo = una clase nueva. La clase Venta NO se toca.
```
