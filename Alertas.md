# Alertas

**Responsable:** Mateo Ramírez. Las reglas de [`prometheus/alertas.yml`](https://github.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/blob/main/prometheus/alertas.yml) no se modificaron.

## Las dos reglas

| Alerta | Condición | RED | `for` |
|---|---|---|---|
| `TasaDeErroresAlta` | Más del 5 % de las peticiones de un servicio terminan en 5xx | Errors | 30 s |
| `LatenciaP95Alta` | El percentil 95 de la latencia supera 500 ms | Duration | 30 s |

Cada regla agrupa por `application`, así que hay una instancia de alerta por servicio.

## Qué hace la cláusula `for`

Cuando la condición se cumple, la alerta no dispara de inmediato: pasa a **Pending** y solo llega a **Firing** si se sigue cumpliendo durante todo el tiempo de `for`. Si la condición deja de cumplirse antes, regresa a **Inactive** sin avisar a nadie. Así un pico de pocos segundos no despierta a nadie, pero un problema sostenido sí.

## Ciclo observado

Provoqué las fallas con el simulador de inventario, con k6 generando tráfico. Registré los cambios de estado consultando la API de Prometheus cada segundo.

### `TasaDeErroresAlta` (`POST /api/fallas?tasaError=0.3` a las 17:41:03)

| Servicio | Pending | Firing | Tiempo en Pending | Se retira la falla | Inactive |
|---|---|---|---|---|---|
| `inventario` | 17:41:14 (+11 s) | 17:41:43 | 29 s | 17:49:11 | 17:50:03 (+52 s) |
| `pedidos` | 17:41:23 (+20 s) | 17:41:53 | 30 s | 17:49:11 | 17:49:58 (+47 s) |

Los 29 s son una diferencia de medir cada segundo; Prometheus cuenta `for` desde su propia evaluación. Pedidos tarda algo más en entrar en Pending porque su error es consecuencia del de inventario y su porcentaje es menor.

### `LatenciaP95Alta` (`POST /api/fallas?latenciaMs=800` a las 17:49:11)

| Servicio | Pending | Firing | Tiempo en Pending | Se retira la falla | Inactive |
|---|---|---|---|---|---|
| `inventario` | 17:49:23 (+12 s) | 17:49:53 | 30 s | 17:52:27 | 17:53:29 (+62 s) |
| `pedidos` | 17:49:23 (+12 s) | 17:49:53 | 30 s | 17:52:27 | 17:53:24 (+57 s) |

**Por qué tarda casi un minuto en volver a Inactive:** las consultas usan una ventana `[1m]`. Después de retirar la falla, los datos malos siguen dentro de esa ventana hasta que el tiempo los saca.

## Evidencias

### Pending

<img src="https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/11-alerta-pending.png" width="700" alt="LatenciaP95Alta en Pending"/>

*Figura 1. LatenciaP95Alta en Pending en los dos servicios*

`LatenciaP95Alta` en **Pending** en los dos servicios, con valores de 0.79 s (mayor que 0.5) y 12 s desde que empezó. En la misma imagen `TasaDeErroresAlta` aún está en Firing: la ventana todavía recordaba los errores que yo acababa de quitar.

### `TasaDeErroresAlta` en Firing

<img src="https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/12-alerta-firing.png" width="700" alt="TasaDeErroresAlta en Firing"/>

*Figura 2. TasaDeErroresAlta en Firing: 30 % en inventario y 20 % en pedidos*

Las dos instancias en **Firing**: 30 % en inventario y 20 % en pedidos. La columna *Value* es el valor medido. El texto `{{ $value | humanizePercentage }}` es la plantilla de la regla, que Prometheus resuelve al generar la alerta (por ejemplo, *30.45% de las peticiones terminan en error 5xx*).

### Panel de errores en el mismo intervalo

<img src="https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/12b-grafana-panel-errores.png" width="700" alt="Panel de errores 5xx en Grafana"/>

*Figura 3. Panel Tasa de errores 5xx en el mismo intervalo de la alerta*

El panel central muestra lo mismo que la alerta, pero en el tiempo: desde las 17:41 ambas curvas cruzan la línea roja del 5 % y se mantienen arriba. La alerta avisa, y el panel muestra desde cuándo y en qué magnitud.

### `LatenciaP95Alta` en Firing

<img src="https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/12c-alerta-latencia-firing.png" width="700" alt="LatenciaP95Alta en Firing"/>

*Figura 4. LatenciaP95Alta en Firing con p95 de 0.80 s*

Las dos instancias en **Firing**, con p95 de 0.80 s. Coincide con los 800 ms simulados más unos pocos de procesamiento. Pedidos casi igual a inventario es la pista de que el problema viene de abajo: pedidos solo espera.

### De nuevo en Inactive

<img src="https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/13-alerta-inactive.png" width="700" alt="Alertas en Inactive"/>

*Figura 5. Las dos reglas de nuevo en Inactive después de DELETE /api/fallas*

Después de `DELETE /api/fallas` las dos reglas regresan a **Inactive**, y así se cierra el ciclo Inactive → Pending → Firing → Inactive.

## ¿Por qué 404 y 409 no disparan la alerta?

Porque son **errores de negocio**: el producto no existe o no hay stock, y el servicio respondió correctamente. La expresión de la alerta filtra `status=~"5.."` para contar solo fallas del servicio. Con el sistema sano, 404 y 409 son cerca del 10 % de las peticiones de pedidos (ver [Métricas](Metricas)); si contaran, la alerta estaría siempre encendida.

## Relación con RED

`TasaDeErroresAlta` vigila la **E** de RED y `LatenciaP95Alta` la **D**. Las dos alertan sobre síntomas que siente el usuario, no sobre CPU o memoria. Durante los incidentes los paneles de recursos no cambiaron (ver [Dashboard](Dashboard)): una alerta de CPU no habría avisado de nada.
