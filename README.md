# Gasto de capital en salud en Argentina

**Análisis descriptivo con datos del Banco Mundial · Excel, SQL y R**

Proyecto realizado por **Andrés Lottersberger y Estanislao Molinas** para comparar el gasto de capital en salud de Argentina en **2019 y 2021**, expresado como porcentaje del PBI.

El trabajo documenta la depuración de datos en Excel, su consulta en MySQL y la visualización en R.

## Resultado principal

![Comparación del gasto de capital en salud en Argentina en 2019 y 2021](output/grafico_final.jpeg)

| Año | Gasto de capital en salud (% del PBI) |
| --- | ---: |
| 2019 | 0,5440 % |
| 2021 | 0,3165 % |

**Variación:** aproximadamente **−0,2275 puntos porcentuales** entre ambos años. Valores redondeados de la [tabla final](https://github.com/andreslottersberger/gasto-capital-salud-argentina/blob/main/data:final/argentina_2019_2021_tabla_final.csv).

La participación del gasto de capital en salud en el PBI fue menor en 2021. La comparación de dos años es descriptiva: no permite atribuir el cambio a la pandemia ni determinar por sí sola la evolución del gasto nominal o real.

## Pregunta y alcance

¿Cómo varió el gasto de capital en salud de Argentina, como porcentaje del PBI, entre 2019 y 2021?

Se eligieron un año previo a la pandemia de COVID-19 y un año posterior a su inicio. El objetivo adicional es mostrar un flujo de trabajo de análisis de datos con herramientas complementarias.

## Fuente e indicador

- **Fuente:** [Health Nutrition and Population Statistics — Banco Mundial](https://datacatalog.worldbank.org/search/dataset/0037652/health-nutrition-and-population-statistics).
- **Indicador:** `Capital health expenditure (% of GDP)`.
- **Unidad:** porcentaje del PBI. Es una proporción, no un importe expresado en moneda.
- **Recorte del trabajo original:** 2015–2025, con disponibilidad observada hasta 2022.
- **Comparación final:** 2019 y 2021.

El indicador corresponde a inversión en capital del sistema de salud; no equivale al gasto total en salud.

## Proceso de trabajo

| Etapa | Herramienta | Trabajo realizado |
| --- | --- | --- |
| Depuración | Excel | Filtrado de Argentina, recorte temporal y tratamiento de valores faltantes. |
| Transformación y consulta | MySQL y DBeaver | Selección del indicador y unión de los registros de 2019 y 2021. |
| Visualización | R y RStudio | Transformación de la tabla y gráfico de barras con `dplyr`, `tidyr` y `ggplot2`. |

### Consulta SQL

La consulta del proyecto utiliza una tabla `argentina` con las columnas `variable`, `anio` y `valor`:

```sql
SELECT
  a.variable,
  a.valor AS valor_2019,
  b.valor AS valor_2021
FROM argentina a
JOIN argentina b
  ON a.variable = b.variable
WHERE a.anio = 2019
  AND b.anio = 2021
  AND a.variable = 'Capital health expenditure (% of GDP)';
```

[Consultar el archivo SQL](sql/query_tabla_final.sql).

## Cómo explorar y reproducir el gráfico

1. Revisá la [tabla depurada](https://github.com/andreslottersberger/gasto-capital-salud-argentina/blob/main/data:processed/argentina_2015_2022_depurado.csv) y la [tabla final](https://github.com/andreslottersberger/gasto-capital-salud-argentina/blob/main/data:final/argentina_2019_2021_tabla_final.csv).
2. En R o RStudio, instalá las dependencias si todavía no las tenés:
   ```r
   install.packages(c("dplyr", "tidyr", "ggplot2"))
   ```
3. Ejecutá [r/grafico_barras_2019_2021.R](r/grafico_barras_2019_2021.R).
4. Cuando se abra el selector de archivos, elegí `argentina_2019_2021_tabla_final.csv`.

El script muestra el gráfico en la sesión de R; la imagen incluida en el repositorio está en `output/`.

## Archivos del repositorio

| Ruta | Contenido |
| --- | --- |
| [data:processed/](https://github.com/andreslottersberger/gasto-capital-salud-argentina/tree/main/data:processed) | Datos depurados de Argentina. |
| [data:final/](https://github.com/andreslottersberger/gasto-capital-salud-argentina/tree/main/data:final) | Tabla con los valores usados en la comparación. |
| [sql/](sql/) | Consulta para obtener la tabla final. |
| [r/](r/) | Script de transformación y visualización. |
| [output/](output/) | Gráfico final en formato JPEG. |

Las carpetas de datos conservan los nombres existentes en el repositorio, incluidos los dos puntos.

## Límites del ejercicio

El análisis utiliza una extracción de datos concreta; no constituye una actualización automática del indicador. El porcentaje puede cambiar por movimientos del gasto, del PBI o de ambos. Para evaluar tendencias, causas o resultados sanitarios harían falta más años e indicadores.

El repositorio conserva datos procesados, la tabla final, la consulta y el script. El archivo original de descarga y los pasos manuales de Excel no están incorporados, por lo que la reproducción completa desde la fuente requiere reconstruir esa etapa.

## Autoría

Proyecto conjunto con fines educativos y demostrativos.

- [Andrés Lottersberger — LinkedIn](https://www.linkedin.com/in/andreslottersberger/)
- [Estanislao Molinas — LinkedIn](https://www.linkedin.com/in/estanislao-molinas-4057ba1b8/)
