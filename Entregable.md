# Entregable 1 Parte 1

Elementos 1 a 4 del entregable.

## 1. Logo del equipo

![Logo de KeyRing](https://raw.githubusercontent.com/Pacha-e/KeyRing/main/frontend/public/logo-keyring.png)

La marca combina una llave y una casa en un solo trazo: el llavero que da nombre al equipo y el inmueble que administra. El bajotítulo, *propiedades en equilibrio*, alude a lo que la aplicación calcula — el balance entre lo que un inmueble produce y lo que cuesta.

Se usa en tres formas: el logotipo completo en la portada, el isotipo cuadrado en la cabecera pública y una variante de tinta clara en la barra lateral, donde el carbón del original no contrastaría contra el fondo oscuro.

## 2. Modelo verbal definitivo

**KeyRing** es un dashboard web para **propietarios de inmuebles en arriendo**, ya sea corto (tipo Airbnb), por contrato fijo, o ambos.

- **Qué es:** una aplicación web (SPA) donde el propietario registra sus propiedades, los contratos de arriendo y las transacciones (ingresos y gastos) de cada inmueble, y obtiene una visión consolidada del negocio mediante tablas filtrables, gráficos y un mapa.
- **Alcance (Entregable 1):** front-end SPA construido con Vue 3 + TypeScript. La "base de datos" vive en el LocalStorage del navegador con datos ficticios sembrados en la primera carga. Incluye autenticación con roles, **cuatro CRUD completos** —propiedades, contratos, transacciones y usuarios—, tres páginas que combinan selectores, tabla y gráficos de Chart.js, un mapa con Leaflet y dos páginas exclusivas de administrador. En entregables posteriores la capa de persistencia se reemplazará por una API real, y por cómo está separado el código ese cambio afecta a un solo archivo.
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
        +string[] properties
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

**Cómo se representan las relaciones.** No hay objetos anidados: cada entidad guarda la clave del otro extremo (`Property.ownerId`, `Contract.propertyId`, `Transaction.propertyId`). Es lo que corresponde a un almacén por colecciones como LocalStorage, y es también lo que hará la API del Entregable 2, así que el modelo no cambia al migrar.

Los identificadores son cadenas porque los genera `crypto.randomUUID()`, no un contador. Las fechas se guardan como texto ISO `YYYY-MM-DD`, que se ordena alfabéticamente igual que cronológicamente y evita problemas de zona horaria.

`Property.latitude` y `Property.longitude` son los dos únicos atributos opcionales del modelo. Se pueden desconocer al registrar un inmueble, y el mapa lo resuelve situándolo cerca del centro de su ciudad en vez de dejarlo fuera. El resto de atributos son obligatorios: si faltara alguno, la entidad no representaría nada útil.

<details>
<summary>Diagrama original de la fase de diseño</summary>

![Diagrama de clases inicial](assets/diagrama-clases.jpeg)

Se conserva como referencia. El diagrama de arriba es el vigente: el original no incluía `UserRole` —del que dependen las páginas de administrador—, llamaba `IncomeSource` a lo que en el código es `TransactionSource`, y modelaba las relaciones con arreglos de objetos en lugar de claves foráneas.

</details>

## 4. Diagrama de arquitectura

Front-end SPA por capas. La relación cliente-servidor en este entregable es simulada: la capa de servicios persiste en el LocalStorage del navegador; en el siguiente entregable se reemplaza por llamados HTTP a la API.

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
        ST["<b>storage.ts</b><br/>repositorio genérico"]
        LS[("LocalStorage")]

        V --> C
        V --> R
        V --> SV
        V --> U
        R --> S
        S --> SV
        SV --> ST
        ST --> LS
        V -.-> CFG
    end

    API["API REST<br/><i>Entregable 2</i>"]
    ST -.->|"sustituye a LocalStorage<br/>sin tocar las capas superiores"| API

    style API stroke-dasharray: 5 5
```

**Relación cliente–servidor.** En este entregable no hay servidor de aplicación: el navegador descarga la SPA una sola vez desde nginx y toda la lógica corre en el cliente contra LocalStorage. El servidor solo entrega archivos estáticos, y su única regla es devolver `index.html` para cualquier ruta que no sea un archivo, para que el router del cliente pueda resolverla.

**Las capas y su responsabilidad:**

| Capa | Responde a | Nunca hace |
|---|---|---|
| Vistas | Orquestar una pantalla | Tocar `storage.ts` |
| Componentes | Cómo se ve | Llamar servicios |
| Router + Guards | Qué se muestra y a quién | Lógica de negocio |
| Store (Pinia) | Quién tiene la sesión | Guardar estado de una sola pantalla |
| Servicios | Qué datos hay y quién puede verlos | Calcular totales |
| `utils/finance` | Cuánto suman | Leer o escribir datos |
| `storage.ts` | Cómo se persiste | Conocer el dominio |

Transversales: `interfaces/` define la forma de las cuatro entidades, `dtos/` los objetos de creación y `config/` los valores que llegan del entorno.

**Por qué importa la separación.** Migrar a la API del Entregable 2 solo reemplaza `storage.ts`. Las vistas, los componentes, los guards y los cálculos quedan intactos, porque ninguno sabe de dónde vienen los datos.

## 5. Enlaces de la entrega

| | |
|---|---|
| **Repositorio GitHub** | https://github.com/Pacha-e/KeyRing |
| **Wiki** | https://github.com/Pacha-e/KeyRing/wiki |
| **Tablero de tareas** | https://github.com/users/Pacha-e/projects/2 |
| **Instancia GCP** | _pendiente de desplegar_ |

El procedimiento de despliegue está en [[Despliegue-en-GCP]]. La instancia sirve por **HTTP**, no HTTPS: la máquina no tiene certificado, que es lo previsto para este entregable.
