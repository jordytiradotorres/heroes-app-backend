# Heroes App Backend

API REST para consultar y gestionar un catálogo de héroes y villanos. Desarrollada con **NestJS y TypeScript**, expone información de personajes, búsqueda por atributos, paginación y estadísticas para su consumo desde una aplicación frontend.

[Explorar el catálogo desplegado](https://heroes-app-backend-p9k5.onrender.com/api/heroes) · [Consultar estadísticas](https://heroes-app-backend-p9k5.onrender.com/api/heroes/summary)

## Funcionalidades

- Listado paginado con filtro por categoría.
- Consulta de personajes por ID o slug.
- Búsqueda combinada por nombre o alias, equipo, categoría, universo, estado y fuerza mínima.
- Resumen del catálogo: totales de héroes y villanos, personaje más fuerte y personaje más inteligente.
- Creación y eliminación de personajes en memoria.
- Validación de entradas mediante DTOs y un `ValidationPipe` global.
- Imágenes de personajes servidas como archivos estáticos.
- CORS habilitado para integrar clientes frontend.

## Tecnologías

| Área | Herramientas |
| --- | --- |
| Lenguaje | TypeScript |
| Backend | Node.js, NestJS 11 y adaptador Express |
| Validación | class-validator y class-transformer |
| Datos | Catálogo inicial en TypeScript y almacenamiento en memoria |
| Herramientas | Nest CLI, ESLint y Prettier |
| Despliegue | Render |

## Ejecutar en local

### Requisitos

- Node.js 20 o superior, compatible con NestJS 11.
- npm y Git.

No requiere base de datos, Docker ni credenciales externas.

```bash
git clone https://github.com/jordytiradotorres/heroes-app-backend.git
cd heroes-app-backend
npm ci
npm run start:dev
```

La API queda disponible en **http://localhost:3000/api/heroes**. El modo de desarrollo recompila y reinicia el servidor cuando cambian los archivos.

### Configuración

| Variable | Valor predeterminado | Uso |
| --- | --- | --- |
| `PORT` | `3000` | Puerto HTTP del servidor |

`PORT` se lee desde el entorno del proceso. La aplicación no incorpora un cargador de archivos `.env`; no es necesario crear uno para ejecutarla.

Para cambiar el puerto en PowerShell:

```powershell
$env:PORT = '3001'
npm run start:dev
```

En Bash:

```bash
PORT=3001 npm run start:dev
```

### Compilar y ejecutar

```bash
npm run build
npm run start:prod
```

La compilación genera `dist/`. Conserva también la carpeta `public/`, utilizada para servir imágenes y la página estática de inicio.

## API

Todas las rutas de negocio utilizan el prefijo **`/api`**.

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/api/heroes` | Lista paginada de personajes |
| `GET` | `/api/heroes/summary` | Estadísticas del catálogo |
| `GET` | `/api/heroes/search` | Búsqueda por uno o varios atributos |
| `GET` | `/api/heroes/:idOrSlug` | Detalle por ID o slug |
| `POST` | `/api/heroes` | Crea un personaje en memoria |
| `PATCH` | `/api/heroes/:idOrSlug` | Devuelve el personaje combinado con los campos enviados; actualmente no guarda la modificación |
| `DELETE` | `/api/heroes/:id` | Elimina un personaje por ID en memoria |

### Listado y paginación

```http
GET /api/heroes?limit=6&offset=0&category=Hero
```

| Parámetro | Predeterminado | Comportamiento |
| --- | --- | --- |
| `limit` | `6` | Cantidad de resultados; mínimo `1` |
| `offset` | `0` | Cantidad de registros que se omiten; mínimo `0` |
| `category` | `all` | Coincidencia exacta sin distinguir mayúsculas; por ejemplo, `Hero` o `Villain` |

La respuesta contiene `total`, `pages` y el arreglo `heroes`.

### Búsqueda y detalle

```http
GET /api/heroes/search?name=batman&universe=DC&strength=5
GET /api/heroes/clark-kent
GET /api/heroes/1
```

La búsqueda admite `name`, `team`, `category`, `universe`, `status` y `strength`. Los filtros se combinan: los textos utilizan coincidencias parciales sin distinguir mayúsculas y `strength` indica la fuerza mínima. `name` consulta tanto el nombre como el alias. Los resultados se devuelven en un arreglo ordenado por nombre.

Envía al menos un filtro de búsqueda; una consulta sin filtros devuelve `400 Bad Request`.

### Crear un personaje

Envía un `POST /api/heroes` con `Content-Type: application/json` y este formato:

```json
{
  "name": "Aurora Vega",
  "slug": "aurora-vega",
  "alias": "Aurora",
  "powers": ["Control de la luz", "Vuelo"],
  "description": "Protectora de una ciudad costera.",
  "strength": 7,
  "intelligence": 8,
  "speed": 9,
  "durability": 6,
  "team": "Guardianes del Alba",
  "image": "1.jpeg",
  "firstAppearance": "2025",
  "status": "Active",
  "category": "Hero",
  "universe": "Original"
}
```

Todos los campos del ejemplo son requeridos por el DTO de creación. El servidor asigna el `id` y genera el `slug` a partir del nombre, aunque el DTO también exige recibir `slug`. Los atributos numéricos no tienen un rango máximo definido en la validación actual.

Los campos no declarados en los DTOs se rechazan con `400 Bad Request`. Si el personaje solicitado no existe, la API devuelve `404 Not Found`.

### Imágenes

El campo `image` contiene el nombre del archivo. Para `1.jpeg`, la URL es:

- Local: `http://localhost:3000/images/1.jpeg`
- Render: [Ver imagen de ejemplo](https://heroes-app-backend-p9k5.onrender.com/images/1.jpeg)

## Despliegue en Render

**URL del servicio:** https://heroes-app-backend-p9k5.onrender.com/

La raíz muestra una página estática básica; para consultar los datos utiliza **`/api/heroes`**.

Para desplegar el repositorio como un servicio web de Node.js:

| Configuración | Valor |
| --- | --- |
| Build command | `npm ci && npm run build` |
| Start command | `npm run start:prod` |
| Puerto | El asignado por Render mediante `PORT` |

## Estructura

```text
src/
├── main.ts                  # Inicio, CORS, prefijo /api y validación global
├── app.module.ts            # Módulos y configuración de archivos estáticos
├── common/dto/              # Parámetros de paginación
├── data/heroes.data.ts      # Catálogo inicial
└── heroes/
    ├── dto/                 # Creación, actualización y búsqueda
    ├── entities/            # Modelo de personaje
    ├── heroes.controller.ts # Rutas HTTP
    ├── heroes.service.ts    # Consultas y operaciones en memoria
    └── heroes.module.ts
public/
├── images/                  # Imágenes del catálogo
└── index.html               # Página estática de inicio
```

## Comandos disponibles

| Comando | Uso |
| --- | --- |
| `npm run start:dev` | Desarrollo con recompilación automática |
| `npm start` | Inicio mediante Nest CLI |
| `npm run start:debug` | Desarrollo con depurador |
| `npm run build` | Compilación a JavaScript |
| `npm run start:prod` | Ejecución de la compilación |
| `npm run lint` | ESLint con corrección automática |
| `npm run format` | Formato con Prettier |

El repositorio incluye configuración y scripts de Jest, pero actualmente no contiene archivos de pruebas. El script `test:e2e` referencia una configuración que todavía no está incluida. Por ello, esos scripts no representan una suite de pruebas implementada.

## Alcance actual

Los datos se cargan desde `src/data/heroes.data.ts` al iniciar el proceso. Las altas y bajas se conservan únicamente durante esa ejecución y se restablecen al reiniciar o redesplegar. Las instancias independientes no comparten cambios.

El endpoint `PATCH` construye y devuelve una respuesta con las modificaciones, pero no actualiza el catálogo almacenado. La API tampoco implementa autenticación ni autorización. Su alcance actual es servir como backend de demostración e integración frontend.

## Autor

**Jordy Tirado Torres** · [GitHub](https://github.com/jordytiradotorres) · [LinkedIn](https://www.linkedin.com/in/jordytiradotorres-developer/)
