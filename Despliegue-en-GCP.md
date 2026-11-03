# Despliegue en GCP

La dirección indicada para la instancia es http://35.253.187.162 y la de Nuxt es http://35.253.187.162:3001. Son referencias de entrega: esta página no acredita que la instancia está disponible ni que ejecute la revisión actual.

## Configuración del repositorio

`docker-compose.yml` define backend Nest en el puerto 3000, frontend nginx en el 80 y Nuxt en el 3001. Los tres Dockerfiles construyen sus artefactos en etapas; `frontend/dist/` no se versiona. El backend guarda SQLite en `keyring-data:/app/data`, con `DATABASE_PATH=/app/data/keyring.sqlite`.

**La configuración de Compose registrada es para localhost.** Antes de un despliegue público hay que configurar el origen permitido de CORS del backend y construir el frontend con `VITE_API_BASE_URL` apuntando a la dirección de API accesible desde el navegador. `localhost` dentro del navegador del visitante es su propio equipo, no la VM. Verificar también la exposición de los puertos necesarios y los requisitos de red de la instancia. Nuxt usa su propia API Nitro para propiedades.

La instalación de Docker, los cambios de red, la publicación y la actualización de la instancia requieren el procedimiento y la autorización correspondientes. Construir imágenes en una VM pequeña puede requerir más memoria; no asumir que la compilación terminará sin comprobar recursos.

## Persistencia y actualización

Identificar la revisión que se publicará y guardar una copia recuperable de SQLite y de la configuración antes de modificar la instancia. Preservar `keyring-data` y `/app/data`; cambiar el nombre o borrar el volumen puede desconectar o destruir los datos existentes. Ejecutar migraciones y recuperación en una copia desechable antes de aplicarlas a datos reales. Las siembras iniciales no recuperan los cambios de usuarios.

## Verificación tras un despliegue autorizado

1. Confirmar la revisión efectiva, estado de los tres servicios y logs sin mostrar credenciales.
2. Abrir la SPA, iniciar y cerrar sesión y probar permisos de propietario y administrador con cuentas autorizadas.
3. Comprobar que la API realmente responde desde el navegador y que los cambios persisten tras reiniciar los contenedores.
4. En Nuxt, abrir el índice y los tres artículos del blog, el listado y detalle de propiedades, y las dos herramientas. Verificar SSG, SSR y CSR con las pruebas correspondientes.
5. Registrar fecha, revisión y resultados. Un HTTP 200 de la portada no demuestra que login, API, persistencia o modos de render funcionen.

La URL indicada usa HTTP; no se ha verificado aquí un certificado ni un canal cifrado. No introducir credenciales reales hasta contar con transporte protegido y un entorno autorizado.

## Referencia histórica

Una versión anterior de esta guía describía una imagen nginx que copiaba `dist/` versionado y levantaba solo frontend. Esa descripción era una instantánea anterior y no corresponde a los Dockerfiles actuales.
