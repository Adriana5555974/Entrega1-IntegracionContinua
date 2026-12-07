# Historial de cambios

Este archivo resume los cambios funcionales de las tres entregas. Los nombres de versión siguen versionado semántico. Los tags de GitHub deben crearse sobre los commits ya publicados que correspondan a cada entrega; no se afirma aquí que esos tags ya existan.

## [Sin publicar]

### Agregado

- Configuración de CircleCI para validar Docker Compose, construir Python y probar la escritura y lectura real en Redis.
- Disparo por sondeo cada dos minutos en el `Jenkinsfile` para detectar cambios en SCM cuando Jenkins no puede recibir webhooks desde Internet.
- Prueba funcional en GitHub Actions y limpieza de los recursos de Compose al terminar.
- Documento consolidado de la entrega final, una vez se complete la ejecución real de CircleCI y se añadan tiempos, capturas y enlace al video.

## [2.0.0] - 2026-11-24

### Agregado

- Pipeline de Jenkins conectado al repositorio y ejecutado en un agente Windows con Docker.
- Construcción de la imagen Python, prueba de integración Python–Redis y limpieza de recursos temporales.
- Evidencias de configuración, historial y ejecución satisfactoria de Jenkins.

## [1.0.0] - 2026-11-23

### Agregado

- Aplicación Python y Redis orquestados con Docker Compose, red propia y volumen persistente.
- Variables de entorno, autenticación de Redis, comprobación de salud, `.dockerignore` y `.env.example`.
- Flujo inicial de GitHub Actions para validar Compose y construir la imagen de Python.

## Convención de versiones

- `1.0.0`: primera entrega Docker y GitHub Actions.
- `2.0.0`: segunda entrega Jenkins.
- `3.0.0`: versión final, después de validar CircleCI, la automatización completa, la documentación, las evidencias y la sustentación.

Los tags `v1.0.0`, `v2.0.0` y `v3.0.0` quedan pendientes de verificar o crear en GitHub después de confirmar los hashes de los commits de cada entrega. No se asignarán tags a hashes no comprobados.
