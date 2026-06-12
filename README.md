## Integrante

- Vicente Díaz

## Curso
- Optimizacion NRC 7924

# Metaheurísticas aplicadas al Problema del Viajante (TSP)

Implementación y análisis de 7 algoritmos de optimización aplicados al
Problema del Viajante (TSP) con 20 ciudades generadas aleatoriamente.

## Problema

El **Problema del Viajante (TSP)** consiste en encontrar el tour de menor
longitud que visita cada ciudad exactamente una vez y regresa al punto de
partida. Es NP-hard: con 20 ciudades hay más de 10¹⁷ tours posibles.

**Instancia compartida:** 20 ciudades, seed=42. Todos los notebooks usan
la misma instancia para que los resultados sean comparables.

---

## Notebooks

### Métodos exactos

| # | Algoritmo | Descripción | Link |
|---|-----------|-------------|------|
| 01 | [Branch & Bound / Cut / Price](./01_branch_and_x.ipynb) | Búsqueda exacta con árbol de ramificación y poda | [Ver](./01_branch_and_x.ipynb) |

### Metaheurísticas de trayectoria

| # | Algoritmo | Descripción | Link |
|---|-----------|-------------|------|
| 02 | [Búsqueda Tabú](./02_tabu_search.ipynb) | Búsqueda local con memoria de corto plazo | [Ver](./02_tabu_search.ipynb) |
| 05 | [Recocido Simulado](./05_simulated_annealing.ipynb) | Aceptación probabilística inspirada en metalurgia | [Ver](./05_simulated_annealing.ipynb) |

### Metaheurísticas poblacionales

| # | Algoritmo | Descripción | Link |
|---|-----------|-------------|------|
| 03 | [Colonia de Hormigas (ACO)](./03_ant_colony_optimization.ipynb) | Inteligencia de enjambre con feromonas | [Ver](./03_ant_colony_optimization.ipynb) |
| 04 | [Algoritmo Genético (GA)](./04_genetic_algorithm.ipynb) | Evolución con selección, cruce y mutación | [Ver](./04_genetic_algorithm.ipynb) |

---

## Resultados comparativos

Todos los algoritmos se aplicaron a la misma instancia TSP de 20 ciudades:

| Algoritmo | Mejor largo | Tiempo | Parámetros clave |
|-----------|-------------|--------|-----------------|
| Branch & Bound (9 ciudades) | 264.45 | 0.004s | — (exacto) |
| Búsqueda Tabú | 341.58 | 0.24s | tenure=5, iter=200 |
| ACO | 341.58 | 1.31s | α=1, β=4, ρ=0.1, 25 hormigas |
| Algoritmo Genético | 342.87 | 0.62s | pob=80, gen=150, mut=0.25 |
| Recocido Simulado | 341.58 | 0.21s | α=0.9985, iter=6000 |

> B&B usa 9 ciudades porque el TSP exacto es inviable para n=20 (10¹⁷ tours).
> Las metaheurísticas convergen al mismo tour óptimo en la instancia de 20 ciudades.

---

## Estructura del repositorio

```
metaheuristics-tsp/
├── 01_branch_and_x.ipynb          # Branch & Bound, Cut y Price
├── 02_tabu_search.ipynb           # Búsqueda Tabú
├── 03_ant_colony_optimization.ipynb  # Colonia de Hormigas
├── 04_genetic_algorithm.ipynb     # Algoritmo Genético
├── 05_simulated_annealing.ipynb   # Recocido Simulado
└── README.md
```

Cada notebook es **autocontenido**: genera la instancia TSP internamente,
implementa el algoritmo desde cero y produce todos los gráficos sin
dependencias externas más allá de `numpy` y `matplotlib`.

---

## Instrucciones de ejecución

### Google Colab (recomendado)

1. Abrir el notebook en Google Colab.
2. Ejecutar todas las celdas con **Runtime → Run all**.
3. No se requiere instalación adicional.

### Local

```bash
pip install numpy matplotlib
jupyter notebook
```

---

## Decisiones de diseño comunes

Todos los notebooks comparten las siguientes decisiones:

**Instancia:** 20 ciudades generadas con `np.random.default_rng(42)` en una
grilla 100×100. Seed fija para reproducibilidad y comparabilidad.

**Vecindad 2-opt:** todos los algoritmos de trayectoria (TS, RS) y la
mutación del AG usan movimientos 2-opt porque:
- Genera buenos vecinos con complejidad manejable para n=20.
- Es la vecindad más estudiada en TSP.
- 3-opt sería O(n³) sin mejora significativa para esta instancia.

**Evaluación común:** todos usan la misma función `longitud_tour` para
calcular el costo, garantizando que los resultados sean comparables.

---

