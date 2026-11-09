# Dashboard en Grafana

**Responsable:** Mateo Ramírez.

## El dashboard con tráfico

<img src="https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/07-grafana-dashboard.png" width="700" alt="Dashboard Tienda - Observabilidad"/>

*Figura 1. Dashboard Tienda - Observabilidad con tráfico de k6 y los dos incidentes provocados*

Esta captura cubre la última hora con k6 generando tráfico. Se distinguen los dos incidentes que provoqué a propósito: errores del 30 % entre las 17:41 y las 17:49, y latencia de 800 ms entre las 17:49 y las 17:52.

## Qué muestra cada panel

| Fila | Panel | RED / USE | Qué se lee en la captura |
|---|---|---|---|
| Tráfico HTTP | Peticiones por segundo | Rate | Inventario estable en 20 req/s. Pedidos baja a unas 16 durante los errores: sin `201` no hay `GET` de seguimiento, así que cae el tráfico. |
| | Tasa de errores 5xx | Errors | Sube a cerca del 30 % en inventario y 20 % en pedidos, muy por encima de la línea roja del 5 %. Vuelve a 0 al quitar la falla. |
| | Latencia p95 | Duration | Normalmente unos milisegundos. Salta a 800 ms durante la falla y cruza la línea roja de 500 ms. |
| | Peticiones por endpoint y código | Rate + Errors | Desglose fino: aparecen las series `500` y `503` solo durante el incidente, mientras `404` y `409` siguen presentes siempre. |
| Métricas de negocio | Pedidos por resultado | negocio | Durante los errores aparece `error_inventario` y baja `confirmado`. Es el impacto real en las ventas. |
| | Stock del inventario | negocio | Las líneas bajan lentamente porque cada pedido confirmado reserva unidades. `portatil` se mantiene en 0. |
| JVM | Memoria heap usada | USE (recursos) | Forma de sierra: sube mientras se crean objetos y baja cuando el recolector de basura la libera. Es normal. |
| | Uso de CPU del proceso | USE (recursos) | Pico al arrancar y luego por debajo del 2 %. El incidente no se debe a falta de recursos. |

Una observación útil: la CPU y la memoria no cambiaron durante los incidentes, pero los paneles de errores y latencia sí. Por eso conviene alertar sobre **síntomas que siente el usuario** y no sobre recursos.

## Panel propio: peticiones por endpoint de inventario

<img src="https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/08-grafana-panel-nuevo.png" width="700" alt="Panel propio de inventario"/>

*Figura 2. Panel propio: peticiones por segundo de cada endpoint de inventario*

```promql
sum by (uri) (rate(http_server_requests_seconds_count{application="inventario", uri!~"/actuator.*"}[1m]))
```

- **Qué aporta:** el panel general de *Rate* dice cuánto tráfico tiene inventario, y este dice **hacia dónde va**. Si un día una reserva dispara el tráfico, aquí se ve qué endpoint es.
- **Cómo se lee:** en tráfico sano, `/api/inventario/{producto}` y `/api/inventario/{producto}/reservas` van a 10 req/s cada uno, porque cada iteración de k6 hace una petición a cada uno. `/api/fallas` solo aparece cuando se activa el simulador.
- En la captura las líneas están subiendo porque se tomó recién levantado el stack, cuando la ventana `[1m]` apenas se estaba llenando.

## Dashboards como código

El panel no vive solo en la base de datos de Grafana: está en [`grafana/dashboards/tienda.json`](https://github.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/blob/main/grafana/dashboards/tienda.json), versionado en Git.

Lo creé desde la interfaz, lo guardé y obtuve el modelo JSON desde la API HTTP de Grafana (`/api/dashboards/uid/tienda-observabilidad`), porque la opción de exportar no me apareció en el menú. Es el mismo modelo que Grafana guardó; revisé que los 11 paneles originales y sus consultas quedaran intactos.

Para probar que sobrevive ejecuté `docker compose down -v`, que borra los volúmenes y con ellos la base de datos de Grafana, y luego `docker compose up -d`. El dashboard volvió con los 12 paneles: como la base de datos estaba vacía, el panel solo pudo salir del archivo del repositorio. La captura de arriba es posterior a esa recreación, y por eso Grafana aparece sin sesión iniciada.
