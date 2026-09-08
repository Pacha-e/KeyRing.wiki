# Arquitectura del código

Recorrido completo del proyecto: qué hace cada carpeta, qué hace cada archivo y
cómo se comunican entre sí. Pensado para poder defender cualquier línea del
código sin tener que abrirlo.

## 1. La idea en una frase

KeyRing es una **SPA**: el navegador descarga la aplicación una sola vez y a
partir de ahí todo ocurre sin recargar la página. No hay servidor propio todavía;
la "base de datos" es el **LocalStorage** del navegador.

El código está organizado en **capas**, y la regla que las gobierna es que cada
capa solo habla con la de abajo:

```
Vistas  ─────►  Componentes reutilizables
   │
   ├──────────►  Router (decide qué vista se muestra y quién puede verla)
   │
   ├──────────►  Store de Pinia (quién tiene la sesión abierta)
   │
   ├──────────►  Servicios  ──────►  storage.ts  ──────►  LocalStorage
   │                                                       (el navegador)
   └──────────►  utils/finance.ts (cálculos puros, sin datos propios)
```

**Por qué importa esta separación.** En el Entregable 2 la persistencia deja de
ser LocalStorage y pasa a ser una API. Cuando eso ocurra, el único archivo que
cambia es `storage.ts`. Las vistas ni se enteran. Eso es el principio ETC
(*Easier to Change*) aplicado de forma concreta, no como frase de manual.

## 2. Raíz del repositorio

```
KeyRing/
├── .gitignore     Qué NO se sube a GitHub, para todo el repositorio
├── README.md      Cómo ejecutar el proyecto y cuál es la ruta principal
└── frontend/      El proyecto Vue completo
```

Esta estructura es la del curso: el proyecto vive dentro de `frontend/` porque en
el Entregable 2 se le suma una carpeta hermana `fullstack/` con la API. Por eso
hay **dos** `.gitignore`: el de la raíz cubre el repositorio entero
(`**/node_modules/`) y el de `frontend/` cubre el proyecto Vue.

Un detalle contraintuitivo: **`dist/` sí se versiona**, cuando normalmente un
build compilado jamás se sube. La razón es el despliegue: la máquina virtual de
Google Cloud clona el repositorio y construye la imagen Docker a partir del build
ya compilado, sin instalar Node. Si `dist/` no estuviera en el repositorio, no
habría nada que servir.

## 3. `frontend/` — archivos de configuración

| Archivo | Qué hace |
|---|---|
| `package.json` | Lista las dependencias y define los comandos (`dev`, `build`, `lint`, `type-check`, `format`) |
| `package-lock.json` | Fija la versión exacta de cada dependencia, para que la app se construya igual en cualquier máquina |
| `vite.config.ts` | Configura Vite (el servidor de desarrollo y el compilador) y activa los plugins de Vue y Tailwind |
| `index.html` | La **única** página HTML real. Contiene un `<div id="app">` vacío que Vue rellena, y carga `src/main.ts` |
| `tsconfig.json` | Reglas de TypeScript para el código de la aplicación |
| `tsconfig.node.json` | Reglas de TypeScript para los archivos que corren en Node, como `vite.config.ts`. Están separados porque el navegador y Node tienen APIs distintas |
| `eslint.config.js` | El linter: qué se considera un error de estilo o una mala práctica |
| `.prettierrc.json` | El formateador: comillas simples, sin punto y coma, comas finales |
| `.env.example` | Plantilla de variables de entorno. El archivo real con valores nunca se sube |
| `Dockerfile` | Receta de la imagen que sirve la app en producción |
| `nginx.conf` | Configuración del servidor web dentro de esa imagen |
| `dist/` | Resultado de `npm run build`: el HTML, CSS y JavaScript ya compilados |

### El par `Dockerfile` + `nginx.conf`

Estos dos archivos resuelven un problema concreto y vale la pena entenderlo.

El router de la aplicación usa **modo history**: la URL se ve como
`/dashboard`, sin almohadilla. Pero en el servidor **no existe** ningún archivo
llamado `dashboard`. Si alguien entra directo a esa dirección o pulsa F5 estando
ahí, un servidor normal responde 404.

La línea que lo resuelve es esta, dentro de `nginx.conf`:

```nginx
try_files $uri $uri/ /index.html;
```

