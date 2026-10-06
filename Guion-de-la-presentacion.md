# Guion de la presentación

Cómo mostrar KeyRing en clase: qué abrir antes, en qué orden contarlo, qué decir en cada pantalla y qué demostrar para que se vea que cada requisito del entregable está cumplido.

---

## Antes de empezar

Cinco minutos antes, con todo abierto y probado:

| Qué | Cómo |
|---|---|
| API corriendo | En la terminal 1: `cd backend && npm run start` — debe responder "API KeyRing is running" en `http://localhost:3000/api` |
| Frontend corriendo | En la terminal 2: `cd frontend && npm run dev` — la app en `http://localhost:5173` |
| Datos limpios | Si hace falta reponer los datos: borrar `backend/database.sqlite` y reiniciar la API; el seed vuelve a correr |
| Sesión cerrada | Empezar en la portada pública, sin haber entrado. La demostración empieza desde fuera. |
| Pestañas abiertas | 1) la aplicación · 2) el repositorio en GitHub · 3) la wiki · 4) el editor con el código |
| Zoom del navegador | 100 %. Con más, el dashboard no cabe y hay que desplazarse en medio de la demostración. |

Las dos cuentas están en los botones de la propia pantalla de ingreso, así que no hay que recordarlas:

- `admin@keyring.co` / `admin123` — administrador
- `user@keyring.co` / `user123` — propietario

---

## Reparto sugerido

| Integrante | De qué habla |
|---|---|
| **Emmanuel** | Modelo verbal, arquitectura por capas, decisiones técnicas, despliegue |
| **Paula** | Recorrido funcional de la aplicación y componentes reutilizables |
| **Juan Andrés** | CRUD de contratos y las pruebas de verificación |

Lo importante no es repartirse a partes iguales, sino que **quien habla de una parte sea quien pueda responder preguntas sobre ella**.

---

## Guion

### 1. Qué problema resuelve (1 min) — sin tocar la aplicación

> «Un propietario que arrienda varios inmuebles tiene la información partida en tres sitios: lo de Airbnb en la plataforma de Airbnb, los contratos fijos en papel, y los gastos en una hoja de cálculo. Nadie le dice cuánto le renta de verdad un apartamento después de descontar administración y mantenimiento. KeyRing junta las tres cosas y responde justamente eso.»

Evitar empezar por «hicimos una SPA en Vue». La tecnología se cuenta después; primero el problema.

### 2. La portada (30 s)

Mostrar la portada pública. Señalar que los dos enlaces de la cabecera llevan a secciones reales de la página, y que hay una sección que enumera los seis frentes del sistema.

### 3. Ingreso y roles (1 min)

Entrar con **`user@keyring.co`** (el propietario). Detenerse en el menú lateral:

> «Fíjense en el menú: este usuario ve cinco opciones. Ahora miren lo que pasa con el administrador.»

Escribir a mano en la barra de direcciones `/reports` y pulsar Enter → **rebota al dashboard**.

> «No es que el botón esté escondido: la ruta está protegida en el router. Aunque se escriba a mano, el guard la bloquea.»

Salir y entrar con **`admin@keyring.co`**. Ahora sí aparecen Reportes y Usuarios.

Esto demuestra de una vez: **login funcional**, **dos páginas solo para administradores** y **guards de rutas**.

### 4. Dashboard (1 min)

> «Las cuatro tarjetas se calculan sobre los datos que esta sesión puede ver, no son números fijos. Y cada una es un enlace a la pantalla donde se gestiona ese dato.»

Pulsar una tarjeta para que se vea que navega. Volver.

Señalar el panel de vencimientos: es lo primero que un propietario necesita saber.

### 5. Propiedades — el requisito de selector + tabla + gráfico (2 min)

Es **la pantalla más importante de la demostración**, porque cumple tres requisitos a la vez.

Cambiar el selector de ciudad a **Medellín** y señalar que se actualizan a la vez la tabla y los dos gráficos.

> «Los dos gráficos responden preguntas distintas a propósito: el de la izquierda cuenta cuántos inmuebles hay de cada tipo, el de la derecha cuánto arriendo concentra cada ciudad. Poner dos veces el mismo dato en dos formas no aporta nada.»

Abrir el selector y hacer notar el desplegable:

