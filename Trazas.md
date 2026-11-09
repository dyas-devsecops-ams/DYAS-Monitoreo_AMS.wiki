# Trazas distribuidas con Jaeger (paso 5)

Una **traza** es el recorrido completo de **una** petición por todos los servicios que toca. Se divide en **spans**: cada span es una operación con inicio y fin, tiene su propio `spanId` y sabe cuál span lo originó (su padre). Todos los spans de una misma petición comparten el mismo `traceId`.

En este taller las trazas las genera Micrometer Tracing con el puente a OpenTelemetry. Cada servicio las envía a Jaeger por **OTLP/HTTP (puerto 4318)**, es decir, por *push*, al contrario de las métricas, que Prometheus va a buscar (*pull*).

**Cómo buscarlas:** en <http://localhost:16686>, *Service* = `pedidos`, *Operation* = `http post /api/pedidos`, **Find Traces**. Las pruebas se hicieron con k6 generando tráfico (10 iteraciones por segundo).

---

## 1. Traza normal

![Traza normal de POST /api/pedidos](https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/09-jaeger-traza-normal.png)

Traza `833b5ff60c9143b16404b703410496eb`: **5.9 ms**, **2 servicios**, **3 spans**, profundidad 3.

| # | Span | Servicio | Duración | Qué representa |
|---|---|---|---|---|
| 1 | `http post /api/pedidos` | pedidos | 5.9 ms | Span **raíz**: la petición completa que llegó de k6 a pedidos. |
| 2 | `http post` | pedidos | 3.8 ms | La llamada **saliente** de pedidos a inventario, hecha con `RestClient`. Es hija del span 1. |
| 3 | `http post /api/inventario/{producto}/reservas` | inventario | 0.74 ms | La misma llamada vista **desde inventario**: la reserva del stock. Es hija del span 2. |

**Lectura de los tiempos:**

- Pedidos usa unos **2 ms propios** (5.9 − 3.8): recibir el pedido, validarlo, contar la métrica `pedidos_total` y responder.
- De los 3.8 ms que pedidos espera a inventario, inventario solo trabaja **0.74 ms**. Los ~3 ms restantes son **red y manejo HTTP** entre los dos contenedores. Eso solo se puede ver comparando el span 2 (visto por quien llama) con el span 3 (visto por quien responde).
- Las primeras trazas después de levantar el stack tardaron ~200 ms porque la JVM estaba "fría". Por eso la captura se tomó con el sistema ya en régimen normal.

### ¿Cómo quedan los dos servicios en la misma traza? Propagación de contexto

1. Llega `POST /api/pedidos`. Como no trae contexto, pedidos crea el **traceId** y el span raíz.
2. Para reservar el stock, pedidos llama a inventario con el `RestClient` construido a partir del **`RestClient.Builder` que inyecta Spring Boot** (`InventarioClienteHttp`). Ese builder viene instrumentado: crea el span 2 y agrega a la petición el encabezado **`traceparent`** del estándar **W3C Trace Context**:

   ```text
   traceparent: 00-<traceId de 32 hex>-<spanId del span 2>-01
   ```

3. Inventario lee el encabezado, **reutiliza el mismo traceId** y crea su span como **hijo** del span 2.
4. Cada servicio envía sus spans a Jaeger por su cuenta. Jaeger los une porque tienen el mismo traceId, y los ordena en árbol con el `parentSpanId`.

Si el cliente se creara con `RestClient.create()`, la llamada funcionaría igual, pero no llevaría `traceparent`. En Jaeger aparecerían **dos trazas separadas**, una por servicio (ver [Reflexion](Reflexion)).

> En Jaeger no aparecen las peticiones a `/actuator/prometheus` ni a `/actuator/health`, aunque Prometheus y Docker las hacen cada pocos segundos: `TrazasConfig` filtra esos spans para no llenar Jaeger de ruido. Sus métricas sí se siguen publicando.

---

## 2. Traza lenta: ¿dónde se fue el tiempo?

Se activó una latencia de 800 ms en el simulador de fallas de inventario:

```sh
curl -s -X POST "http://localhost:8082/api/fallas?latenciaMs=800"
# {"latenciaMs":800,"tasaError":0.0}
```

![Traza lenta con latencia de 800 ms en inventario](https://raw.githubusercontent.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS/main/img/10-jaeger-traza-lenta.png)

Traza `28f1e6bc9600ebade57b112b9ae8c225`: **803 ms**, los mismos 3 spans.

| Span | Servicio | Normal | Con falla | Diferencia |
|---|---|---|---|---|
| `http post /api/pedidos` | pedidos | 5.9 ms | 803 ms | +797 ms |
| `http post` (llamada a inventario) | pedidos | 3.8 ms | 802.2 ms | +798 ms |
| `http post /api/inventario/{producto}/reservas` | inventario | 0.74 ms | **800.5 ms** | **+800 ms** |

**Servicio responsable: `inventario`**, en la operación de **reservas**.

- El span de inventario creció exactamente los 800 ms inyectados. En la captura, la barra naranja de inventario ocupa todo el ancho de la traza.
- Los dos spans de pedidos también duran ~800 ms, pero **no porque pedidos sea lento**: están **esperando** la respuesta de inventario. El tiempo propio de pedidos sigue siendo de menos de 1 ms (803 − 802.2), igual que antes.
- La red tampoco es la causa: entre el span 2 y el span 3 hay ~1.7 ms, del mismo orden que en la traza normal.

Al terminar se revirtió la falla:

```sh
curl -s -X DELETE http://localhost:8082/api/fallas
# {"latenciaMs":0,"tasaError":0.0}
```

---

## Para discutir: si un pedido tarda 2 segundos, ¿cómo saberlo sin trazas?

Sin trazas solo tendríamos:

- **Métricas:** el p95 de pedidos **y** el de inventario suben a la vez (en nuestra prueba, la alerta `LatenciaP95Alta` se disparó para los dos servicios). Se ve que hay lentitud, pero no quién la causa y quién solo la sufre. Habría que deducirlo comparando paneles y suponiendo la dependencia entre servicios.
- **Logs:** habría que agregar a mano logs con marcas de tiempo antes y después de cada llamada, y luego cruzarlos entre servicios, sin un identificador común.

Con la traza, la respuesta está en **una sola pantalla**: cuánto tardó cada paso, en qué servicio y cuál dependía de cuál. Eso es lo que diferencia la observabilidad del monitoreo: el monitoreo avisa que "está lento" y la traza dice **dónde**.
