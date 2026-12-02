# Aplicación y Análisis Comparativo de Modelos de Regresión

Proyecto del curso **Estructura de Datos Avanzadas** — *Universidad Nacional del Altiplano (Puno), Escuela Profesional de Ingeniería de Sistemas*.

- **Estudiante:** Royer Apaza Quispe
- **Dataset:** *Daily Minimum Temperatures in Melbourne, Australia* (primeros 2 años cronológicos: 730 registros diarios, 1981-01-01 a 1982-12-31)

## Estructura del Proyecto

```text
.
├── daily-minimum-temperatures-in-me.csv   # Dataset original
├── proyecto_regresion.ipynb               # Notebook principal ejecutado con todas sus salidas
├── requirements.txt                       # Dependencias de Python
├── graficos/                              # 11 gráficas en alta resolución (300 dpi)
│   ├── modelo_*.png                       # 8 curvas individuales (una por modelo)
│   ├── comparativa_8_modelos.png          # Cuadrícula 2x4 de los 8 modelos
│   ├── comparativa_metricas.png           # Barras comparativas de R² y RMSE
│   └── residuos_mejor_modelo.png          # Diagnóstico de residuos del ganador
├── resultados/
│   └── tabla_metricas_tiempos.csv         # Métricas (R², MSE, RMSE, MAE) y tiempos (ms)
└── presentacion/
    ├── presentacion.tex                   # Fuente LaTeX Beamer (pdflatex, 16:9)
    ├── presentacion.pdf                   # Presentación compilada en PDF
    └── presentacion.html                  # Presentación interactiva en HTML
```

## Resultados Principales (Conjunto de Prueba 20%, `n = 146`)

| Modelo | R² | MSE | RMSE (°C) | MAE (°C) | T. Entren. (ms) | T. Pred. (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **RFR (Ganador)** | **0.6041** | **7.0120** | **2.6480** | **2.1305** | 110.8488 | 7.3790 |
| XGBoost | 0.5858 | 7.3364 | 2.7086 | 2.2151 | 79.0416 | 1.6183 |
| DTR | 0.5623 | 7.7529 | 2.7844 | 2.2525 | 1.2515 | 0.2463 |
| ANNR | 0.5441 | 8.0749 | 2.8416 | 2.3193 | 1186.4126 | 0.4479 |
| Polinomica | 0.5380 | 8.1830 | 2.8606 | 2.3410 | 2.0581 | 0.4445 |
| KNNR | 0.5376 | 8.1898 | 2.8618 | 2.3297 | 1.3594 | 1.0271 |
| SVMR | 0.5246 | 8.4208 | 2.9019 | 2.3363 | 13.6995 | 5.8551 |
| Regresion_Lineal | -0.0251 | 18.1552 | 4.2609 | 3.4674 | 1.3874 | 0.1827 |

## Ejecución Rápida

```bash
pip install -r requirements.txt
jupyter notebook proyecto_regresion.ipynb
```

Para compilar la presentación en LaTeX Beamer:

```bash
cd presentacion
pdflatex presentacion.tex
pdflatex presentacion.tex
```
