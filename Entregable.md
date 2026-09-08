# Entregable 1 Parte 1

Elementos 1 a 4 del entregable.

## 1. Logo del equipo

> TODO: insertar aquí el logo del equipo KeyRing (Sprint 0 — issue #4).

## 2. Modelo verbal definitivo

**KeyRing** es un dashboard web para **propietarios de inmuebles en arriendo**, ya sea corto (tipo Airbnb), por contrato fijo, o ambos.

- **Qué es:** una aplicación web (SPA) donde el propietario registra sus propiedades, los contratos de arriendo y las transacciones (ingresos y gastos) de cada inmueble, y obtiene una visión consolidada del negocio mediante tablas filtrables, gráficos y un mapa.
- **Alcance (Entregable 1):** front-end SPA construido con Vue 3 + TypeScript. La "base de datos" vive en el LocalStorage del navegador con datos ficticios sembrados en la primera carga. Incluye autenticación con roles (usuario y administrador), 2 CRUDs completos (propiedades, contratos y transacciones), páginas con selectores + tablas + gráficos (Chart.js), un mapa (Leaflet) y páginas exclusivas de administrador. En entregables posteriores la capa de persistencia se reemplazará por una API real.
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

<details>
<summary>Diagrama original de la fase de diseño</summary>

![Diagrama de clases inicial](assets/diagrama-clases.jpeg)

Se conserva como referencia. El diagrama de arriba es el vigente: el original no incluía `UserRole` —del que dependen las páginas de administrador—, llamaba `IncomeSource` a lo que en el código es `TransactionSource`, y modelaba las relaciones con arreglos de objetos en lugar de claves foráneas.

</details>

## 4. Diagrama de arquitectura

Front-end SPA por capas. La relación cliente-servidor en este entregable es simulada: la capa de servicios persiste en el LocalStorage del navegador; en el siguiente entregable se reemplaza por llamados HTTP a la API.

```mermaid
flowchart TB
    subgraph Cliente["Cliente — SPA Vue 3 (navegador)"]
        V["Vistas (SFC) — una por ruta"]
        C["Componentes reutilizables<br/>DataTable · FilterSelect · ChartCard · StatCard"]
        R["Router + Guards<br/>(requiresAuth / requiresAdmin)"]
        S["Stores (Pinia)"]
        SV["Servicios<br/>auth · property · contract · transaction"]
        ST["storage.ts — repositorio genérico"]
        LS[("LocalStorage<br/>(base de datos simulada)")]
        V --> C
        V --> R
        R --> S
        V --> SV
        S --> SV
        SV --> ST
        ST --> LS
    end
```

**Capas:** Vistas → Componentes reutilizables → Router/Guards → Stores (Pinia) → Servicios → Repositorio genérico → LocalStorage. Capas transversales: `interfaces/` (contratos de las 4 entidades del diagrama de clases) y `dtos/` (objetos de creación).
