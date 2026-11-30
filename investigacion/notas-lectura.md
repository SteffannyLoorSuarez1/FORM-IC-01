# Notas de lectura

## 27 de noviembre de 2026

### Fuente 1 - Caso Zalando

#### Contexto del caso

- Zalando ya utilizaba microservicios como estándar arquitectónico.
- El equipo Returns necesitaba separar la lógica de devoluciones de una aplicación monolítica.
- Uno de los objetivos de la empresa era unificar la experiencia de los usuarios entre sus plataformas.

#### Problemas identificados

- En algunas partes del código antiguo no habían pruebas.
- Se tenía el riesgo de interpretar incorrectamente la lógica del monolito.
- No era posible detener la aplicación durante la migración.

#### Estrategia utilizada

- Utilizaron el patrón Parallel Run para ejecutar las dos implementaciones.
- El monolito seguía respondiendo al cliente mientras el nuevo microservicio procesaba la solicitud en segundo plano.
- Comparaban las respuestas para identificar diferencias antes de realizar el cambio definitivo.

### Fuente 2 - Ayas, Leitner y Hebig (2023)

#### Aspectos relevantes

- La investigación se basa en 19 entrevistas a profesionales de 16 empresas y 215 discusiones de Stack Overflow.
- Los autores identifican que la migración hacia microservicios es un proceso iterativo.
- La migración no implica únicamente cambios en el código sino que también cambios técnicos y organizacionales.
- La separación de servicios requiere planificación a corto y largo plazo.

#### Relación entre las fuentes

El caso de Zalando permite observar en la práctica el carácter iterativo de las migraciones estudiadas por Ayas y sus colaboradores. La empresa no sustituyó inmediatamente toda la funcionalidad, lo que utilizó fue una estrategia de verificación y transición gradual.

## 28 de noviembre de 2026

### Continuación del caso Zalando

- El monolito continuaba respondiendo al cliente durante la migración.
- El nuevo microservicio procesaba las solicitudes en segundo plano.
- Se comparaban los códigos HTTP, las cabeceras y el contenido de las respuestas.
- Utilizaron Prometheus y Grafana para monitorear las diferencias.
- Skipper permitió realizar el cambio de forma gradual por endpoints.
- Después de la migración eliminaron aproximadamente 700 líneas de código y 1300 líneas de pruebas del mecanismo de comparación.

### Dificultades del patrón Parallel Run

- Ejecutar las solicitudes dos veces podía incrementar la carga.
- No todas las respuestas podían compararse directamente.
- Era necesario tener cuidado con los datos personales.
- Repetir operaciones no idempotentes podía generar efectos secundarios.

### Fuente 3 - Su, Li y Taibi (2024)

#### Metodología

- Los autores realizaron una revisión multivocal de literatura.
- Seleccionaron 32 publicaciones: una académica y 31 de literatura gris.
- Analizaron casos en los que se decidió regresar de microservicios a una arquitectura monolítica.

#### Resultados

- Identificaron cuatro casos: Istio el servicio de monitoreo de Amazon Prime Video, Segment e InVision.
- El costo fue el problema más frecuente presente en los cuatro casos.
- También identificaron problemas de complejidad, escalabilidad, rendimiento y organización.
- La elección de la arquitectura depende de las necesidades del sistema y de las capacidades del equipo.

#### Limitaciones del estudio

- No se realizaron entrevistas ni encuestas a profesionales.
- Parte de la información procede de experiencias y opiniones publicadas en Internet.

#### Relación con el caso Zalando

El artículo sirve como contraste al caso de Zalando. Permite analizar las dificultades que pueden aparecer al trabajar con microservicios y considerar si la complejidad adicional realmente se justifica.

### Fuente 4 - Zalando: Key figures 2021

Datos del periodo comprendido entre el 1 de enero y el 31 de diciembre de 2021:

- Clientes activos: 48,5 millones.
- Pedidos: 252,2 millones.
- Visitas al sitio: 7461,3 millones.
- Empleados: 17 043.
- Incremento de pedidos respecto a 2020: 35,9 %.
- Incremento de clientes activos respecto a 2020: 25,3 %.

Observaciones:

- Las cifras permiten conocer la escala de operaciones de Zalando durante el año del caso estudiado.
- No representan exclusivamente el tráfico del servicio Returns.
- Parte de los datos de visitas se estimó mediante un método estadístico debido los cambios en la gestión del consentimiento relacionados con el GDPR.
## Notas de lectura - 29 de noviembre de 2026

### Rappi como ejemplo de microservicios

- Rappi comenzó con una aplicación monolítica.
- Posteriormente adoptó una arquitectura de microservicios.
- Los microservicios se organizaron por unidades de negocio y países.
- Utilizó Elasticsearch para el catálogo y las búsquedas.
- Compartir un mismo clúster entre varios microservicios provocaba problemas de rendimiento y podía afectar a otros servicios.
- Este caso permite reconocer que separar funcionalidades no garantiza por sí solo la independencia entre servicios.