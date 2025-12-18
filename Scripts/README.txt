# Orquestación de Jobs Batch – Dataflow

Este directorio contiene scripts de automatización utilizados para
la ejecución batch de pipelines de procesamiento de datos en
Google Cloud Dataflow.

## Descripción

El script `run_dataflow_jobs.sh` permite ejecutar de forma automatizada
el pipeline batch de Dataflow para el procesamiento histórico de datos,
dividiendo la carga por año y mes.

La ejecución se realiza para el período comprendido entre los años
2022 y 2024, generando logs individuales por cada job ejecutado.

## Funcionalidad principal

- Ejecución mensual de pipelines batch (año / mes)
- Automatización del reprocesamiento histórico
- Generación de logs por ejecución
- Registro centralizado de ejecuciones exitosas
- Manejo básico de errores

## Flujo de ejecución

1. Itera por los años definidos (2022–2024)
2. Itera por los 12 meses del año
3. Ejecuta el pipeline de Dataflow con parámetros de año y mes
4. Guarda la salida estándar y errores en archivos de log
5. Registra los jobs ejecutados correctamente

## Requisitos

- Python 3
- Apache Beam
- Acceso configurado a Google Cloud Platform
- Permisos para ejecutar jobs de Dataflow

## Uso

```bash
chmod +x run_dataflow_jobs.sh
./run_dataflow_jobs.sh
