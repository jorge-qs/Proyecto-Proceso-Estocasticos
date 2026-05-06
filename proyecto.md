# 🕸️ Proyecto: Eficiencia de Difusión en Redes de Mundo Pequeño (Small-World)
**Curso:** Procesos Estocásticos (DS3012) - UTEC 2026-1
**Objetivo:** Modelar y simular la conectividad y difusión de información mediante Caminatas Aleatorias (Random Walks) sobre grafos complejos.

---

## 🎯 Contexto del Problema
En sistemas complejos (redes sociales, redes eléctricas, propagación de virus), el fenómeno de "Mundo Pequeño" explica cómo un nodo puede conectar con cualquier otro en un número sorprendentemente bajo de saltos. El proyecto busca cuantificar este fenómeno usando la teoría de **Cadenas de Markov de Tiempo Discreto (DTMC)**.

## 🏗️ Arquitectura del Modelo Estocástico

### 1. Definición del Grafo (Modelo Watts-Strogatz)
Generaremos una red $G(V, E)$ donde:
- $V$: Nodos (entidades).
- $E$: Aristas (conexiones).
- **Parámetros:** - $n$: Número de nodos (~500 a 1000).
    - $k$: Cada nodo se conecta a $k$ vecinos cercanos.
    - $p$: Probabilidad de "reconexión aleatoria" (atajos).

### 2. Formalismo de Cadena de Markov
Cada caminata aleatoria se modela como una DTMC donde la **Matriz de Transición** $P$ se define como:
$$P_{ij} = \begin{cases} \frac{1}{deg(v_i)} & \text{si } (v_i, v_j) \in E \\ 0 & \text{en otro caso} \end{cases}$$
Donde $deg(v_i)$ es el grado de salida del nodo.

### 3. Métricas Estocásticas a Calcular
- **Hitting Time (Tiempo de Golpe) $E[T_{ij}]$:** Esperanza matemática del número de pasos para llegar del nodo $i$ al $j$.
- **Commute Time:** $H(i, j) + H(j, i)$.
- **Distribución Estacionaria $\pi$:** Vector que satisface $\pi P = \pi$, representando la importancia (centralidad) de cada nodo en el proceso de difusión.
- **Velocidad de Convergencia:** Analizar el segundo autovalor más grande ($\lambda_2$) de la matriz $P$, que determina qué tan rápido se esparce la información en la red.

---

## 🛠️ RoadMap de Implementación (Tareas para el Agente)

### Fase 1: Generación y Estructura (Fase Actual)
- [ ] Implementar script en Python usando `networkx` para generar redes de Watts-Strogatz.
- [ ] Crear función para extraer la Matriz de Transición $P$ desde el objeto grafo.
- [ ] Visualizar el grafo resaltando los "atajos" creados por el parámetro $p$.

### Fase 2: Simulación y Análisis de Monte Carlo
- [ ] Desarrollar un simulador de **Caminata Aleatoria**: Un agente que salta de nodo en nodo según las probabilidades de $P$.
- [ ] Ejecutar 10,000 simulaciones para estimar el "Tiempo de Conexión promedio" entre dos nodos aleatorios.
- [ ] Comparar resultados de la simulación vs. el cálculo analítico (inversión de matrices).

### Fase 3: Análisis de Sensibilidad
- [ ] Evaluar cómo varía el tiempo de conexión al cambiar $p$ (de una red regular a una de mundo pequeño).
- [ ] Graficar la relación entre "Número de Pasos" vs. "Probabilidad de Reconexión".

---

## 📊 Entregables Esperados
1. **Notebook de Python:** Con el generador de grafos y el motor de simulación estocástica.
2. **Visualizaciones:** Gráficos de dispersión de los Hitting Times.
3. **Análisis Matemático:** Cálculo de la distribución estacionaria para identificar nodos críticos.

## 🛠️ Stack Tecnológico Sugerido
- `python` 3.10+
- `networkx` (Manejo de grafos)
- `numpy` / `scipy` (Álgebra lineal para matrices de transición)
- `matplotlib` / `seaborn` (Visualización)