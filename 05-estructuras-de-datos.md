# Módulo 5 — Estructuras de Datos

> 📚 **Material de autoestudio completo.** Estudia a tu ritmo: teoría → ejemplos (ejecútalos tú) → ejercicios. Soluciones en la carpeta `soluciones/` (consúltalas SOLO después de intentar). Pregunta tus dudas a Claude en cualquier sesión y, cuando te sientas seguro, di "evalúame" para aprobar el módulo.

> Este es el módulo más largo. Se divide en 7 sub-temas y cada uno se evalúa por separado.
> Primero las estructuras nativas de Python (5.1), luego las clásicas de ciencias de la computación (5.2–5.7).

## 🎯 Objetivos
- Usar listas, tuplas, diccionarios y sets de Python.
- Entender e implementar: listas enlazadas, pilas, colas, tablas hash, árboles binarios y grafos.
- Saber CUÁNDO usar cada estructura (sus ventajas y costos).

---

## 5.1 Estructuras nativas de Python (la base)

### Listas — colección ordenada y modificable
```python
frutas = ["manzana", "pera", "uva"]
frutas.append("kiwi")        # agregar al final
frutas.insert(0, "mango")    # insertar en posición 0
frutas.remove("pera")        # eliminar por valor
ultimo = frutas.pop()        # saca y devuelve el último
print(frutas[0])             # acceso por índice (empieza en 0)
print(frutas[-1])            # el último
print(len(frutas))           # cuántos elementos hay
print(frutas[1:3])           # rebanada: del índice 1 al 2

# Recorrer con índice y valor
for i, fruta in enumerate(frutas):
    print(f"{i}: {fruta}")
```

### Tuplas — como listas pero INMUTABLES
```python
coordenada = (19.43, -99.13)   # no se puede modificar después
x, y = coordenada               # "desempacar"
```

### Diccionarios — pares clave: valor
```python
alumno = {"nombre": "Ana", "edad": 22, "carrera": "Sistemas"}
print(alumno["nombre"])          # Ana
alumno["edad"] = 23              # modificar
alumno["promedio"] = 9.1         # agregar clave nueva
print(alumno.get("email", "no tiene"))  # get evita error si no existe

for clave, valor in alumno.items():
    print(f"{clave}: {valor}")
```

### Sets — colección SIN duplicados y sin orden
```python
numeros = {1, 2, 2, 3, 3, 3}
print(numeros)        # {1, 2, 3} — eliminó duplicados
numeros.add(4)
print(2 in numeros)   # True — búsqueda muy rápida
```

**Ejercicio 5.1:** Crea un programa de agenda: un diccionario donde la clave es el nombre y el valor el teléfono. Menú con bucle: agregar, buscar, eliminar, listar todos, salir.

---

## 5.2 Listas Enlazadas (Linked Lists)

### Concepto
Una lista de Python guarda elementos en cajones **contiguos** de memoria. Una lista enlazada los guarda **dispersos**, donde cada elemento (nodo) guarda su dato Y la dirección del siguiente:

```
[dato:5 | sig] ──→ [dato:8 | sig] ──→ [dato:3 | None]
   cabeza                                  cola
```

| Operación | Lista Python | Lista enlazada |
|-----------|-------------|----------------|
| Acceder al elemento i | Rápido O(1) | Lento O(n), hay que recorrer |
| Insertar al inicio | Lento O(n), mueve todo | Rápido O(1) |

### Implementación
```python
class Nodo:
    def __init__(self, dato):
        self.dato = dato
        self.siguiente = None

class ListaEnlazada:
    def __init__(self):
        self.cabeza = None

    def insertar_inicio(self, dato):
        nuevo = Nodo(dato)
        nuevo.siguiente = self.cabeza
        self.cabeza = nuevo

    def insertar_final(self, dato):
        nuevo = Nodo(dato)
        if self.cabeza is None:
            self.cabeza = nuevo
            return
        actual = self.cabeza
        while actual.siguiente is not None:
            actual = actual.siguiente
        actual.siguiente = nuevo

    def mostrar(self):
        actual = self.cabeza
        while actual is not None:
            print(actual.dato, end=" -> ")
            actual = actual.siguiente
        print("None")

# Uso
lista = ListaEnlazada()
lista.insertar_final(5)
lista.insertar_final(8)
lista.insertar_inicio(1)
lista.mostrar()   # 1 -> 5 -> 8 -> None
```

**Ejercicio 5.2:** Agrega a la clase los métodos `buscar(dato)` (devuelve True/False) y `eliminar(dato)`.

---

## 5.3 Pilas (Stacks) — LIFO

