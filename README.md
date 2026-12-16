# El algoritmo PageRank de Google — Análisis Exploratorio de Datos (UGR)

![Estado](https://img.shields.io/badge/Estado-Completado-1B365D)
![Asignatura](https://img.shields.io/badge/UGR-An%C3%A1lisis%20Exploratorio%20de%20Datos-D95F02)
![Lenguaje](https://img.shields.io/badge/R-igraph%20%7C%20ggplot2%20%7C%20maps-276DC3)
![Documentaci%C3%B3n](https://img.shields.io/badge/LaTeX-Memoria%20%26%20Beamer-008080)

> **Proyecto cerrado y defendido en clase (diciembre de 2026).** Este repositorio recoge la versión final y definitiva de la memoria escrita, la presentación en Beamer y el cuaderno reproducible en R; queda archivado como entrega completada sin cambios posteriores previstos.

Trabajo realizado para la asignatura **Análisis Exploratorio de Datos** (Doble Grado en Ingeniería Informática y Matemáticas, Universidad de Granada) por **Luis Esteban Valdivieso González**.

<p align="center">
  <img src="assets/presentacion_portada.png" alt="Portada de la presentación Beamer sobre PageRank" width="760">
</p>

---

## Entregables principales

| Documento | Descripción | Enlace |
| :--- | :--- | :--- |
| **Memoria escrita (PDF)** | Desarrollo teórico, estudio en R y conclusiones | [report/build/memoria.pdf](report/build/memoria.pdf) ([fuente `.tex`](report/memoria.tex)) |
| **Presentación de defensa (PDF)** | Exposición oral en formato Beamer 16:9 (12 diapositivas) | [presentation/build/presentacion.pdf](presentation/build/presentacion.pdf) ([fuente `.tex`](presentation/presentacion.tex)) |
| **Cuaderno R Markdown** | Implementación completa, métricas y generación de figuras | [R/analisis_pagerank.Rmd](R/analisis_pagerank.Rmd) |
| **Informe HTML compilado** | Salida ejecutada del cuaderno R Markdown | [R/analisis_pagerank.html](R/analisis_pagerank.html) |

---

## Resumen del estudio y resultados

### 1. Formulación matemática y redes grandes
- **De enlaces a cadenas de Markov:** a partir de la matriz de adyacencia $A$ normalizada por filas ($P$), corregir los nodos sumidero ($\bar{P} = P + av^T$) y añadir teletransporte ($G = \alpha \bar{P} + (1-\alpha)ev^T$, con $v^T > 0$ y $\alpha \in (0,1)$) garantiza que $G$ tenga todas sus entradas positivas y sus filas sumen $1$, asegurando una distribución estacionaria única $\pi^T G = \pi^T$ por el Teorema de Perron-Frobenius.
- **Iteración sin construir $G$:** en grafos grandes la matriz densa $G$ ocupa $\mathcal{O}(N^2)$ en memoria, por lo que en la práctica se itera explotando la dispersión de $P$. En la comparativa se analiza el método de las potencias frente a Arnoldi (`arpack`) y al motor determinista por defecto de `igraph` (`prpack`), así como por qué aproximaciones simétricas como Nyström (válidas en Escalamiento Multidimensional clásico) introducen valores negativos sobre grafos dirigidos ($G \neq G^T$).

### 2. Análisis exploratorio de `USairports` en R
El estudio empírico se realiza sobre la red aérea estadounidense `USairports` ($N = 755$ aeropuertos, $|E| = 8\,228$ rutas únicas y $8$ nodos sumidero), fuertemente asimétrica a la derecha (**Grado:** media $21{,}80$ frente a mediana $8{,}00$; **PageRank:** media $0{,}1325\,\%$ frente a mediana $0{,}0799\,\%$).

<p align="center">
  <img src="assets/usairports_map.png" alt="Red USairports coloreada por PageRank con alpha = 0.85" width="760">
</p>

Al contrastar el grado total frente al PageRank ($R^2 = 0{,}89$ por la casi bidireccionalidad de las rutas), las **medidas resistentes** y las vallas de Tukey destacan cuellos de botella estructurales que pasan desapercibidos al contar únicamente conexiones:

- **Fairbanks (`FAI`):** pasa del puesto `#44` por grado al `#6` en PageRank (`+38` posiciones).
- **Anchorage (`ANC`):** pasa del puesto `#34` al `#9` (`+25` posiciones).
- **Contrastes extremos:** Merrill Field (`MRI`, Alaska) sube `225` puestos al heredar peso de `ANC`, mientras que Tallahassee (`TLH`) cae `214` puestos pese a tener más rutas locales redundantes.

<p align="center">
  <img src="assets/degree_vs_pagerank.png" alt="Grado total frente a PageRank en USairports" width="780">
</p>

### 3. Sensibilidad a $\alpha$, comparativa en R y PageRank personalizado
- **Elección de $\alpha = 0{,}85$:** valores bajos como $0{,}50$ introducen demasiados saltos aleatorios y diluyen la estructura de la red, mientras que valores cercanos a $1$ ($0{,}99$) frenan la convergencia. Con $\alpha = 0{,}85$, el ordenamiento medido con la correlación ordinal $\tau$ de Kendall alcanza $\tau \ge 0{,}99$ en solo $8$ iteraciones.
- **`prpack` frente a `arpack`:** en $50$ ejecuciones repetidas, `prpack` es más rápido y estable para valores habituales ($\alpha \le 0{,}95$); Arnoldi (`arpack`) solo adelanta al acercarse a $\alpha = 0{,}99$, pero sufre `10/50` fallos silenciosos devolviendo entradas negativas con $\alpha = 0{,}85$ debido al arranque aleatorio.
- **PageRank personalizado (`ANC`):** sesgar $v^T$ exclusivamente hacia Anchorage convierte el ranking global en un análisis local del tráfico aéreo de Alaska sin modificar el grafo.

| Sensibilidad a $\alpha$ y $\tau$ de Kendall | Productos matriz-vector y tiempos (`prpack` vs. `arpack`) |
| :---: | :---: |
| <img src="assets/convergence_alpha.png" alt="Convergencia y tau de Kendall según alpha" width="440"> | <img src="assets/arnoldi_vs_prpack.png" alt="Comparativa de Arnoldi y PRPACK en R" width="440"> |

---

## Estructura del repositorio

```text
.
├── assets/                          # Previsualizaciones PNG usadas en este README
├── plots/                           # Figuras vectoriales finales en PDF generadas desde R
│   ├── 01_usairports_map.pdf
│   ├── 02_degree_vs_pagerank.pdf
│   ├── 03_convergence_alpha.pdf
│   └── 04_arnoldi_vs_prpack.pdf
├── presentation/
│   ├── presentacion.tex             # Fuente LaTeX Beamer (16:9, 12 diapositivas)
│   └── build/presentacion.pdf       # Presentación compilada final
├── R/
│   ├── analisis_pagerank.Rmd        # Cuaderno R Markdown reproducible
│   └── analisis_pagerank.html       # Informe HTML generado
├── report/
│   ├── memoria.tex                  # Fuente LaTeX de la memoria
│   └── build/memoria.pdf            # Memoria final compilada
├── resources/                       # Artículos originales de referencia
│   ├── deeper-inside-pagerank.pdf
│   └── the-pagerank-citation-algorithm.pdf
├── .gitignore
└── README.md
```

---

## Reproducción

```bash
# Reejecutar el análisis en R y regenerar las figuras PDF y el informe HTML
Rscript -e "rmarkdown::render('R/analisis_pagerank.Rmd')"

# Compilar la memoria y la presentación (doble pasada para referencias y cajas)
cd report && pdflatex -interaction=nonstopmode -output-directory=build memoria.tex && pdflatex -interaction=nonstopmode -output-directory=build memoria.tex
cd presentation && pdflatex -interaction=nonstopmode -output-directory=build presentacion.tex && pdflatex -interaction=nonstopmode -output-directory=build presentacion.tex
```

## Referencias base

- Page, L., Brin, S., Motwani, R., & Winograd, T. (1998). *The PageRank Citation Ranking: Bringing Order to the Web*. [resources/the-pagerank-citation-algorithm.pdf](resources/the-pagerank-citation-algorithm.pdf)
- Langville, A. N., & Meyer, C. D. (2004). *Deeper Inside PageRank*. [resources/deeper-inside-pagerank.pdf](resources/deeper-inside-pagerank.pdf)
