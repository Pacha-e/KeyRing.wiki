# Entregable 1 Parte 1

Elementos 1 a 4 del entregable.

## 1. Logo del equipo

![Logo de KeyRing](https://raw.githubusercontent.com/Pacha-e/KeyRing/main/frontend/public/logo-keyring.png)

La marca combina una llave y una casa en un solo trazo: el llavero que da nombre al equipo y el inmueble que administra. El bajotítulo, *propiedades en equilibrio*, alude a lo que la aplicación calcula — el balance entre lo que un inmueble produce y lo que cuesta.

Se usa en tres formas: el logotipo completo en la portada, el isotipo cuadrado en la cabecera pública y una variante de tinta clara en la barra lateral, donde el carbón del original no contrastaría contra el fondo oscuro.

## 2. Modelo verbal definitivo

**KeyRing** es un dashboard web para **propietarios de inmuebles en arriendo**, ya sea corto (tipo Airbnb), por contrato fijo, o ambos.

- **Qué es:** una aplicación web (SPA) donde el propietario registra sus propiedades, los contratos de arriendo y las transacciones (ingresos y gastos) de cada inmueble, y obtiene una visión consolidada del negocio mediante tablas filtrables, gráficos y un mapa.
- **Alcance:** aplicación **fullstack** — SPA en Vue 3 + TypeScript que consume una API Nest.js (TypeORM + SQLite) por HTTP con axios. Incluye autenticación con roles validada en el servidor, **cuatro CRUD completos** —propiedades, contratos, transacciones y usuarios—, tres páginas que combinan selectores, tabla y gráficos de Chart.js, un mapa con Leaflet y dos páginas exclusivas de administrador. La API siembra la base de datos con datos ficticios al primer arranque.
- **Lo que el sistema responde:** cuánto rinde cada inmueble una vez descontados administración y gastos, qué ciudad concentra la mayor utilidad, de qué fuente llega el ingreso —Airbnb o contrato fijo— y qué contratos están por vencer.
- **Actores:**
  - **Usuario (propietario):** gestiona sus propiedades, contratos y transacciones; consulta su dashboard.
  - **Administrador:** accede a reportes globales del negocio y a la gestión de usuarios.
- **Beneficio:** centraliza en un solo lugar la operación y la rentabilidad de los inmuebles, información que hoy está dispersa entre la plataforma de Airbnb, contratos en papel y hojas de cálculo.

## 3. Diagrama de clases

Cuatro clases de dominio —`User`, `Property`, `Contract` y `Transaction`— con siete enumeraciones. Cada clase tiene su interfaz en `frontend/src/interfaces/` y los enums viven en `enums.ts`.

```mermaid
classDiagram
    class User {
        +string id
        +string fullName
        +string email
        +string password
        +string phone
        +string city
        +string memberSince
        +UserRole role
    }

    class Property {
        +string id
        +string name
        +string address
        +string city
        +PropertyType type
        +RentalMode rentalMode
        +PropertyStatus status
        +number estimatedMonthlyRent
        +number adminFee
        +number otherFixedCosts
        +string ownerId
        +number latitude
        +number longitude
    }

    class Contract {
        +string id
        +string propertyId
        +number fixedRent
        +string startDate
        +string endDate
        +string tenantName
        +string tenantContact
        +ContractStatus status
    }

    class Transaction {
        +string id
        +string propertyId
        +TransactionType type
        +TransactionSource source
        +number amount
        +string date
        +string description
    }

    class UserRole {
        <<enumeration>>
        ADMIN
        USER
    }
    class PropertyType {
        <<enumeration>>
        HOUSE
        APARTMENT
        FARM
    }
    class RentalMode {
        <<enumeration>>
        AIRBNB
        FIXED_CONTRACT
        BOTH
    }
    class PropertyStatus {
        <<enumeration>>
        ACTIVE
        VACANT
    }
    class ContractStatus {
        <<enumeration>>
        ACTIVE
        EXPIRED
        TERMINATED
    }
    class TransactionType {
        <<enumeration>>
        INCOME
        EXPENSE
    }
    class TransactionSource {
        <<enumeration>>
        AIRBNB
        CONTRACT
        OTHER
    }

    User "1" --> "0..*" Property : es dueño de
    Property "1" --> "0..*" Contract : se arrienda mediante
    Property "1" --> "0..*" Transaction : registra
    User --> UserRole
    Property --> PropertyType
    Property --> RentalMode
    Property --> PropertyStatus
    Contract --> ContractStatus
    Transaction --> TransactionType
    Transaction --> TransactionSource
```

**Cómo se representan las relaciones.** No hay objetos anidados: cada entidad guarda la clave del otro extremo (`Property.ownerId`, `Contract.propertyId`, `Transaction.propertyId`). En la base de datos esas claves son relaciones reales (`ManyToOne` con `RelationId` en TypeORM), y la API **no permite** crear un contrato o una transacción que apunte a una propiedad inexistente: responde 404 y la fila huérfana es imposible.

Los identificadores son cadenas porque son **UUID** generados por la base de datos, no contadores. Las fechas se guardan como texto ISO `YYYY-MM-DD`, que se ordena alfabéticamente igual que cronológicamente y evita problemas de zona horaria.

`Property.latitude` y `Property.longitude` son los dos únicos atributos opcionales del modelo. Se pueden desconocer al registrar un inmueble, y el mapa lo resuelve situándolo cerca del centro de su ciudad en vez de dejarlo fuera. El resto de atributos son obligatorios: si faltara alguno, la entidad no representaría nada útil.

<details>
<summary>Diagrama original de la fase de diseño</summary>

![Diagrama de clases inicial](assets/diagrama-clases.jpeg)

Se conserva como referencia. El diagrama de arriba es el vigente: el original no incluía `UserRole` —del que dependen las páginas de administrador—, llamaba `IncomeSource` a lo que en el código es `TransactionSource`, y modelaba las relaciones con arreglos de objetos en lugar de claves foráneas.

</details>

## 4. Diagrama de arquitectura

Aplicación **fullstack**: SPA Vue 3 en el cliente y API Nest.js en el servidor, comunicadas por HTTP (axios). La capa de servicios del frontend es la única que conoce el transporte.

```mermaid
flowchart TB
    subgraph Navegador["Cliente — SPA Vue 3"]
        direction TB
        V["<b>Vistas</b> (SFC)<br/>una por ruta"]
        C["<b>Componentes reutilizables</b><br/>DataTable · FilterSelect · ChartCard<br/>StatCard · StatusBadge"]
        R["<b>Router + Guards</b><br/>requiresAuth / requiresAdmin"]
        S["<b>Store de sesión</b> (Pinia)"]
        SV["<b>Servicios por entidad</b><br/>property · contract · transaction · user · auth"]
        U["<b>utils/finance</b><br/>cálculo puro"]
        CFG["<b>config/app.config</b><br/>variables de entorno"]
        HTTP["<b>http.ts</b> (axios)<br/>cliente compartido"]

        V --> C
        V --> R
        V --> SV
        V --> U
        R --> S
        S --> SV
        SV --> HTTP
        V -.-> CFG
        HTTP -.-> CFG
    end

    subgraph Servidor["Servidor — API Nest.js (backend/)"]
        direction TB
        CTRL["<b>Controladores</b> (uno por entidad)"]
        SRV["<b>Servicios</b> con las reglas de dominio"]
        REPO["<b>TypeORM</b> repositorios"]
        DB[("SQLite")]
        SEED["<b>seed</b> al primer arranque"]

        CTRL --> SRV
        SRV --> REPO
        REPO --> DB
        SEED -.-> REPO
    end

    HTTP -->|"HTTP /api"| CTRL

    style Navegador fill:#eef6ff
    style Servidor fill:#f0fdf4
```

**Relación cliente–servidor.** El navegador descarga la SPA desde nginx y de ahí habla con la API por HTTP: axios hace las peticiones y la API responde JSON. Los datos viven en SQLite detrás de la API; la sesión abierta se conserva en el navegador solo para no repetir el login en cada recarga.

**Las capas y su responsabilidad:**

| Capa | Responde a | Nunca hace |
|---|---|---|
| Vistas | Orquestar una pantalla | Tocar `http.ts` o axios |
| Componentes | Cómo se ve | Llamar servicios |
| Router + Guards | Qué se muestra y a quién | Lógica de negocio |
| Store (Pinia) | Quién tiene la sesión | Guardar estado de una sola pantalla |
| Servicios | Qué datos hay y quién puede verlos | Calcular totales |
| `utils/finance` | Cuánto suman | Leer o escribir datos |
| `http.ts` | Cómo se habla con la API | Conocer el dominio |
| Controladores | Traducir HTTP a llamadas de servicio | Reglas de negocio |
| Servicios API | Las reglas del dominio | Hablar HTTP |
| TypeORM | Cómo se persiste en SQLite | Conocer el dominio |

Transversales: `interfaces/` define la forma de las cuatro entidades, `dtos/` los objetos de creación (en el backend, validados con class-validator) y `config/` los valores que llegan del entorno.

**Por qué importa la separación.** La primera versión persistía en LocalStorage; la migración a la API reemplazó únicamente `storage.ts` por `http.ts` y volvió `async` la capa de servicios. Las vistas, los componentes, los guards y los cálculos quedaron intactos, porque ninguno sabe de dónde vienen los datos.

## 5. Enlaces de la entrega

| | |
|---|---|
| **Repositorio GitHub** | https://github.com/Pacha-e/KeyRing |
| **Wiki** | https://github.com/Pacha-e/KeyRing/wiki |
| **Tablero de tareas** | https://github.com/users/Pacha-e/projects/2 |
| **Instancia GCP** | http://34.58.221.78 |

El procedimiento de despliegue está en [[Despliegue-en-GCP]]. La instancia sirve por **HTTP**, no HTTPS: la máquina no tiene certificado, que es lo previsto para este entregable.
