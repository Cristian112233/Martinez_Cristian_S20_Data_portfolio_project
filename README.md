# Pulgadas y Milímetros: usuarios e ingresos por anuncios

Mi primer proyecto de análisis de datos: reviso cuántos usuarios tiene mi app Android **Pulgadas y Milímetros**, de qué países son y cuánto dinero gana con anuncios.

![Dashboard en Excel](visuals/04_dashboard_excel.png)

## Pregunta

¿La app está creciendo y está ganando más dinero con anuncios?

## Datos

| Fuente | Qué tiene | Periodo |
|---|---|---|
| Google Play Console | Usuarios con la app instalada por día (total y 9 países) | 05/08/2026 – 07/12/2026 |
| AdMob | Ingresos, impresiones y clics de anuncios por día | 09/08/2026 – 09/12/2026 |

Son datos reales de mi app, descargados el 10/12/2026.

## Qué hay en el repositorio

```
├── README.md
├── data/
│   ├── raw/          Datos originales, tal como los descargué
│   └── processed/    Datos limpios
├── notebooks/
│   └── 01_initial_eda.ipynb   Primera exploración en Python
├── visuals/          Gráficas
├── docs/
│   └── plan_eda.md   Preguntas y variables que voy a explorar
└── reports/
    ├── Analisis_Pulgadas_y_Milimetros.xlsx   Análisis y dashboard en Excel
    └── hallazgos_iniciales.md
```

## Cómo lo hice

1. Descargué los datos de Google Play Console y AdMob.
2. Los limpié en Excel: cambié textos a fechas y números, quité los días sin usuarios y anoté cada cambio en la hoja `02_Limpieza_Log`.
3. Hice tablas resumen con fórmulas sencillas (BUSCARV, SUMAR.SI.CONJUNTO) y un dashboard con 4 números clave y 3 gráficas.
4. Revisé los datos limpios en Python (pandas y matplotlib) en el notebook.

## Primeros hallazgos

- **Los usuarios crecen:** de 38 (5 de agosto) a 3,550 (7 de diciembre).
- **India es el país #1** con 939 usuarios, seguido de Brasil (499) y México (424).
- **Los ingresos bajaron mucho:** USD 5.22 en septiembre y USD 0.37 en noviembre, aunque hay más usuarios.

Más detalle en [reports/hallazgos_iniciales.md](reports/hallazgos_iniciales.md).

## Siguientes pasos

- Arreglar el anuncio que AdMob restringió y revisar si suben los ingresos.
- Ver cuántos usuarios instalan y cuántos desinstalan la app cada mes.
- Traducir la página de la app en Google Play al inglés y al portugués.

## Cómo abrirlo

- **Excel:** descarga `reports/Analisis_Pulgadas_y_Milimetros.xlsx` y empieza por la hoja `00_README`.
- **Notebook:** ábrelo directo en GitHub para ver los resultados, o en Jupyter o Google Colab para correrlo (necesita `pandas` y `matplotlib`, ver `requirements.txt`).

## Herramientas

Excel · Python (pandas, matplotlib) · Jupyter Notebook · Git y GitHub

## Autor

Cristian Jair Martínez Flores · [Portafolio](https://cristian112233.github.io/) · cristianjair01@gmail.com
