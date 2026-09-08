# Pantallazos

Las tres secciones más importantes de la aplicación, capturadas sobre los datos que se siembran en la primera carga.

## 1. Dashboard

Primera pantalla tras iniciar sesión. Resume el negocio en cuatro tarjetas calculadas sobre los datos que la sesión puede ver: número de propiedades, contratos activos, ingresos del mes en curso y balance neto.

El propietario ve aquí solo sus inmuebles; el administrador, todos.

![Dashboard](assets/dashboard.png)

## 2. Propiedades — selectores, tabla y gráficos

Una de las tres páginas que combinan los tres elementos que pide el entregable.

Dos selectores (ciudad y tipo) filtran a la vez la tabla y los dos gráficos de Chart.js. El primero cuenta cuántos inmuebles hay de cada tipo; el segundo responde una pregunta distinta: cuánto arriendo estimado concentra cada ciudad. Cuando hay algún filtro puesto aparece un enlace para limpiarlos.

Los selectores no son el `<select>` del navegador sino el componente `SelectField`: el nativo no permite dar estilo a su lista de opciones porque la dibuja el sistema operativo. La tabla usa `DataTable`, con las acciones de editar y eliminar inyectadas por la vista mediante un slot, y los estados y modalidades se pintan con `StatusBadge`, que decide el color a partir de una tabla única en `utils/badges.ts`.

![Propiedades](assets/propiedades.png)

## 3. Mapa de propiedades

Segunda librería visual del proyecto, además de Chart.js: **Leaflet** sobre teselas de OpenStreetMap, con la URL configurada por variable de entorno.

Cada marcador corresponde a una propiedad visible para la sesión, situada en las coordenadas del inmueble: “Apartamento El Poblado” cae en El Poblado y no en el centro de Medellín. Un inmueble registrado sin coordenadas se sitúa cerca del centro de su ciudad, desplazado para no taparse con otros en la misma situación.

Al pasar por encima de un marcador se abre el globo con la dirección y el estado; al pulsarlo se navega a la ficha de esa propiedad. El globo se construye con nodos del DOM y `textContent`, de modo que el nombre de una propiedad no pueda inyectar marcado.

![Mapa de propiedades](assets/mapa.png)