> «Este no es el `select` del navegador. El nativo no deja dar estilo a la lista de opciones porque la dibuja el sistema operativo, así que hicimos el nuestro. Funciona con teclado: flechas, Enter, Escape.»

Demostrarlo con el teclado, que es lo que nadie espera.

### 6. Un CRUD completo (1,5 min)

Crear una propiedad, editarla y borrarla, sin saltarse pasos. Al borrar, señalar la confirmación.

> «Hay cuatro CRUD completos: propiedades, contratos, transacciones y usuarios. El entregable pedía dos.»

### 7. Mapa — la segunda librería (1 min)

> «La segunda librería visual es Leaflet, sobre teselas de OpenStreetMap.»

Pasar el ratón por un marcador (aparece el globo) y **pulsarlo** (navega a la ficha).

> «Cada inmueble está en las coordenadas de su barrio, no en el centro de la ciudad: el apartamento de El Poblado cae en El Poblado.»

### 8. Reportes (1 min)

Mostrar los tres gráficos y el resumen por propiedad. Mover el rango de meses para que se vea que todo reacciona al filtro.

### 9. El código (2–3 min)

Abrir el editor y contar **la arquitectura fullstack por capas**, apoyándose en el diagrama de la wiki:

> «Ninguna vista habla con axios ni con HTTP. Una vista llama a un servicio, el servicio usa el cliente compartido `http.ts`, y solo esa capa sabe que hay una API Nest.js debajo con SQLite. La primera versión persistía en LocalStorage y al migrar a la API las vistas quedaron intactas — esa migración ya ocurrió, no es una promesa.»

Es el argumento más fuerte que tiene el proyecto. Mostrar `http.ts` y un servicio cualquiera al lado, y de ahí saltar al backend: controlador → servicio con las reglas → repositorio TypeORM.

Si preguntan por la regla más difícil: contar la de integridad referencial — la API responde 404 si un contrato apunta a una propiedad que no existe, y esa regla la cazó la suite de verificación cuando todavía se podían crear contratos huérfanos.

Después, DRY con un ejemplo concreto:

> «El cálculo del balance vive en un solo sitio, `utils/finance.ts`. Son funciones puras: no saben de Vue ni de dónde vinieron los datos. El dashboard, transacciones y reportes usan las mismas.»

### 10. Cierre (30 s)

Enlace del repositorio, de la wiki y de la instancia en GCP.

---

## Cómo demostrar cada requisito, en una tabla

Por si preguntan directamente por el checklist:

| Requisito | Dónde se ve |
|---|---|
| 7–14 páginas | 13 páginas más la de «no encontrada» |
| Home y Login | Portada pública y pantalla de ingreso |
| 2 páginas solo admin | Reportes y Usuarios — demostrado escribiendo la ruta a mano |
| 2 páginas selector + tabla + Chart.js | Propiedades, Transacciones y Reportes (son tres) |
| 2 componentes reutilizables | `DataTable`, `SelectField`, `ChartCard`, `StatCard`, `StatusBadge`, `FilterBar`, `PageHeader`, `AppIcon` |
| Chart.js + otra librería | Chart.js y Leaflet |
| 2 CRUD | Cuatro: propiedades, contratos, transacciones, usuarios |
| Las 4 clases implementadas | `User`, `Property`, `Contract`, `Transaction` |
| Datos ficticios en la primera carga | El seed de la API (`backend/src/seed/`) siembra SQLite al primer arranque; se demuestra borrando `database.sqlite` y reiniciando |
| DRY y ETC | `utils/finance.ts`, `utils/format.ts`, `utils/badges.ts`, `http.ts` cliente compartido |
| API + persistencia | Nest.js + TypeORM + SQLite (backend/), consumida con axios |

---

## Errores a evitar

- **No hacer la demostración con la sesión ya iniciada.** Se pierde la parte de roles, que es de lo más sólido que hay.
- **No leer el código en voz alta línea por línea.** Contar la decisión, no la sintaxis.
- **No decir «esto lo hicimos rápido» ni «esto está feo».** Si algo es una limitación consciente, se cuenta como decisión: «el login va por query param porque es el alcance del tutorial; el siguiente paso es POST con hash».
- **No abrir la consola del navegador durante la demostración.** Si hay que mostrar algo del backend, usar la terminal con los logs de la API.
- **Si algo falla en vivo:** recargar y seguir. Está la wiki con los pantallazos como respaldo.
