# Reflexión final

La página tiene dos partes: primero, las respuestas del equipo a las preguntas de reflexión del taller, apoyadas en lo que medimos (páginas [Metricas](Metricas), [Alertas](Alertas), [Trazas](Trazas) y [Correlacion](Correlacion)); después, la reflexión individual de cada integrante.

---

## Preguntas del taller

### 1. ¿Qué diferencia hay entre monitoreo y observabilidad?

**Monitoreo** es vigilar preguntas que **ya sabíamos hacer** y avisar cuando algo se sale de lo normal. Alguien decide de antemano qué es "malo" (más de 5 % de errores, p95 mayor a 500 ms) y escribe una regla.

**Observabilidad** es poder responder preguntas **que no anticipamos**, usando los datos que el sistema ya produce (métricas, logs y trazas), sin cambiar el código ni desplegar de nuevo.

**Ejemplo con este taller.** Cuando activamos 800 ms de latencia en inventario:

- **Monitoreo:** la alerta `LatenciaP95Alta` pasó a *Firing*, pero **para los dos servicios** (p95 de 786.9 ms en inventario y 776 ms en pedidos). La alerta dice "está lento", no quién es el culpable.
- **Observabilidad:** nadie había escrito una regla para "¿en qué servicio se va el tiempo?", y aun así la traza lenta lo respondió: el span de inventario creció exactamente +800 ms y pedidos seguía usando menos de 1 ms propio; solo estaba esperando.

Lo mismo pasó con los errores: la alerta dijo *que* había errores; el traceId del log nos llevó a *cuál* petición, *qué* excepción y *en qué* servicio nació.

### 2. ¿Por qué la latencia se mide con percentiles y no con el promedio?

Porque el promedio **mezcla a todos los usuarios y esconde a los que sufren**. Si 95 peticiones tardan 10 ms y 5 tardan 2 s, el promedio es 110 ms: una cifra que no le pasó a nadie, mientras 1 de cada 20 usuarios esperó 2 segundos.

El **p95** dice "el 95 % tardó menos que esto": describe la experiencia del peor 5 %, que son los que se quejan y abandonan. El p99 mira todavía más a la cola.

- En el taller, las primeras peticiones con la JVM recién arrancada tardaron ~200 ms y las normales ~6 ms. Unas pocas lentas casi no mueven el promedio, pero sí aparecen en el p95.
- El p95 se puede calcular porque `application.properties` activa `percentiles-histogram.http.server.requests=true`: así Micrometer publica los *buckets* del histograma y Prometheus usa `histogram_quantile(0.95, …)`.
- **En Pet Finder** lo vimos con k6: en la operación `voz_listar` el p95 fue de 106.1 ms mientras `voz_registrar` tenía 15.7 ms. El promedio global ocultaría que una de las dos operaciones es unas 7 veces más lenta. Por eso nuestro SLO se escribió como **p95 ≤ 500 ms** y no como un promedio.

### 3. ¿Por qué los errores 404 y 409 no cuentan para la alerta de tasa de errores?

Porque **no son fallas del servicio**. Un `404` ("no existe el producto `tablet`") y un `409` ("no hay stock de `portatil`") son respuestas **correctas**: el servidor funcionó bien y le dijo al cliente que su petición no se podía cumplir. Son errores del cliente o reglas de negocio.

Un `5xx` sí significa que **el servicio falló** y que el equipo tiene que hacer algo. Por eso la regla de `alertas.yml` solo cuenta `status=~"5.."`.

