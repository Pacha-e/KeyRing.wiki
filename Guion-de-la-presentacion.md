# Guion de la presentación

Guía para explicar el proyecto. Ajustar el recorrido a la revisión y a las pruebas realmente disponibles; no afirmar resultados que no se hayan observado.

## Preparación

- Tener a mano repositorio, wiki, revisión que se va a mostrar y aplicaciones verificadas.
- Usar Node 26 y pnpm 11.10.0. Para desarrollo local, ejecutar `pnpm dev` desde `backend/`, `frontend/` y `nuxt/` en terminales separadas; comprobar puertos y configuración antes de la demostración. Nuxt y backend pueden competir por el puerto 3000: configurar un puerto libre para Nuxt.
- Usar únicamente cuentas y datos de demostración autorizados. No mostrar contraseñas ni tokens en pantalla.
- Si se necesitan datos limpios, preparar una base SQLite **temporal y separada** mediante `DATABASE_PATH` en un entorno aislado. No borrar la base real ni el volumen de Compose; la siembra no es una copia de seguridad.

## Reparto sugerido

| Integrante | Tema |
|---|---|
| Emmanuel | Modelo, arquitectura y despliegue. |
| Paula | Recorrido de la interfaz y componentes. |
| Juan Andrés | Backend, contratos y pruebas. |

## Recorrido

1. Explicar el problema: concentrar información de propiedades, contratos y movimientos.
2. Mostrar el ingreso y comparar las vistas accesibles para propietario y administrador. Explicar que el router mejora la navegación y que la API verifica identidad, rol y pertenencia.
3. Mostrar dashboard, filtros de propiedades, gráficos y mapa. Hacer un CRUD solo sobre datos de demostración y restaurar el estado si corresponde.
4. Mostrar `frontend/src/utils/HttpClient.ts`, un servicio y su controlador Nest. Explicar DTO, validación y SQLite. Señalar que login es POST, bcrypt verifica el hash y la sesión Bearer dura hasta 12 horas o se revoca al salir.
5. Abrir Nuxt: blog con tres artículos SSG, listado y detalle SSR servidos por Nitro, e índice de herramientas con calculadora y FAQ CSR. Distinguir sus datos locales del backend Nest.
6. Mostrar los resultados reales de pruebas y la revisión desplegada si están disponibles. La instancia indicada es http://35.253.187.162 y Nuxt http://35.253.187.162:3001; no suponer que están activos sin verificarlos.

Si la demostración falla, describir el límite observado. Las imágenes de [[Pantallazos]] son históricas hasta que se renueven.
