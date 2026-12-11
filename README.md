# Country Chaos: Egypt

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%2B-4169E1?logo=postgresql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-5.x-008CC1?logo=neo4j&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-8.x-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose%20V2-2496ED?logo=docker&logoColor=white)

Juego web de estrategia epidemiológica por turnos ambientado en **Egipto**, diseñado sobre una arquitectura de **persistencia políglota** que combina **PostgreSQL**, **Neo4j** y **Redis** detrás de una API REST en **FastAPI** y una interfaz viva en **HTML5, CSS3, JavaScript modular y SVG**.

El jugador selecciona uno de cuatro agentes biológicos (`VIRUS`, `BACTERIA`, `HONGO`, `PARASITO`), elige la ciudad del paciente cero entre 15 centros urbanos reales de Egipto y evoluciona el patógeno a través de un árbol de mutaciones con prerrequisitos y exclusiones mutuas, mientras el país responde de forma autónoma restringiendo rutas, gestionando presión económica e investigando una cura.

![Interfaz de juego en vivo](docs/imagenes/ui_03_juego_vivo.png)

---

## Arquitectura Políglota

El sistema desacopla completamente la interfaz web del almacenamiento mediante **FastAPI** y el patrón **Puertos y Adaptadores (`GraphPort`)**, asignando a cada motor de base de datos el patrón de datos para el que está optimizado:

![Arquitectura del sistema](docs/imagenes/diag_01_arquitectura.png)

| Motor | Rol en el sistema | Datos gestionados |
| :--- | :--- | :--- |
| **PostgreSQL** | Fuente de verdad relacional (ACID) | Jugadores, enfermedades, partidas, historial diario por ciudad (`sanos`, `infectados`, `muertos`, `puntos_ganados`), historial global diario, noticias del país y ranking histórico. |
| **Neo4j** | Fuente de verdad topológica y evolutiva | Mapa de Egipto (`15 :Ciudad`, `35 :CONECTADA_CON`), catálogo de `4 :Agente` y `60 :Mutacion` (`:REQUIERE`, `:EXCLUYE`), estado dinámico aislado por partida (`:Enfermedad`, `:RUTA_PARTIDA`, `:ADQUIRIO`) y cadena de contagio (`:CONTAGIO_A`). |
| **Redis** | Capa de caché *Cache-Aside* en RAM | Consultas frecuentes y agregaciones costosas (`ranking:partidas:*`, `partida:<id>:estado`, `resumen_dia`, `noticias`, `rutas`, `mutaciones` y `catalogo:*`) con TTL explícito, invalidación activa y degradación segura ante fallos. |
| **FastAPI** | Orquestador REST + motor de simulación | Validación Pydantic, motor epidemiológico por turnos, respuesta autónoma de Egipto, compensación distribuida (*Saga*) entre PostgreSQL/Neo4j y servicio de estáticos en `/web/`. |

---

## Aspectos Técnicos Destacados

### PostgreSQL — Integridad, Índices y Rendimiento
- **Esquema normalizado de 6 tablas** con restricciones `CHECK` de dominio (incluyendo `chk_estado_fecha_fin` para coherencia de fechas de cierre) y relación 1:1 estricta `partidas ↔ enfermedades`.
- **Índices orientados a patrones de consulta:** `UNIQUE (id_partida, dia, ciudad_nombre)` con `id_partida` como columna líder del árbol B-Tree, más índices explícitos sobre llaves foráneas (`partidas(id_jugador)`, `partidas(estado_partida)`) y `noticia_pais(id_partida, dia DESC)`.
- **Pool ligero de conexiones (`LifoQueue` + `threading.Lock`)** en `feature/persistence/postgres/connection.py` con limpieza automática de transacciones y cierre ordenado (`atexit`).
- **Inserciones multi-fila en lote** (`INSERT ... VALUES (...), (...) RETURNING ...`) dentro de transacciones atómicas por turno (`registrar_avance_dia`).

### Neo4j — Modelado de Grafos e Integridad en Cypher
- **Separación entre catálogo compartido y subgrafo dinámico por partida**, garantizando aislamiento total en partidas simultáneas mediante propiedades `id_partida`.
- **Índices nativos de relación (Neo4j 5)** sobre `:RUTA_PARTIDA (id_partida, id_ruta)` y `:CONTAGIO_A (id_partida)` para evitar degradación por nodos densos (*Supernodes*).
- **Validación atómica en Cypher:** tanto la consulta de mutaciones disponibles como la escritura `:ADQUIRIO` validan directamente en el grafo prerrequisitos (`:REQUIERE`) y exclusiones mutuas bidireccionales (`:EXCLUYE`), evitando condiciones de carrera (*TOCTOU*).
- **Carga inicial 100 % idempotente** (`feature/neo4j/seed.py`) basada en restricciones `UNIQUE` y sentencias `MERGE`.

