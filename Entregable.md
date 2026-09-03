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

Cuatro clases de dominio: `User`, `Property`, `Contract` y `Transaction`, con las enumeraciones `PropertyType`, `RentalMode`, `PropertyStatus`, `ContractStatus`, `TransactionType` e `IncomeSource`.

![Diagrama de clases](assets/diagrama-clases.jpeg)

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