Significa: *busca un archivo con esa ruta; si no existe, busca una carpeta; y si
tampoco, entrega `index.html`*. Así el navegador siempre recibe la aplicación, y
es el router de Vue quien decide qué mostrar.

El `Dockerfile` parte de `nginx:alpine`, copia dentro `dist/` y ese `nginx.conf`,
y expone el puerto 80. Nada más: la imagen no compila, solo sirve.

## 4. El arranque: `main.ts`, `App.vue`, `index.html`

Estos tres archivos son la cadena que pone la aplicación en pantalla.

**`index.html`** carga `src/main.ts`. **`main.ts`** hace cuatro cosas en orden:

```ts
seedDatabase()                 // 1. siembra datos ficticios si es la primera vez
const app = createApp(App)     // 2. crea la aplicación a partir de App.vue
app.use(createPinia())         // 3. activa el manejo de estado
app.use(router)                // 4. activa las rutas
app.mount('#app')              //    y la inyecta en el <div id="app">
```

El orden importa: la siembra ocurre **antes** de montar, porque el store de
sesión se hidrata al crearse y necesita que los usuarios ya existan.

**`App.vue`** es el marco que rodea a todas las páginas: la barra de navegación
arriba, el pie abajo, y en medio un `<router-view />`. Ese `<router-view />` es un
hueco donde el router va insertando la vista que corresponde a la URL actual. Por
eso la navegación no recarga nada: solo cambia lo que hay dentro de ese hueco.

### `env.d.ts` — el archivo de una sola línea

```ts
/// <reference types="vite/client" />
```

Esa línea no es código que se ejecute. Es una instrucción para **TypeScript**:
"carga las definiciones de tipos de Vite". Sin ella, TypeScript no sabría que
existen cosas como `import.meta.env` (las variables de entorno) ni que se pueden
importar archivos `.vue` o imágenes, y marcaría errores falsos en todo el
proyecto.

Es un archivo de una línea porque su trabajo es exactamente ese: existir para que
el compilador encuentre la referencia. Borrarlo rompe la compilación.

## 5. `src/interfaces/` — el vocabulario del negocio

Aquí viven las **cuatro clases del diagrama de clases**, traducidas a tipos de
TypeScript. Ninguna contiene lógica: solo describen la forma de los datos.

| Archivo | Describe |
|---|---|
| `UserInterface.ts` | Un usuario: nombre, correo, credencial, teléfono, ciudad, antigüedad, rol y los ids de sus propiedades |
| `PropertyInterface.ts` | Un inmueble: nombre, dirección, ciudad, tipo, modalidad de arriendo, estado, arriendo estimado, administración, otros costos y el id de su dueño |
| `ContractInterface.ts` | Un contrato: propiedad, canon, fechas de inicio y fin, arrendatario, contacto y estado |
| `TransactionInterface.ts` | Un movimiento: propiedad, tipo (ingreso o gasto), fuente, monto, fecha y descripción |
| `enums.ts` | Los valores cerrados del dominio y su etiqueta en español |

### Por qué `enums.ts` es más importante de lo que parece

Un enum evita los **strings mágicos**. Sin él, el estado de una propiedad sería
la cadena `"ACTIVE"` escrita a mano en quince sitios, y un solo `"Active"` mal
tecleado rompería un filtro sin que nadie lo notara. Con el enum, escribir
`PropertyStatus.ACTIVO` es un error de compilación inmediato.

El archivo tiene dos mitades. Arriba, los valores que se **guardan**:

```ts
export enum PropertyStatus { ACTIVE = 'ACTIVE', VACANT = 'VACANT' }
```

Abajo, cómo se **muestran** en pantalla:

```ts
export const PropertyStatusLabel = Object.freeze({
  [PropertyStatus.ACTIVE]: 'Activa',
  [PropertyStatus.VACANT]: 'Vacante',
})
```

Esa separación permite que el dato guardado sea estable en inglés mientras la
interfaz está toda en español, sin traducir a mano en cada vista. `Object.freeze`
impide que alguien modifique las etiquetas en tiempo de ejecución por accidente.

## 6. `src/dtos/` — los archivos de una línea, explicados

Los cuatro archivos de esta carpeta son casi idénticos:

```ts
export type CreatePropertyDTO = Omit<PropertyInterface, 'id'>
```

**Qué dice:** "un `CreatePropertyDTO` es exactamente una propiedad, pero sin el
campo `id`".

