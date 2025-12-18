# Cloud Run

Este directorio contiene el código del servicio desplegado en
Cloud Run para la recepción de eventos vía HTTP.

El servicio recibe datos en formato JSON y los publica en un
tópico de Pub/Sub para su posterior procesamiento.

## Función del servicio

- Recibir eventos desde clientes externos
- Validar el contenido básico del request
- Publicar mensajes en Pub/Sub

Este componente corresponde a la capa de ingestión en tiempo real
del proyecto.
