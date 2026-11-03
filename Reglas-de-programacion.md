# Reglas de programación

La referencia completa y sus límites están en `docs/programming-rules.md`. Estas reglas resumen la organización del código actual y las observaciones del docente.

1. Separar importaciones externas e internas y ordenar nombres alfabéticamente; documentar excepciones donde el orden afecte la ejecución o una herramienta imponga otra agrupación.
2. Usar nombres descriptivos en inglés, comentarios útiles y separadores de secciones. Preservar citas y datos localizados.
3. Mantener utilidades y servicios ordinarios en clases con métodos; los callbacks requeridos por el framework son excepciones.
4. Una vista orquesta la pantalla y llama servicios; el transporte HTTP compartido está en `frontend/src/utils/HttpClient.ts`.
5. Separar interfaces, DTO, enums y datos de siembra por responsabilidad. Las cuatro entidades son `User`, `Property`, `Contract` y `Transaction`; la propiedad usa `userId`.
6. Los controladores Nest reciben DTO validados y delegan operaciones; la API valida permisos y pertenencia, sin confiar en el estado del navegador.
7. PiniaConfig registra una instancia y gestiona persistencia del estado compartido. El token de sesión tiene vigencia y puede ser revocado por el servidor.
8. En Nuxt, el blog se prerenderiza, propiedades se renderizan en el servidor con datos de Nitro y las herramientas se renderizan en el cliente.
9. Los diagramas y guías deben describir el código vigente; las capturas antiguas se identifican como históricas.
10. Antes de integrar, ejecutar lint, formato, tipos, build y pruebas relevantes desde cada aplicación; revisar el resultado sin asumir que CI ya lo hizo. No versionar dependencias, bases de datos ni artefactos de build.

El proyecto organiza la revisión mediante ramas y solicitudes de cambios. La documentación no autoriza por sí sola un commit, publicación o despliegue.