### Concepto
**LIFO: Last In, First Out** (el último en entrar es el primero en salir). Como una pila de platos: solo agregas y quitas por arriba.

Usos reales: botón "deshacer" (Ctrl+Z), historial del navegador, la pila de llamadas de funciones.

```python
class Pila:
    def __init__(self):
        self.items = []

    def apilar(self, item):        # push
        self.items.append(item)

    def desapilar(self):           # pop
        if self.esta_vacia():
            return None
        return self.items.pop()

    def cima(self):                # peek: ver sin sacar
        if self.esta_vacia():
            return None
        return self.items[-1]

    def esta_vacia(self):
        return len(self.items) == 0

# Uso: invertir una palabra
pila = Pila()
for letra in "hola":
    pila.apilar(letra)
invertida = ""
while not pila.esta_vacia():
    invertida += pila.desapilar()
print(invertida)   # "aloh"
```

**Ejercicio 5.3:** Verificador de paréntesis balanceados: dado un texto como `"(2+(3*4))"`, usa una pila para verificar que cada `(` tiene su `)`. `"(()"` → no balanceado.

---

## 5.4 Colas (Queues) — FIFO

### Concepto
**FIFO: First In, First Out** (el primero en llegar es el primero en salir). Como la fila del banco.

Usos reales: cola de impresión, turnos en un sistema, mensajes pendientes.

```python
from collections import deque   # deque es eficiente para colas

class Cola:
    def __init__(self):
        self.items = deque()

    def encolar(self, item):       # enqueue: llega al final
        self.items.append(item)

    def desencolar(self):          # dequeue: sale el primero
        if self.esta_vacia():
            return None
        return self.items.popleft()

    def esta_vacia(self):
        return len(self.items) == 0

# Uso: turnos de atención
cola = Cola()
cola.encolar("Ana")
cola.encolar("Luis")
cola.encolar("María")
print(f"Atendiendo a: {cola.desencolar()}")   # Ana (llegó primero)
print(f"Atendiendo a: {cola.desencolar()}")   # Luis
```

**Ejercicio 5.4:** Simulador de fila de tortillería: menú con opciones "llega cliente" (pide nombre y lo encola), "despachar" (atiende al primero), "ver fila", "salir".

---

## 5.5 Tablas Hash (Hash Tables)

### Concepto
¿Cómo encuentra un diccionario el valor de una clave **instantáneamente** sin recorrer todo? Con una **función hash**: convierte la clave en un número que indica EN QUÉ CAJÓN guardar el valor.

```
clave "Ana"  → hash("Ana")  → 7   → guardar en cajón 7
clave "Luis" → hash("Luis") → 2   → guardar en cajón 2
```
Para buscar "Ana": se calcula el hash de nuevo → cajón 7 → ahí está. Sin recorrer nada. Por eso es O(1).

**Colisión:** dos claves pueden caer en el mismo cajón. Solución común: cada cajón guarda una pequeña lista (encadenamiento).

El `dict` y el `set` de Python SON tablas hash. Esta implementación es para entender cómo funcionan por dentro:

```python
class TablaHash:
    def __init__(self, tamano=10):
        self.tamano = tamano
        self.cajones = [[] for _ in range(tamano)]  # lista de listas

    def _indice(self, clave):
        return hash(clave) % self.tamano   # convierte clave → número de cajón

    def guardar(self, clave, valor):
        idx = self._indice(clave)
        for par in self.cajones[idx]:          # ¿la clave ya existe?
            if par[0] == clave:
                par[1] = valor                 # actualizar
                return
        self.cajones[idx].append([clave, valor])  # agregar (maneja colisiones)

    def obtener(self, clave):
        idx = self._indice(clave)
        for par in self.cajones[idx]:
            if par[0] == clave:
                return par[1]
        return None

tabla = TablaHash()
tabla.guardar("manzana", 25)
tabla.guardar("pera", 18)
print(tabla.obtener("manzana"))   # 25
```

**Ejercicio 5.5:** Agrega el método `eliminar(clave)` y un método `mostrar()` que imprima cada cajón con sus pares para que VEAS las colisiones.

---

## 5.6 Árboles Binarios

### Concepto
Estructura jerárquica: cada nodo tiene hasta **2 hijos** (izquierdo y derecho). En un **Árbol Binario de Búsqueda (BST)**: menores a la izquierda, mayores a la derecha.

```
        50
       /  \
     30    70
    /  \   /  \
  20   40 60   80
```

Buscar el 60: ¿60 > 50? → derecha. ¿60 < 70? → izquierda. ¡Encontrado en 2 saltos! En una lista de 1 millón de elementos ordenados, un BST balanceado encuentra cualquiera en ~20 saltos. Eso es O(log n).