| Mapa de Egipto en Neo4j | Árbol de Mutaciones (`VIRUS`) |
| :---: | :---: |
| ![Mapa de Egipto en Neo4j](docs/imagenes/neo4j_01_mapa_egipto.png) | ![Árbol de mutaciones en Neo4j](docs/imagenes/neo4j_02_arbol_mutaciones.png) |

### Redis — Caché Real con Observabilidad y Resiliencia
- **Patrón Cache-Aside** con objeto centinela `CACHE_MISS` para distinguir claves ausentes de resultados vacíos válidos (`[]` o `{}`).
- **Invalidación no bloqueante** por patrón mediante `SCAN` (`scan_iter` por lotes de 100) en lugar de `KEYS *`, ejecutada una sola vez al finalizar bloques multi-día.
- **Observabilidad integrada:** cabeceras HTTP `X-Cache-Hit`, `X-Cache-Source`, `X-Cache-Elapsed-Ms` y endpoint de métricas en vivo `GET /api/cache/stats`.
- **Tolerancia a fallos:** timeouts cortos (`1s`) con degradación transparente hacia PostgreSQL/Neo4j si Redis deja de estar disponible.

### Motor de Simulación, Consistencia y Visualización
- **4 agentes biológicamente diferenciados** con sensibilidad específica a densidad, higiene, agua potable, humedad, clima, altitud y afinidad por 4 tipos de ruta (`CARRETERA`, `FLUVIAL`, `AEREO`, `MARITIMO`).
- **Redondeo estocástico insesgado** (`_redondeo_estocastico`) para modelar contagios y mortalidad discretos sin artefactos numéricos en poblaciones pequeñas.
- **Respuesta autónoma de Egipto:** detección ponderada por el sigilo efectivo del agente, 4 niveles de alerta (`NORMAL → VIGILANCIA → ALERTA → EMERGENCIA`), cierre gradual de rutas priorizado por patógeno con flujo residual mínimo, reapertura parcial por presión económica y avance dinámico de la cura.
- **Compensación distribuida (estilo Saga):** reversión automática en PostgreSQL si una escritura asociada en Neo4j falla al crear una partida o adquirir una mutación.
- **Frontend modular sin frameworks:** separación visual de rutas paralelas mediante **curvas cuadráticas de Bézier** en SVG, grafo final jerárquico real basado en `:REQUIERE` con **curvas cúbicas de Bézier**, cola de compra anti-colisión y controles de velocidad de simulación (`1x`, `3x`, `5x`, `+5d`, `+10d`).

---

## Estructura del Proyecto

```text
country-chaos-egypt/
├── feature/
│   ├── backend/
│   │   ├── config/          # Configuración y variables de entorno
│   │   ├── engine/          # Motor diario, respuesta autónoma, catálogo y GraphPort
│   │   ├── models/          # Esquemas Pydantic de request/response
│   │   ├── routes/          # Endpoints FastAPI (/api/*)
│   │   ├── services/        # Orquestación políglota, caché y compensación Saga
│   │   ├── tests/           # Pruebas E2E de la API
│   │   └── main.py          # Punto de entrada FastAPI + montaje de /web/
│   ├── neo4j/
│   │   ├── data/            # egypt_catalog.json (15 ciudades, 35 rutas, 4 agentes, 60 mutaciones)
│   │   ├── queries/         # constraints.cypher, seed.cypher, catalog_queries.cypher, game_queries.cypher
│   │   ├── repositories/    # Repositorios Cypher y Neo4jGraphProvider
│   │   ├── tests/           # Pruebas de integración contra Neo4j
│   │   ├── connection.py
│   │   └── seed.py
│   └── persistence/
│       ├── postgres/
│       │   ├── repositories/# Repositorios CRUD parametrizados y ranking SQL
│       │   ├── scripts/     # init.sql (6 tablas, checks e índices)
│       │   └── connection.py# Pool ligero de conexiones + transacciones
│       ├── redis/
│       │   ├── services/    # CacheService (genérico) y GameCacheService (dominio)
│       │   └── connection.py
│       └── tests/           # Pruebas de PostgreSQL, Ranking y Redis
├── frontend/
│   ├── assets/              # Fuentes, iconos e ilustraciones
│   ├── components/          # mapa-egipto.js (marcadores y rutas Bézier SVG)
│   ├── css/                 # Hojas de estilo modulares y variables CSS
│   ├── js/                  # api.js, menu.js, paciente-cero.js, juego.js, fin-partida.js, ranking.js
│   ├── pages/               # Pantallas secundarias HTML5
│   └── index.html
├── docs/
│   ├── diagramas/           # Diagramas editables en draw.io
│   └── imagenes/            # Diagramas exportados y capturas del sistema
├── compose.yaml             # Servicios Docker para Neo4j y Redis
├── requirements.txt
└── .env.example
```

