# Arquitectura del código

Esta guía describe la estructura actual del repositorio. Las rutas citadas son relativas a su raíz. El código y las comprobaciones ejecutadas para una versión concreta son la evidencia definitiva de su comportamiento.

## Vista general

```mermaid
flowchart LR
  V[SPA Vue: vistas] --> S[Servicios por dominio]
  S --> H[HttpClient / axios]
  H -->|Bearer y REST| G[Guard de Nest]
  G --> C[Controladores y DTO]
  C --> D[Servicios Nest]
  D --> R[Repositorios TypeORM]
  R --> DB[(SQLite)]
  N[Nuxt: páginas] --> A[API Nitro]
  A --> F[Datos de propiedades en server/data]
  B[Blog Nuxt] --> L[Artículos locales]
  T[Herramientas Nuxt] --> U[Calculadora y FAQ]
```

La SPA y Nuxt son aplicaciones diferentes. La SPA consume la API Nest. Nuxt cumple el ejercicio híbrido con datos de propiedades propios en su carpeta `server/`; no consulta Nest para ese listado.

## Raíz y herramientas

| Ruta | Responsabilidad |
|---|---|
| `frontend/` | SPA Vue 3 y TypeScript. |
| `backend/` | API Nest, TypeORM y SQLite. |
| `nuxt/` | Aplicación híbrida Nuxt 4. |
| `docs/` | Guía de estilo, reglas y diagramas del repositorio. |
| `docker-compose.yml` | Configura los tres servicios y el volumen SQLite. |
| `.github/workflows/` | Comprobaciones CI por aplicación. |

La versión de Node seleccionada es 26 y los manifiestos fijan pnpm 11.10.0. Cada aplicación tiene su `package.json` y `pnpm-lock.yaml`. Los Dockerfiles usan compilación en varias etapas: no se versionan `dist/`, `.nuxt/` ni `.output/`. La imagen Vue compila con Node y sirve el resultado con nginx; `nginx.conf` devuelve `index.html` para rutas del router.

## SPA: inicio y navegación

`frontend/src/main.ts` crea Vue, registra una instancia de Pinia mediante `PiniaConfig.init()`, restaura el token si hay sesión, configura el manejo de respuestas 401 y registra el router. `PiniaConfig` intenta recuperar y guardar el estado en `localStorage`; un fallo de almacenamiento no impide iniciar la aplicación.

`frontend/src/router/index.ts` importa las vistas de forma estática. Las rutas declaran `requiresAuth` o `requiresAdmin` cuando corresponde. Los guards orientan la navegación, pero no son la autoridad de seguridad: la API vuelve a comprobar identidad, rol y propiedad.

Las vistas gestionan estado y eventos de pantalla. Los componentes como `SelectField`, `FilterSelect`, `ChartCard`, `StatCard` y `StatusBadge` presentan datos reutilizables; las tablas son específicas de sus vistas. `frontend/src/utils/finance.ts` agrupa cálculos, mientras `format.ts` ayuda con presentación y `enums/badge-tones.ts` con tonos de estados.

## Contratos, servicios y transporte

Las cuatro entidades principales son `User`, `Property`, `Contract` y `Transaction`. Sus interfaces están en `frontend/src/interfaces/`, los DTO de creación en `frontend/src/dtos/` y los enums en archivos separados de `frontend/src/enums/`. Una propiedad usa `userId`; contratos y transacciones se relacionan con una propiedad por `propertyId`.

Las vistas llaman clases de `frontend/src/services/`. Estas usan `frontend/src/utils/HttpClient.ts`, que centraliza axios, la URL base y el encabezado de autorización. `VITE_API_BASE_URL` se incorpora al construir la SPA; cambiar solo la variable de un contenedor ya construido no cambia el JavaScript generado.

## Sesión y seguridad de la API

`POST /api/users/login` recibe correo y contraseña en el cuerpo y devuelve `{ user, token }`. El backend verifica el hash con `PasswordHasher` (`bcryptjs`) y no incluye la contraseña en el usuario de respuesta. Una migración trata las contraseñas antiguas en texto plano.

`AuthService` crea un token opaco aleatorio con vigencia de 12 horas y lo guarda en memoria. El cliente lo envía como `Authorization: Bearer ...`. `AuthGuard` comprueba la sesión; el usuario y su rol se consultan en SQLite, y las operaciones de propiedades, contratos y transacciones comprueban pertenencia. `POST /api/users/logout` revoca el token. Al reiniciar el backend las sesiones se pierden; el estado guardado en el navegador no las recrea y una respuesta 401 limpia la sesión local. El almacenamiento del token en el navegador exige proteger la aplicación frente a ejecución de scripts no confiables.

## Backend y persistencia

Cada dominio de `backend/src/` contiene módulo, controlador, servicio, entidad y DTO. Los controladores reciben y validan solicitudes; los servicios coordinan operaciones y repositorios. `main.ts` configura el prefijo `/api`, validación y CORS. Los enums viven en `domain/enums/`.

`database/data-source.ts` configura SQLite, entidades y migraciones con `synchronize: false`. `database/migrations/` contiene la creación inicial, la relación de propiedad con usuario y la migración de hashes. `database/seeders/` separa los datos iniciales por entidad. La siembra no sustituye una copia de seguridad: recuperar datos reales requiere una copia de la base persistente.

## Nuxt: tres modos de renderizado

| Ruta | Modo | Datos |
|---|---|---|
| `/blog` y sus tres artículos | SSG: rutas prerenderizadas | `nuxt/app/data/articles.ts` y `ArticleRepository`. |
| `/properties` y `/properties/:id` | SSR | `useFetch` llama `nuxt/server/api/properties/`, que consulta `server/data/PropertyRepository.ts`. |
| `/tools`, `/tools/faq`, `/tools/rent-calculator` | CSR | Datos y calculadora del cliente. |

`nuxt.config.ts` declara reglas para las rutas raíz y descendientes y enumera las tres rutas de artículos para prerender. Los endpoints rechazan identificadores de propiedad inválidos o inexistentes. `nuxt/tests/e2e/` contiene comprobaciones de navegación, SSR sin JavaScript, CSR y calculadora; su existencia no demuestra que hayan pasado para una revisión concreta.

## Ejemplo de recorrido

Al abrir propiedades en la SPA, la vista llama al servicio de propiedades; `HttpClient` envía el Bearer a Nest; el guard identifica la sesión, el servidor limita los resultados según rol y `userId`, y TypeORM lee SQLite. La vista presenta la respuesta. En Nuxt el recorrido correspondiente usa su propia API Nitro y sus datos locales de servidor, no la base SQLite.

## Límites y fuentes

Los diagramas de `docs/diagrams/` y las reglas de `docs/programming-rules.md` complementan esta página. La configuración de Compose usa `keyring-data:/app/data`: no se debe sustituir el nombre del volumen o la ruta sin plan de migración y respaldo. La configuración local de CORS y la URL de API de Compose deben adaptarse y verificarse para una IP pública.
