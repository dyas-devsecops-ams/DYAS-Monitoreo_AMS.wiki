# Reflexión final

## Reflexión individual: Santiago Escobar

**Mi parte:** la base del taller. Creé el fork, dejé `mvn verify` en verde, levanté el stack, probé los servicios con k6 y escribí las páginas [Home](Home) y [Arquitectura](Arquitectura).

### Lo que aprendí montando el stack

**Que "funciona con un solo comando" es una decisión de diseño, no suerte.** `docker compose up -d --build` deja todo listo porque nada se configura a mano: los targets de Prometheus, las reglas de alerta, las fuentes de datos de Grafana y el dashboard son archivos del repositorio. Lo comprobé con `docker compose down -v`, que borra los volúmenes, y un `up` desde cero: todo volvió igual, con un pedido respondiendo `201`. Mateo vio lo mismo con su panel, que solo pudo reaparecer porque está en `tienda.json`. Es la misma idea de los talleres de Docker e integración continua: si la configuración no está en Git, no existe.

**Que el orden de arranque también es observabilidad.** `pedidos` no arranca hasta que `inventario` responde en `/actuator/health/readiness`, y Grafana espera a Prometheus. El primer uso de los endpoints de Actuator no es un dashboard, es que Docker sepa cuándo un servicio está listo de verdad y no solo cuándo el proceso existe.

**Que *healthy* no significa que esté funcionando bien.** El healthcheck de inventario consulta `/actuator/health/readiness`, y ese endpoint no pasa por el simulador de fallas, que solo afecta las operaciones de stock y reservas. Por cómo está configurado, con `tasaError=0.3` activo Docker lo seguiría considerando `(healthy)`, aunque, como midió Mateo en [Métricas](Metricas), cerca de un tercio de las peticiones de inventario terminaban en error. Para mí esta es la diferencia práctica entre monitoreo y observabilidad: el healthcheck responde una pregunta que ya conocíamos (¿está vivo?), y solo con métricas, trazas y logs se puede responder la que importa (¿por qué fallan los pedidos y dónde?).

**Que saber quién inicia la comunicación explica qué pasa cuando algo se cae.** Al dibujar la arquitectura entendí por qué hay dos modelos:

- Las métricas son *pull*: si un servicio se cae, Prometheus lo nota solo porque el scrape falla y `up` pasa a 0, aunque el servicio ya no pueda decir nada. Por eso sirven para alertar.
- Las trazas son *push*: si un servicio se cae, simplemente deja de enviar spans y Jaeger no se entera de que falta algo. Por eso las trazas sirven para diagnosticar una petición concreta, no para avisar que el servicio desapareció.

**Que hay que leer el error antes de reintentar.** El primer `docker compose up` falló con `failed to connect to the docker API ... dockerDesktopLinuxEngine`. El mensaje decía exactamente la causa: el motor de Docker Desktop no estaba corriendo. Algo parecido pasó con el CI: en un fork, GitHub Actions viene apagado hasta que alguien lo activa, y sin eso la PR no muestra ningún check. En ninguno de los dos casos el problema estaba en el código.

### Cómo lo llevaría a Pet Finder (entrega 3)

Revisé cómo está hoy nuestro proyecto: Pet Finder es **un solo servicio** Spring Boot con arquitectura hexagonal, desplegado en Render, con H2 en memoria. Ya tiene `spring-boot-starter-actuator`, pero solo expone `health`. También llama a la **API de Claude** para armar los reportes a partir de lo que dice el usuario, y tiene pruebas de carga con k6 en `perf/`.

Para la bonificación de observabilidad, partiendo del checklist del README del taller:

| Qué falta | Cómo lo haríamos en Pet Finder |
|---|---|
| Métricas en Prometheus | Agregar `micrometer-registry-prometheus`, exponer `prometheus` en `management.endpoints.web.exposure.include` y activar `percentiles-histogram` para `http.server.requests`, igual que en `application.properties` del taller. |
| Métrica de negocio | Un `Counter` de reportes creados con la etiqueta `tipo` (perdida o encontrada) y otro de coincidencias encontradas. Responden si la app cumple su propósito: que las mascotas aparezcan. Sin ids ni nombres como etiqueta, para no disparar la cardinalidad. |
| Dashboard ligado al SLO | Copiar `prometheus/` y `grafana/` del taller, cambiar el target y dejar los tres paneles RED (throughput, tasa de error y p95) con la línea del umbral del SLO del Corte 2. |
| Regla de alerta | Reutilizar `TasaDeErroresAlta` y `LatenciaP95Alta` con nuestros umbrales. |
| Trazas por al menos dos componentes | Aunque Pet Finder es un solo servicio, la llamada a la API de Claude es un segundo componente, y seguramente el paso más lento. Con `spring-boot-starter-opentelemetry` y el cliente HTTP construido desde el `RestClient.Builder` inyectado (no con `RestClient.create()`), cada reporte por voz se vería en Jaeger como una traza con el span del asistente separado. Así sabríamos cuánto del tiempo de respuesta es nuestro y cuánto es del modelo. |
| Logs con traceId | Sale gratis al activar el tracing: Spring Boot agrega `[traceId-spanId]` a cada línea. |
| Tráfico para probarlo | Los scripts de k6 que ya tenemos en `perf/`. |

Un cuidado importante: la app está pública en Render, y una buena práctica del taller es no exponer `/actuator` a Internet. Para la demostración levantaríamos Pet Finder con Prometheus, Grafana y Jaeger en Docker Compose local, como en este taller, en vez de abrir esos endpoints en producción.

### Lo que me llevo

Antes de este taller, para mí "desplegado" era el final del trabajo. Ahora lo veo como el principio de otra parte: si no puedo ver qué hace el sistema mientras corre, cada falla se diagnostica adivinando. Lo más valioso fue ver que la observabilidad no se agrega cuando ya hay un incidente: se diseña desde el inicio, como las pruebas o el pipeline, y vive en el mismo repositorio que el código.
