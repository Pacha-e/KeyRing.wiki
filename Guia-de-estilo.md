# Guía de estilo

El proyecto usa **ESLint** (flat config) + **Prettier**. Se escogió ESLint sobre oxlint (visto en los tutoriales) porque es el estándar de la industria, tiene reglas específicas de Vue (`eslint-plugin-vue`) y soporte de TypeScript (`typescript-eslint`), y su configuración queda versionada en el repo para que todo el equipo use exactamente las mismas reglas.

## Uso

Antes de cada push, desde la raíz del proyecto:

```bash
npm run lint      # revisa errores y malas prácticas
npm run format    # formatea todo el código con Prettier
npm run type-check  # verifica tipos TypeScript (vue-tsc)
```

Los tres comandos deben pasar **sin errores** antes de abrir un PR.

## Configuración vigente

- `eslint.config.js` — flat config: reglas recomendadas de JS + Vue + TypeScript + Prettier
- `.prettierrc.json` — sin punto y coma (`semi: false`), comillas sencillas, trailing commas

## Reglas de estilo

- Indentación y formato: **solo** los que aplique Prettier; no se formatea a mano
- Nombres: componentes y vistas en `PascalCase.vue`; servicios, stores, interfaces y dtos en `camelCase.ts`; constantes y enums en `UPPER_SNAKE` o `PascalCase` según el caso
- Imports ordenados: librerías externas primero, luego capas internas (router → stores → services → interfaces)
- Texto de la UI siempre en **español**; identificadores de código en **inglés**
- Comentarios en español, solo cuando el código no es evidente por sí mismo
