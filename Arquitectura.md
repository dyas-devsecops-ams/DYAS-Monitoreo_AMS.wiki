# Arquitectura de observabilidad

## Vista general

El stack completo corre en una sola red de Docker Compose (proyecto `dyasmonitoreo`). Hay dos grupos de contenedores: la **aplicación**, que es lo que queremos vigilar, y la **plataforma de observabilidad**, que recoge y muestra lo que la aplicación produce.

```mermaid
flowchart TB
    usuario(["k6 / curl"])

    subgraph app["Aplicación: imagen dyasmonitoreo/tienda:1.0"]
        pedidos["pedidos :8081<br/>perfil pedidos"]
        inventario["inventario :8082<br/>perfil inventario<br/>+ simulador de fallas"]
    end

    subgraph obs["Plataforma de observabilidad"]
        prometheus[("Prometheus :9090<br/>series de tiempo<br/>+ reglas de alerta")]
        jaeger[("Jaeger :16686<br/>almacén de trazas")]
        grafana["Grafana :3000<br/>dashboards"]
    end

    usuario -- "POST /api/pedidos" --> pedidos
    pedidos -- "POST /api/inventario/{producto}/reservas<br/>+ encabezado traceparent" --> inventario

    prometheus -. "PULL: GET /actuator/prometheus cada 5 s" .-> pedidos
    prometheus -. "PULL: GET /actuator/prometheus cada 5 s" .-> inventario

    pedidos == "PUSH: spans por OTLP HTTP :4318" ==> jaeger
    inventario == "PUSH: spans por OTLP HTTP :4318" ==> jaeger

    grafana -- "PromQL" --> prometheus
    grafana -- "búsqueda por traceId" --> jaeger
```

*Figura 1. Diagrama del stack: aplicación, plataforma de observabilidad y sentido de cada comunicación*

Cómo leer el diagrama: cada flecha sale de **quien inicia la conversación**. Las líneas punteadas son el modelo *pull* (Prometheus va a buscar), las gruesas son el modelo *push* (el servicio envía) y las normales son peticiones de negocio o de consulta.

## Los componentes, uno por uno

### Una sola imagen, dos servicios

`pedidos` e `inventario` no son dos proyectos distintos: el `Dockerfile` construye **una sola imagen** (`dyasmonitoreo/tienda:1.0`) y cada contenedor arranca con un perfil de Spring diferente en la variable `SPRING_PROFILES_ACTIVE`. El perfil decide qué controladores se activan, en qué puerto escucha y qué propiedades carga (`application-pedidos.properties` o `application-inventario.properties`).

En el `docker-compose.yaml` esto se nota en que solo `inventario` tiene `build: .`; `pedidos` reutiliza la imagen ya construida con `pull_policy: never` para que Docker no la busque en Docker Hub. Ventaja: se compila y se prueba una vez, y los dos servicios siempre corren exactamente el mismo código.

### pedidos (puerto 8081)

Es la puerta de entrada. Recibe `POST /api/pedidos` y, antes de confirmar, le pide a inventario que reserve las unidades. Si inventario responde bien devuelve `201`; si no hay stock, `409`; si el producto no existe, `404`; y si inventario falla, `503`.

Lleva la cuenta de los pedidos en la métrica propia `pedidos_total`, separada por la etiqueta `resultado` (`confirmado`, `sin_stock`, `producto_inexistente`, `error_inventario`).

La llamada a inventario se hace con el `RestClient.Builder` que inyecta Spring Boot. Ese detalle es clave: el builder autoconfigurado es el que agrega el encabezado `traceparent` a la petición saliente, y gracias a eso la traza no se corta entre los dos servicios.

### inventario (puerto 8082)

Guarda el stock en memoria y lo publica como la métrica `inventario_stock` (un *gauge*, porque sube y baja). Incluye un **simulador de fallas** que se controla en caliente con `POST /api/fallas?tasaError=...&latenciaMs=...` y se apaga con `DELETE /api/fallas`. Es la herramienta que usamos para provocar los incidentes del taller.

### Prometheus (puerto 9090): métricas por *pull*

Prometheus no espera a que le lleguen datos: **cada 5 segundos** hace un `GET /actuator/prometheus` a `pedidos:8081` y a `inventario:8082` (job `tienda` en `prometheus/prometheus.yml`). Los servicios solo exponen sus números en ese endpoint y no saben que Prometheus existe.

Cada 5 segundos también evalúa las reglas de `prometheus/alertas.yml`:

| Alerta | Condición | `for` |
|---|---|---|
| `TasaDeErroresAlta` | más del 5 % de las peticiones de un servicio terminan en 5xx | 30 s |
| `LatenciaP95Alta` | el percentil 95 de la latencia supera 500 ms | 30 s |

