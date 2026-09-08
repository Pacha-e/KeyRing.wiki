# Preguntas y respuestas

Preguntas que es razonable que salgan en la sustentación, con la respuesta y el archivo donde está la prueba. Sirve también para estudiar el proyecto: si se puede responder todo esto, se conoce el código.

---

## Sobre el proyecto

**¿Por qué LocalStorage y no una base de datos?**
Porque el alcance de este entregable es el front-end. La aplicación está construida para que eso cambie sin tocar casi nada: solo `services/storage.ts` sabe que hay un LocalStorage debajo. Las vistas hablan con servicios, y los servicios con `storage.ts`. Sustituir ese archivo por llamadas HTTP deja intactas vistas, componentes, guards y cálculos.

**¿Qué pasa si dos personas usan la aplicación?**
Cada navegador tiene su propio LocalStorage, así que hoy no comparten datos. Es una consecuencia asumida del alcance, y desaparece cuando la persistencia pase a la API del Entregable 2.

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

**¿Por qué los datos se cargan en el cuerpo del `setup` y no en `onMounted`?**
Porque LocalStorage responde de forma síncrona. Si se esperara a `onMounted`, la primera pintada mostraría la tabla vacía y un instante después los datos. Con una API real sí habría que hacerlo asíncrono, y ahí `onMounted` volvería a ser lo correcto.

**¿Cómo se comunican los componentes?**
Hacia abajo con props, hacia arriba con `emit`. `DataTable` recibe `columns` y `rows` y no sabe qué son; la vista le inyecta los botones de cada fila con un slot con alcance (`#actions="{ row }"`) y el contenido de una celda con `#cell-<clave>`. Así el componente no conoce el dominio.

**¿Qué es `v-model` en un componente propio?**
Azúcar para una prop `modelValue` más un evento `update:modelValue`. `SelectField` y `FilterSelect` lo implementan así, por eso se usan igual que un campo nativo.

**¿Qué hace `computed` y por qué no una función normal?**
`computed` cachea: solo recalcula cuando cambia alguna de sus dependencias reactivas. Las tablas filtradas y los datos de los gráficos son `computed`, así que al cambiar un selector se recalculan una sola vez y no en cada repintado.

---

## Sobre la arquitectura

**Explique las capas.**
Vistas → Componentes / Servicios → `storage.ts` → LocalStorage, con el router y sus guards decidiendo qué vista se monta y el store de sesión diciendo quién es el usuario. `utils/finance.ts` queda aparte: son funciones puras que reciben arreglos y devuelven números.

| Capa | Responde a | Nunca hace |
|---|---|---|
| Vistas | Orquestar una pantalla | Tocar `storage.ts` |
| Componentes | Cómo se ve | Llamar servicios |
| Router + Guards | Qué se muestra y a quién | Lógica de negocio |
| Store | Quién tiene la sesión | Estado de una sola pantalla |
| Servicios | Qué datos hay y quién los ve | Calcular totales |
| `utils/finance` | Cuánto suman | Leer o escribir datos |
| `storage.ts` | Cómo se persiste | Conocer el dominio |

**¿Por qué `storage.ts` es genérico y no uno por entidad?**
Porque las cuatro entidades necesitan exactamente lo mismo: listar, buscar por id, insertar, actualizar y borrar. Escribir eso cuatro veces sería la violación de DRY más obvia del proyecto. Lo específico de cada entidad —quién puede ver qué— vive en su servicio.

**¿Cómo se protegen las rutas de administrador?**
Con `meta: { requiresAdmin: true }` en la ruta y un `router.beforeEach` que consulta el store. Se puede demostrar escribiendo `/reports` a mano estando con la cuenta de propietario: rebota al dashboard.

**¿Eso es seguridad real?**
No, y conviene decirlo sin rodeos. Es control de navegación en el cliente: cualquiera con las herramientas de desarrollo puede alterar el LocalStorage. La seguridad de verdad se hace en el servidor, y llega con la API del Entregable 2. Lo que hay aquí es lo que corresponde a un front-end.

