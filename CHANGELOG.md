### Historial de cambios

Este archivo resume las entregas publicadas del proyecto. Las versiones semánticas se verificaron contra los tags existentes en GitHub.

## [3.0.0] - 2026-12-08

### Agregado

- Pipeline de CircleCI para validar Compose, construir la aplicación y ejecutar la prueba Python–Redis.
- Comparación de Jenkins, GitHub Actions y CircleCI con mediciones sobre el mismo commit `e185a39`.
- Evidencias del uso de CircleCI, de las pruebas de integración y del fallo controlado/corrección en GitHub Actions.
- Registro de incidentes reales, soluciones, medidas preventivas y límites de evidencia histórica.
- Responsabilidad y opinión individual de Adriana del Pilar Salgado Pérez.
- Enlace OneDrive al video de sustentación en el documento final.

### Verificación

- Tag `v3.0.0`: `9b16df1433eebdf2f8b5645737a3257930865235`.
- Jenkins: 18 s; GitHub Actions: 25 s; CircleCI: 23 s para la medición sobre `e185a39`.

## [2.0.0] - 2026-11-24

### Agregado

- Pipeline de Jenkins conectado al repositorio y ejecutado en un agente Windows con Docker.
- Construcción de la imagen Python, prueba de integración Python–Redis y limpieza de recursos temporales.
- Evidencias de configuración, historial y ejecución satisfactoria de Jenkins.

### Verificación

- Tag `v2.0.0`: `bd952f2853ff8f8d76a9d70a16b6609c4d67ef54`.

## [1.0.0] - 2026-11-23

### Agregado

- Aplicación Python y Redis orquestados con Docker Compose, red propia y volumen persistente.
- Variables de entorno, autenticación de Redis, comprobación de salud, `.dockerignore` y `.env.example`.
- Flujo inicial de GitHub Actions para validar Compose y construir la imagen Python.

### Verificación

- Tag `v1.0.0`: `a74c962d3e0f8242abc12d28c6ae88a5e5683145`.

