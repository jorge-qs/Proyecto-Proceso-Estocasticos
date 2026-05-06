# Outline PPT: Propagación Epidémica en Redes Small-World
## Procesos Estocásticos DS3012 — UTEC 2026-1
**Tiempo estimado:** 11–12 minutos | **12 slides**

---

## Slide 1 — Título
- **Título:** Propagación Epidémica en Redes de Mundo Pequeño
- **Subtítulo:** Cadenas de Markov sobre el Modelo Watts-Strogatz
- Integrantes / Curso / Fecha
- *Visual:* fig8 (curvas SIR) de fondo o fig1 panel central

---

## Slide 2 — Motivación
**¿Por qué las epidemias se propagan tan rápido?**

- COVID-19 llegó a 150 países en 3 meses desde Wuhan
- El experimento de Milgram (1967): cualquier persona conecta con otra en ~6 pasos
- **Hipótesis:** la estructura small-world de las redes sociales acelera la propagación
- **Herramienta:** modelaremos esto con Cadenas de Markov

*Visual:* esquema sencillo de red con un foco de infección y flechas de propagación

---

## Slide 3 — El Modelo de Red: Watts-Strogatz (1998)
**Grafo** $G(n, k, p)$: anillo regular con reconexión aleatoria de probabilidad $p$

*Visual:* **fig1_redes_ws.png** (3 paneles: regular / SW / aleatoria) + **fig2_lp_cp_curva.png**

$$L(p) \downarrow \text{ rápido}, \qquad C(p) \approx \text{constante}$$

Con muy pocos atajos la red gana eficiencia global sin perder estructura local.

---

## Slide 4 — Framework Estocástico: DTMC sobre el Grafo
**La caminata aleatoria es el mecanismo de propagación.** Un nodo infectado "salta"
a sus vecinos exactamente como un random walk sobre la red.

$$P_{ij} = \frac{1}{\deg(v_i)} \text{ si } (v_i,v_j) \in E, \quad 0 \text{ en otro caso}$$

$$\pi_i = \frac{\deg(i)}{\mathrm{vol}(G)}, \qquad \pi P = \pi$$

*Visual:* **fig5_caminata_aleatoria.png** (camino visual) + **fig7_dist_estacionaria.png**

---

## Slide 5 — Ejemplo Sencillo: Epidemia en 5 Nodos ★
**Red de 5 personas** ($n=5$, $k=2$, $p=0$). Trazar el proceso paso a paso.

```
Red:   0 — 1 — 2 — 3 — 4 — 0     (anillo regular)

t=0:   [I] S   S   S   S          nodo 0 infectado
        ↓β                         β = prob. de contagio por contacto

t=1:   [I][I]  S   S  [I]         nodos 1 y 4 se infectan con prob. β
        ↓γ  ↓β                     γ = prob. de recuperación

t=2:   [R][I] [I]  S  [I]         nodo 0 se recupera, nodo 2 se infecta
```

**Fórmulas aplicadas:**
$$P(\text{nodo 1 se infecta}) = 1-(1-\beta)^1 = \beta$$
$$P(\text{nodo 0 se recupera}) = \gamma$$

*Visual:* diagrama dibujado a mano / esquema simple en la PPT (no requiere figura generada)

---

## Slide 6 — El Modelo SIR como DTMC
Cada nodo $i$ tiene estado $X_i(t) \in \{S,\, I,\, R\}$.  
Probabilidades de transición en cada paso de tiempo:

$$P(i: S \to I) = 1-(1-\beta)^{k_I(i)}, \qquad k_I(i) = \text{vecinos infectados de } i$$
$$P(i: I \to R) = \gamma$$

**Parámetros** (Kuperman & Abramson, 2001): $\beta = 0.5$, $\gamma = 0.1$, $n=500$, $k=4$

*Visual:* diagrama de estados $S \to I \to R$ con flechas y probabilidades anotadas

---

## Slide 7 — Ejemplo Numérico: Tiempo de Golpe $H(0,j)$
**Red de 20 personas.** ¿Cuántos pasos tarda el contagio del nodo 0 al nodo $j$?

$$Z = (I - P + \Pi)^{-1}, \qquad H(0,j) = \frac{Z_{jj} - Z_{0j}}{\pi_j}$$

*Visual:* **fig11_ejemplo_numerico.png**

> Nodo más lejano (nodo 10):  
> Red regular ($p=0$): **47 pasos** → Small-World ($p=0.2$): **24 pasos** — 49% menos

---

## Slide 8 — Replicación Kuperman & Abramson (2001)
**Resultado central del paper:** los atajos de la red SW aceleran y amplifican la epidemia.

*Visual:* **fig8_sir_curvas.png**

| $p$ | Pico $I(t)/N$ | Instante del pico |
|---|---|---|
| 0.00 (regular) | 5%  | t = 18 |
| 0.01           | 24% | t = 39 |
| 0.10           | 57% | t = 20 |
| 0.50           | 73% | t = 14 |

Con $p=0.01$ (1% de atajos) la epidemia ya se multiplica por **5×**.

---

## Slide 9 — Tamaño Final de la Epidemia $R(\infty)/N$ vs $p$

*Visual:* **fig9_tamano_epidemia.png**

- En la zona SW ($p \in [0.01,\, 0.1]$): salto abrupto de ~10% a ~80%
- Con solo 1% de reconexiones, el brote se vuelve global
- Esto explica matemáticamente por qué las epidemias en redes sociales son tan difíciles de contener