---

## Instalación y Ejecución Rápida

### Requisitos previos
- Python **3.12+**
- Docker Desktop (Docker Compose V2)
- PostgreSQL **16+** local

### 1. Clonar e instalar dependencias

```powershell
git clone https://github.com/VilladaV/country-chaos-egypt.git
cd country-chaos-egypt
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### 2. Configurar variables de entorno

```powershell
Copy-Item .env.example .env
```

Ajusta las credenciales locales de PostgreSQL, Neo4j y Redis en `.env`.

### 3. Iniciar servicios y cargar esquemas

```powershell
# Levantar Neo4j y Redis en Docker
docker compose up -d

# Crear la base 'country_chaos' en PostgreSQL y ejecutar:
# feature/persistence/postgres/scripts/init.sql

# Cargar catálogo inicial, constraints e índices en Neo4j (idempotente)
python -m feature.neo4j.seed
```

### 4. Ejecutar la aplicación

```powershell
python -m uvicorn feature.backend.main:app --reload
```

| Recurso | URL |
| :--- | :--- |
| **Aplicación web (Juego)** | http://127.0.0.1:8000/web/ |
| **Documentación interactiva (Swagger)** | http://127.0.0.1:8000/docs |
| **Health Check (PostgreSQL, Neo4j, Redis)** | http://127.0.0.1:8000/api/health |
| **Métricas del caché Redis** | http://127.0.0.1:8000/api/cache/stats |
| **Neo4j Browser** | http://localhost:7474 |

---

## Endpoints Principales de la API

| Grupo | Método y ruta | Descripción |
| :--- | :--- | :--- |
| Sistema | `GET /api/health` | Verifica conectividad real con PostgreSQL, Redis y Neo4j. |
| Sistema | `GET /api/cache/stats` | Métricas en vivo de hits, misses, consultas a BD, errores e invalidaciones. |
| Catálogo | `GET /api/catalogo/agentes` | Los 4 agentes biológicos y sus parámetros base. |
| Catálogo | `GET /api/catalogo/ciudades` | Las 15 ciudades de Egipto con atributos epidemiológicos. |
| Catálogo | `GET /api/catalogo/rutas` | Las 35 conexiones base entre ciudades. |
| Catálogo | `GET /api/catalogo/mutaciones/{agente}` | Árbol de 15 mutaciones para el agente indicado. |
| Partidas | `POST /api/partidas` | Inicia una nueva partida en PostgreSQL y Neo4j (día 0). |
| Partidas | `GET /api/partidas/{id}/estado` | Snapshot completo: indicadores, ciudades, rutas, mutaciones y noticias. |
| Partidas | `POST /api/partidas/{id}/avanzar-dia` | Ejecuta de `1` a `30` días de simulación y respuesta autónoma. |
| Partidas | `GET / POST /api/partidas/{id}/mutaciones` | Consulta disponibilidad o adquiere una mutación en Neo4j. |
| Partidas | `GET /api/partidas/{id}/evolucion` | Grafo de mutaciones adquiridas y cadena de contagio (`:CONTAGIO_A`). |
| Partidas | `GET /api/partidas/{id}/noticias` | Feed cronológico de decisiones de Egipto (cacheado en Redis). |
| Partidas | `GET /api/partidas/{id}/resumen-final` | Consolidado final para el resumen y árbol evolutivo SVG. |
| Ranking | `GET /api/ranking` | Historial y ranking con filtros por agente/estado y caché Redis. |

---

## Pruebas Automatizadas

Con PostgreSQL, Neo4j y Redis activos, ejecuta las 5 suites (29 pruebas de integración y E2E):

```powershell
python -m unittest `
    feature.persistence.tests.test_postgres_repositories `
    feature.persistence.tests.test_ranking_repository `
    feature.persistence.tests.test_redis_cache `
    feature.neo4j.tests.test_neo4j_repositories `
    feature.backend.tests.test_backend_api -v
```

---

## Colaboradores

Proyecto desarrollado colaborativamente con conservación íntegra del historial de commits y autoría:

- **Johan Villada** (`@VilladaV`) — Arquitectura, Backend FastAPI, Motor de Simulación, Respuesta Autónoma e Integración
- **Juan Camilo Pulgarín** (`@JuanCa240`) — Interfaz Web (Frontend), Diseño Visual, Mapa Interactivo y Narrativa
- **Alejandro Díaz** (`@GuppyProg1`) — Modelado en Neo4j, Consultas Cypher y Repositorios de Grafo
- **Tomás Restrepo** (`@TomasRestrepC`) — Esquema PostgreSQL, Repositorios Relacionales y Caché Redis
