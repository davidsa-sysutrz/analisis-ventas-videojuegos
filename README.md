# Análisis de ventas de videojuegos — Tienda Ice

Análisis exploratorio de datos históricos de ventas de videojuegos para identificar qué hace exitoso a un juego y planear la campaña publicitaria de 2017 de Ice, una tienda en línea que vende videojuegos en todo el mundo. Proyecto del bootcamp de Data Science de TripleTen.

## Resultados principales

- **PS4 y Xbox One** son las plataformas líderes del periodo reciente (2014–2016); PS3 y Xbox 360 están en declive.
- Las **reseñas de críticos** tienen una correlación moderada con las ventas (r ≈ 0.40 en PS4 y 0.43 en Xbox One), mientras que las **reseñas de usuarios** prácticamente no se relacionan con ellas (r ≈ 0).
- **Acción y Shooter** son los géneros más rentables; Puzzle y Estrategia, los que menos venden.
- Los mercados son distintos: Norteamérica y Europa prefieren Acción y Shooter en consolas de sobremesa, mientras que en **Japón dominan los RPG y las consolas portátiles como la 3DS**.
- Pruebas de hipótesis (t de Welch, α = 0.05): las calificaciones de usuarios de **Xbox One y PC no difieren** (p = 0.12), pero las de **Acción y Deportes sí** (p < 0.001).

## Problema de negocio

Ice necesita saber qué plataformas, géneros y mercados priorizar en su campaña de 2017.

## Datos

16,715 videojuegos con plataforma, año de lanzamiento, género, ventas por región (Norteamérica, Europa, Japón y otras), calificaciones de críticos y usuarios, y clasificación ESRB. Los datos los proporcionó TripleTen y no se incluyen en el repositorio.

## Metodología

1. **Preparación:** nombres de columnas en minúsculas, corrección de tipos (año a entero y `user_score` a número, con 'tbd' como valor ausente), análisis de los valores ausentes y cálculo de las ventas totales.
2. **Análisis exploratorio:** lanzamientos por año, ciclo de vida de las plataformas (unos 10 años) y selección del periodo relevante (2014–2016).
3. **Plataformas y géneros:** diagramas de caja de las ventas, y efecto de las reseñas con gráficos de dispersión y correlaciones.
4. **Perfil por región:** las 5 plataformas y los 5 géneros principales de cada mercado, y el impacto de la clasificación ESRB.
5. **Pruebas de hipótesis:** prueba t de Student para muestras independientes (Welch) con α = 0.05.

## Recomendaciones

Priorizar juegos de **Acción y Shooter para PS4 y Xbox One** en Norteamérica y Europa, usar las **reseñas de críticos** como señal de demanda y diseñar una estrategia distinta para Japón, enfocada en **RPG para consolas portátiles**.

## Tecnologías

Python · pandas · Matplotlib · seaborn · SciPy · Jupyter

## Contenido

- `sprint6videojuegos.ipynb`: notebook completo con el análisis, los gráficos y las conclusiones.

**Autor:** David Sandoval Ulloa · [LinkedIn](https://www.linkedin.com/in/david-sandoval-u) · [Portafolio](https://app.notion.com/p/Portafolio-de-Ciencia-de-Datos-David-Sandoval-eb27fd1af3d04d18b05450c5eda5c534)
