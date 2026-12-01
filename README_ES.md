# Sweet Lift Taxi — Predicción de demanda de taxis por hora

**Proyecto académico de TripleTen (2026).** El objetivo es pronosticar cuántos pedidos de taxi habrá durante la próxima hora para apoyar la planificación de conductores.

## Resultados

| Indicador | Resultado |
| --- | ---: |
| Registros de 10 minutos | 26,496 |
| Observaciones por hora | 4,416 |
| Periodo | Marzo–agosto de 2018 |
| Modelo seleccionado | Random Forest (140 árboles, profundidad 18) |
| **RECM en prueba** | **41.952 pedidos/hora** |
| RECM del pronóstico ingenuo | 58.856 pedidos/hora |
| Reducción del error frente a referencia | 28.7 % |
| Meta del curso | RECM no mayor que 48 |

## Trabajo realizado

- Preparación de fechas y remuestreo por hora de los pedidos.
- Análisis de tendencia, horarios y estacionalidad.
- Creación de características temporales, rezagos y media móvil desplazada.
- División cronológica, validación de modelos y evaluación final independiente.
- Interpretación de los picos de demanda donde el modelo todavía se equivoca.

## Limitaciones

El modelo subestima algunos picos importantes. La evaluación corresponde a predicción a un paso con datos históricos; no demuestra un sistema de producción. Los resultados se recuperan del notebook original, no se han vuelto a calcular aquí.

## Archivos y datos

El análisis completo está en `notebooks/sweet_lift_taxi_forecasting.ipynb` y las imágenes en `assets/`. **El CSV original no se publica**. Si cuentas con permiso para utilizarlo, colócalo como `data/taxi.csv` y sigue las instrucciones del README en inglés. La copia pública se ha preparado retirando comentarios privados del revisor.
