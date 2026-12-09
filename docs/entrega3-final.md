# Entrega final y sustentación

**Estudiante:** Adriana del Pilar Salgado Pérez (trabajo individual)  
**Docente:** John Olarte  
**Asignatura:** Integración Continua  
**Fecha:** 8 de diciembre de 2026

## Enlaces para revisión

- [Repositorio GitHub](https://github.com/Adriana5555974/Entrega1-IntegracionContinua)
- [Ejecuciones de GitHub Actions](https://github.com/Adriana5555974/Entrega1-IntegracionContinua/actions)
- [Pipelines de CircleCI](https://app.circleci.com/pipelines/github/Adriana5555974/Entrega1-IntegracionContinua)
- [Jenkins local](http://localhost:8080/job/Entrega2-Jenkins/) — `localhost` 

[Agente fuera de línea](evidencias-incidentes/01-agente-fuera-de-linea.png) · [Agente conectado](evidencias-incidentes/01-agente-conectado.png) · [Medición del build #8](jenkins-medicion-e185a39.png)

- [Video de sustentación en OneDrive](https://poligran-my.sharepoint.com/:v:/r/personal/adesalgado_poligran_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fadesalgado_poligran_edu_co%2FDocuments%2FVIDEO_ENTREGA_FINAL_INTEGRACION_CONTINUA.mp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&share=cQpnYkAyHeTZR59oCxOjQh46EgUDFxmDh9kW5vklJNOc0Z1B1w) (comprobar que el docente tenga acceso).

## Resumen

El proyecto integra una aplicación Python con Redis mediante Docker Compose. Jenkins, GitHub Actions y CircleCI validan la configuración, construyen la aplicación, levantan Redis, prueban escritura y lectura, y limpian los recursos temporales. El código, los workflows, el historial de cambios y las evidencias se encuentran en el repositorio enlazado.

## Flujo de integración

```mermaid
flowchart LR
    A[Commit en GitHub] --> J[Jenkins Windows local<br/>sondeo SCM]
    A --> G[GitHub Actions<br/>push / pull request]
    A --> C[CircleCI Linux]
    J --> J1[Validar Compose y construir]
    G --> G1[Validar Compose y construir]
    C --> C1[Validar Compose y construir]
    J1 --> R[Prueba Python + Redis]
    G1 --> R
    C1 --> R
    R --> L[Limpiar recursos y reportar resultado]
```

Jenkins sondea el repositorio cada dos minutos porque su agente se ejecuta en un equipo Windows local. GitHub Actions se activa en `push` y `pull_request`. CircleCI ejecuta el mismo flujo en un agente Linux.

## Comparación de servicios

| Servicio | Agente/configuración | Duración observada | Costo observado para el trabajo | Resultado |
|---|---|---:|---|---|
| Jenkins | Agente Windows local, Docker Desktop y `Jenkinsfile` | 18 s (build #8, commit `e185a39`) | Sin tarifa de licencia reportada; usa el equipo y electricidad. | Exitosa |
| GitHub Actions | Agente Linux administrado; `.github/workflows/ci.yml` | 25 s (run #17, commit `e185a39`) | No se calculó costo monetario específico para esta ejecución; consultar uso y facturación de la cuenta. | Exitosa |
| CircleCI | Agente Ubuntu 22.04; `.circleci/config.yml` | 23 s (run #9, commit `e185a39`) | Panel: 77 de 30.000 créditos usados y 29.923 restantes; 4 minutos de cómputo en el periodo mostrado. | Exitosa |

Las tres mediciones corresponden al mismo commit y a la prueba de integración con Redis. En esta muestra, Jenkins tardó 18 s, CircleCI 23 s y GitHub Actions 25 s. Es una ejecución por servicio, por lo que la carga del agente, las descargas y la red pueden afectar los tiempos.

![Uso de créditos de CircleCI](circleci-plan-usage.png)

![Plan gratuito de CircleCI y créditos disponibles](circleci-plan-free.png)

![Medición Jenkins sobre e185a39](jenkins-medicion-e185a39.png)

**Recomendación:** para este repositorio alojado en GitHub, GitHub Actions ofrece la integración más directa con código, pull requests e historial. CircleCI comprueba la portabilidad del flujo a otro proveedor cloud. Jenkins permite controlar el agente local, pero depende de que Windows, Docker y el agente estén activos.

## Historial de cambios

| Tag | Commit | Entrega |
|---|---|---|
| `v1.0.0` | `a74c962d3e0f8242abc12d28c6ae88a5e5683145` | Aplicación Python, Redis, Docker Compose y flujo inicial de GitHub Actions. |
| `v2.0.0` | `bd952f2853ff8f8d76a9d70a16b6609c4d67ef54` | Pipeline Jenkins para construir y probar la integración. |
| `v3.0.0` | `9b16df1433eebdf2f8b5645737a3257930865235` | Integración final, comparación, evidencias, documentación y enlace a la sustentación. |

Los tres tags semánticos están publicados en GitHub. El detalle está en [`CHANGELOG.md`](../CHANGELOG.md).

## Problemas reales y soluciones

| Problema observado | Causa | Solución y prevención | Evidencia |
|---|---|---|---|
| Jenkins esperaba un agente Windows fuera de línea; al cancelar el build también apareció un error de contexto en la acción posterior. | El agente no estaba conectado en ese momento; el error ocurrió durante la cancelación. | Reconectar el agente inbound por WebSocket y verificarlo en línea antes de ejecutar. Evitar cancelar mientras corre la acción posterior. | Capturas guardadas: `evidencias-incidentes/01-agente-fuera-de-linea.png`, `01-agente-conectado.png`; consola #2 y build exitoso #8. |
| PowerShell rechazó `&` al pegar una línea preparada para `cmd.exe`. | Sintaxis de shell incompatible. | Ejecutar descarga `curl.exe` e inicio `java -jar` en líneas separadas; confirmar el shell. | Error histórico compartido; no se conservó la captura original. |
| Una terminal mostró Java 17 y `JAVA_HOME` vacío; una terminal posterior mostró Temurin 21.0.13.1. | El motivo exacto de la diferencia no quedó registrado; que la sesión no hubiera actualizado su entorno es una inferencia. | Abrir una nueva consola y comprobar `java -version` y `JAVA_HOME`; confirmar la versión usada por Jenkins/agente. | Salidas de ambas sesiones compartidas; no se conservó la captura original. |
| Git indicó `fatal: not a git repository` al trabajar desde `C:\Users\adpsp`. | El prompt estaba fuera de `C:\ProyectoGit`. | Cambiar a la carpeta del repositorio y verificar `git status` antes de agregar archivos. | Error y solución documentados en la conversación; no se conservó captura original. |
| Git rechazó un push porque el remoto contenía cambios nuevos. | La rama local estaba desactualizada. | Actualizar con `git pull --ff-only`, integrar el commit local y publicar; verificar historial. | Transcripción compartida de rechazo, integración y push correcto. |
| Git devolvió `pathspec ... did not match any files`. | Se indicó una ruta de capturas distinta de la ubicación real. | Comprobar la ubicación y agregar las rutas desde la raíz del repo; validar con `git status`. | Error y corrección compartidos; se añadieron luego las capturas con las rutas reales. |
| GitHub Actions falló con `no such service: servicio-inexistente`. | En la rama de demostración se indicó un nombre Compose inexistente. | Corregir la referencia a `python-app`; mantener los experimentos en una rama separada de `main`. | Capturas guardadas de run fallido, log y run corregido en `evidencias-incidentes/`. |

Las capturas conservadas son pantallas reales. En los incidentes donde solo se conserva la transcripción, se indica expresamente esa limitación y no se sustituye por una captura recreada.

## Evidencias de ejecución

### GitHub Actions

![Prueba de escritura y lectura con Redis](github-actions-redis-test.png)

### CircleCI

![Prueba de escritura y lectura con Redis en CircleCI](circleci-redis-test.png)

### Jenkins

![Prueba de Redis exitosa en Jenkins](jenkins-prueba-redis.png)

### Fallo y corrección de GitHub Actions

![Run fallido](evidencias-incidentes/github-actions-fallo-run.png)

![Detalle del error](evidencias-incidentes/github-actions-fallo-log.png)

![Run corregido](evidencias-incidentes/github-actions-correccion-run.png)

[Log del error](evidencias-incidentes/github-actions-fallo-log.png) 

## Responsabilidad y opinión individual

El proyecto fue realizado individualmente por **Adriana del Pilar Salgado Pérez**. Configuré la aplicación y los contenedores, preparé los pipelines, ejecuté y revisé las pruebas con Redis, corregí errores de configuración, reuní las evidencias y redacté la documentación y la sustentación. Mi participación puede revisarse en el historial de commits del repositorio.

GitHub Actions me pareció la opción más cómoda para este proyecto porque integra código, pull requests e historial de ejecuciones en el mismo sitio. CircleCI permitió comprobar que el flujo se puede trasladar a otro proveedor cloud. Jenkins ofrece flexibilidad y control del equipo local, aunque depende de mantener Windows, Docker y el agente disponibles. Para este repositorio elegiría GitHub Actions como servicio principal y conservaría Jenkins como práctica de administración local. Los tiempos registrados describen solo las ejecuciones comparadas.

## Conclusiones

- La prueba Python–Redis se ejecutó satisfactoriamente en Jenkins, GitHub Actions y CircleCI.
- En el commit medido, Jenkins registró 18 s, CircleCI 23 s y GitHub Actions 25 s; esta muestra no permite concluir que una plataforma sea siempre más rápida.
- El fallo controlado mostró cómo un servicio Compose mal nombrado interrumpe la construcción y cómo una corrección conduce a un run exitoso.
- Jenkins requiere disponibilidad del equipo/agente local; los dos servicios cloud ejecutan en agentes alojados por sus proveedores.
- El informe diferencia capturas archivadas de transcripciones históricas cuyos originales no se guardaron.

## Video de sustentación

[Ver video de sustentación en OneDrive](https://poligran-my.sharepoint.com/:v:/r/personal/adesalgado_poligran_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fadesalgado_poligran_edu_co%2FDocuments%2FVIDEO_ENTREGA_FINAL_INTEGRACION_CONTINUA.mp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&share=cQpnYkAyHeTZR59oCxOjQh46EgUDFxmDh9kW5vklJNOc0Z1B1w)

El requisito del profesor indica una duración máxima de cinco minutos y acceso para el docente. No se incluyen marcas de tiempo del recorrido en el documento.

## Referencias

- CircleCI. (s. f.). *Installing and using Docker Compose*. https://circleci.com/docs/guides/execution-managed/docker-compose/
- CircleCI. (s. f.). *First steps*. https://circleci.com/docs/guides/getting-started/first-steps/
- CircleCI. (s. f.). *Free plan*. https://circleci.com/docs/guides/plans-pricing/plan-free/
- Docker. (s. f.). *Docker Compose documentation*. https://docs.docker.com/compose/
- GitHub. (s. f.). *Billing and usage for GitHub Actions*. https://docs.github.com/en/actions/concepts/billing-and-usage
- Jenkins. (s. f.). *Pipeline syntax*. https://www.jenkins.io/doc/book/pipeline/syntax/
- Jenkins. (s. f.). *Getting started with Pipeline*. https://www.jenkins.io/doc/book/pipeline/getting-started/
- Redis. (s. f.). *Redis persistence*. https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/
- Salgado Pérez, A. del P. (2026). *Entrega1-IntegracionContinua* [Repositorio de código]. GitHub. https://github.com/Adriana5555974/Entrega1-IntegracionContinua
