# Entregable de KeyRing

## Logo y modelo verbal

![Logo de KeyRing](https://raw.githubusercontent.com/Pacha-e/KeyRing/main/frontend/public/logo-keyring.png)

KeyRing ayuda a propietarios a organizar inmuebles de arriendo, contratos y transacciones, y a consultar información con tablas, filtros, gráficos y mapa. La SPA Vue consume una API Nest con TypeORM y SQLite. La aplicación Nuxt añade una versión pequeña híbrida para el Entregable 2.

Los actores principales son el propietario, que gestiona sus datos visibles, y el administrador, que dispone de funciones de administración. El servidor verifica identidad, rol y pertenencia; el router del navegador no es la barrera de seguridad.

## Clases de dominio

Las cuatro entidades de la API son `User`, `Property`, `Contract` y `Transaction`. `Property.userId` vincula una propiedad con su usuario; `Contract.propertyId` y `Transaction.propertyId` identifican su propiedad. Las relaciones TypeORM también se representan como objetos. La base permite algunos vínculos nulos; no se debe asumir que cada fila histórica tiene relación completa.

```mermaid
classDiagram
  class User {
    +string id
    +string email
    +string fullName
    +UserRole role
  }
  class Property {
    +string id
    +string name
    +string userId
    +PropertyType type
    +PropertyStatus status
    +RentalMode rentalMode
  }
  class Contract {
    +string id
    +string propertyId
    +ContractStatus status
  }
  class Transaction {
    +string id
    +string propertyId
    +TransactionType type
    +TransactionSource source
  }
  User "0..1" <-- "0..*" Property : user
  Property "0..1" <-- "0..*" Contract : property
  Property "0..1" <-- "0..*" Transaction : property
```

El diagrama resume relaciones y no enumera todos los campos. Para el modelo completo y los tipos anulables, consultar `docs/diagrams/class-diagram.md` y las entidades en `backend/src/`.

<details>
<summary>Diagrama original de la fase de diseño: referencia histórica</summary>

![Diagrama de clases inicial](assets/diagrama-clases.jpeg)

Esta imagen es histórica y no representa necesariamente las entidades y relaciones actuales.
</details>

## Arquitectura

```mermaid
flowchart LR
  V[SPA Vue] --> S[Servicios y HttpClient]
  S -->|Bearer /api| N[Guard y controladores Nest]
  N --> B[Servicios y TypeORM]
  B --> DB[(SQLite)]
  P[Nuxt propiedades SSR] --> A[API Nitro]
  A --> F[Datos server/data]
  Blog[Blog SSG] --> Art[3 artículos]
  Tools[Herramientas CSR] --> UI[FAQ y calculadora]
```

`POST /api/users/login` verifica la contraseña con bcrypt y devuelve usuario sin contraseña y token opaco. El token Bearer vive hasta 12 horas en memoria del backend y se revoca al cerrar sesión; reiniciar el proceso invalida las sesiones. Nuxt usa sus propios datos de propiedades en `server/`, independientes de la API Nest.

El blog de Nuxt tiene un índice y tres artículos prerenderizados; propiedades tiene índice y detalle SSR; herramientas tiene índice, FAQ y calculadora CSR. La configuración y las pruebas están en `nuxt/`; se deben ejecutar para la revisión entregada.

## Enlaces

- Repositorio: https://github.com/Pacha-e/KeyRing
- Wiki: https://github.com/Pacha-e/KeyRing/wiki
- Tablero: https://github.com/users/Pacha-e/projects/2
- Instancia indicada: http://35.253.187.162
- Nuxt indicado: http://35.253.187.162:3001

La disponibilidad de los enlaces y la revisión desplegada deben comprobarse. El procedimiento y las precauciones de persistencia están en [[Despliegue-en-GCP]]. Las capturas de [[Pantallazos]] son históricas hasta actualizarlas.
