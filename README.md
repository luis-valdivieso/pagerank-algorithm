# Algoritmo PageRank — Análisis Exploratorio de Datos (UGR)

Trabajo de la asignatura **Análisis Exploratorio de Datos** (Doble Grado en Ingeniería Informática y Matemáticas, Universidad de Granada) sobre el algoritmo **PageRank** de Google. El estudio cubre su formulación mediante cadenas de Markov finitas y el Teorema de Perron-Frobenius, el cálculo en redes grandes con el método de las potencias y Arnoldi frente a `prpack` (junto con el análisis de por qué métodos simétricos como Nyström en MDS clásico no aplican a la Matriz de Google), el análisis exploratorio resistente sobre la red aérea `USairports` en R y el estudio de PageRank personalizado.

## Estructura del repositorio

- `R/analisis_pagerank.Rmd` — Cuaderno de R Markdown con la implementación del método de las potencias disperso, la exploración resistente de `USairports`, la sensibilidad a $\alpha$, la comparativa entre `prpack` y `arpack`, y PageRank personalizado desde Anchorage (`ANC`).
- `R/analisis_pagerank.html` — Salida compilada del cuaderno R Markdown.
- `plots/` — Figuras vectoriales finales generadas desde R (`01_usairports_map.pdf`, `02_degree_vs_pagerank.pdf`, `03_convergence_alpha.pdf`, `04_arnoldi_vs_prpack.pdf`).
- `report/memoria.tex` y `report/build/memoria.pdf` — Fuente LaTeX y memoria final compilada en PDF.
- `presentation/presentacion.tex` y `presentation/build/presentacion.pdf` — Fuente LaTeX Beamer (16:9, 12 diapositivas) y presentación final compilada en PDF.

## Recursos de referencia

La carpeta `resources/` recoge los dos artículos base del estudio:

- `resources/the-pagerank-citation-algorithm.pdf` — Page, Brin, Motwani y Winograd (1998), *The PageRank Citation Ranking: Bringing Order to the Web*.
- `resources/deeper-inside-pagerank.pdf` — Langville y Meyer (2004), *Deeper Inside PageRank*.