- Si contáramos los 4xx, la alerta sonaría cada vez que un usuario busca algo que no existe: **falsas alarmas**. Una alerta que suena sin que haya nada que arreglar termina ignorada, y entonces tampoco se atiende la que sí importa. La buena práctica es alertar sobre **síntomas que exigen una acción**.
- El código es consistente con esto: en `ManejadorErrores`, los 404 y 409 solo devuelven la respuesta; únicamente los 5xx pasan por `errorDelServidor`, que escribe el `log.error` y marca el span con error. Por eso en el paso 7 solo vimos líneas `ERROR` de los 500 y 503.
- Los 404 y 409 no se pierden: se miden en la métrica de negocio `pedidos_total{resultado="sin_stock"}` y `{resultado="producto_inexistente"}`. Si un día se dispararan los "sin stock", sería un tema de negocio, no una caída del sistema.

### 4. ¿Qué pasaría con las trazas si `InventarioClienteHttp` usara `RestClient.create()`?

La llamada **seguiría funcionando** (el pedido se confirmaría igual), pero **la traza se cortaría** entre los dos servicios:

1. `InventarioClienteHttp` hoy usa el `RestClient.Builder` **que inyecta Spring Boot**. Ese builder viene instrumentado por Micrometer: crea el span del cliente y agrega el encabezado `traceparent` con el traceId.
2. `RestClient.create()` crea un cliente "pelado", sin esa instrumentación: **no envía `traceparent`**.
3. Inventario no recibe contexto, así que **inicia una traza nueva con otro traceId**.

Consecuencias concretas sobre nuestro trabajo:

- En Jaeger veríamos **dos trazas sueltas** de 1 span cada una, en lugar de una traza de 3 spans (también desaparece el span `http post` del cliente).
- La **traza lenta** ya no mostraría en una sola vista que los 800 ms están en inventario dentro del pedido.
- La **correlación del paso 7 fallaría**: el traceId del log de pedidos no aparecería en el log de inventario y la búsqueda por traceId en inventario no devolvería nada.

La propagación de contexto no es automática "porque sí": depende de usar los clientes autoconfigurados (`RestClient.Builder`, `WebClient.Builder`).

### 5. ¿Qué tendríamos que agregar a este stack para la bonificación de observabilidad de la entrega 3?

**Qué pide la bonificación.** La sección 6 del enunciado del Corte 3 da **+5** por *métricas expuestas por la aplicación (Prometheus o equivalente) y un tablero en Grafana con las métricas del SLO (latencia p95, tasa de error y throughput)*, **o** por logs centralizados con búsqueda (Loki, ELK/EFK). La rúbrica deja en **parcial (+2 a +3)** las métricas sin tablero o **sin relación con el SLO**. No basta con copiar el dashboard del taller: tiene que estar ligado a **nuestro** SLO.

**Nuestro SLO** quedó fijado en el Corte 2, antes de medir (`perf/README.md` de Pet Finder): **p95 ≤ 500 ms, errores < 1 % y al menos 30 req/s**. La prueba de carga lo cumplió (p95 de 89.2 ms, 0 % de errores, 79.2 req/s), con un cuello de botella identificado: `ver reportes` no está paginado y hace consultas **N+1**.

En su reflexión individual (más abajo), Santiago armó la tabla de qué agregar a Pet Finder. Sobre esa base:

- **Lo mínimo para el +5** son las dos primeras filas de su tabla: métricas en Prometheus con `percentiles-histogram` activado (sin los *buckets* no hay p95) y el tablero aprovisionado desde el repositorio, en la carpeta `observabilidad/` que sugiere el enunciado. Los tres paneles deben llevar **nuestros** umbrales: línea en **500 ms** para el p95, en **1 %** para la tasa de error (no el 5 % del taller) y referencia en **30 req/s** para el throughput.
- **La alerta, la métrica de negocio y las trazas** no las exige la bonificación, pero son las que más nos ayudaron a diagnosticar en este taller.
- **Una precisión sobre la traza de Claude.** Pet Finder llama a la API con el SDK oficial (`AnthropicOkHttpClient`, en `ClienteModeloAnthropic`), que usa **OkHttp** y no el `RestClient.Builder` de Spring. Es exactamente el caso de la pregunta 4: aunque agreguemos OpenTelemetry, esa llamada **no aparecería** en la traza. Para verla habría que envolverla en una `Observation` propia (o instrumentar OkHttp). Con eso sí tendríamos el span del asistente separado, como propone Santiago.
- **El otro componente es la base de datos.** Las consultas JDBC tampoco generan spans solas; instrumentando el `DataSource` (por ejemplo con `datasource-micrometer`), una traza de `ver reportes` mostraría **una consulta por cada pérdida**: el problema N+1 que hoy describimos con un análisis aparte se **vería** directamente en Jaeger, y después de corregirlo (`JOIN FETCH` o paginación) se podría comprobar con la misma traza.

