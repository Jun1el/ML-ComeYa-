# ComeYa! — Machine Learning para demanda y descuentos

Este proyecto contiene un notebook de Google Colab que utiliza el dataset externo **Retail Sales Forecasting Data** como histórico inicial para explorar una futura Fase 2 de ComeYa!: predicción de demanda, análisis de promociones y recomendación de descuentos.

El análisis es una prueba de concepto académica. Cuando ComeYa! disponga de suficiente información propia, el histórico externo deberá reemplazarse por datos de `products`, `orders` y `order_items`.

## Notebook

El análisis completo está en:

- `ComeYa_ML_Demand_Discounts_Colab.ipynb`

El notebook está preparado para Google Colab, monta Google Drive y espera los CSV de Kaggle en:

```text
MyDrive/comeya_dataset/
```

Los resultados se guardan en:

```text
MyDrive/comeya_outputs/
```

## Archivos generados

### `comeya_model_metrics.csv`

Compara el promedio histórico usado como baseline con el modelo `HistGradientBoostingRegressor`.

Las métricas se interpretan así:

- **MAE:** error absoluto medio en unidades vendidas. Menor es mejor.
- **RMSE:** penaliza con mayor fuerza los errores grandes. Menor es mejor.
- **MAPE:** error porcentual medio en observaciones cuya cantidad real no es cero. Menor es mejor.
- **R²:** proporción de variabilidad explicada. Un valor cercano a 1 es mejor; un valor negativo indica que el modelo es peor que una predicción media simple.

El modelo aporta valor si mejora de forma consistente al baseline, especialmente en MAE y RMSE sobre las fechas recientes.

### `comeya_discount_recommendations.csv`

Contiene una recomendación por combinación reciente de producto y tienda:

- demanda predicha;
- descuento recomendado;
- precio recomendado;
- vencimiento simulado;
- explicación de la regla aplicada.

`business_rule_reason` permite mostrar una explicación legible en la futura interfaz de ComeYa!.

### `comeya_category_analysis.csv`

Resume el comportamiento por departamento o categoría. `observed_discount_uplift` compara la cantidad media vendida con y sin descuento.

Esta diferencia representa una **asociación descriptiva**, no demuestra que el descuento haya causado el incremento de ventas.

### `comeya_store_analysis.csv`

Resume volumen, ingresos, demanda media y descuentos por tienda. Puede utilizarse para identificar qué tipos de comercios o ubicaciones presentan mayor actividad.

### `comeya_ml_dataset.csv`

Es el dataset final de modelado por fecha, producto y tienda. Incluye precios, promociones, calendario, promedios móviles, categorías y vencimiento simulado.

Este archivo puede ser grande y no es necesario para revisar las conclusiones principales.

### `comeya_discount_recommendations.xlsx`

Versión consolidada para revisión manual. Incluye las hojas:

- `recommendations`
- `model_metrics`
- `category_analysis`
- `store_analysis`

### `trained_demand_model.joblib` y `feature_columns.json`

El archivo `.joblib` contiene el pipeline entrenado. El JSON documenta las variables, sus grupos y la configuración necesaria para preparar futuras predicciones.

### `comeya_web_dashboard.json`

Archivo ligero pensado para el frontend de ComeYa!. Contiene KPIs, métricas, ventas mensuales, ventas por día, productos y categorías principales, relaciones de descuento, distribuciones de recomendaciones y una muestra de 50 casos prioritarios.

Las colecciones del JSON pueden conectarse directamente a gráficas de barras o líneas en Next.js sin cargar el CSV completo de recomendaciones.

### `comeya_results_summary.md`

Resumen pequeño con las métricas y hallazgos principales. Es el archivo recomendado para compartir rápidamente o incorporar al informe.

## Resultados obtenidos

### Alcance del procesamiento

La ejecución final produjo un dataset analítico con:

- **7,423,481** observaciones por fecha, producto y tienda;
- **28,167** productos;
- **4** tiendas;
- corte temporal de evaluación en **2024-04-27**;
- **200,000** observaciones recientes utilizadas para evaluar los modelos;
- **58,000** recomendaciones finales por producto y tienda.

### Rendimiento del modelo

| Modelo | MAE | RMSE | MAPE | R² |
|---|---:|---:|---:|---:|
| Promedio histórico (baseline) | 3.3965 | 36.0771 | 94.37% | 0.2682 |
| HistGradientBoostingRegressor | **2.6780** | **33.6964** | **73.23%** | **0.3616** |

Frente al baseline, el modelo principal redujo:

- el MAE en aproximadamente **21.2%**;
- el RMSE en aproximadamente **6.6%**;
- el MAPE en aproximadamente **22.4%**;
- y aumentó R² en **0.0934** puntos.

La mejora demuestra que las variables históricas aportan señal predictiva. Sin embargo, el MAPE de 73.23%, el RMSE elevado y el R² de 0.3616 indican que el modelo conserva errores importantes, especialmente en observaciones de demanda alta. Debe presentarse como una prueba de concepto con capacidad predictiva moderada, no como un modelo listo para producción.

### Comportamiento de ventas