---

## Slide 10 — Validación Monte Carlo
**40 simulaciones independientes** para $p=0.1$, $N=300$.

*Visual:* **fig10_montecarlo_sir.png**

- Trayectorias individuales (transparentes) + media $\pm 2\sigma$
- El modelo DTMC-SIR es estadísticamente consistente y reproducible

---

## Slide 11 — Revisión de Literatura: De lo Clásico a lo Moderno

```
1927 ──────── 1949 ──────── 1998 ──────── 2001 ──────── 2015 ──────── 2020
  │              │              │              │              │              │
Kermack &    Bartlett       Watts &       Kuperman &    Pastor-        Thurner
McKendrick   (estocástico)  Strogatz      Abramson      Satorras       et al.
(SIR-ODE)    individual     (redes SW)    (SIR en SW)   (review)       (COVID)
  CLÁSICO      CLÁSICO      TRANSICIÓN    REPLICADO      MODERNO       MUY MODERNO
```

| Paper | Aporte clave |
|---|---|
| Kermack & McKendrick (1927) | SIR determinístico como EDOs — fundamento de toda la epidemiología matemática |
| Bartlett (1949) | Primer modelo SIR estocástico — introduce la aleatoriedad individual |
| Watts & Strogatz (1998) | Modelo WS — base de fig1 y fig2 |
| Kuperman & Abramson (2001) | **Paper replicado** — SIR en redes SW, base de fig8 y fig9 |
| Ige (2020) | Formalismo DTMC/CTMC para SIR — sustento de fig10 |
| Pastor-Satorras et al. (2015) | Revisión completa de epidemias en redes complejas |
| Thurner, Klimek & Hanel (2020) | SW explica curvas lineales del COVID-19 — validación moderna |

---

## Slide 12 — Conclusiones

- La estructura **small-world** amplifica dramáticamente la propagación epidémica
- Con $p \geq 0.01$, el tamaño final de la epidemia salta de ~10% a ~80%
- El **hitting time** $H(i,j)$ cuantifica el tiempo de contagio entre personas concretas
- El **gap espectral** $\gamma = 1-\lambda_2$ mide la velocidad de mezcla de la DTMC
- La **validación Monte Carlo** confirma la consistencia estocástica del modelo

> *"Un pequeño número de contactos aleatorios de largo alcance es suficiente para transformar un brote local en una pandemia."*  
> — Inspirado en Kuperman & Abramson (2001)

---

## Notas de Producción
- Figuras en `../figures/` — todas generadas y verificadas
- Slide 5 (ejemplo 5 nodos): construir directamente en la PPT, no requiere figura
- Fórmulas: ecuaciones de PowerPoint o LaTeX/Beamer
- Tiempo: ~1 min/slide → 12 slides = 12 min
- Colores: azul `#1565C0` para red regular, rojo `#C62828` para SW/epidemia

---

---

# SOURCES — Papers a agregar a la carpeta /sources

Buscar y descargar los siguientes archivos PDF:

## Ya en /sources
- [x] `Markov Chain Epidemic Models and Parameter Estimation.pdf` — Ige (2020)

## Pendientes de descargar

### 1. Kermack & McKendrick (1927) ★ PRIORITARIO
**Título:** A Contribution to the Mathematical Theory of Epidemics  
**Autores:** Kermack, W.O. & McKendrick, A.G.  
**Revista:** Proceedings of the Royal Society A, 115(772), 700–721  
**Año:** 1927  
**Dónde buscarlo:** JSTOR, Royal Society Publishing, o buscar "Kermack McKendrick 1927 PDF"

### 2. Watts & Strogatz (1998)
**Título:** Collective dynamics of 'small-world' networks  
**Autores:** Watts, D.J. & Strogatz, S.H.  
**Revista:** Nature, 393, 440–442  
**Año:** 1998  
**Dónde buscarlo:** Nature.com, ResearchGate, o buscar "Watts Strogatz 1998 small world PDF"

### 3. Kuperman & Abramson (2001) ★ PAPER A REPLICAR
**Título:** Small World Effect in an Epidemiological Model  
**Autores:** Kuperman, M. & Abramson, G.  
**Revista:** Physical Review Letters, 86(13), 2909–2912  
**Año:** 2001  
**Dónde buscarlo:** APS Physics (journals.aps.org), ResearchGate, arXiv

### 4. Pastor-Satorras et al. (2015)
**Título:** Epidemic processes in complex networks  
**Autores:** Pastor-Satorras, R., Castellano, C., Van Mieghem, P. & Vespignani, A.  
**Revista:** Reviews of Modern Physics, 87(3), 925–979  
**Año:** 2015  
**Dónde buscarlo:** APS Physics, arXiv:1408.2701

### 5. Thurner, Klimek & Hanel (2020)
**Título:** A network-based explanation of why most COVID-19 infection curves are linear  
**Autores:** Thurner, S., Klimek, P. & Hanel, R.  
**Revista:** PNAS, 117(37), 22684–22689  
**Año:** 2020  
**Dónde buscarlo:** PNAS.org, PubMed Central (acceso libre), arXiv:2007.15034

### 6. Bartlett (1949) — opcional, si quieres cubrir el clásico estocástico
**Título:** Some Evolutionary Stochastic Processes  
**Autores:** Bartlett, M.S.  
**Revista:** Journal of the Royal Statistical Society B, 11(2), 211–229  
**Año:** 1949  
**Dónde buscarlo:** JSTOR