**Cómo se conecta con el resto del Corte 3:**

- **Con el pipeline.** El enunciado pide que el SLO sea el *threshold* de una prueba de carga corta después de cada despliegue (sección 3.2). Eso verifica el SLO **en el momento del despliegue**, con tráfico sintético. Prometheus y el tablero lo verifican **todo el tiempo**, con el tráfico real, y la alerta avisaría si algo lo rompe entre un despliegue y otro (por ejemplo, cuando crece la tabla de reportes y `ver reportes` se vuelve lento).
- **Con el modelo de amenazas.** Exponer `/actuator/prometheus` en el entorno desplegado es una amenaza de **divulgación de información** (STRIDE): revela rutas, versiones y volumen de tráfico. Grafana con `admin`/`admin` es una credencial por defecto. Por eso, como dice Santiago, la demostración iría en Docker Compose local; y si se despliega, la clave de Grafana va en `.env` y GitHub Secrets (no en el repositorio, y Gitleaks lo verifica en el pipeline) y `/actuator` no se expone a Internet. Es la buena práctica 10 del taller aplicada a nuestro despliegue.

---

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

---

## Reflexión individual: Antonio Benítez

**Mi parte:** trazas y correlación (pasos 5 y 7) y las respuestas a las preguntas del taller. Escribí las páginas [Trazas](Trazas) y [Correlacion](Correlacion).

### Lo que aprendí

**Que un identificador bien propagado vale más que mil líneas de log.** En el paso 7 no tuve que adivinar qué línea de inventario correspondía al error de pedidos: bastó buscar el traceId. Y la prueba más clara fue ver que el **spanId** de la línea de log de inventario (`b0d87a3a60fb9c55`) era exactamente el mismo que mostraba Jaeger en el span de reservas. La línea de log y el span no eran "parecidos": eran el mismo evento visto de dos formas.

**Que en una traza, quien espera también parece lento.** En la traza lenta los tres spans duraban ~800 ms, y a primera vista pedidos parecía tan culpable como inventario. Solo restando (803 − 800) se veía que pedidos aportaba menos de 1 ms propio. Leer una traza es comparar cada span con sus hijos, no mirar la barra más larga.

**Que el orden de las horas también es evidencia.** Inventario registró el error 3 ms antes que pedidos. Sin saber nada del código, eso ya dice dónde nació la falla.

**Que hay que leer el error antes de reintentar (otra vez).** Mi primer `docker compose up --build` falló al descargar las dependencias de Maven con `PKIX path building failed`. No era la red ni el proyecto: mi antivirus (Avast) interceptaba el HTTPS y firmaba los certificados con su propia raíz, en la que Windows confía pero el Java del contenedor no. Lo confirmé mirando el emisor del certificado de `repo.maven.apache.org` antes de cambiar nada. Y Jaeger 2.21 respondía `404` en `/api/services`, no porque no tuviera datos, sino porque esa versión ya solo expone la API `/api/v3`.

### Lo que me llevo

Antes pensaba en las trazas como algo "para sistemas grandes". Ahora veo que son la forma más directa de responder la pregunta que siempre aparece cuando algo falla: ¿dónde? En Pet Finder, que es un solo servicio, la traza igual cruzaría la base de datos y la API de Claude, y ahí es donde se va el tiempo.