```python
class NodoArbol:
    def __init__(self, valor):
        self.valor = valor
        self.izquierda = None
        self.derecha = None

class ArbolBinarioBusqueda:
    def __init__(self):
        self.raiz = None

    def insertar(self, valor):
        if self.raiz is None:
            self.raiz = NodoArbol(valor)
        else:
            self._insertar(self.raiz, valor)

    def _insertar(self, nodo, valor):
        if valor < nodo.valor:
            if nodo.izquierda is None:
                nodo.izquierda = NodoArbol(valor)
            else:
                self._insertar(nodo.izquierda, valor)
        else:
            if nodo.derecha is None:
                nodo.derecha = NodoArbol(valor)
            else:
                self._insertar(nodo.derecha, valor)

    def buscar(self, valor):
        actual = self.raiz
        while actual is not None:
            if valor == actual.valor:
                return True
            actual = actual.izquierda if valor < actual.valor else actual.derecha
        return False

    def inorden(self, nodo):
        """Recorrido que imprime los valores ORDENADOS"""
        if nodo is not None:
            self.inorden(nodo.izquierda)
            print(nodo.valor, end=" ")
            self.inorden(nodo.derecha)

arbol = ArbolBinarioBusqueda()
for v in [50, 30, 70, 20, 40, 60, 80]:
    arbol.insertar(v)
arbol.inorden(arbol.raiz)      # 20 30 40 50 60 70 80 (¡ordenados!)
print()
print(arbol.buscar(60))        # True
print(arbol.buscar(99))        # False
```

**Recorridos:** inorden (izq, raíz, der → ordenado), preorden (raíz, izq, der), postorden (izq, der, raíz).

**Ejercicio 5.6:** Agrega los métodos `preorden()` y `postorden()`, y un método `minimo()` que devuelva el valor más pequeño (pista: es el nodo más a la izquierda).

---

## 5.7 Grafos

### Concepto
Nodos (vértices) conectados por aristas, sin jerarquía. Modelan: redes sociales (amistades), mapas (ciudades y carreteras), internet (páginas y links).

```
   Ana ─── Luis
    │       │
  María ── Pedro ── Sofía
```

Representación más común: **lista de adyacencia** (un diccionario: nodo → lista de vecinos).

```python
class Grafo:
    def __init__(self):
        self.adyacencia = {}

    def agregar_nodo(self, nodo):
        if nodo not in self.adyacencia:
            self.adyacencia[nodo] = []

    def agregar_arista(self, a, b):
        """Conexión en ambos sentidos (grafo no dirigido)"""
        self.agregar_nodo(a)
        self.agregar_nodo(b)
        self.adyacencia[a].append(b)
        self.adyacencia[b].append(a)

    def bfs(self, inicio):
        """Recorrido en anchura: visita por 'capas' de cercanía"""
        from collections import deque
        visitados = {inicio}
        cola = deque([inicio])
        orden = []
        while cola:
            nodo = cola.popleft()
            orden.append(nodo)
            for vecino in self.adyacencia[nodo]:
                if vecino not in visitados:
                    visitados.add(vecino)
                    cola.append(vecino)
        return orden

g = Grafo()
g.agregar_arista("Ana", "Luis")
g.agregar_arista("Ana", "María")
g.agregar_arista("Luis", "Pedro")
g.agregar_arista("María", "Pedro")
g.agregar_arista("Pedro", "Sofía")
print(g.bfs("Ana"))   # ['Ana', 'Luis', 'María', 'Pedro', 'Sofía']
```

**BFS** (anchura, usa cola) encuentra el camino más corto en saltos. **DFS** (profundidad, usa pila o recursión) explora una rama completa antes de regresar.

**Ejercicio 5.7:** Agrega un método `son_amigos(a, b)` que diga si hay arista directa, y `amigos_de(nodo)` que liste los vecinos. Reto: implementa `dfs(inicio)`.

---

## 📊 Resumen: ¿cuándo usar cada una?

| Estructura | Úsala cuando... |
|------------|----------------|
| Lista Python | Colección ordenada de uso general (el 90% de los casos) |
| Lista enlazada | Muchas inserciones/eliminaciones al inicio |
| Pila | Necesitas deshacer/regresar (LIFO) |
| Cola | Procesar en orden de llegada (FIFO) |
| Tabla hash / dict | Buscar por clave al instante |
| Árbol BST | Datos ordenados con búsqueda rápida |
| Grafo | Relaciones en red (conexiones muchos-a-muchos) |

## ✅ Para aprobar este módulo
Cada sub-tema (5.1 a 5.7) se evalúa por separado: concepto + diferencia clave + ejercicio.