**Por qué existe.** Cuando se crea una propiedad todavía no hay `id`: lo genera
el repositorio al guardarla. Si el formulario usara `PropertyInterface`,
TypeScript exigiría un `id` que aún no existe y habría que inventarse un valor
falso. El DTO (*Data Transfer Object*) es el tipo de "lo que viaja hacia el
almacenamiento".

**Por qué una sola línea es la respuesta correcta.** `Omit` deriva el tipo del
original. Si mañana `PropertyInterface` gana un campo, el DTO lo hereda solo. Si
en vez de eso se hubieran copiado los diez campos a mano, cada cambio habría que
hacerlo en dos sitios y tarde o temprano se desincronizan. Una línea que no se
puede desincronizar es mejor que diez que sí.

Es DRY aplicado a los tipos, no solo al código.

## 7. `src/services/` — la única puerta a los datos

Esta es la capa más importante del proyecto. **Ninguna vista ni componente puede
importar `storage.ts`**: todos pasan por un servicio. Es la regla 14 de las
[[Reglas-de-programacion]].

### `storage.ts` — el repositorio genérico

Es el único archivo que habla con el navegador. Guarda cada colección como un
arreglo JSON bajo su propia clave:

```ts
export const STORAGE_KEYS = {
  users: 'keyring_users',
  properties: 'keyring_properties',
  contracts: 'keyring_contracts',
  transactions: 'keyring_transactions',
}
```

Y expone cinco operaciones **genéricas**, que sirven para las cuatro entidades:

| Función | Qué hace |
|---|---|
| `findAll<T>(key)` | Devuelve la colección completa |
| `findById<T>(key, id)` | Un registro, o `null` |
| `insert<T>(key, nuevo)` | Genera un id con `crypto.randomUUID()` e inserta |
| `applyChanges<T>(key, id, cambios)` | Modifica solo los campos indicados |
| `deleteById(key, id)` | Elimina |

El `<T>` es lo que evita cuatro copias de este archivo. `findAll<PropertyInterface>`
devuelve propiedades tipadas; `findAll<UserInterface>` devuelve usuarios. Una sola
implementación, cuatro entidades: eso es DRY.

Dos decisiones defensivas que conviene poder explicar:

- `readCollection` está envuelto en `try/catch` y devuelve `[]` si el JSON está
  corrupto. Si un usuario edita el LocalStorage a mano, la app arranca vacía en
  vez de romperse en blanco.
- `applyChanges` termina con `{ ...registro, ...cambios, id }`. El `id` va **al
  final** a propósito: aunque alguien mande un id distinto entre los cambios, el
  original gana y el registro no puede cambiar de identidad.

### Los cuatro servicios de entidad

`property.service.ts`, `contract.service.ts`, `transaction.service.ts` y
`user.service.ts`. Todos importan el repositorio como namespace:

```ts
import * as storage from './storage'
```

Así, en el punto de uso se lee `storage.findAll(storage.STORAGE_KEYS.properties)`
y queda a la vista que se está tocando la persistencia.

Cada uno expone `list`, `listForUser`, `findById`, `create`, `update` y `remove`,
más las consultas propias de su entidad. **La pieza clave es `listForUser`:**

```ts
export function listForUser(user: SessionUser | null): PropertyInterface[] {
  if (!user) return []
  const allProperties = list()
  return user.role === UserRole.ADMIN
    ? allProperties
    : allProperties.filter((property) => property.ownerId === user.id)
}
```

Es lo que hace verdad el modelo verbal: el administrador ve todo el negocio, el
propietario solo sus inmuebles. Contratos y transacciones lo heredan preguntando
primero qué propiedades ve el usuario:

```ts
const visibles = new Set(propertyService.listForUser(user).map((p) => p.id))
return list().filter((c) => visibles.has(c.propertyId))
```

`user.service.ts` añade las **guardas de integridad**: `countAdmins()` y
`blockedFromRemoval()`, que impiden que alguien se elimine a sí mismo o que el
sistema se quede sin ningún administrador. Están en el servicio y no en la vista
a propósito: son reglas del negocio, no de la pantalla.

### `auth.service.ts` y `seed.ts`

**`auth.service.ts`** valida correo y credencial contra la colección de usuarios y
guarda la sesión. El detalle importante:

```ts
export type SessionUser = Omit<UserInterface, 'password'>
```

