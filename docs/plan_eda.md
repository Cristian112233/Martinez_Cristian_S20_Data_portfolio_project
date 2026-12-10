# Plan de exploración (EDA)

## Pregunta principal

¿La app Pulgadas y Milímetros está creciendo y está ganando más dinero con anuncios?

## Preguntas que voy a explorar

1. ¿Cuántos usuarios tiene la app y cómo cambian mes con mes?
2. ¿De qué países son los usuarios?
3. ¿Cuánto dinero dejan los anuncios cada mes?
4. ¿Los ingresos suben cuando suben los usuarios?

## Variables de interés

| Archivo | Variable | Qué significa |
|---|---|---|
| `usuarios_por_dia.csv` | Fecha | Día del dato |
| | Mes | Número del mes (8 = agosto … 12 = diciembre) |
| | Total | Usuarios con la app instalada ese día (todos los países) |
| | India, Brasil, México… | Usuarios con la app instalada en cada país |
| `ingresos_por_dia.csv` | Ingresos (USD) | Dinero estimado que ganó la app con anuncios ese día |
| | Impresiones | Veces que se mostró un anuncio |
| | Clics | Veces que alguien tocó un anuncio |

## Limpieza que hice

- Cambié las fechas y los números que venían como texto.
- Quité 53 días sin usuarios (antes de que la app tuviera usuarios).
- Ordené los datos de AdMob por fecha y les agregué el año.

El detalle está en la hoja `02_Limpieza_Log` del Excel (`reports/`).
