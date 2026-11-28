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