La credencial se **borra** del objeto antes de guardarlo como sesión. Aunque el
almacenamiento sea ficticio, la sesión nunca la contiene.

**`seed.ts`** crea los datos de demostración la primera vez que se abre la app.
Usa una bandera (`keyring_seeded`) para no duplicarlos en cada recarga, y calcula
las fechas con `isoDateDaysAgo(n)` en vez de escribirlas fijas, para que los
datos siempre se vean recientes. También expone `resetDatabase()` para volver a
empezar desde la consola del navegador.

## 8. `src/utils/finance.ts` — la aritmética, en un solo sitio

Funciones **puras**: reciben arreglos, devuelven números. No conocen Vue, ni
LocalStorage, ni de dónde salieron los datos.

| Función | Devuelve |
|---|---|
| `sumAmountsByType` | Total de ingresos o de gastos |
| `summarizeTransactions` | `{ income, expense, net }` de un conjunto |
| `summarizePropertyBalance` | Lo mismo, para una propiedad |
| `listMonthsPresent` | Los meses con movimientos, para el eje X de los gráficos |
| `sumAmountsByMonth` | Total de un tipo dentro de un mes |
| `sumIncomeForCurrentMonth` | Ingresos del mes en curso |
| `sumIncomeBySource` | Ingresos agrupados por fuente |
| `sumNetProfitByCity` | Utilidad neta por ciudad |
| `sumEstimatedRentByCity` | Arriendo estimado por ciudad |

**Por qué es una capa aparte de los servicios.** Un servicio responde *"¿qué
datos hay?"*; `finance.ts` responde *"¿cuánto suman?"*. Son preguntas distintas.
Mezclarlas llevó en su momento a tener la misma suma escrita en el servicio y
otra vez dentro de cada vista. Al concentrarla aquí, el dashboard, los reportes y
la página de transacciones calculan el neto con **la misma función**, y si la
fórmula cambia, cambia en un solo lugar.

Además, al ser puras, son las funciones más fáciles de probar de todo el
proyecto: entran datos, sale un número, sin montar nada.

### Los otros dos módulos de `utils/`, y por qué están separados

`finance.ts` responde *"¿cuánto suman?"*. Junto a él hay otros dos archivos que
resuelven repeticiones distintas, y están aparte a propósito porque responden a
preguntas distintas:

| Archivo | Responde a | Por qué existe |
|---|---|---|
| `format.ts` | ¿Cómo se escribe un peso colombiano? | El mismo `toLocaleString('es-CO', …)` estaba repetido en seis vistas. Si mañana se decide mostrar decimales, se cambia aquí |
| `badges.ts` | ¿De qué color va este estado? | Antes cada vista decidía el color por su cuenta, y el dashboard llegó a pintar de verde cualquier contrato sin mirar su estado |

`badges.ts` no calcula nada: es una tabla de correspondencias entre cada valor de
los enums del dominio y un tono de `StatusBadge`. Al estar tipada como
`Record<ContractStatus, BadgeTone>`, **añadir un estado nuevo al enum rompe la
compilación** hasta que se decida su color. Es la clase de error que conviene que
salte al compilar y no en la pantalla del docente.

Junto a ellos, `config/chart.config.ts` hace lo mismo con la paleta de los
gráficos: el verde de ingreso y el rojo de gasto —los mismos de los badges— y los
dos colores de la marca. Está en `config/` y no en `utils/` porque no es una
función, son valores.

## 9. `src/stores/auth.ts` — la sesión

Pinia es el estado **compartido entre vistas**. Aquí solo vive una cosa: quién
inició sesión.

```ts
state:   { user: SessionUser | null }
getters: isAuthenticated, isAdmin
actions: login(email, password), logout()
```

Se hidrata al crearse llamando a `authService.currentUser()`, por eso al
refrescar la página la sesión sobrevive.

**Por qué solo esto está en Pinia.** El filtro de ciudad de la página de
propiedades es un `ref` dentro de esa vista, no un store, porque a nadie más le
importa. La sesión sí: la usan el router para las guardas, la barra de navegación
para mostrar enlaces y todos los servicios para filtrar por propietario. La regla
es: al store solo sube lo que necesitan varias pantallas a la vez.

## 10. `src/router/index.ts` — rutas y permisos

Define las 13 rutas de contenido más el 404. Dos mecanismos:

**Carga diferida.** Cada ruta importa su vista así:

