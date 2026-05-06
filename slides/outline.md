# Outline: Eficiencia de Difusión en Redes Small-World
## Procesos Estocásticos DS3012 — UTEC 2026-1
**Tiempo estimado:** 10-12 minutos

---

## Slide 1 — Título
- **Título:** Eficiencia de Difusión en Redes de Mundo Pequeño
- **Subtítulo:** Cadenas de Markov sobre el Modelo Watts-Strogatz
- Integrantes / Curso / Fecha
- *Visual:* Logo UTEC + imagen de red de fondo (fig1, panel central)

---

## Slide 2 — Motivación
**Pregunta central:** ¿Cómo se propaga información en una red compleja?

- El experimento de Milgram (1967): "6 grados de separación"
  - Una carta llegó de Nebraska a Boston en promedio en 6 reenvíos
- Aplicaciones: redes sociales, propagación de virus, redes eléctricas
- **Pregunta matemática:** ¿En cuántos pasos un nodo alcanza a cualquier otro?

*Visual:* Diagrama simple de red con una ruta resaltada (puede ser esquemático)

---

## Slide 3 — El Modelo Watts-Strogatz (1998)
**Grafo** $G(n, k, p)$:
- $n$: número de nodos
- $k$: cada nodo conectado a $k$ vecinos cercanos (anillo regular)
- $p$: probabilidad de **reconexión aleatoria** (atajos)

*Visual:* **fig1_redes_ws.png**
- Panel izquierdo: $p=0$ (regular, anillo)
- Panel central: $p=0.1$ (small-world, atajos)
- Panel derecho: $p=1.0$ (aleatoria)

Bajo la tabla de figuras: $L$ = camino promedio, $C$ = clustering

---

## Slide 4 — Resultado Fundamental de Watts & Strogatz
**La paradoja small-world**: con pocos atajos ($p$ pequeño):

$$\frac{L(p)}{L(0)} \downarrow \text{ rápido} \qquad \frac{C(p)}{C(0)} \approx 1 \text{ (se mantiene)}$$

*Visual:* **fig2_lp_cp_curva.png**

- Zona verde = **sweet spot**: alta clustering + bajo camino promedio
- Para red regular: $L_0 \approx n/(2k)$, $C_0 \approx 3(k-2)/4(k-1)$

---

## Slide 5 — Formalismo Markoviano: la Cadena de Markov

**Caminata aleatoria simple** sobre $G$ como DTMC:

$$P_{ij} = \begin{cases} \dfrac{1}{\deg(v_i)} & \text{si } (v_i, v_j) \in E \\ 0 & \text{en otro caso} \end{cases}$$

**Distribución estacionaria** (nodos más conectados = más visitados):

$$\pi_i = \frac{\deg(i)}{\text{vol}(G)}, \qquad \text{vol}(G) = \sum_j \deg(j)$$

Propiedad: $\pi P = \pi$ (satisface la ecuación de balance)

*Visual:* **fig7_dist_estacionaria.png** (tamaño del nodo ∝ $\pi_i$)

---

## Slide 6 — Tiempo de Golpe $H(i,j)$

$$H(i,j) = \mathbb{E}\bigl[T_j \mid X_0 = i\bigr]$$

**Cálculo analítico** via Matriz Fundamental (Kemeny & Snell, 1960):

$$Z = (I - P + \Pi)^{-1}, \quad \Pi_{ij} = \pi_j$$

$$H(i,j) = \frac{Z_{jj} - Z_{ij}}{\pi_j} \qquad (i \neq j)$$

*Visual:* **fig3_hitting_times.png**
- De izquierda a derecha: $p=0$, $p=0.05$, $p=0.3$
- Los colores más oscuros desaparecen con $p$ mayor → difusión más eficiente

---

## Slide 7 — Gap Espectral y Velocidad de Mezcla

Autovalores de $P$: $\quad 1 = \lambda_1 \geq \lambda_2 \geq \cdots \geq \lambda_n \geq -1$

$$\gamma = 1 - \lambda_2 \quad \text{(gap espectral)}$$

$$\tau_{\text{mix}} \approx \frac{1}{\gamma} = \frac{1}{1-\lambda_2} \quad \text{(tiempo de mezcla)}$$

**Resultado clave:** Mayor $p$ → mayor $\gamma$ → información se propaga exponencialmente más rápido

*Visual:* **fig4_gap_espectral.png**
- Eje izquierdo (morado): $\gamma$ sube con $p$
- Eje derecho (naranja): $\tau_{\text{mix}}$ cae con $p$

---

## Slide 8 — Ejemplo Sencillo (el corazón de la presentación)

**Escenario:** Red de 15 personas ($n=15$, $k=4$, $p=0.2$)

*Visual:* **fig5_caminata_aleatoria.png**

- Color de arista = instante de tiempo (plasma colormap)
- Verde = origen, Rojo = destino
- La información "salta" de nodo en nodo siguiendo $P$

**Pregunta para el público:** ¿Cuántos pasos tarda en llegar del nodo 0 al nodo 7?  
→ Lo responde $H(0, 7)$ calculado con la fórmula de la Slide 6

---

## Slide 9 — Comparación: Regular vs Small-World

*Visual:* **fig6_dist_hitting.png**

| | Red Regular ($p=0$) | Small-World ($p=0.3$) |
|---|---|---|
| Media $H(i,j)$ | Mayor | Significativamente menor |
| Dispersión | Alta | Baja |
| Interpretación | Caminos largos e impredecibles | Difusión rápida y uniforme |

**Conclusión visual:** Los "atajos" aleatorios colapsan toda la distribución hacia la izquierda.

---

## Slide 10 — Revisión de Literatura

1. **Watts & Strogatz (1998)** — *Nature* 393:440-442  
   → Artículo fundacional. Define el modelo y la paradoja small-world.

2. **Lovász (1993)** — *Combinatorics, Paul Erdős is Eighty*, Vol. 2  
   → Revisión rigurosa de caminatas aleatorias en grafos. Base teórica.

3. **Kemeny & Snell (1960)** — *Finite Markov Chains*. Van Nostrand  
   → Formulación clásica de tiempos de golpe y distribución estacionaria.

4. **Newman (2003)** — *SIAM Review* 45(2):167-256  
   → Revisión completa de redes complejas. Conecta con aplicaciones reales.

5. **Aldous & Fill (2002)** — *Reversible Markov Chains and Random Walks on Graphs*  
   → Teoría de mezcla, cobertura y tiempo de commute.

---

## Slide 11 — Conclusiones

- Las redes **Small-World** logran la paradoja: alta clustering local + baja distancia global
- El modelo **Watts-Strogatz** + **DTMC** captura formalmente la velocidad de difusión
- El **gap espectral** $\gamma = 1 - \lambda_2$ es la métrica clave:
  - $\gamma$ pequeño → mezcla lenta (red regular)
  - $\gamma$ grande → mezcla rápida (red small-world)
- La zona óptima es $p \in [0.01, 0.1]$: máximo beneficio con mínimo rewiring

> *"Un pequeño número de atajos aleatorios es suficiente para transformar una red regular en una red de mundo pequeño."*  
> — Watts & Strogatz, 1998

---

## Notas de Producción

- **Figuras generadas** en `../figures/` al ejecutar `notebooks/analisis.ipynb`
- **Tema recomendado:** Fondo blanco/gris claro, tipografía sans-serif, paleta azul-rojo
- **Fórmulas LaTeX:** Usar herramienta de ecuaciones de PowerPoint o exportar desde LaTeX/Beamer
- **Duración por slide:** ~1 minuto promedio → 10-11 slides = 10-12 min presentación
