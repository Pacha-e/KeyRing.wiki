# Preguntas y respuestas

Preguntas que es razonable que salgan en la sustentación, con la respuesta y el archivo donde está la prueba. Sirve también para estudiar el proyecto: si se puede responder todo esto, se conoce el código.

---

## Sobre el proyecto

**¿Por qué API propia y no LocalStorage como en la primera versión?**
Porque el curso llegó a los Tutoriales 06–08 (API REST Nest, FullStack con axios, despliegue Docker) y el proyecto tenía que estar a la altura. La separación en capas hizo la migración barata: solo `services/` cambió — `storage.ts` fue reemplazado por `http.ts` (axios) y las funciones pasaron a `async`. Vistas, componentes, guards y cálculos quedaron intactos, que es la demostración práctica del principio ETC.

**¿Qué pasa si dos personas usan la aplicación?**
Comparten los datos: viven en SQLite detrás de la API, no en cada navegador. El administrador ve todo el negocio; cada propietario solo sus inmuebles — la regla la hace cumplir la API (`findVisible`), no el cliente.

**¿Cuántas páginas tiene?**
Trece más la de «página no encontrada». El rango pedido era de 7 a 14.

**¿Por qué cuatro CRUD si pedían dos?**
Porque las cuatro clases del diagrama tenían que estar implementadas, y una clase sin forma de crearla ni editarla queda a medias. Propiedades y contratos ocupan tres rutas cada uno —listar, crear, editar—; transacciones y usuarios resuelven el formulario dentro de la misma página.

---

## Sobre Vue

**¿Por qué `<script setup>` y no la Options API?**
Es la forma recomendada en Vue 3 y la que se vio en el curso. Da menos código repetido, y con TypeScript infiere los tipos de props y emits sin declararlos dos veces.

**¿Dónde está el estado y por qué Pinia solo para la sesión?**
`stores/auth.ts` guarda quién inició sesión, que es lo único que varias pantallas necesitan a la vez. Todo lo demás —qué filtro está puesto, si el formulario está abierto— vive con `ref` dentro de la vista que lo usa. Meter en un store global algo que solo le importa a una pantalla añade acoplamiento sin dar nada.

**¿Por qué los datos se cargan en `onMounted` y no en el cuerpo del `setup`?**
Porque ahora los datos llegan por HTTP y la respuesta tarda. `onMounted` lanza la carga cuando la vista ya existe y la función es `async` — la tabla se pinta vacía un instante y se llena al llegar la respuesta de la API. Con LocalStorage era síncrono y no hacía falta; con la API es lo correcto.

**¿Cómo se comunican los componentes?**
Hacia abajo con props, hacia arriba con `emit`. `DataTable` recibe `columns` y `rows` y no sabe qué son; la vista le inyecta los botones de cada fila con un slot con alcance (`#actions="{ row }"`) y el contenido de una celda con `#cell-<clave>`. Así el componente no conoce el dominio.

**¿Qué es `v-model` en un componente propio?**
Azúcar para una prop `modelValue` más un evento `update:modelValue`. `SelectField` y `FilterSelect` lo implementan así, por eso se usan igual que un campo nativo.

**¿Qué hace `computed` y por qué no una función normal?**
`computed` cachea: solo recalcula cuando cambia alguna de sus dependencias reactivas. Las tablas filtradas y los datos de los gráficos son `computed`, así que al cambiar un selector se recalculan una sola vez y no en cada repintado.

---

## Sobre la arquitectura

**Explique las capas.** En el cliente: Vistas → Componentes / Servicios → `http.ts` (axios) → **API Nest.js** → TypeORM → SQLite. El router y sus guards deciden qué vista se monta; el store de sesión dice quién es el usuario. `utils/finance.ts` queda aparte: son funciones puras que reciben arreglos y devuelven números. En el servidor: controladores → servicios (las reglas de dominio) → repositorios TypeORM.