```ts
component: () => import('../views/PropertyList.vue')
```

La flecha convierte el import en una función que solo se ejecuta cuando alguien
visita esa ruta. Por eso en el build aparecen archivos separados: el mapa con
Leaflet pesa 157 KB y no se descarga si el usuario nunca entra al mapa.

**Guardas.** Cada ruta declara qué exige:

```ts
meta: { requiresAuth: true, requiresAdmin: true }
```

Y un único `beforeEach` las hace cumplir, antes de mostrar nada:

```ts
if (to.name === 'login' && authStore.isAuthenticated) return { name: 'dashboard' }
if (to.meta.requiresAuth && !authStore.isAuthenticated)
  return { name: 'login', query: { redirect: to.fullPath } }
if (to.meta.requiresAdmin && !authStore.isAdmin) return { name: 'dashboard' }
```

Tres reglas que cubren todos los casos: quien ya entró no vuelve al login; quien
no entró va al login **guardando a dónde quería ir**, para devolverlo allí
después; y quien no es administrador no llega a las páginas de admin aunque
escriba la URL a mano.

## 11. `src/components/` — lo reutilizable

Todos son **presentacionales**: reciben props, emiten eventos, y **no llaman
servicios ni conocen el almacenamiento**. Esa es la regla 11 de la wiki y es lo
que los hace reutilizables: no saben de dónde salen sus datos.

| Componente | Qué recibe | Qué hace |
|---|---|---|
| `DataTable` | `columns`, `rows`, `emptyMessage`, `emptyHint` | Pinta cualquier tabla. Slot `actions` con la fila y slot `cell-<clave>` por celda. Las columnas marcadas `align: 'right'` van alineadas a la derecha y no parten de línea, que es lo que necesitan el dinero y las fechas |
| `SelectField` | `options`, `modelValue`, `label`, `labelVariant` | El desplegable del proyecto. Dibuja la lista con HTML porque el `<select>` nativo no deja darle estilo. Genérico en el tipo del valor |
| `FilterSelect` | `label`, `options`, `modelValue`, `allLabel` | Envuelve a `SelectField` añadiendo la opción “Todos” delante. Es el que usan las barras de filtro |
| `FilterBar` | `title` | Agrupa los selectores de un listado en una pieza con fondo propio, para que se lean como un control de la tabla y no como campos sueltos |
| `ChartCard` | `title`, `type`, `chartData`, `height` | Envuelve Chart.js. Resuelve el tipo por prop: `bar`, `line`, `doughnut` o `pie`. Fija el alto del lienzo y desactiva la relación de aspecto |
| `StatCard` | `title`, `value`, `icon`, `to`, `hint` | La tarjeta de métrica del dashboard. Con `to` se comporta como enlace a la pantalla donde se gestiona ese dato |
| `StatusBadge` | `label`, `tone` | Etiqueta de color para estados dentro de las tablas |
| `PageHeader` | `title`, `subtitle` | El encabezado de todas las pantallas, con un slot `actions` para el botón principal |
| `AppIcon` | `name`, `size` | Los iconos de trazo, en un solo archivo. Heredan el color del texto que los rodea |
| `AppNavbar` | — | Navegación. Lee el store para mostrar enlaces según el rol |
| `AppFooter` | — | Pie de página |
| `PublicHeader` | — | Cabecera de las páginas públicas |

### Cómo se comunica `DataTable` con quien lo usa

Es el mejor ejemplo del patrón. La vista le pasa datos hacia abajo y el
componente le devuelve el control hacia arriba:

```vue
<DataTable :columns="tableColumns" :rows="tableRows">
  <template #actions="{ row }">
    <button @click="deleteTransaction(String(row.id))">Eliminar</button>
  </template>
</DataTable>
```

`DataTable` no sabe qué es una transacción ni qué significa eliminarla. Solo sabe
pintar filas y ofrecer un hueco. La vista pone dentro de ese hueco los botones
que tengan sentido para su entidad. Por eso la misma tabla sirve en propiedades,
contratos, transacciones, reportes y usuarios sin tocarla.

`AppNavbar` es la excepción consciente: sí lee el store, porque su trabajo
**es** reaccionar a la sesión. No lee datos de negocio.

### Por qué existe `SelectField`

