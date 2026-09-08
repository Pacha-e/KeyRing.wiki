# Pantallazos

Las tres secciones más importantes de la aplicación, capturadas sobre los datos que se siembran en la primera carga.

## 1. Dashboard

Primera pantalla tras iniciar sesión. Resume el negocio en cuatro tarjetas calculadas sobre los datos que la sesión puede ver: número de propiedades, contratos activos, ingresos del mes en curso y balance neto.

El propietario ve aquí solo sus inmuebles; el administrador, todos.

![Dashboard](assets/dashboard.png)

## 2. Propiedades — selectores, tabla y gráficos

Una de las tres páginas que combinan los tres elementos que pide el entregable.

Dos selectores encadenados (ciudad y tipo) filtran a la vez la tabla y los dos gráficos de Chart.js. El primero cuenta cuántos inmuebles hay de cada tipo; el segundo responde una pregunta distinta: cuánto arriendo estimado concentra cada ciudad. La tabla usa el componente reutilizable `DataTable`, con las acciones de editar y eliminar inyectadas por la vista mediante un slot.

![Propiedades](assets/propiedades.png)

## 3. Mapa de propiedades

Segunda librería visual del proyecto, además de Chart.js: **Leaflet** sobre teselas de OpenStreetMap, con la URL configurada por variable de entorno.

Cada marcador corresponde a una propiedad visible para la sesión, ubicada por ciudad y desplazada ligeramente para que dos inmuebles de la misma ciudad no queden superpuestos. El globo se construye con nodos del DOM y `textContent`, de modo que el nombre de una propiedad no pueda inyectar marcado.

![Mapa de propiedades](assets/mapa.png)
