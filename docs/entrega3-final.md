# Entrega final y sustentación

## Criterios de la entrega

Este documento consolida el estado conocido del proyecto para preparar la Entrega 3 y su sustentación. No se presentan como logrados los resultados que aún requieren conexión de una cuenta o evidencia propia.

| Criterio | Estado con la información disponible | Acción para cerrar |
|---|---|---|
| Aplicación Python y Redis integrados con Jenkins y disparo automático | Jenkins ya ejecutó la prueba real Python–Redis. Se añadió sondeo SCM cada dos minutos al Jenkinsfile local. | Publicar el cambio y volver a ejecutar el job; esperar hasta dos minutos después de un commit y guardar captura del build automático. |
| Primer CI en la nube, build, prueba, historial, fallo y corrección | GitHub Actions ya tenía ejecuciones exitosas, pero el workflow previo construía sin hacer la prueba Redis. Se amplió para ejecutar la prueba y limpiar recursos. | Publicar, capturar una ejecución nueva y documentar un fallo real con su corrección. No provocar ni reportar fallos simulados. |
| Segundo CI en la nube | Se preparó CircleCI como alternativa a Codeship, cuya disponibilidad fue descartada en las recomendaciones del profesor. | Crear/conectar la cuenta a GitHub y habilitar el proyecto; guardar configuración y build real. |
| Comparación de Jenkins, GitHub Actions y CircleCI | Hay evidencia histórica de una ejecución de Jenkins de 1 min 3 s y de GitHub Actions de 19 s, pero esas ejecuciones no corrían exactamente la misma prueba. CircleCI aún no tiene tiempo medido. | Medir cada pipeline tras ejecutar el mismo flujo; agregar duración, configuración, costo visible del plan y limitaciones. |
| CHANGELOG y tags semánticos | Se creó CHANGELOG con versiones propuestas 1.0.0, 2.0.0 y 3.0.0. Los tags todavía se deben confirmar/crear en GitHub. | Verificar los commits exactos de cada entrega y crear los tags tras publicar el commit final. |
| Cinco problemas reales | Se reconstruyeron cinco incidentes que aparecieron durante la instalación y operación. | Reunir una captura real de cada error y de su solución en `docs/evidencias/`. |
| Responsabilidades y opiniones | El historial y la portada disponible muestran a Adriana del Pilar Salgado Pérez como integrante identificado. | Confirmar si hubo más integrantes y agregar la opinión personal de cada uno. |
| Documento consolidado | Este material lista los capítulos requeridos; el documento final debe actualizarse con resultados de CircleCI, capturas, comparación y referencias. | Incorporar los datos faltantes al Word/PDF final. |
| Video de máximo cinco minutos | Aún no se ha proporcionado un enlace de video. | Grabar el flujo completo después de conectar CircleCI y pegar el enlace accesible para el docente. |

## Flujo integrado

```mermaid
flowchart LR
    Dev[Integrante cambia código y publica commit] --> GH[GitHub main]
    GH -->|webhook/SCM polling| J[Jenkins Windows local]
    GH -->|push y pull request| GA[GitHub Actions cloud]
    GH -->|push y pull request al conectar el proyecto| CC[CircleCI cloud]
    J --> Build1[Validar Compose y construir Python]
    GA --> Build2[Validar Compose y construir Python]
    CC --> Build3[Validar Compose y construir Python]
    Build1 --> Redis1[Redis + prueba SET/GET]
    Build2 --> Redis2[Redis + prueba SET/GET]
    Build3 --> Redis3[Redis + prueba SET/GET]
    Redis1 --> Clean1[Limpiar recursos de la ejecución]
    Redis2 --> Clean2[Limpiar recursos de la ejecución]
    Redis3 --> Clean3[Limpiar recursos de la ejecución]
```

El equipo Windows no recibe tráfico entrante desde GitHub. Por eso Jenkins usa sondeo SCM (polling). GitHub Actions y CircleCI ejecutan en sus agentes Linux administrados por las plataformas y no necesitan acceso al equipo local.

## Enlaces del proyecto

- Repositorio: https://github.com/Adriana5555974/Entrega1-IntegracionContinua
- GitHub Actions: https://github.com/Adriana5555974/Entrega1-IntegracionContinua/actions
- CircleCI: pendiente de conectar el repositorio y copiar la URL del proyecto.
- Jenkins local: http://localhost:8080/job/Entrega2-Jenkins/ (disponible solo en el equipo donde corre Jenkins; mostrar capturas en el documento y el video).

## Servicios de CI y comparación

