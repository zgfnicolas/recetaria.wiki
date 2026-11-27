# Recorrido de la API

Este recorrido sigue la vida completa de una receta, del alta al borrado, pasando por la aprobación profesional, e intercala los errores que la API devuelve cuando algo no está permitido.

Todas las respuestas son **reales**: se obtuvieron el 2026-11-27 contra la versión 1.0.0 corriendo en local (`npm run dev`) con los usuarios semilla. Los ids y las fechas cambian en cada ejecución, y los JWT aparecen recortados.

Para reproducirlo, levantá el entorno como indica la [Guía para evaluadores](https://github.com/zgfnicolas/recetaria#guía-para-evaluadores). Los usuarios semilla usan la contraseña `password123`.

## Resumen

| Paso | Quién | Acción | Código |
|---|---|---|---|
| 1 | `USER` | Inicia sesión | `200` |
| 2 | Sin sesión | Intenta crear una receta | `401` |
| 3 | `USER` | Crea una receta con datos inválidos y después una válida | `400` → `201` |
| 4 | Cualquiera | Lista con filtros y ve el detalle (obtiene el `ETag`) | `200` |
| 5 | `USER` / `CHEF` | Intentan aprobar: sin rol, sin `If-Match`, y bien | `403` → `428` → `200` |
| 6 | `CHEF` | Aprueba otra vez | `409` |
| 7 | `CHEF` / autor | Editan: el que no es autor no puede; el autor sí y la receta vuelve a `DRAFT` | `403` → `200` |
| 8 | `CHEF` | Aprueba con el `ETag` viejo | `412` |
| 9 | `CHEF` / `ADMIN` | Borran: el `CHEF` no puede; el `ADMIN` sí | `403` → `200` |
| 10 | Cualquiera | Consulta la receta borrada y un id inválido | `404`, `400` |

Todas las respuestas usan el sobre **JSend**: `success`, `statusCode`, `message` y `data` (éxito) o `errors` (error).

## 1. Iniciar sesión

El login devuelve un JWT que se envía después en el header `Authorization: Bearer <token>`. El token solo lleva `{ id, role }`, sin datos sensibles.

**Pedido**
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "user@recetaria.com",
  "password": "password123"
}
```
**Respuesta**
```jsonc
// HTTP 200
{
  "success": true,
  "statusCode": 200,
  "message": "Inicio de sesión exitoso",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIs…(recortado)",
    "user": {
      "id": "e7e25558-7073-4606-a4a2-5956913eac59",
      "email": "user@recetaria.com",
      "role": "USER"
    }
  }
}
```

El `CHEF` y el `ADMIN` inician sesión igual (`chef@recetaria.com` y `admin@recetaria.com`).

## 2. Crear sin token → `401`

Las rutas que crean, modifican o borran pasan por `authMiddleware`, que exige un JWT válido.

**Pedido**
```http
POST /api/v1/recipes
Content-Type: application/json

