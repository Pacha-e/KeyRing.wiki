# Reglas de programación

Reglas esenciales del proyecto KeyRing. Si un push no las sigue, el arquitecto lo remite a esta página y puede revertirlo.

## Generales

1. TypeScript estricto: **toda función declara tipos de parámetros y de retorno**; prohibido `any` salvo justificación en el PR.
2. Toda vista es un **Single File Component** con `<script setup lang="ts">`.
3. Toda variable de entorno se define en el archivo de entorno local (prefijo `VITE_`); **nunca** se sube al repo ni se hardcodea un valor de configuración.
4. DRY: si la misma lógica aparece 2 veces, se extrae (componente, servicio o util).
5. ETC (*Easier to Change*): las vistas no conocen axios ni HTTP; solo hablan con servicios/stores. Cambiar la API de dirección o de tecnología no debe tocar las vistas.

## Rutas (`src/router/`)

6. Toda ruta está asociada a **una** vista en `src/views/`.
7. Toda ruta declara su `meta`: `requiresAuth` y/o `requiresAdmin`. Página nueva sin `meta` = PR devuelto.
8. Rutas de admin bajo `/admin/...` o con nombre explícito, siempre con `requiresAdmin: true`.

## Vistas (`src/views/`)

9. Una vista representa una pantalla completa; **no es reutilizable** (lo reutilizable va a `components/`).
10. Sin lógica de negocio compleja en la vista: delega a servicios/stores. La vista orquesta y muestra.

## Componentes (`src/components/`)

11. Los componentes reutilizables (`DataTable`, `FilterSelect`, `ChartCard`, `StatCard`) son **presentacionales**: reciben props, emiten eventos, no llaman servicios ni conocen la API.
12. Props tipadas con `defineProps<{...}>()` y eventos con `defineEmits<{...}>()`.
13. Antes de crear una tabla, un selector de filtro, un gráfico o una tarjeta de resumen, **usa el componente reutilizable existente**.

## Servicios (`src/services/`)

14. Toda lectura/escritura de datos pasa por un servicio; **ningún componente o vista toca `http.ts` ni axios directamente**.
15. Un servicio por entidad (`property.service.ts`, `contract.service.ts`, ...), construido sobre el cliente HTTP compartido `http.ts`. Los servicios son `async`: la respuesta de la API tarda.
16. Las operaciones de creación reciben el DTO correspondiente de `src/dtos/`.

## Interfaces y DTOs (`src/interfaces/`, `src/dtos/`)

17. Las 4 entidades del diagrama de clases tienen su interfaz en `src/interfaces/`; los campos nuevos se acuerdan con el arquitecto antes de agregarlos.
18. Los enums del dominio viven en `src/interfaces/enums.ts`; no se usan strings mágicos para type/status/mode/source.

## Stores (`src/stores/`)

19. Pinia solo para estado de sesión/global compartido entre vistas. Estado local de una pantalla va en la vista (`ref`/`computed`).

## Estilos

20. Se usa **Tailwind** (utilidades en el template). CSS personalizado solo en `src/assets/main.css` para tokens y casos que Tailwind no cubre.

## Git

21. Ramas `feature/#N-nombre-corto` desde `main`, un issue = una rama = un PR.
22. Commits en español, formato: `tipo: descripción` (feat, fix, refactor, docs, style).
23. Antes del push: `npm run lint && npm run type-check && npm run build` en verde.
24. El arquitecto revisa cada PR; puede revertir a versiones anteriores si no se siguen estas reglas.