Es el único componente del proyecto que reimplementa algo que el navegador ya
trae, así que conviene poder justificarlo: un `<select>` nativo **no permite dar
estilo a su lista de opciones**, porque la dibuja el sistema operativo y el CSS
de la página no la alcanza. Con el nativo, la caja se podía integrar con la marca
pero la lista desplegada seguía siendo ajena.

El coste de dibujarla con HTML es tener que devolver a mano todo lo que el
control nativo daba gratis, y por eso `SelectField` incluye:

- Teclado completo: flechas para moverse, `Inicio` y `Fin` para ir a los
  extremos, `Enter` o espacio para elegir, `Escape` y `Tab` para cerrar.
- Cierre al pulsar fuera, con el listener global montado **solo mientras la
  lista está abierta**.
- Roles `combobox`, `listbox` y `option`, con `aria-expanded`, `aria-selected` y
  la etiqueta enlazada por `aria-labelledby`.

Además es **genérico en el tipo del valor** (`generic="T extends string | number"`).
Enlazado con `v-model` a un campo de tipo `PropertyType`, lo que emite sigue
siendo `PropertyType`: si alguien pasara una opción de otro enum, falla al
compilar en vez de fallar en ejecución.

## 12. `src/views/` — una vista por ruta

Una vista representa **una pantalla completa** y no se reutiliza: lo reutilizable
vive en `components/`.

| Vista | Ruta | Acceso |
|---|---|---|
| `HomeView` | `/` | Pública |
| `LoginView` | `/login` | Pública |
| `DashboardView` | `/dashboard` | Con sesión |
| `PropertyList` | `/properties` | Con sesión |
| `PropertyForm` | `/properties/new` y `/properties/:id/edit` | Con sesión |
| `ContractList` | `/contracts` | Con sesión |
| `ContractForm` | `/contracts/new` y `/contracts/:id/edit` | Con sesión |
| `TransactionList` | `/transactions` | Con sesión |
| `PropertyMap` | `/map` | Con sesión |
| `ReportsView` | `/reports` | **Solo admin** |
| `UserAdmin` | `/admin/users` | **Solo admin** |
| `NotFound` | cualquier otra | Pública |

### El patrón que siguen todas

```ts
const visibleProperties = ref<PropertyInterface[]>([])   // 1. estado local

function reloadFromStorage(): void {                      // 2. cómo se llena
  visibleProperties.value = propertyService.listForUser(authStore.user)
}

onMounted(reloadFromStorage)                              // 3. se llena al entrar

const matchingProperties = computed(() => ...)            // 4. se deriva lo demás
```

Lo importante del paso 3 y 4: cada vez que se crea, edita o elimina algo, la vista
vuelve a llamar `reloadFromStorage()`. Sin eso, la fila borrada seguiría en
pantalla hasta recargar. Y todo lo que se muestra es `computed`, así que basta
cambiar un filtro para que tabla y gráfico se recalculen solos.

### Detalles concretos que vale la pena conocer

**`PropertyForm` y `ContractForm` sirven para crear y para editar.** Distinguen
por la ruta: si hay `:id` están editando. Y usan `watch` en vez de `onMounted`:

```ts
watch(propertyId, loadFormFromRoute, { immediate: true })
```

La razón es sutil: al ir de `/properties/A/edit` a `/properties/B/edit` la ruta es
la misma, así que Vue **reutiliza** el componente y `onMounted` no se dispara de
nuevo. El formulario seguiría mostrando la propiedad A. El `watch` sí reacciona.
Además, si el id no existe, redirigen al listado en lugar de guardar sobre la
nada.

**`TransactionList` y `UserAdmin` gestionan sus formularios dentro de la misma
página**, con un modal, en lugar de rutas propias. Es una decisión de diseño: el
enunciado limita a 14 páginas y hacerlo por rutas habría sumado cuatro más.

**`PropertyMap` construye los globos del mapa con nodos del DOM**, no con texto
HTML:

```ts
const titulo = document.createElement('strong')
titulo.textContent = property.name
```

Leaflet inserta como HTML crudo lo que se le pase. Como el usuario puede escribir
el nombre de la propiedad, un nombre con etiquetas se ejecutaría. `textContent`
lo trata siempre como texto.

**`ReportsView` no filtra por propietario**, a diferencia de todas las demás. Es
deliberado: es la vista global del negocio y solo la ven administradores.

## 13. Un recorrido completo, de punta a punta