| Capa | Responde a | Nunca hace |
|---|---|---|
| Vistas | Orquestar una pantalla | Tocar `http.ts` o axios |
| Componentes | Cómo se ve | Llamar servicios |
| Router + Guards | Qué se muestra y a quién | Lógica de negocio |
| Store | Quién tiene la sesión | Estado de una sola pantalla |
| Servicios | Qué datos hay y quién los ve | Calcular totales |
| `utils/finance` | Cuánto suman | Leer o escribir datos |
| `http.ts` | Cómo se habla con la API | Conocer el dominio |
| Controladores API | Traducir HTTP a servicio | Reglas de negocio |
| Servicios API | Las reglas del dominio | Hablar HTTP |

**¿Por qué un cliente compartido (`http.ts`) y no axios directo en cada servicio?**
Porque la URL base de la API es una decisión de entorno, no de código. Al desplegar, la IP cambia; con el cliente compartido se cambia `VITE_API_BASE_URL` en un archivo y los cuatro servicios quedan apuntando al sitio correcto. Además `http.ts` concentra `apiErrorMessage`, que traduce errores HTTP a español.

**¿Cómo se protegen las rutas de administrador?**
Con `meta: { requiresAdmin: true }` en la ruta y un `router.beforeEach` que consulta el store. Se puede demostrar escribiendo `/reports` a mano estando con la cuenta de propietario: rebota al dashboard.

**¿Eso es seguridad real?**
La navegación se protege en el cliente, pero **la regla de verdad vive en el servidor**: la API solo devuelve a un propietario las propiedades de las que es dueño (`findVisible` filtra por rol y userId), y la validación de credenciales ocurre en el backend. Alterar el LocalStorage del navegador ya no da acceso a datos ajenos: la API no los envía.

---

## Sobre decisiones concretas del código

**¿Por qué no hay objetos anidados en el modelo?**
Cada entidad guarda la clave del otro extremo: `Property.ownerId`, `Contract.propertyId`, `Transaction.propertyId`. En SQLite esas claves son relaciones reales (`ManyToOne` con `RelationId`), y la API impide crear un contrato o transacción que apunte a una propiedad inexistente — responde 404 con el mensaje en español.

**¿Por qué todos los `id` son `string`?**
Porque son **UUID** generados por la base de datos. Un contador central crearía carreras entre sesiones y `number` en JavaScript es float64, que pierde precisión con enteros de 64 bits; como un id solo se compara por igualdad y jamás se suma ni se ordena, `string` es el tipo honesto.

**¿Por qué las fechas son texto y no `Date`?**
Se guardan como ISO `YYYY-MM-DD`. Así se ordenan alfabéticamente igual que cronológicamente, se comparan con `<` sin convertir, y no hay sorpresas de zona horaria al serializar a JSON.

**¿Por qué un desplegable propio en vez del `<select>` nativo?**
Porque el nativo no permite dar estilo a su lista de opciones: la dibuja el sistema operativo y CSS no la alcanza. `SelectField` la dibuja con HTML. El coste es tener que devolver a mano lo que el nativo daba gratis, y está hecho: flechas, Inicio y Fin, Enter, Escape, cierre al pulsar fuera, y los roles `combobox`, `listbox` y `option` para lectores de pantalla.

**¿Por qué `SelectField` es genérico?**
Para que el valor no pierda su tipo. Enlazado a un campo de tipo `PropertyType`, lo que devuelve sigue siendo `PropertyType` y no una cadena cualquiera, así que un error de tipo se ve al compilar y no en ejecución.

**¿Por qué se versiona `dist/`?**
Para no tener que compilar dentro de la máquina virtual. La `e2-micro` tiene 1 GB de RAM y construir con Vite allí es lento. La imagen Docker copia el build ya hecho.

**¿Por qué el color de un estado se decide en un archivo aparte?**
`utils/badges.ts` decide una sola vez que «activo» es verde y «vencido» rojo. Antes de centralizarlo, el dashboard pintaba de verde cualquier contrato sin mirar su estado. Con la tabla única, añadir un estado nuevo al dominio obliga a decidir su color en un solo sitio.

---

## Sobre código limpio

