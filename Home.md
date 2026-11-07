# Taller de Monitoreo y Observabilidad

**Curso:** Diseño y Arquitectura de Software, Ingeniería Informática, Universidad de La Sabana
**Profesor:** César Augusto Vega Fernández
**Entrega:** 8 de noviembre de 2026

## Integrantes

| Nombre | Correo institucional | GitHub | Responsabilidad |
|---|---|---|---|
| Santiago Escobar | santiagoesga@unisabana.edu.co | [DrearSanti](https://github.com/DrearSanti) | Repositorio, stack, Home y Arquitectura, ensamblaje de la wiki |
| Mateo Ramírez | mateoraca@unisabana.edu.co | [technologybyteo](https://github.com/technologybyteo) | Métricas y PromQL, dashboard, alertas |
| Antonio Benítez | antonioberu@unisabana.edu.co | [antobeni07](https://github.com/antobeni07) | Trazas, correlación de logs y reflexión |

## Propósito del taller

Una aplicación que funciona en el computador del desarrollador no dice nada sobre cómo se comporta cuando ya está desplegada. En este taller tomamos una tienda pequeña de dos servicios (`pedidos` e `inventario`, en Java 21 con Spring Boot) y le montamos alrededor un stack de observabilidad para responder tres preguntas con datos y no con suposiciones:

1. **¿Está funcionando bien?** Métricas en Prometheus y un dashboard en Grafana (cuántas peticiones llegan, cuántas fallan y cuánto tardan).
2. **¿Nos enteramos cuando algo se daña?** Reglas de alerta que pasan de *Inactive* a *Pending* y a *Firing*.
3. **¿Dónde está la falla?** Trazas distribuidas en Jaeger y logs que comparten el mismo `traceId`.

Para comprobarlo provocamos errores y latencia en el inventario con el simulador de fallas y seguimos el problema desde la alerta hasta la línea de log que lo explica.

## Cómo reproducirlo

```sh
git clone https://github.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS.git
cd DYAS-Monitoreo_AMS
mvn -B verify                    # 47 pruebas, cobertura >= 80 %
docker compose up -d --build     # levanta los 5 contenedores
docker compose run --rm k6       # genera tráfico durante 5 minutos
docker compose down -v           # apaga todo y borra los datos
```

## Contenido de la wiki

| Página | Qué contiene | Rúbrica |
|---|---|---|
| [Arquitectura](Arquitectura) | Diagrama propio del stack, qué hace cada componente y cómo viajan métricas y trazas | Repositorio y stack |
| [Métricas](Metricas) | Targets en UP y consultas PromQL del paso 3 con su interpretación | Métricas y PromQL |
| [Dashboard](Dashboard) | Dashboard *Tienda - Observabilidad* con tráfico y el panel nuevo del equipo | Dashboard en Grafana |
| [Trazas](Trazas) | Traza normal y traza lenta con los spans de los dos servicios | Trazas distribuidas |
| [Alertas](Alertas) | Ciclo Inactive, Pending, Firing e Inactive de las dos alertas | Alertas |
| [Correlación](Correlacion) | Recorrido métrica, log y traza con el mismo traceId | Correlación de logs y trazas |
| [Reflexión](Reflexion) | Respuestas a las preguntas del taller y conexión con la entrega 3 | Reflexión técnica |

## Enlaces

- Repositorio del equipo: <https://github.com/dyas-devsecops-ams/DYAS-Monitoreo_AMS>
- Repositorio base del taller: <https://github.com/CesarAVegaF312/DYAS-Monitoreo>
