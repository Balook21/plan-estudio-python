# 🔑 Soluciones Módulo 5 — Estructuras de Datos

> ⚠️ Consulta esto SOLO después de intentar cada ejercicio en serio.

## Ejercicio 5.1 — Agenda con diccionario
```python
agenda = {}

while True:
    print("\n1) Agregar  2) Buscar  3) Eliminar  4) Listar  5) Salir")
    opcion = input("Elige: ")

    if opcion == "1":
        nombre = input("Nombre: ")
        telefono = input("Teléfono: ")
        agenda[nombre] = telefono
        print("Guardado ✅")
    elif opcion == "2":
        nombre = input("Nombre a buscar: ")
        telefono = agenda.get(nombre)        # get evita el error si no existe
        if telefono is not None:
            print(f"{nombre}: {telefono}")
        else:
            print("No encontrado")
    elif opcion == "3":
        nombre = input("Nombre a eliminar: ")
        if nombre in agenda:
            del agenda[nombre]
            print("Eliminado ✅")
        else:
            print("No existe")
    elif opcion == "4":
        if not agenda:
            print("Agenda vacía")
        for nombre, telefono in agenda.items():
            print(f"  {nombre}: {telefono}")
    elif opcion == "5":
        break
```

## Ejercicio 5.2 — Lista enlazada: buscar y eliminar
```python
# (agregar a la clase ListaEnlazada)

def buscar(self, dato):
    actual = self.cabeza
    while actual is not None:
        if actual.dato == dato:
            return True
        actual = actual.siguiente
    return False

def eliminar(self, dato):
    if self.cabeza is None:                  # lista vacía
        return
    if self.cabeza.dato == dato:             # caso especial: eliminar la cabeza
        self.cabeza = self.cabeza.siguiente
        return
    actual = self.cabeza
    while actual.siguiente is not None:
        if actual.siguiente.dato == dato:
            # "puentear" el nodo: el anterior salta directo al siguiente
            actual.siguiente = actual.siguiente.siguiente
            return
        actual = actual.siguiente
```

## Ejercicio 5.3 — Paréntesis balanceados con pila
```python
def balanceado(texto):
    pila = []
    for caracter in texto:
        if caracter == "(":
            pila.append(caracter)            # apilar apertura
        elif caracter == ")":
            if len(pila) == 0:               # cierre sin apertura
                return False
            pila.pop()                       # desapilar su pareja
    return len(pila) == 0                    # vacía = todo emparejado

print(balanceado("(2+(3*4))"))   # True
print(balanceado("(()"))         # False — quedó un ( sin cerrar
print(balanceado(")("))          # False — cierra antes de abrir
```

## Ejercicio 5.4 — Fila de tortillería
```python
from collections import deque

fila = deque()

while True:
    print("\n1) Llega cliente  2) Despachar  3) Ver fila  4) Salir")
    opcion = input("Elige: ")

    if opcion == "1":
        nombre = input("Nombre del cliente: ")
        fila.append(nombre)                  # encolar al FINAL
        print(f"{nombre} se formó. Hay {len(fila)} en fila")
    elif opcion == "2":
        if fila:
            cliente = fila.popleft()         # sale el PRIMERO (FIFO)
            print(f"Despachando a {cliente}")
        else:
            print("No hay nadie en la fila")
    elif opcion == "3":
        print("Fila:", " → ".join(fila) if fila else "(vacía)")
    elif opcion == "4":
        break
```

## Ejercicio 5.5 — Tabla hash: eliminar y mostrar
```python
# (agregar a la clase TablaHash)

def eliminar(self, clave):
    idx = self._indice(clave)
    for i, par in enumerate(self.cajones[idx]):
        if par[0] == clave:
            del self.cajones[idx][i]
            return True
    return False                             # no existía

def mostrar(self):
    for i, cajon in enumerate(self.cajones):
        print(f"Cajón {i}: {cajon}")
# Si un cajón muestra 2+ pares, ¡esa es una colisión resuelta por encadenamiento!
```

## Ejercicio 5.6 — Árbol: preorden, postorden, mínimo
```python
# (agregar a la clase ArbolBinarioBusqueda)

def preorden(self, nodo):                    # raíz, izquierda, derecha
    if nodo is not None:
        print(nodo.valor, end=" ")
        self.preorden(nodo.izquierda)
        self.preorden(nodo.derecha)

def postorden(self, nodo):                   # izquierda, derecha, raíz
    if nodo is not None:
        self.postorden(nodo.izquierda)
        self.postorden(nodo.derecha)
        print(nodo.valor, end=" ")

def minimo(self):
    if self.raiz is None:
        return None
    actual = self.raiz
    while actual.izquierda is not None:      # caminar siempre a la izquierda
        actual = actual.izquierda
    return actual.valor

# Con el árbol [50,30,70,20,40,60,80]:
# preorden:  50 30 20 40 70 60 80
# postorden: 20 40 30 60 80 70 50
# minimo:    20
```

## Ejercicio 5.7 — Grafo: amigos y DFS
```python
# (agregar a la clase Grafo)

def son_amigos(self, a, b):
    return b in self.adyacencia.get(a, [])

def amigos_de(self, nodo):
    return self.adyacencia.get(nodo, [])

def dfs(self, inicio):
    """Profundidad: explora una rama completa antes de regresar"""
    visitados = set()
    orden = []

    def explorar(nodo):                      # recursión = pila implícita
        if nodo in visitados:
            return
        visitados.add(nodo)
        orden.append(nodo)
        for vecino in self.adyacencia[nodo]:
            explorar(vecino)

    explorar(inicio)
    return orden

# Con el grafo del módulo: g.dfs("Ana") → ['Ana', 'Luis', 'Pedro', 'María', 'Sofía']
# Compara con BFS: ['Ana', 'Luis', 'María', 'Pedro', 'Sofía'] — otro orden de visita
```
