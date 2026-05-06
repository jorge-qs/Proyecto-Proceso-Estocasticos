# Propagación Epidémica en Redes de Mundo Pequeño
**Curso:** Procesos Estocásticos (DS3012) — UTEC 2026-1  
**Sector:** Salud Pública — Epidemiología Computacional  
**Objetivo:** Modelar la difusión de enfermedades infecciosas en redes de contacto social mediante Cadenas de Markov (DTMC) sobre el modelo Watts-Strogatz, replicando los resultados de Kuperman & Abramson (2001).

---

## Literatura Base

| Rol | Referencia |
|---|---|
| **Paper a replicar** | Kuperman, M. & Abramson, G. (2001). *Small World Effect in an Epidemiological Model*. Physical Review Letters, 86(13), 2909–2912. |
| **Modelo de red** | Watts, D.J. & Strogatz, S.H. (1998). *Collective dynamics of 'small-world' networks*. Nature, 393, 440–442. |
| **Marco teórico DTMC** | Ige, O. (2020). *Markov Chain Epidemic Models and Parameter Estimation*. Tesis M.A., Marshall University. |
| **Validación moderna** | Thurner, S., Klimek, P. & Hanel, R. (2020). *A network-based explanation of why most COVID-19 infection curves are linear*. PNAS, 117(37), 22684–22689. |

---

## Contexto del Problema

En una red de contacto social, cada persona (nodo) puede transmitir una enfermedad a sus vecinos. El fenómeno **Small-World** (Watts & Strogatz, 1998) muestra que un pequeño número de contactos aleatorios de largo alcance (atajos) transforma radicalmente la dinámica de propagación: la enfermedad alcanza a más personas, más rápido.

**Pregunta central:** ¿Cómo afecta la probabilidad de reconexión $p$ de la red al tamaño y velocidad de una epidemia?

---

## Arquitectura del Modelo

### 1. Red de Contacto — Watts-Strogatz $G(n, k, p)$
- $n$: número de personas (~300–500)
- $k$: contactos cercanos por persona
- $p$: probabilidad de "atajo" aleatorio

### 2. Modelo SIR como DTMC
Cada nodo $i$ tiene estado $X_i(t) \in \{S, I, R\}$ con probabilidades de transición:

$$P(i: S \to I \mid t) = 1 - (1-\beta)^{k_I(i,t)}, \qquad k_I(i,t) = \text{vecinos infectados de } i$$
$$P(i: I \to R \mid t) = \gamma$$

### 3. Métricas Estocásticas
- **Hitting Time** $H(i,j)$: pasos esperados para que el contagio llegue de $i$ a $j$
- **Distribución estacionaria** $\pi_i = \deg(i)/\text{vol}(G)$: nodos más visitados
- **Gap espectral** $\gamma = 1 - \lambda_2$: velocidad de mezcla de la DTMC
- **Tamaño final** $R(\infty)/N$: fracción total de población infectada

---

## Entregables

| Archivo | Estado |
|---|---|
| `notebooks/analisis.ipynb` | Completado — framework WS + DTMC (figs 1–7) |
| `notebooks/sir_epidemico.ipynb` | Completado — modelo SIR + Kuperman (figs 8–11) |
| `slides/outline.md` | Completado — guión PPT 11 slides |
| `sources/` | Papers de referencia |
| Informe Word/LaTeX | Pendiente |
| PPT final | Pendiente |

---

## Stack Tecnológico
- `python` 3.10+
- `networkx` — generación y análisis de grafos
- `numpy` / `scipy` — álgebra lineal, autovalores
- `matplotlib` / `seaborn` — visualización
