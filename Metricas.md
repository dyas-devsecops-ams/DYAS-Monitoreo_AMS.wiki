# Métricas y PromQL

**Responsable:** Mateo Ramírez. Datos medidos el 8 de noviembre de 2026 en mi stack local, con k6 generando 10 iteraciones por segundo.

## Qué estoy midiendo y por qué

Cada servicio publica sus métricas en `/actuator/prometheus` y Prometheus las lee cada 5 segundos (modelo *pull*). Las consultas siguen el método **RED**, que resume la salud de un servicio en tres preguntas:

| RED | Pregunta | Consulta |
|---|---|---|
| **Rate** | ¿Cuántas peticiones por segundo atiende? | 3 |
| **Errors** | ¿Qué fracción falla por culpa del servicio? | 5 |
| **Duration** | ¿Cuánto tardan las peticiones? | 6 |

La consulta 7 agrega la mirada de negocio: no pregunta cómo le va a HTTP, sino qué les pasó a los pedidos.

## Targets

<img src="https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/02-targets-up.png" width="700" alt="Targets de Prometheus en UP"/>

*Figura 1. Targets del job tienda: pedidos e inventario en estado UP*

Los dos servicios del job `tienda` (`pedidos:8081` e `inventario:8082`) están en **UP**: Prometheus logra leer su endpoint de métricas en cada scrape, y por eso todo lo que sigue tiene datos.

## Consulta 3: peticiones por segundo (Rate)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

<img src="https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/03-promql-consulta3.png" width="700" alt="Resultado de la consulta 3"/>

*Figura 2. Consulta 3 (Rate): peticiones por segundo de cada servicio*

- **Tipo de métrica:** contador, leído con `rate`. El valor crudo solo crece y depende de cuándo arrancó el servicio; lo que importa es cuánto crece por segundo.
- **Resultado:** `inventario` 20.0 req/s y `pedidos` 18.8 req/s.
- **Lectura:** cuadra con k6. Cada iteración le hace a inventario dos peticiones (consulta de stock y reserva), o sea 2 × 10 = 20. A pedidos le hace un `POST` y, solo si el pedido se confirma, un `GET`; por eso queda un poco por debajo de 20.

## Consulta 5: fracción de errores 5xx (Errors)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*", status=~"5.."}[1m])) / sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

<img src="https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/04-promql-consulta5.png" width="700" alt="Resultado de la consulta 5"/>

*Figura 3. Consulta 5 (Errors): fracción de respuestas 5xx con tasaError=0.3*

- **Tipo de métrica:** cociente entre dos `rate` de contadores.
- **Resultado (con `tasaError=0.3` activo):** `inventario` 0.3155 (31.5 %) y `pedidos` 0.2098 (21 %).
- **Lectura:** inventario falla prácticamente lo que le pedí al simulador (30 %). Pedidos también falla, con `503`, porque depende de inventario: **la falla se propaga**. Su porcentaje es menor porque también atiende `GET /api/pedidos/{id}`, que no llama a inventario y no falla.
- Sin fallas activas la consulta responde *Empty query result*: no existe ninguna serie con estado 5xx que dividir.

### ¿Por qué 404 y 409 no cuentan como errores?

Un `404` (el producto no existe) y un `409` (no hay stock) son **respuestas correctas del sistema a una petición que no se puede cumplir**: el servicio funcionó bien y le dijo la verdad al cliente. Un `5xx`, en cambio, significa que el servicio falló. Solo este último exige que alguien actúe.

La consulta 4 lo demuestra con datos. Con el sistema sano, sin ninguna falla simulada, pedidos recibía:

| Estado | req/s |
|---|---|
| 200 | 8.20 |
| 201 | 8.20 |
| 404 | 0.84 |
| 409 | 0.96 |

Los 404 y 409 suman 1.80 de 18.20 req/s: **cerca del 10 %**. Si contaran como errores, la alerta (umbral 5 %) estaría disparada todo el tiempo con el sistema funcionando perfectamente, y una alerta que siempre suena deja de servir.

## Consulta 6: latencia p95 (Duration)

```promql
histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{uri!~"/actuator.*"}[1m])))
```

<img src="https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/05-promql-consulta6.png" width="700" alt="Resultado de la consulta 6"/>

*Figura 4. Consulta 6 (Duration): latencia p95 de cada servicio*

- **Tipo de métrica:** histograma. `histogram_quantile` estima el percentil a partir de los *buckets* (`le` es el límite superior de cada uno).
- **Resultado (tráfico sano):** `inventario` 0.00095 s (menos de 1 ms) y `pedidos` 0.0027 s (2.7 ms).
- **Lectura:** el 95 % de las peticiones tarda menos que ese valor. Pedidos tarda más porque espera la respuesta de inventario. Con `latenciaMs=800` activo, el mismo p95 subió a unos 800 ms en los dos servicios.

### ¿Por qué p95 y no el promedio?

El promedio mezcla a todos en un solo número y esconde a los usuarios que peor la pasan. En este taller se ve con un cálculo sencillo: durante la falla de latencia, en pedidos solo el `POST` se demora, porque llama a inventario, y el `GET /api/pedidos/{id}` sigue siendo rápido. Con unas 10 de 18.5 peticiones por segundo tardando 800 ms, el promedio se estima en unos 430 ms, **por debajo del umbral de 500 ms**: la alerta no habría sonado, aunque más de la mitad de las peticiones estuviera tardando 800 ms. El p95 sí lo detectó: 800 ms. (El promedio es una estimación mía a partir de las tasas medidas; el p95 sí fue medido.)

## Consulta 7: pedidos por resultado (negocio)

```promql
sum by (resultado) (increase(pedidos_total[5m]))
```

<img src="https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/06-promql-consulta7.png" width="700" alt="Resultado de la consulta 7"/>

*Figura 5. Consulta 7 (negocio): pedidos de los últimos 5 minutos por resultado*

- **Tipo de métrica:** contador propio (`pedidos_total`), leído con `increase` para saber cuántos hubo en los últimos 5 minutos.
- **Resultado (con `tasaError=0.3` activo):** `confirmado` 1752, `error_inventario` 917, `producto_inexistente` 171 y `sin_stock` 160.
- **Lectura:** suman unos 3000 pedidos, justo 10 por segundo durante 300 segundos. `error_inventario` es cerca del 30 %: un dato que le habla al negocio (casi uno de cada tres clientes no pudo comprar). Los decimales del resultado original salen porque `increase` extrapola a toda la ventana.

## Las demás consultas

| # | Consulta | Tipo | Resultado medido (tráfico sano) |
|---|---|---|---|
| 1 | `up{job="tienda"}` | medidor | 1 en los dos servicios: Prometheus logra leerlos. |
| 2 | `http_server_requests_seconds_count{application="pedidos"}` | contador crudo | 6 series, una por combinación de etiquetas. Por ejemplo, 1609 respuestas `201` en `/api/pedidos`. |
| 4 | Peticiones por `application` y `status` | contador con `rate` | Ver la tabla de pedidos arriba. |
| 8 | `inventario_stock` | medidor | Baja a medida que se confirman pedidos. `portatil` en 0, por eso responde 409. |
| 9 | Memoria heap por servicio | medidor | Unos 36.5 MB en inventario y 31.3 MB en pedidos. |