{
  "title": "Tarta de zapallitos",
  "description": "Tarta casera de zapallitos y queso, horneada 35 minutos a 180 °C.",
  "difficulty": "EASY",
  "prepTimeMinutes": 50,
  "tags": [
    "vegetariana"
  ],
  "ingredients": [
    {
      "name": "Zapallitos",
      "quantity": 500,
      "unit": "g"
    },
    {
      "name": "Huevos",
      "quantity": 3,
      "unit": "unidad"
    },
    {
      "name": "Queso cremoso",
      "quantity": 200,
      "unit": "g"
    }
  ]
}
```
**Respuesta**
```jsonc
// HTTP 401
{
  "success": false,
  "statusCode": 401,
  "message": "Token de autenticación requerido",
  "errors": []
}
```

## 3. Crear una receta

### Con datos inválidos → `400`

Las validaciones de negocio viven en `RecipeService` (`RN-07`): el tiempo de preparación va de 1 a 1440 minutos y cada ingrediente tiene `quantity > 0`. El servicio acumula **todos** los errores en una sola respuesta.

**Pedido**
```http
POST /api/v1/recipes
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Tarta de zapallitos",
  "description": "Tarta casera de zapallitos y queso, horneada 35 minutos a 180 °C.",
  "difficulty": "EASY",
  "prepTimeMinutes": 2000,
  "tags": [
    "vegetariana"
  ],
  "ingredients": [
    {
      "name": "Zapallitos",
      "quantity": 0,
      "unit": "g"
    }
  ]
}
```
**Respuesta**
```jsonc
// HTTP 400
{
  "success": false,
  "statusCode": 400,
  "message": "Error de validación de negocio",
  "errors": [
    {
      "field": "prepTimeMinutes",
      "message": "El tiempo de preparación debe ser un entero entre 1 y 1440 minutos"
    },
    {
      "field": "ingredients.0.quantity",
      "message": "La cantidad del ingrediente debe ser mayor a 0"
    }
  ]
}
```

### Con datos válidos → `201`

La receta nace en `DRAFT`, con el autor tomado del token (no del body) y un `slug` generado a partir del título (`RN-01`).

**Pedido**
```http
POST /api/v1/recipes
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Tarta de zapallitos",
  "description": "Tarta casera de zapallitos y queso, horneada 35 minutos a 180 °C.",
  "difficulty": "EASY",
  "prepTimeMinutes": 50,
  "tags": [
    "vegetariana"
  ],
  "ingredients": [
    {
      "name": "Zapallitos",
      "quantity": 500,
      "unit": "g"
    },
    {
      "name": "Huevos",
      "quantity": 3,
      "unit": "unidad"
    },
    {
      "name": "Queso cremoso",
      "quantity": 200,
      "unit": "g"
    }
  ]
}
```
**Respuesta**
```jsonc
// HTTP 201
{
  "success": true,
  "statusCode": 201,
  "message": "Receta creada exitosamente",
  "data": {
    "id": "80ac2604-0f86-4baf-b581-ec5e2fed39a5",
    "title": "Tarta de zapallitos",
    "slug": "tarta-de-zapallitos-931b7062",
    "description": "Tarta casera de zapallitos y queso, horneada 35 minutos a 180 °C.",
    "difficulty": "EASY",
    "status": "DRAFT",
    "prepTimeMinutes": 50,
    "tags": [
      "vegetariana"
    ],
    "ingredients": [
      {
        "name": "Zapallitos",
        "quantity": 500,
        "unit": "g"
      },
      {
        "name": "Huevos",
        "quantity": 3,
        "unit": "unidad"
      },
      {
        "name": "Queso cremoso",
        "quantity": 200,
        "unit": "g"
      }
    ],
    "nutritionalInfo": null,
    "coverImageUrl": null,
    "videoUrl": null,
    "authorId": "e7e25558-7073-4606-a4a2-5956913eac59",
    "reviewedById": null,
    "publishedAt": null,
    "createdAt": "2026-11-27T15:36:19.936Z",
    "updatedAt": "2026-11-27T15:36:19.936Z"
  }
}
```

## 4. Consultar

### Listar con filtros → `200`

`GET /api/v1/recipes` es público y acepta filtros por `status`, `difficulty` y `authorId`, más paginación (`page`, `limit`). La respuesta trae `items` y `meta`.

**Pedido**
```http
GET /api/v1/recipes?authorId=e7e25558-7073-4606-a4a2-5956913eac59&status=DRAFT&limit=1
```
**Respuesta**
```jsonc
// HTTP 200
// Se muestran solo los campos relevantes; el resto es igual al paso 3.
{
  "success": true,
  "statusCode": 200,
  "message": "Recetas obtenidas exitosamente",
  "data": {
    "items": [
      {
        "id": "80ac2604-0f86-4baf-b581-ec5e2fed39a5",
        "title": "Tarta de zapallitos",
        "slug": "tarta-de-zapallitos-931b7062",
        "status": "DRAFT",
        "prepTimeMinutes": 50,
        "authorId": "e7e25558-7073-4606-a4a2-5956913eac59",
        "reviewedById": null,
        "publishedAt": null
      }
    ],
    "meta": {
      "page": 1,
      "limit": 1,
      "total": 1,
      "totalPages": 1
    }
  }
}
```

### Ver el detalle → `200` con `ETag`

El detalle devuelve un `ETag` con la versión de la receta. Un revisor lo necesita para aprobar: así se garantiza que aprueba exactamente el contenido que leyó.

**Pedido**
```http
GET /api/v1/recipes/80ac2604-0f86-4baf-b581-ec5e2fed39a5
```
**Respuesta**
```jsonc
// HTTP 200
// ETag: "1"
// Se muestran solo los campos relevantes; el resto es igual al paso 3.
{
  "success": true,
  "statusCode": 200,
  "message": "Receta obtenida exitosamente",
  "data": {
    "id": "80ac2604-0f86-4baf-b581-ec5e2fed39a5",
    "title": "Tarta de zapallitos",
    "slug": "tarta-de-zapallitos-931b7062",
    "status": "DRAFT",
    "prepTimeMinutes": 50,
    "authorId": "e7e25558-7073-4606-a4a2-5956913eac59",
    "reviewedById": null,
    "publishedAt": null
  }
}
```

## 5. Aprobar

### Como `USER` → `403`

Solo `CHEF` y `NUTRITIONIST` aprueban (`RN-04`). El control de rol (`rbacMiddleware`) corta antes de mirar la receta.

**Pedido**
```http
PUT /api/v1/recipes/80ac2604-0f86-4baf-b581-ec5e2fed39a5/approve
If-Match: "1"
Authorization: Bearer <token>
```
**Respuesta**
```jsonc
// HTTP 403
{
  "success": false,
  "statusCode": 403,
  "message": "No tienes permisos para realizar esta acción",
  "errors": []
}
```

### Sin `If-Match` → `428`

**Pedido**
```http
PUT /api/v1/recipes/80ac2604-0f86-4baf-b581-ec5e2fed39a5/approve
Authorization: Bearer <token>
```
**Respuesta**
```jsonc
// HTTP 428
{
  "success": false,
  "statusCode": 428,
  "message": "Se requiere If-Match con el ETag de la versión revisada",
  "errors": []
}
```

### Como `CHEF`, con el `ETag` → `200`

La receta pasa a `APPROVED`, con `reviewedById` y `publishedAt`. El cambio y el registro `APPROVE` en `audit_logs` se guardan en la misma transacción (`RN-06`). El `ETag` sube a `"2"`.

**Pedido**
```http
PUT /api/v1/recipes/80ac2604-0f86-4baf-b581-ec5e2fed39a5/approve
If-Match: "1"
Authorization: Bearer <token>
```
**Respuesta**
```jsonc
// HTTP 200
// ETag: "2"
// Se muestran solo los campos relevantes; el resto es igual al paso 3.
{
  "success": true,
  "statusCode": 200,
  "message": "Receta aprobada exitosamente",
  "data": {
    "id": "80ac2604-0f86-4baf-b581-ec5e2fed39a5",
    "title": "Tarta de zapallitos",
    "slug": "tarta-de-zapallitos-931b7062",
    "status": "APPROVED",
    "prepTimeMinutes": 50,
    "authorId": "e7e25558-7073-4606-a4a2-5956913eac59",
    "reviewedById": "8953874d-0880-400c-85c9-73557b42cb6c",
    "publishedAt": "2026-11-27T15:36:20.092Z"
  }
}
```

Un `CHEF` que intenta aprobar **su propia** receta recibe `403` (`RN-05`).

## 6. Aprobar otra vez → `409`

**Pedido**
```http
PUT /api/v1/recipes/80ac2604-0f86-4baf-b581-ec5e2fed39a5/approve
If-Match: "2"
Authorization: Bearer <token>
```
**Respuesta**
```jsonc
// HTTP 409
{
  "success": false,
  "statusCode": 409,
  "message": "La receta ya está aprobada",
  "errors": []
}
```

## 7. Editar

### Sin ser el autor → `403`

Solo el autor edita su receta, ni siquiera un `ADMIN` (`RN-02`).

**Pedido**
```http
PUT /api/v1/recipes/80ac2604-0f86-4baf-b581-ec5e2fed39a5
Authorization: Bearer <token>
Content-Type: application/json

