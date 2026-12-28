# 🧳 Sistema de gestión turística: Python + Neo4j + MongoDB + Redis (Docker)

**Trabajo Integrador · Base de Datos · UNLP · 2025**
Integrantes: Emilio Cerrate · Franco Urricelqui

El trabajo simula el sistema de una agencia de turismo, con usuarios, destinos, hoteles, actividades y reservas. En lugar de guardar todo en una sola base, repartimos la información entre **MongoDB**, **Neo4j** y **Redis** según lo que cada una hace mejor, y las combinamos desde un notebook de Python.

Los datos son de ejemplo y se cargan desde el mismo notebook: 14 usuarios, 12 destinos, 15 hoteles, 17 actividades y 17 reservas.

## 🗃️ Qué guarda cada base

| Base | Qué guarda | Por qué |
|---|---|---|
| **MongoDB** | Usuarios, destinos, hoteles, actividades y reservas | Los documentos pueden tener campos distintos, como las reservas con o sin paquete |
| **Neo4j** | Qué destinos visitó cada usuario y cómo se relacionan los usuarios (amigos, familiares, parejas) | Las preguntas sobre conexiones se resuelven recorriendo el grafo |
| **Redis** | Caché de búsquedas, usuarios conectados y reservas sin concretar | Son datos temporales y de acceso rápido |

## 📁 Estructura del repositorio

```
.
├── notebooks/
│   ├── project.ipynb            # trabajo completo
│   ├── test_connections.ipynb   # prueba de conexión a las tres bases
│   └── test_connections.py
├── python/                      # Dockerfile y dependencias del contenedor de Python
├── docker-compose.yml           # Python, Neo4j, MongoDB y Redis
├── .env.example                 # credenciales de ejemplo
└── README.md
```

## 📝 Partes del trabajo

El notebook `project.ipynb` está dividido en tres partes:

| Parte | Qué hace |
|---|---|
| 1. Carga de datos | Carga las colecciones en MongoDB, el grafo en Neo4j y los datos temporales en Redis |
| 2. Consultas | Resuelve búsquedas, recomendaciones y estadísticas con gráficos |
| 3. Modificación de datos | Actualiza precios y servicios, y elimina destinos, usuarios y relaciones |

## 🚀 Requisitos
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows/Mac) o Docker Engine (Linux)
- `docker compose` (v2+)

> En Windows, si usás WSL2, asegurate de que Docker Desktop tenga activado el backend WSL.

## 🧩 Servicios
- **python**: JupyterLab en `http://localhost:8888` (sin token), con `neo4j`, `pymongo` y `redis` ya instalados.
- **neo4j**: Browser en `http://localhost:7474`, Bolt en `bolt://localhost:7687`.
- **mongo**: Servidor en `mongodb://<user>:<pass>@localhost:27019/`.
- **redis**: Servidor en `redis://:<password>@localhost:6379`.

> Estas direcciones son para conectarse desde tu computadora. Desde los notebooks se usa el nombre del servicio, por ejemplo `mongo:27017`.

## 🔒 Credenciales
Copiá `.env.example` a `.env` sin cambiar los valores, porque el notebook usa los mismos:
```bash
cp .env.example .env
```
Contiene estas credenciales de ejemplo:
```
NEO4J_PASSWORD=neo4j123
MONGO_INITDB_ROOT_USERNAME=admin
MONGO_INITDB_ROOT_PASSWORD=admin123
REDIS_PASSWORD=redis123
```

> El entorno está pensado solo para uso local.

## ▶️ Levantar el entorno
```bash
docker compose up --build
```
La primera vez tarda un poco (descarga imágenes e instala dependencias).

## 📒 Ejecutar el trabajo
1. Abrí `http://localhost:8888`.
2. Si querés comprobar que las tres bases responden, ejecutá `test_connections.ipynb`.
3. Abrí `project.ipynb` y ejecutalo completo, en orden.

## 🧪 Pruebas rápidas desde Python
Dentro de JupyterLab:
```python
# Neo4j
from neo4j import GraphDatabase
driver = GraphDatabase.driver("bolt://neo4j:7687", auth=("neo4j", "neo4j123"))
with driver.session() as s:
    s.run("CREATE (:City {name:'La Plata'})")
    print(s.run("MATCH (n:City) RETURN count(n) AS c").single()["c"])

# MongoDB
from pymongo import MongoClient
client = MongoClient("mongodb://admin:admin123@mongo:27017/")
db = client["clase"]
db.alumnos.insert_one({"nombre":"Edu","tema":"Grafos"})
print(db.alumnos.count_documents({}))

# Redis
import redis
r = redis.Redis(host="redis", port=6379, password="redis123", decode_responses=True)
r.set("saludo","hola")
print(r.get("saludo"))
```

## ⏹️ Apagar y borrar contenedores
```bash
docker compose down
```
Para borrar volúmenes (datos persistentes), agregá `-v`:
```bash
docker compose down -v
```

## 🧠 Decisiones principales
- **Neo4j solo para relaciones:** los nodos tienen la información básica, y el detalle completo queda en MongoDB.
- **Caché:** las consultas cacheadas primero buscan el resultado en Redis. Si no está, consultan la base que corresponde y lo guardan para la próxima vez.
- **Usuarios conectados:** cada sesión es una clave que vence sola, para simular que el usuario se desconecta.
- **Eliminaciones:** al borrar un usuario o un destino se borran también sus datos asociados en las tres bases. En el caso de un destino, se conservan las reservas ya hechas.

## 📊 Resultados principales
- **Recomendaciones:** el sistema sugiere destinos que visitaron los amigos de un usuario, y también destinos que no visitaron ni él ni sus amigos.
- **Consultas que combinan bases:** las recomendaciones salen de Neo4j, quedan guardadas en Redis y se usan para buscar los hoteles en MongoDB.
- **Agregaciones en MongoDB:** cantidad de reservas por usuario, incluidos los que no tienen ninguna, y actividades más populares.
- **Destino más visitado:** Bariloche, con 5 visitas.

## ⚠️ Limitaciones
- La caché de búsquedas no vence ni se actualiza cuando cambian los datos, así que puede devolver resultados viejos.
- La coherencia entre las tres bases se mantiene desde el código. Si una eliminación falla a la mitad, no se deshace sola.
- Con tan pocos datos no medimos cuánto mejora el tiempo de respuesta con la caché.

## 💡 Tips
- Si `7474`/`7687`/`27019`/`6379`/`8888` están ocupados, cambiá los puertos publicados en `docker-compose.yml`.
- Los datos **persisten** en los volúmenes de Docker. Antes de volver a ejecutar `project.ipynb`, hacé `docker compose down -v` para no duplicar los documentos.
