# Preguntas y respuestas

Preguntas para estudiar la revisión actual. La presencia de código o pruebas no demuestra que un despliegue está funcionando: hay que verificar la revisión concreta.

## Modelo y capas

**¿Qué problema resuelve KeyRing?** Organiza propiedades de arriendo, contratos y transacciones para consultar su desempeño mediante filtros, tablas, gráficos y mapa.

**¿Cuáles son las cuatro entidades?** `User`, `Property`, `Contract` y `Transaction`. `Property.userId` identifica al propietario; contratos y transacciones se asocian mediante `propertyId`. Las entidades TypeORM incluyen relaciones; no son solo campos planos. Algunas relaciones permiten valores nulos en la base, por lo que no se debe afirmar que todo registro histórico tiene propietario o propiedad.

**¿Cómo llega una solicitud a SQLite?** Una vista llama un servicio del frontend; este usa `HttpClient` con axios. Nest recibe la solicitud, valida identidad y permisos, el controlador delega al servicio y TypeORM consulta SQLite. La dirección de API se configura al construir el frontend.

**¿Qué hace Pinia?** Comparte el estado de sesión entre pantallas. `PiniaConfig` intenta restaurarlo y persistirlo en el navegador. La autorización sigue siendo responsabilidad del servidor.

## Autenticación

**¿Cómo funciona el ingreso?** `POST /api/users/login` recibe correo y contraseña en el cuerpo. El backend verifica el hash bcrypt y devuelve `{ user, token }`; no devuelve la contraseña. La migración de contraseñas antiguas está en `backend/src/database/migrations/`.

**¿Cómo protege la API los datos?** El cliente envía el token opaco mediante Bearer. El guard comprueba la sesión y recupera el usuario de la base; los controladores y servicios aplican rol y pertenencia. Un guard de Vue por sí solo no protege la API.

**¿Qué ocurre al cerrar sesión o reiniciar?** Logout revoca el token; las sesiones en memoria expiran tras 12 horas y se pierden al reiniciar el backend. Una sesión guardada en el navegador puede necesitar iniciar de nuevo.

## Nuxt

**¿Qué diferencia SSG, SSR y CSR aquí?** El blog y sus tres artículos se prerenderizan; propiedades se genera en el servidor por solicitud usando la API Nitro; herramientas se renderiza en el navegador. Las propiedades de Nuxt son datos propios en `server/data/`, independientes de Nest y SQLite.

**¿Por qué un servidor Nuxt en producción?** Las páginas de propiedades requieren SSR por solicitud. Un sitio estático generado por sí solo no cubre todo el comportamiento híbrido.

## Pruebas y despliegue

**¿Qué pruebas existen?** Hay Playwright para la SPA y Nuxt y pruebas de integración en el backend. Se ejecutan con los scripts de cada `package.json`; consultar el resultado de la revisión actual antes de afirmar que pasan.

**¿Se versiona `dist/`?** No. Docker construye el frontend en una etapa Node y copia el resultado a nginx. El volumen SQLite conserva datos entre reinicios de contenedor, pero no reemplaza un respaldo.

**¿Cómo se entrega?** La dirección indicada es http://35.253.187.162 y Nuxt usa http://35.253.187.162:3001. Hay que comprobar revisión, configuración pública, rutas y persistencia antes de afirmar que el despliegue está listo. Ver [[Despliegue-en-GCP]].

## Referencia histórica

La primera versión guardaba datos en el navegador. Algunas capturas y decisiones anteriores se conservan como historia en [[Pantallazos]]; no deben confundirse con el código ni con pruebas actuales.