---

## Sobre decisiones concretas del código

**¿Por qué no hay objetos anidados en el modelo?**
Cada entidad guarda la clave del otro extremo: `Property.ownerId`, `Contract.propertyId`, `Transaction.propertyId`. Es lo que corresponde a un almacén por colecciones, y es también lo que devolverá la API, así que el modelo no cambia al migrar.

**¿Por qué todos los `id` son `string`?**
Porque son UUID v4, que son cadenas. LocalStorage no tiene un contador central que pudiera entregar «el siguiente número»: habría que guardar el último id aparte por colección, y dos pestañas abiertas podrían leer el mismo valor y duplicar. El UUID no necesita coordinación. Además es lo que devolverá la API del Entregable 2 —los ids de texto son lo habitual en bases reales, como el ObjectId de Mongo—, así que el modelo no cambia al migrar. Y de regalo: `number` en JavaScript es float64 y los enteros de 64 bits pierden precisión; como un id solo se compara por igualdad y jamás se suma ni se ordena, `string` es el tipo honesto. En el código los emite `generateId()` en `storage.ts`: usa `crypto.randomUUID()` cuando el contexto lo permite (HTTPS o localhost) y construye el mismo UUID a mano cuando no, que es lo que pasa al servir la app por HTTP en la instancia.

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
- `storage.ts`: un repositorio para las cuatro entidades.
- `utils/finance.ts`: la aritmética del negocio en un solo lugar; la usan dashboard, transacciones y reportes.
- `utils/format.ts`: el formato del peso colombiano, que estaba repetido en seis sitios.
- `.field-input`: las clases de un campo de formulario, que estaban copiadas en los cuatro formularios.
- Los componentes reutilizables: una tabla, un selector, una tarjeta de gráfico.

**¿Y ETC («fácil de cambiar»)?**
La prueba concreta es el cambio de persistencia: pasar a una API toca un archivo. La segunda es el formato de moneda: mostrar decimales se cambia en una función.

**¿Qué es lo que más les costó?**
Una respuesta honesta y concreta funciona mejor que una genérica: integrar el trabajo de tres personas sin que se duplicara la lógica. Hubo código repetido entre ramas y hubo que auditarlo y unificarlo antes de la entrega.

---

## Sobre las pruebas

**¿Tienen pruebas?**
Hay tres suites de verificación en `frontend/.verify/`, ejecutables con `npm run verify`:
- `servicios` — la capa de datos sin DOM.
- `guards` — autenticación y permisos por rol.
- `vistas` — renderiza las vistas de verdad y comprueba lo que muestran.

No son pruebas unitarias con Vitest, sino comprobaciones contra los criterios de las tareas del tablero.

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

**«Esto no tiene backend, ¿no es muy poco?»**
El entregable pedía explícitamente el front-end con la base en LocalStorage. Lo que sí se puede defender es que está preparado para el siguiente paso, y eso es una decisión de arquitectura, no una casualidad.

**«Las contraseñas están en texto plano.»**
Cierto, y está reconocido. En LocalStorage no hay forma de guardarlas de manera segura: cualquier cosa que hiciera el cliente sería reversible desde el propio cliente. El cifrado corresponde al servidor. Lo que sí se cuidó es que la capa de usuarios nunca exponga la contraseña a la vista: la tabla de administración arma cada fila campo por campo en lugar de volcar el objeto.

**«¿Por qué tantos componentes?»**
Cada uno resuelve una repetición real que existía. `PageHeader` nació porque siete pantallas tenían el mismo encabezado escrito de siete formas distintas.

**«¿Este código lo escribieron ustedes?»**
Está el historial de commits, el tablero con las tareas repartidas y las ramas de cada integrante. La respuesta se sostiene sola si cada uno puede explicar su parte, que es justamente para lo que sirve esta página.