Para amarrar todo, seguimos **qué pasa exactamente cuando alguien elimina una
transacción**:

1. El usuario pulsa "Eliminar" en una fila. Ese botón está dentro del slot
   `actions` que `TransactionList` le pasó a `DataTable`.
2. `DataTable` **no sabe** qué hace ese botón. Solo entrega la fila al slot.
3. Se ejecuta `deleteTransaction(id)` en la vista, que pide confirmación.
4. La vista llama `transactionService.remove(id)`. **No toca LocalStorage.**
5. El servicio traduce eso a
   `storage.deleteById(storage.STORAGE_KEYS.transactions, id)`.
6. `storage.ts` lee la colección, filtra el registro y reescribe el arreglo JSON.
   **Es el único punto donde se toca el navegador.**
7. La vista llama `reloadFromStorage()`, que vuelve a pedir la lista al servicio
   filtrada por sesión.
8. Al cambiar `visibleTransactions`, Vue recalcula `matchingTransactions`,
   `tableRows` e `incomeVsExpenseChart`, porque los tres son `computed`.
9. Tabla y gráfico se repintan solos. Nadie los actualizó a mano.

Ahora imagina el Entregable 2, cuando los datos vengan de una API. Cambia
**únicamente el paso 6**. Los pasos 1 a 5 y 7 a 9 quedan idénticos. Eso es lo que
compra la separación en capas, y es exactamente el argumento a dar si preguntan
por qué el código está organizado así.

## 14. Resumen de responsabilidades

| Capa | Responde a | No debe |
|---|---|---|
| `interfaces/` | ¿Qué forma tienen los datos? | Contener lógica |
| `dtos/` | ¿Qué viaja al crear algo? | Duplicar campos a mano |
| `storage.ts` | ¿Cómo se guarda? | Conocer el dominio |
| `services/` | ¿Qué datos hay y quién los ve? | Calcular totales |
| `utils/finance.ts` | ¿Cuánto suman? | Leer o escribir datos |
| `stores/` | ¿Quién tiene la sesión? | Guardar estado de una sola pantalla |
| `router/` | ¿Qué se muestra y quién puede? | Contener lógica de negocio |
| `components/` | ¿Cómo se ve? | Llamar servicios |
| `views/` | ¿Cómo se orquesta una pantalla? | Tocar `storage.ts` |

Si al escribir código una capa necesita hacer algo de la columna "No debe", casi
siempre significa que falta una función en la capa de al lado.

## 15. Convenciones de nombres

Hay **una sola** forma de nombrar cada cosa. Si encuentras dos, es un error que
hay que corregir, no una alternativa válida.

| Elemento | Convención | Ejemplo |
|---|---|---|
| Vistas y componentes | `PascalCase.vue` | `PropertyList.vue` |
| Servicios, stores, utils | `camelCase.ts` | `property.service.ts` |
| Interfaces y DTOs | `PascalCase.ts` | `UserInterface.ts` |
| Store de sesión en una vista | `authStore` | `const authStore = useAuthStore()` |
| Lista cargada de un servicio | `visibleX` | `visibleProperties` |
| Resultado de aplicar filtros | `matchingX` | `matchingTransactions` |
| Valor elegido en un selector | `selectedX` | `selectedCity` |
| Datos de la tabla | `tableRows`, `tableColumns` | |
| Estado de un formulario | `xForm` | `propertyForm` |
| Mensaje de error de formulario | `formError` | |
| Id del registro en edición | `editingXId` | `editingUserId` |
| Booleano | `isX` | `isEditing`, `isFormVisible` |
| Recargar un listado | `reloadFromStorage()` | |
| Cargar un formulario desde la ruta | `loadFormFromRoute()` | |
| Construir un registro vacío | `buildEmptyX()` | `buildEmptyContract()` |
| Validar antes de guardar | `findValidationError()` | Devuelve el mensaje o `null` |
| Guardar | `saveX()` | `saveTransaction()` |

**Idioma.** Los identificadores van en **inglés**; los comentarios y todo el texto
que ve el usuario, en **español**. Nunca mezclados dentro del mismo nombre.

**Funciones.** Empiezan por verbo y dicen la acción completa. `sumAmountsByMonth`
en lugar de `sumByMonth`; `loadFormFromRoute` en lugar de `load`, porque cargar
un formulario y recargar un listado no son la misma operación aunque ambas
"carguen".
