# Análisis multivariante del terrorismo mundial (R) 📊

> Multivariate analysis (PCA, exploratory and confirmatory factor analysis) of terrorist attacks by method across countries, in R + Quarto.

Trabajo en grupo de la asignatura **Análisis de Datos** del Grado en Ciencia e Ingeniería de Datos (Universidad de Oviedo, 2024-25).

## Pregunta
¿Hay patrones comunes entre los **tipos de ataque terrorista** (bombas, asaltos armados, secuestros, asesinatos, ataques a infraestructuras…) de cada país? ¿Se pueden resumir en unas pocas dimensiones interpretables?

## Qué se hace
1. **Preparación de datos** (`tidyverse`, `janitor`): agregación por país y eliminación de agregados regionales (continentes, "World"…).
2. **Exploración**: distribución por continente (gráficos de sectores con `ggplot2`), diagramas de caja y matriz de correlaciones (`ggcorrplot`).
3. **Análisis de Componentes Principales** (`FactoMineR`, `factoextra`): gráfico de sedimentación, biplot, círculo de correlaciones y contribuciones de las variables.
4. **Validez del análisis factorial**: test de esfericidad de Bartlett, normalidad multivariante (`MVN`) y KMO.
5. **Análisis Factorial Exploratorio** (`psych`): número de factores, estimación por máxima verosimilitud y ejes principales, y rotaciones *varimax* y *oblimin*.
6. **Análisis Factorial Confirmatorio** (`lavaan`, `semPlot`): modelo de dos factores latentes, *ataques a personas* y *ataques a infraestructuras*.

## Resultados principales
- Las 2 primeras componentes principales explican el **78 %** de la varianza (66,6 % + 11,6 %).
- **KMO = 0,87** y el test de Bartlett significativo indican que los datos se prestan muy bien al análisis factorial.
- El modelo de **2 factores** explica el **73 %** de la varianza. Separa los ataques dirigidos contra personas (secuestros, asesinatos, asaltos armados) de los ataques contra infraestructuras o masivos.

## Cómo reproducirlo
1. Descarga el dataset *Terrorist attacks by method* de [Our World in Data](https://ourworldindata.org/terrorism) (fuente: Global Terrorism Database) y guárdalo como `terrorist-attacks-by-method.csv` junto al `.qmd`.
2. Abre `analisis_terrorismo.qmd` en RStudio y pulsa **Render** (los paquetes se instalan solos con `pacman`).

## Tecnologías
R · Quarto · tidyverse · ggplot2 · FactoMineR · factoextra · psych · lavaan · semPlot · MVN
