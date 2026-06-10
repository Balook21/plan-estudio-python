# Plan de Estudio — Python 3 desde cero

Plan autodidacta de programación con Python 3: teoría, ejemplos ejecutables, ejercicios y soluciones explicadas. Metodología *gated*: no se avanza al siguiente módulo sin aprobar la evaluación del actual.

> Plan hermano: [plan-estudio-sql](https://github.com/cmrengifor/plan-estudio-sql) — SQL / MySQL / PostgreSQL.

---

## Módulos

| # | Módulo | Temas clave | Tiempo estimado |
|---|--------|-------------|-----------------|
| 1 | [Tipos de Datos, Variables, Constantes y Memoria](01-tipos-datos-variables-memoria.md) | `int`, `float`, `str`, `bool`, `NoneType`, casting, referencias mutables/inmutables | 2–3 h |
| 2 | [Entrada, Proceso, Salida](02-entrada-proceso-salida.md) | `input()`, `print()`, formateo, operadores | 1–2 h |
| 3 | [Sentencias de Control](03-sentencias-de-control.md) | `if`, `elif`, `else`, operadores lógicos | 2–3 h |
| 4 | [Sentencias Repetitivas](04-sentencias-repetitivas.md) | `for`, `while`, `break`, `continue`, `range()` | 3–4 h |
| 5 | [Estructuras de Datos](05-estructuras-de-datos.md) | Listas enlazadas, pilas, colas, tablas hash, árboles binarios, grafos | 8–12 h |
| 6 | [Funciones](06-funciones.md) | Definición, parámetros, retorno, ámbito, funciones lambda | 3–4 h |
| 7 | [Programación Orientada a Objetos](07-programacion-orientada-a-objetos.md) | Clases, herencia, polimorfismo, encapsulamiento | 4–6 h |
| 8 | [Patrones de Diseño](08-patrones-de-diseno.md) | Singleton, Factory, Builder, Adapter, Observer, Strategy | 4–6 h |

**Tiempo total estimado:** 27–40 horas · A 3–4 h/semana: completable en 2–3 meses.

**Progreso actual:** ver [00-PROGRESO.md](00-PROGRESO.md).

---

## Estructura del Repositorio

```
plan-estudio-python/
├── 00-PROGRESO.md      ← estado de los módulos, metodología y tiempos
├── 01..08-*.md         ← módulos: teoría + ejemplos + ejercicios
├── ejercicios/         ← mis soluciones en archivos .py
└── soluciones/         ← soluciones explicadas (consultar SOLO después de intentar)
```

---

## Metodología

1. **Estudiar** la teoría del módulo y ejecutar cada ejemplo (no solo leerlos).
2. **Resolver** los ejercicios de forma independiente en la carpeta `ejercicios/`.
3. **Verificarse** consultando la carpeta `soluciones/` solo tras haberlo intentado.
4. **Evaluación con Claude** — solicitar evaluación formal: preguntas teóricas + ejercicio nuevo sin ayuda.
5. **Avanzar** al siguiente módulo únicamente al aprobar la evaluación ✅.

---

## Cómo Empezar

```bash
git clone https://github.com/cmrengifor/plan-estudio-python.git
cd plan-estudio-python
```

Abre `01-tipos-datos-variables-memoria.md` y sigue el orden de los módulos numerados.
