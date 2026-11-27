# Recetaria API

API REST para publicar recetas y validarlas profesionalmente: la comunidad publica, y chefs y nutricionistas aprueban el contenido con trazabilidad completa. Es el TP integrador del Bootcamp 5.0 (módulo Node.js).

**Stack:** Node.js 24 · Express 5 · TypeScript · PostgreSQL 15 + Prisma 7 · Zod 4 · JWT + Bcrypt · Docker Compose · Vitest + Supertest · Thunder Client

> Esta wiki es una puerta de entrada. La documentación técnica vive en el repositorio, en [`docs/`](https://github.com/zgfnicolas/recetaria/tree/main/docs), y es la única fuente de verdad: se revisa en cada pull request y parte de ella la verifican los tests.

## Empezar

- **[Recorrido de la API](Recorrido-de-la-API):** la vida completa de una receta (alta, aprobación, edición y borrado) con pedidos y respuestas reales, incluidos los errores.
- **[README](https://github.com/zgfnicolas/recetaria#readme):** instalación, variables de entorno y catálogo de endpoints.
- **[Guía para evaluadores](https://github.com/zgfnicolas/recetaria#guía-para-evaluadores):** cómo levantar el entorno, correr las pruebas y la colección de Thunder Client, y dónde se cumple cada requisito de la consigna.
- **[Solución de problemas](https://github.com/zgfnicolas/recetaria#solución-de-problemas):** puertos ocupados, Docker en Windows/macOS/Linux y Thunder Client.

## Cómo funciona

| Rol | Puede |
|---|---|
| Visitante | Ver y filtrar el catálogo |
| `USER` | Publicar recetas y editar o borrar las propias |
| `CHEF` / `NUTRITIONIST` | Lo mismo que `USER`, y aprobar recetas **de otros** |
| `ADMIN` | Borrar cualquier receta, y cambiar el rol o activar/desactivar otras cuentas |

Toda receta nace en `DRAFT`. Un revisor profesional la pasa a `APPROVED`, y si el autor la edita vuelve a `DRAFT` para que se revise de nuevo. Las aprobaciones, los reinicios, los borrados y los cambios de rol o de estado de cuenta quedan registrados en `audit_logs`, en la misma transacción que el cambio.

## Documentación del repositorio

| Documento | Contenido |
|---|---|
| [Requisitos del producto (PRD)](https://github.com/zgfnicolas/recetaria/blob/main/docs/prd.md) | Visión, alcance, historias de usuario y criterios de aceptación |
| [Reglas de negocio](https://github.com/zgfnicolas/recetaria/blob/main/docs/business_rules.md) | `RN-01` a `RN-10` y el ciclo de vida de una receta |
| [Roles y permisos](https://github.com/zgfnicolas/recetaria/blob/main/docs/roles.md) | Matriz de permisos por rol |
| [Arquitectura (SAD)](https://github.com/zgfnicolas/recetaria/blob/main/docs/sad.md) | Capas, contrato JSend, seguridad, riesgos y deuda técnica |
| [Modelo de datos](https://github.com/zgfnicolas/recetaria/blob/main/docs/data_model.md) | Diagrama ER, diccionario de datos, índices y restricciones |
| [Decisiones de arquitectura (ADR)](https://github.com/zgfnicolas/recetaria/tree/main/docs/adr) | Por qué se eligió cada parte del stack y del diseño |
| [Estrategia de pruebas](https://github.com/zgfnicolas/recetaria/blob/main/docs/testing.md) | Niveles de prueba, aislamiento de la base y cobertura HTTP |
| [Glosario](https://github.com/zgfnicolas/recetaria/blob/main/GLOSSARY.md) | Términos del dominio |
| [Roadmap](https://github.com/zgfnicolas/recetaria/blob/main/docs/roadmap.md) | Qué queda para después del MVP |