- La tienda **1** concentró aproximadamente 23.07 millones de unidades, alrededor del **55%** del volumen total de las cuatro tiendas.
- El mayor volumen mensual observado correspondió a **mayo de 2024**, con aproximadamente 2.46 millones de unidades.
- El viernes fue el día con mayor volumen acumulado, con aproximadamente **7.21 millones** de unidades; el domingo presentó el menor, con aproximadamente **5.30 millones**.
- Entre las categorías con mayor volumen aparecen `ХЛЕБ` (pan), `ФРУКТЫ` (frutas) y `ОВОЩИ` (verduras). Los nombres se conservan en ruso porque proceden del catálogo original.
- La cantidad media fue 5.96 en observaciones asociadas a promoción y 5.57 sin promoción. Esta diferencia es descriptiva y no controla estacionalidad, disponibilidad ni selección de productos.

### Descuentos y categorías

La categoría `ПИРОЖНЫЕ` —pasteles o productos de pastelería— presentó la mayor diferencia descriptiva entre ventas con y sin descuento: 18.35 frente a 4.54 unidades medias.

Este resultado debe interpretarse con especial cautela: solamente **122** observaciones del dataset final quedaron asociadas a un porcentaje de descuento mayor que cero, mientras más de **7.42 millones** quedaron en el grupo sin descuento. La unión exige coincidencia exacta entre fecha, producto y tienda, por lo que el análisis promocional tiene una cobertura muy pequeña y no permite concluir causalidad ni generalizar el incremento observado.

### Recomendaciones generadas

Las 58,000 recomendaciones quedaron distribuidas de la siguiente manera:

| Descuento recomendado | Recomendaciones |
|---:|---:|
| 20% | 12,747 |
| 25% | 13,779 |
| 30% | 12,738 |
| 35% | 5,892 |
| 40% | 12,844 |

Los grupos de demanda baja, media y alta contienen cerca de un tercio de las recomendaciones cada uno porque se definieron mediante los percentiles 33 y 67 de la demanda predicha. El descuento medio recomendado fue aproximadamente 34.37% para demanda baja, 31.15% para demanda media y 22.44% para demanda alta.

Estas recomendaciones combinan predicción y reglas de negocio. El vencimiento y el piso de precio son simulados; por tanto, no deben ejecutarse automáticamente ni interpretarse como optimización real de margen.

### Conclusión ejecutiva

El experimento respalda técnicamente la viabilidad de una Fase 2 para ComeYa!: el modelo supera al promedio histórico y el pipeline puede transformar ventas, precios y promociones en recomendaciones explicables. El principal valor actual es demostrar la arquitectura analítica. Para avanzar a producción se necesitan datos propios de ventas, días sin venta, inventario, vencimiento, costo y margen, además de una validación temporal sobre comercios reales.

## Cómo revisar los resultados

1. Confirmar en `comeya_model_metrics.csv` si el modelo supera al baseline.
2. Revisar en `comeya_category_analysis.csv` las categorías con mayor respuesta observada a descuentos.
3. Identificar en `comeya_store_analysis.csv` las tiendas con mayor volumen y demanda media.
4. Revisar una muestra de `comeya_discount_recommendations.csv`, especialmente los descuentos altos y los casos donde se aplicó el piso de precio.
5. Verificar que los precios recomendados sean positivos y los descuentos permanezcan entre 10% y 70%.

## Cómo compartir los resultados para elaborar el informe

La opción más ligera es adjuntar en el chat:

```text
comeya_web_dashboard.json
comeya_results_summary.md
```

Estos dos archivos permiten revisar métricas, agregados y ejemplos prioritarios sin transferir el Excel de recomendaciones.

No es necesario compartir:

- los CSV originales de Kaggle;
- `comeya_ml_dataset.csv`;
- `trained_demand_model.joblib`.

Los resultados reales de la ejecución compartida ya se encuentran documentados en este README.

## Limitaciones

- El dataset externo no representa todavía a los usuarios o comercios reales de ComeYa!.
- La ausencia de una venta no se interpreta automáticamente como demanda cero.
- `simulated_days_until_expiry` no es una fecha de vencimiento observada.
- El piso de precio no garantiza margen, porque no existen costos unitarios en el dataset.
- Las relaciones entre promoción, descuento y demanda no deben presentarse como efectos causales.
- Solo 122 observaciones del dataset final presentaron un descuento mayor que cero; el análisis de respuesta promocional tiene cobertura limitada.
- Los niveles de demanda baja, media y alta se definieron por percentiles y generan grupos de tamaño similar por diseño.
- La licencia CC BY-NC-SA 4.0 del dataset debe revisarse antes de cualquier uso comercial.

## Aplicación futura en ComeYa!

Cuando exista historial propio, el mismo enfoque puede adaptarse para:

- anticipar demanda por producto y comercio;
- priorizar alimentos con riesgo de desperdicio;
- recomendar descuentos según stock, vencimiento y demanda;
- mostrar al comercio la explicación de cada recomendación;
- alimentar archivos o endpoints consumidos por el frontend y el backend de ComeYa!.
