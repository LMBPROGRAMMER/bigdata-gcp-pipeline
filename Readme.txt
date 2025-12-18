# Proyecto Big Data en Google Cloud

Este repositorio contiene un proyecto de procesamiento de datos
implementado sobre Google Cloud Platform, combinando procesamiento
batch y manejo de eventos en tiempo real.

El objetivo es mostrar una solución completa que cubra desde la
ingesta de datos hasta su preparación para análisis.

## Descripción general

Los datos históricos se procesan mediante pipelines batch ejecutados
en Cloud Dataflow. En paralelo, los eventos en tiempo real se reciben
a través de un servicio en Cloud Run y se publican en Pub/Sub para su
consumo posterior.

Los datos procesados se almacenan en BigQuery, donde se realiza la
limpieza final y se preparan las tablas para análisis y visualización.

## Tecnologías utilizadas

- Google Cloud Storage
- Cloud Run
- Pub/Sub
- Cloud Dataflow (Apache Beam)
- BigQuery
- SQL
- Bash

El dashboard construido en Looker Studio puede visualizarse en el
siguiente enlace:https://lookerstudio.google.com/reporting/25556e50-258b-49eb-abd4-7868bb9801fd

## Estructura del repositorio

Cada carpeta del repositorio corresponde a una parte específica
de la solución y está documentada de forma independiente.