**¿Dónde se aplica DRY?**
- `http.ts`: un cliente axios compartido por los cuatro servicios, con la URL base en la configuración.
- `utils/finance.ts`: la aritmética del negocio en un solo lugar; la usan dashboard, transacciones y reportes.
- `utils/format.ts`: el formato del peso colombiano, que estaba repetido en seis sitios.
- `.field-input`: las clases de un campo de formulario, que estaban copiadas en los cuatro formularios.
- Los componentes reutilizables: una tabla, un selector, una tarjeta de gráfico.
- En el backend: `findPropertyOrThrow` vive una vez en cada servicio de contratos y transacciones, y las reglas de dominio (`assertValid`) se comparten entre `create` y `update`.

**¿Y ETC («fácil de cambiar»)?**
La prueba concreta ya ocurrió: la migración de LocalStorage a la API tocó solo la capa de servicios del frontend. La segunda es el formato de moneda: mostrar decimales se cambia en una función.

**¿Qué es lo que más les costó?**
Una respuesta honesta y concreta funciona mejor que una genérica: la primera versión permitía crear contratos huérfanos — el id de la propiedad no se guardaba en la relación. Lo detectó la suite de verificación al probar la integración con la API, y el arreglo (validar la propiedad y asignar el objeto relación) dejó la regla como invariantes: hoy la API responde 404 en vez de guardar una fila que apunta a la nada.

---

## Sobre las pruebas

**¿Tienen pruebas?**
Hay tres suites de verificación en `frontend/.verify/`, ejecutables con `npm run verify` (con la API corriendo):
- `servicios` — **integración contra la API real**: CRUD completo de las cuatro entidades, autenticación con roles, visibilidad por rol y cálculos. 42 comprobaciones.
- `guards` — autenticación y permisos por rol, navegando las rutas reales.
- `vistas` — renderiza las vistas de verdad (SSR) y comprueba lo que muestran.

No son pruebas unitarias con Vitest, sino comprobaciones contra los criterios de las tareas del tablero. La de servicios **exige la API arriba**, que es lo que las hace pruebas de integración.

**¿Qué bug encontraron con las pruebas?**
El más valioso: la primera versión de la API creaba contratos sin guardar el `propertyId` — la fila quedaba huérfana y el listado la perdía. El test "todos los contratos referencian una propiedad existente" lo cazó, y el arreglo quedó como regla del servicio: la propiedad debe existir (404 si no) antes de crear el contrato.

---

## Sobre el despliegue

**¿Cómo está desplegado?**
Máquina virtual `e2-micro` en Compute Engine, con Docker y una imagen `nginx:alpine` que sirve el build. El procedimiento está en [[Despliegue-en-GCP]].

**¿Por qué HTTP y no HTTPS?**
La instancia no tiene certificado. Para el alcance del entregable sirve; en producción se pondría un certificado con Let's Encrypt o un balanceador con certificado gestionado.

**¿Qué es el `try_files` de nginx?**
En una SPA el enrutado ocurre en el cliente. Si alguien entra directo a `/reports`, nginx buscaría un archivo con ese nombre y devolvería 404. La regla hace que entregue siempre `index.html` y entonces el router de Vue resuelve la ruta.

---

## Preguntas incómodas, y qué responder

**«Las contraseñas están en texto plano.»**
Es cierto en el alcance del curso: la API las compara en texto plano (login por query param, como se vio en el tutorial). Lo que sí es real: **la API jamás las devuelve** — ninguna respuesta HTTP incluye el campo `password`, la sesión del navegador tampoco, y la tabla de administración arma cada fila campo por campo. El siguiente paso natural (hash con bcrypt en el login) es un cambio del servicio de usuarios del backend, sin tocar nada más.

**«¿Y si se me borra la base de datos?»**
Es SQLite en un volumen de Docker: sobrevive reinicios del contenedor. Y si desaparece, la API la siembra de nuevo al arrancar — el seed corre en `onModuleInit` cuando las tablas están vacías.

**«¿Por qué tantos componentes?»**
Cada uno resuelve una repetición real que existía. `PageHeader` nació porque siete pantallas tenían el mismo encabezado escrito de siete formas distintas.

**«¿Este código lo escribieron ustedes?»**
Está el historial de commits, el tablero con las tareas repartidas y las ramas de cada integrante. La respuesta se sostiene sola si cada uno puede explicar su parte, que es justamente para lo que sirve esta página.
