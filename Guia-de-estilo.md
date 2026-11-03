# Guía de estilo

La referencia detallada por herramienta está en `docs/style-guide.md`. El proyecto usa Node 26 y pnpm 11.10.0; cada aplicación ejecuta sus comandos desde su propia carpeta.

## Herramientas

- **TypeScript y Vue:** contratos explícitos, componentes con props tipadas y orden de bloques del framework.
- **ESLint:** revisa reglas de código y orden configurado en cada aplicación. Ejecutar `pnpm lint`.
- **Prettier:** comprueba formato con `pnpm format:check`; `pnpm format` modifica archivos.
- **Tipos:** `pnpm typecheck` en `frontend/` y `nuxt/`; el backend compila con `pnpm build`.
- **Playwright:** `pnpm test:e2e` en las aplicaciones que lo ofrecen, después del build requerido por su configuración.

Los identificadores, comentarios y texto de desarrollo se escriben en inglés, salvo datos localizados o citas conservadas. Se separan importaciones externas e internas con comentarios y se ordenan alfabéticamente, preservando orden semántico y las excepciones de herramientas. Las utilidades y servicios ordinarios son clases con métodos; los callbacks exigidos por el framework son excepciones. CSS, rutas y bloques Vue conservan el orden que afecta su funcionamiento.

Los comandos y sus resultados deben verificarse para la revisión entregada; tener scripts configurados no implica que hayan pasado.