Las dos excluyen `/actuator` para que las consultas de Prometheus y de los healthchecks no ensucien los resultados.

### Jaeger (puertos 16686, 4317 y 4318): trazas por *push*

Aquí el sentido es el contrario: cada servicio **envía** sus spans a Jaeger usando OTLP, el protocolo estándar de OpenTelemetry, por HTTP en `http://jaeger:4318/v1/traces` (variable `OTLP_TRACES_ENDPOINT`). El puerto 4317 (OTLP por gRPC) queda abierto pero la tienda no lo usa. La interfaz web para buscar trazas está en el 16686.

Se envían el 100 % de las peticiones (`management.tracing.sampling.probability=1.0`), excepto las de `/actuator`, que filtra la clase `TrazasConfig`.

### Grafana (puerto 3000): visualización

Grafana no guarda datos propios: **consulta** a Prometheus con PromQL para dibujar los paneles y a Jaeger para abrir una traza por su `traceId`. Todo se aprovisiona desde el repositorio al arrancar: las dos fuentes de datos (`grafana/provisioning/datasources/datasources.yml`) y el dashboard *Tienda - Observabilidad* (`grafana/dashboards/tienda.json`). Por eso cualquier integrante obtiene el mismo tablero sin configurar nada a mano.

### k6: generador de tráfico

No hace parte del stack permanente. Tiene `profiles: ["trafico"]`, así que `docker compose up` no lo arranca y solo corre con `docker compose run --rm k6`. Por defecto hace 10 iteraciones por segundo durante 5 minutos; cada iteración consulta stock, crea un pedido y lo consulta.

## Recorrido de un pedido

Este diagrama muestra qué pasa con una sola petición y cómo cada señal (métrica, traza y log) se genera en el camino:

```mermaid
sequenceDiagram
    participant k6
    participant P as pedidos
    participant I as inventario
    participant J as Jaeger
    participant Pr as Prometheus

    k6->>P: POST /api/pedidos
    Note over P: crea el traceId y el span raíz
    P->>I: POST /api/inventario/teclado/reservas<br/>traceparent: 00-traceId-spanId-01
    Note over I: lee traceparent y crea su span<br/>como hijo, con el mismo traceId
    I-->>P: 200 OK
    P-->>k6: 201 Created
    P--)J: spans de pedidos (OTLP)
    I--)J: span de inventario (OTLP)
    Note over P,I: los logs llevan [traceId-spanId]<br/>y los contadores suben en memoria
    Pr->>P: GET /actuator/prometheus (cada 5 s)
    Pr->>I: GET /actuator/prometheus (cada 5 s)
```

*Figura 2. Recorrido de un pedido y cómo se generan sus métricas, trazas y logs*

El resultado en Jaeger es una traza de **3 spans**: la petición que recibe pedidos, la llamada saliente hacia inventario y la petición que recibe inventario.

## Orden de arranque

El `docker-compose.yaml` define dependencias con *healthchecks* para que nadie arranque antes de tiempo:

```mermaid
flowchart LR
    jaeger --> inventario
    inventario -- "healthy" --> pedidos
    jaeger --> pedidos
    prometheus -- "healthy" --> grafana
    jaeger --> grafana
    pedidos -- "healthy" --> k6
```

*Figura 3. Orden de arranque definido por depends_on y los healthchecks*

`pedidos` no arranca hasta que `inventario` responde en `/actuator/health/readiness`, porque sin inventario no puede atender ningún pedido. Jaeger no tiene healthcheck porque su imagen no trae herramientas como `curl` o `wget` para definirlo.

## Evidencia: el stack levanta con un solo comando

```sh
mvn -B verify                   # Tests run: 47, Failures: 0 - BUILD SUCCESS
docker compose up -d --build
docker compose ps
```

<img src="https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/01-compose-ps.png" width="700" alt="Salida de docker compose ps"/>

*Figura 4. docker compose ps: los cinco contenedores arriba, cuatro healthy y jaeger Up*

Los servicios `pedidos`, `inventario`, `prometheus` y `grafana` quedan `(healthy)` y `jaeger` en `Up`. No fue necesario ningún ajuste manual: ni variables de entorno extra, ni archivos fuera del repositorio.

## Resumen: pull contra push

| | Métricas | Trazas |
|---|---|---|
| Modelo | *Pull* (scrape) | *Push* |
| Quién inicia | Prometheus | Cada servicio |
| Protocolo | HTTP, formato de texto de Prometheus | OTLP por HTTP (4318) |
| Frecuencia | Cada 5 s | Al terminar cada span |
| Qué guarda | Números agregados (contadores, histogramas, gauges) | El recorrido de cada petición individual |
| Para qué sirve | Ver tendencias y disparar alertas | Saber en qué servicio y en qué paso se fue el tiempo o apareció el error |
