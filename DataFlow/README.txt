# Dataflow

En este directorio se encuentra el pipeline batch desarrollado
con Apache Beam y ejecutado en Cloud Dataflow.

El pipeline procesa archivos Parquet almacenados en Google Cloud
Storage y carga los datos en BigQuery para su análisis posterior.

## Consideraciones

El pipeline está diseñado para ejecutarse de forma mensual,
recibiendo como parámetros el año y el mes a procesar.