{
  "prepTimeMinutes": 45
}
```
**Respuesta**
```jsonc
// HTTP 403
{
  "success": false,
  "statusCode": 403,
  "message": "Solo el autor puede editar la receta",
  "errors": []
}
```

### Como autor → `200` y vuelta a `DRAFT`

Editar una receta aprobada anula la aprobación: vuelve a `DRAFT`, se limpian `reviewedById` y `publishedAt`, y se registra `RESET_TO_DRAFT` en `audit_logs`. El contenido cambiado tiene que revisarse de nuevo.

**Pedido**
```http
PUT /api/v1/recipes/80ac2604-0f86-4baf-b581-ec5e2fed39a5
Authorization: Bearer <token>
Content-Type: application/json

{
  "prepTimeMinutes": 45
}
```
**Respuesta**
```jsonc
// HTTP 200
// ETag: "3"
// Se muestran solo los campos relevantes; el resto es igual al paso 3.
{
  "success": true,
  "statusCode": 200,
  "message": "Receta actualizada exitosamente",
  "data": {
    "id": "80ac2604-0f86-4baf-b581-ec5e2fed39a5",
    "title": "Tarta de zapallitos",
    "slug": "tarta-de-zapallitos-931b7062",
    "status": "DRAFT",
    "prepTimeMinutes": 45,
    "authorId": "e7e25558-7073-4606-a4a2-5956913eac59",
    "reviewedById": null,
    "publishedAt": null
  }
}
```

## 8. Aprobar con un `ETag` viejo → `412`

El `CHEF` todavía tiene el `ETag` `"2"`, pero la edición lo llevó a `"3"`. La API rechaza la aprobación porque el contenido ya no es el que el revisor leyó.

**Pedido**
```http
PUT /api/v1/recipes/80ac2604-0f86-4baf-b581-ec5e2fed39a5/approve
If-Match: "2"
Authorization: Bearer <token>
```
**Respuesta**
```jsonc
// HTTP 412
{
  "success": false,
  "statusCode": 412,
  "message": "La receta cambió desde la versión revisada; vuelva a consultarla antes de aprobar",
  "errors": []
}
```

## 9. Borrar

### Sin ser autor ni `ADMIN` → `403`

**Pedido**
```http
DELETE /api/v1/recipes/80ac2604-0f86-4baf-b581-ec5e2fed39a5
Authorization: Bearer <token>
```
**Respuesta**
```jsonc
// HTTP 403
{
  "success": false,
  "statusCode": 403,
  "message": "Solo el autor o un administrador pueden eliminar la receta",
  "errors": []
}
```

### Como `ADMIN` → `200`

El borrado es físico, y antes de borrar se guarda en `audit_logs` un registro `DELETE` con una copia de `title`, `authorId` y `status`, en la misma transacción (`RN-03`, `RN-06`).

**Pedido**
```http
DELETE /api/v1/recipes/80ac2604-0f86-4baf-b581-ec5e2fed39a5
Authorization: Bearer <token>
```
**Respuesta**
```jsonc
// HTTP 200
{
  "success": true,
  "statusCode": 200,
  "message": "Receta eliminada exitosamente",
  "data": {
    "id": "80ac2604-0f86-4baf-b581-ec5e2fed39a5"
  }
}
```

## 10. Consultar después del borrado

### Receta inexistente → `404`

**Pedido**
```http
GET /api/v1/recipes/80ac2604-0f86-4baf-b581-ec5e2fed39a5
```
**Respuesta**
```jsonc
// HTTP 404
{
  "success": false,
  "statusCode": 404,
  "message": "Receta no encontrada",
  "errors": []
}
```

### Id con formato inválido → `400`

Zod valida que `:id` sea un UUID v4 antes de llegar al controlador.

**Pedido**
```http
GET /api/v1/recipes/123
```
**Respuesta**
```jsonc
// HTTP 400
{
  "success": false,
  "statusCode": 400,
  "message": "Error de validación",
  "errors": [
    {
      "field": "id",
      "message": "id debe ser un UUID v4 válido"
    }
  ]
}
```

## Para seguir

- [Catálogo completo de endpoints](https://github.com/zgfnicolas/recetaria#catálogo-de-endpoints)
- [Reglas de negocio (`RN-01` a `RN-10`)](https://github.com/zgfnicolas/recetaria/blob/main/docs/business_rules.md)
- [Roles y permisos](https://github.com/zgfnicolas/recetaria/blob/main/docs/roles.md)