| Servicio | Ejecutor y configuración | Duración observada | Costo para este trabajo | Estado |
|---|---|---:|---|---|
| Jenkins | Agente Windows local, Docker Desktop y Jenkinsfile. | 18 s (ejecución #8, commit `e185a39`). | Sin costo de licencia reportado; usa el equipo y su consumo eléctrico. | Exitosa; activada al detectar un cambio en el repositorio. |
| GitHub Actions | Agente Linux administrado; `.github/workflows/ci.yml`. | 25 s (ejecución #17, commit `e185a39`). | Pendiente de registrar según el plan y uso de la cuenta. | Exitosa. |
| CircleCI | Agente Linux; `.circleci/config.yml`. | 23 s (ejecución #9, commit `e185a39`). | Plan Gratis; periodo mostrado: 77 de 30.000 créditos usados, 29.923 restantes (4 min). | Exitosa. |

![Uso de créditos de CircleCI en el periodo mostrado](circleci-plan-usage.png)

![Plan Gratis de CircleCI y créditos disponibles](circleci-plan-free.png)

Las tres plataformas ejecutaron el mismo commit (`e185a39`) y la prueba de integración con Redis. En esta medición, Jenkins tardó 18 s, CircleCI 23 s y GitHub Actions 25 s. Es una sola ejecución por plataforma; los tiempos pueden variar según la carga del agente.

![Ejecución #8 de Jenkins sobre el commit e185a39, finalizada en 18 segundos](jenkins-medicion-e185a39.png)

## Historial de cambios

El `CHANGELOG.md` resume las entregas por versiones propuestas. La evidencia final debe mostrar los tags `v1.0.0`, `v2.0.0` y `v3.0.0` en GitHub y enlazarlos a los commits correctos. Confirmar el historial real en **GitHub → Código → Historial** antes de asignar cada tag.

## Problemas reales y soluciones

La tabla detallada de los cinco incidentes está en [problemas-y-soluciones.md](problemas-y-soluciones.md). Las evidencias disponibles se enlazan aquí. Las capturas que no se conservaron se indican como pendientes; no se sustituyen por imágenes de otros errores.

| Caso | Evidencia disponible |
|---|---|
| Agente de Jenkins fuera de línea y reconexión | [Consola de la ejecución #2: agente fuera de línea](evidencias-incidentes/01-agente-fuera-de-linea.png) · [Registro del nodo: agente conectado](evidencias-incidentes/01-agente-conectado.png) |
| Error de PowerShell con `&` | Pendiente: no se encontró la captura original del error. |
| Java 17 y `JAVA_HOME` | Pendiente: no se encontraron las capturas originales de las versiones. |
| Git ejecutado fuera del repositorio | Pendiente: no se encontró la captura original del error y la corrección. |
| Error de `pathspec` al agregar capturas | Pendiente: no se encontró la captura original del error. |
| Fallo controlado de GitHub Actions y corrección | [Ejecución fallida](evidencias-incidentes/github-actions-fallo-run.png) · [Detalle del error](evidencias-incidentes/github-actions-fallo-log.png) · [Ejecución corregida](evidencias-incidentes/github-actions-correccion-run.png) |

La captura de [detección automática de cambios en Jenkins](evidencias-incidentes/jenkins-deteccion-cambios.png) documenta el disparo de una ejecución, no un error.

## Responsabilidades y opiniones

### Responsabilidades

| Integrante | Responsabilidades realizadas |
|---|---|
| Adriana del Pilar Salgado Pérez | Configuré y ejecuté los flujos de integración continua con GitHub Actions, CircleCI y Jenkins. Preparé las pruebas de integración con Redis y Docker, revisé los registros de ejecuciones exitosas y fallidas, corregí errores del pipeline y reuní la documentación y las evidencias del proyecto. |

### Opinión personal

La práctica permitió comparar tres servicios de integración continua con el mismo proyecto. GitHub Actions se integra directamente con el repositorio; CircleCI ofrece una ejecución alojada en la nube; Jenkins permite configurar un agente local y controlar su entorno, aunque requiere más preparación. Las tres plataformas completaron la prueba con Redis. Los tiempos registrados sirven como referencia de estas ejecuciones y pueden variar según el agente y la carga del servicio.

La evidencia disponible identifica a Adriana del Pilar Salgado Pérez como integrante. El historial de commits permite verificar su participación en el repositorio. Si solo participa una integrante, documentar su responsabilidad en la aplicación, contenedores, pipelines, pruebas, documentación y sustentación.

La opinión sobre las herramientas debe ser personal. Completar con una reflexión propia y concreta: facilidad de configuración, visibilidad de errores, diferencias entre agente local y agentes cloud, límites de costo, y cuál elegiría para el proyecto y por qué. No se atribuyen opiniones a integrantes sin su validación.

## Plan de sustentación en video, máximo cinco minutos

1. **0:00–0:30 — Contexto:** presentar el repositorio y el propósito del sistema Python–Redis.
2. **0:30–1:10 — Docker:** mostrar `docker-compose.yml`, la red, el volumen y la prueba de escritura/lectura.
3. **1:10–2:00 — Jenkins:** realizar un cambio pequeño de texto en `app.py`, publicarlo y mostrar cómo SCM polling detecta el cambio, el build y la consola.
4. **2:00–3:10 — CI en la nube:** mostrar GitHub Actions y CircleCI ejecutando el mismo build/prueba y sus resultados.
5. **3:10–4:10 — Fallo y corrección:** mostrar el fallo real documentado y el commit que lo corrige; explicar causa y prevención.
6. **4:10–5:00 — Comparación y cierre:** mencionar tiempos medidos, límites/costo, versiones y una conclusión personal.

Pegar aquí el enlace final del video: **Pendiente**. Usar YouTube no listado o OneDrive con acceso para el docente y comprobar el enlace en una ventana privada antes de entregar.

## Evidencias reunidas y pendientes

### Prueba de integración en GitHub Actions

La ejecución automática del commit `c12b6a3` finalizó correctamente. El trabajo tardó 23 segundos y la prueba de integración con Redis, 6 segundos. Redis quedó saludable y la aplicación escribió y leyó el mismo mensaje.

![GitHub Actions muestra la escritura y lectura del dato en Redis](github-actions-redis-test.png)

### Ejecución de CircleCI

CircleCI completó correctamente el flujo del commit `3f02e5d` en 21 segundos. El paso de prueba con Redis tardó 6 segundos y mostró la escritura y lectura del mismo mensaje.

![Ejecución exitosa del pipeline de CircleCI](circleci-build-success.png)

![Registros de escritura y lectura con Redis en CircleCI](circleci-redis-test.png)

### Disparo automático de CircleCI

El push del commit `86b07fc` inició automáticamente la ejecución #3 de CircleCI. El pipeline terminó exitosamente en 40 segundos.

![CircleCI muestra la ejecución automática del commit 86b07fc](circleci-push-trigger.png)

### Fallo y corrección en GitHub Actions

En la rama temporal `demo-fallo-ci`, el commit `8b58f0e` falló porque solicitaba el servicio inexistente `servicio-inexistente`. Se corrigió la configuración para volver a construir `python-app`; el commit `a5bbedd` terminó exitosamente en 24 segundos.

![Ejecución fallida en la rama demo-fallo-ci](github-actions-fallo-run.png)

![Registro que muestra el servicio inexistente](github-actions-fallo-log.png)

![Ejecución exitosa después de corregir el pipeline](github-actions-correccion-run.png)

### Evidencias pendientes

- Captura de un commit reciente que dispare automáticamente Jenkins.
- - Confirmar que CircleCI también se ejecute automáticamente al hacer un push. La primera ejecución se activó mediante API.
- Un fallo real de una plataforma cloud y la ejecución posterior exitosa tras corregirlo.
- Duraciones de Jenkins, GitHub Actions y CircleCI usando la misma configuración y prueba.
- Captura del plan y costo de CircleCI en la cuenta utilizada.
- Capturas de los cinco incidentes y sus correcciones.
- Página de GitHub con los tags semánticos y los commits asociados.
- Enlace al video final.

## Cómo registrar un fallo y su corrección en GitHub Actions

Cuando CircleCI ya esté conectado y la integración aprobada para la rama, crear una rama temporal `demo-fallo-ci` para no dañar `main`. Cambiar solo en esa rama la etapa de construcción para pedir temporalmente un servicio Compose inexistente, publicar el commit y guardar el run fallido real de GitHub Actions. Luego corregir esa línea para volver a construir `python-app`, publicar un segundo commit en la misma rama y guardar el run exitoso. No mantener el error intencional en `main`; borrar la rama de demostración después de capturar ambas ejecuciones si ya no se necesita. Registrar commit, fecha, duración, mensaje de error y enlace a ambos runs en el informe.

### Ejecución automática de Jenkins

La ejecución #5 detectó cambios en el repositorio, obtuvo el commit de la fusión y terminó correctamente.

![Jenkins detecta cambios en el repositorio](jenkins-auto-inicio.png)

![Jenkins obtiene el commit de main](jenkins-auto-checkout.png)

![Ejecución de Jenkins finalizada con éxito](jenkins-auto-exito.png)

## Video de sustentación

[Ver video de sustentación](https://poligran-my.sharepoint.com/:v:/r/personal/adesalgado_poligran_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fadesalgado_poligran_edu_co%2FDocuments%2FVIDEO_ENTREGA_FINAL_INTEGRACION_CONTINUA.mp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&share=cQpnYkAyHeTZR59oCxOjQh46EgUDFxmDh9kW5vklJNOc0Z1B1w)

## Referencias

- CircleCI. (s. f.). *Installing and using Docker Compose*. https://circleci.com/docs/guides/execution-managed/docker-compose/
- CircleCI. (s. f.). *Sign up and try CircleCI*. https://circleci.com/docs/guides/getting-started/first-steps/
- CircleCI. (s. f.). *CircleCI plans overview*. https://circleci.com/docs/guides/plans-pricing/plan-free/
- GitHub. (s. f.). *Billing and usage for GitHub Actions*. https://docs.github.com/en/actions/concepts/billing-and-usage
- Jenkins. (s. f.). *Pipeline syntax*. https://www.jenkins.io/doc/book/pipeline/syntax/
- Jenkins. (s. f.). *Getting started with Pipeline*. https://www.jenkins.io/doc/book/pipeline/getting-started/
- Repositorio del proyecto. (2026). *Entrega1-IntegracionContinua*. https://github.com/Adriana5555974/Entrega1-IntegracionContinua
