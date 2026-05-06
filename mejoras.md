# Log de Iteraciones

## Iteración 1 — Completada
- Framework WS + DTMC (analisis.ipynb)
- Figuras 1–7: redes, curva L/C, hitting times, gap espectral, caminata, distribuciones
- Outline PPT inicial (11 slides abstracto)

**Pendiente al cierre:** sector industrial no definido, sin Monte Carlo, sin ejemplo numérico, sin modelo SIR.

---

## Iteración 2 — Completada
- Sector definido: **Salud Pública / Epidemiología**
- Literatura consolidada: Kuperman (2001) + Watts-Strogatz (1998) + Ige (2020) + Thurner (2020)
- `sir_epidemico.ipynb` con modelo SIR como DTMC
- Replicación Kuperman & Abramson (2001) — fig8
- Tamaño final de epidemia R(∞) vs p — fig9
- Validación Monte Carlo (40 simulaciones) — fig10
- Ejemplo numérico concreto H(0,j) para n=20 — fig11
- `proyecto.md` actualizado con enfoque epidemiológico
- `slides/outline.md` actualizado con narrativa SIR (11 slides)

**Resultado numérico clave:**
- H(0,10) con p=0: **47 pasos** | con p=0.2: **24 pasos** (49% menos)
- Pico epidémico con p=0: 5% | con p=0.5: 73%

---

## Pendiente para Iteración 3

**Alta prioridad**
- [ ] Informe Word/LaTeX (estructura: intro → marco teórico → metodología → resultados → conclusiones)
- [ ] Agregar papers restantes a `sources/` (Watts-Strogatz 1998, Thurner 2020)

**Media prioridad**
- [ ] Commute time CT(i,j) = H(i,j) + H(j,i) como métrica adicional
- [ ] Suavizar fig2 (n=500, 35 puntos en p_range)
- [ ] Conectar literatura con figuras en slide 10

**Baja prioridad**
- [ ] PPT final en PowerPoint/Beamer (sobre el outline ya completo)
