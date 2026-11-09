# Correlación: métrica → log → traza (paso 7)

Cada pilar de la observabilidad responde una pregunta distinta, y ninguno basta por sí solo:

| Pilar | Pregunta | En este ejercicio |
|---|---|---|
| **Métrica** | ¿Algo anda mal? | La alerta `TasaDeErroresAlta` avisa que más del 5 % de las peticiones terminan en 5xx. |
| **Log** | ¿Qué pasó exactamente? | La línea `ERROR` dice el mensaje del error y en qué petición ocurrió. |
| **Traza** | ¿Dónde ocurrió y por dónde pasó la petición? | Jaeger muestra los 3 spans marcados con error y en cuál nació la excepción. |

Lo que los une es el **traceId**: Spring Boot lo agrega automáticamente a cada línea de log en el bloque `[traceId-spanId]` mientras hay una traza activa, y es el mismo identificador con el que Jaeger guarda la traza.

---

## 0. La falla

Con k6 generando tráfico se activaron errores en inventario: el 30 % de sus operaciones responde `500`.

```sh
curl -s -X POST "http://localhost:8082/api/fallas?tasaError=0.3"
# {"latenciaMs":0,"tasaError":0.3}
```

## 1. La métrica avisa

Unos segundos después, Prometheus evaluó la regla `TasaDeErroresAlta` y la pasó a **Pending** para inventario:

```text
TasaDeErroresAlta  inventario  pending  desde 03:04:38 UTC
  -> 7.026% de las peticiones terminan en error 5xx (umbral: 5%).
```

Después de 30 s más en esa condición (`for: 30s`) pasa a **Firing**. El ciclo completo de las alertas está en la página [Alertas](Alertas).

La alerta dice **que** inventario falla, pero no **qué** falla ni en qué petición. Para eso vamos a los logs.

## 2. El log dice qué pasó: pedidos

Buscamos las líneas `ERROR` en el log de pedidos (en PowerShell, `Select-String` en lugar de `grep`):

```sh
docker compose logs pedidos | Select-String "ERROR" | Select-String "fc7badcdfac52edf0a7a58d4f384a52b"
```

![Línea ERROR en el log de pedidos](https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/14-log-pedidos-error.png)

```text
2026-11-09T03:04:24.380Z ERROR [pedidos] [fc7badcdfac52edf0a7a58d4f384a52b-264b4f895c19e140]
  ManejadorErrores : Error al atender la solicitud: El inventario respondió 500
```

- **traceId:** `fc7badcdfac52edf0a7a58d4f384a52b` (antes del guion).
- **spanId:** `264b4f895c19e140` (después del guion).
- **Qué dice:** pedidos no falló por sí mismo; inventario le respondió `500`. Por eso pedidos le devolvió `503 Service Unavailable` al cliente.

El log de pedidos señala hacia otro servicio, así que seguimos el traceId.

## 3. El mismo traceId en inventario: el error original

```sh
docker compose logs inventario | Select-String "fc7badcdfac52edf0a7a58d4f384a52b"
```

![Línea ERROR en el log de inventario con el mismo traceId](https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/15-log-inventario.png)

```text
2026-11-09T03:04:24.377Z ERROR [inventario] [fc7badcdfac52edf0a7a58d4f384a52b-b0d87a3a60fb9c55]
  ManejadorErrores : Error al atender la solicitud: Falla simulada en el servicio de inventario
```

- **El traceId es el mismo**: es la misma petición del usuario, vista desde el otro servicio. Llegó a inventario en el encabezado `traceparent` (ver [Trazas](Trazas)).
- **El spanId cambia** (`b0d87a3a60fb9c55`): cada servicio registra su propio span dentro de la traza.
- **El orden de las horas confirma la causa:** inventario registra el error a las `.377`, **3 ms antes** que pedidos (`.380`). El error nace en inventario y pedidos solo lo reporta.

## 4. La traza muestra dónde ocurrió

Abrimos `http://localhost:16686/trace/fc7badcdfac52edf0a7a58d4f384a52b`:

![Traza fallida en Jaeger con el mismo traceId](https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/16-jaeger-mismo-traceid.png)

Los **3 spans** aparecen con el ícono rojo de error:

| Span | Servicio | Estado HTTP | Excepción |
|---|---|---|---|
| `http post /api/pedidos` | pedidos | 503 | `InventarioNoDisponibleException` |
| `http post` (llamada a inventario) | pedidos | 500 | `InventarioNoDisponibleException` |
| `http post /api/inventario/{producto}/reservas` | inventario | 500 | **`FallaSimuladaException`** |

En la captura está abierto el span de inventario: `error = true`, `exception = FallaSimuladaException`, el evento `exception.message = Falla simulada en el servicio de inventario` y, abajo, **SpanID: `b0d87a3a60fb9c55`**: el **mismo spanId** de la línea de log de inventario del punto 3. La línea de log y el span no solo son de la misma petición: son **el mismo evento**.

> Jaeger muestra la hora en hora local (22:04:24.375, Colombia, UTC−5) y los logs en UTC (03:04:24.377Z): es el mismo instante.

Al terminar se revirtió la falla:

```sh
curl -s -X DELETE http://localhost:8082/api/fallas
# {"latenciaMs":0,"tasaError":0.0}
```

---

## El recorrido completo

```text
MÉTRICA  TasaDeErroresAlta (7.03 % > 5 %)          → "inventario está fallando"
   │
LOG      pedidos  ERROR [fc7badcd…-264b4f89]        → "inventario respondió 500"
   │        traceId
LOG      inventario ERROR [fc7badcd…-b0d87a3a]      → "falla simulada en inventario"
   │        traceId
TRAZA    Jaeger /trace/fc7badcd…                     → error nace en el span de reservas
                                                       de inventario; pedidos lo propaga (503)
```

1. **La métrica avisa** que algo anda mal y en qué servicio, sin necesidad de que alguien mire.
2. **El log dice qué pasó** en una petición concreta y entrega el traceId.
3. **El traceId lleva a la traza**, que muestra el camino completo de la petición y en qué span se originó el error.

### ¿Por qué funciona?

Dos piezas del código lo hacen posible:

- **`RestClient.Builder` autoconfigurado** en `InventarioClienteHttp`: propaga el traceId a inventario con `traceparent`. Sin él, inventario tendría otro traceId y la búsqueda del punto 3 no devolvería nada.
- **`ManejadorErrores`**: para los errores 5xx escribe el `log.error` (con el traceId) y marca la petición como fallida en la métrica y en el span (`span.error(ex)`). Como la excepción se maneja ahí, Spring no la vería: sin esas líneas el span no saldría en rojo y la etiqueta `exception` de la métrica diría `none`. Los 404 y 409 no pasan por ese método, por eso no generan líneas `ERROR` ni cuentan para la alerta.

### Limitación

`docker compose logs` sirve en una sola máquina con pocos contenedores. Con varios servidores habría que **centralizar los logs** (Grafana Loki u OpenSearch) para buscar un traceId en todos los servicios a la vez; en Grafana incluso se puede saltar de la línea de log a la traza.
