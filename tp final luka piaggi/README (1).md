### Trabajo Practico Final – Backend API
# descripcion
bienvenido a Registrum, la App para el registro de personas y almacenaminto de datos personales de forma segura y privada,
la cual permite al usuario hacer tramites sin necesidad de llevar documentacion fisica.


Registrum es una API desarrollada con Node.js, Express y MongoDB.  

La API implementa:
- Autenticación con JWT
- Protección de rutas
- CRUD completo
- Arquitectura MVC
- Manejo centralizado de errores

Cada usuario autentificado solo puede operar sobre sus propios registros.

---

## Tecnologías utilizadas

- Node.js
- MongoDB
- JSON Web Tokens (JWT)


---

## Validación y manejo de errores

La API valida los datos de entrada.
Si los datos no cumplen el esquema definido, se devuelve un error 400 con el detalle correspondiente.

El manejo de errores está centralizado mediante un middleware global.

## Arquitectura

El proyecto sigue el patrón MVC:
- models → estructura y validación de datos
- routes → definición de endpoints
- middlewares → autenticación y manejo de errores

Estructura del proyecto:
src/
├── config        → conexión DB / env 
├── interfaces   → tipado TS
├── middlewares  → auth / errores
├── models       → mongoose schemas
├── routes       → endpoints  
├── services     → lógica separada
├── types        → tipos globales
├── App.ts
└── index.ts

---

# Instalación

## Requisitos

- Node.js instalado
- MongoDB local 
---

## Paso 1 – Instalar dependencias

```npm install
```

### Paso 2 – Crear archivo .env

Crear un archivo `.env` en la raíz del proyecto con el siguiente contenido:
```env
PORT=3002
MONGO_URI=TU_URI_DE_MONGO
JWT_SECRET=TU_CLAVE_SECRETA
```
---

## Paso 3 – Levantar el servidor

```npm run dev
```

El servidor quedará disponible en:

```
http://localhost:3005
```
---
---


POST /auth/register

```json
{
  "username": "Luk p",
  "password": "1234",
}

## autentificacion

Antes de utilizar cualquier ruta protegida es necesario realizar login.

## Login

Endpoint:

```
POST /auth/login
```

Body:
```json
{
  "usuario": "TU_USUARIO",
  "password": "TU_PASSWORD"
}
```
Respuesta esperada:

```json
{
  "token": "JWT_TOKEN"
}
```

Copiar el token.
Todas las rutas protegidas requieren el siguiente header:

```Authorization: Bearer JWT_TOKEN
```
---

---

## Implementación

Los parámetros enviados en `req.query` son procesados en el controlador y utilizados para construir dinámicamente el objeto de búsqueda en MongoDB.

Esto permite:
- Filtrado dinámico
- Mayor flexibilidad sin crear nuevos endpoints

### Ejemplo de uso de Query Params

Filtrar horas trabajadas por rango de fechas:
GET /hours?from=2026-01-01&to=2026-01-31
Este request devuelve únicamente los registros comprendidos dentro del período indicado.
También es posible combinar parámetros para realizar búsquedas de datos más específicas sin crear nuevos endpoints, aprovechando el filtrado dinámico implementado en el backend.

# Cómo probar el CRUD

El CRUD puede probarse utilizando cualquier cliente HTTP (Thunder, Postman, Bruno, etc.).
Además, el proyecto incluye archivos: test/trips, test/hours, test/users.

---

## Carpeta /test

El proyecto incluye una carpeta `/test` con archivos `.http` para probar los endpoints directamente desde VSCode (usando la extensión REST Client) o como referencia para HTTP.

Contiene:
- users.http → registro y login de usuarios  


Estos archivos permiten ejecutar requests rápidamente facilitando el testing manual de la API durante el desarrollo.

---

# Cómo probar el sistema

1. Levantar el backend con `npm run dev`
2. Realizar login en `/auth/login`
3. Copiar el token
4. Enviar el header `Authorization: Bearer TOKEN`
5. Ejecutar las operaciones CRUD

Puede probarse con:
- Bruno
- mongoDB

---

# Resultado final

El sistema implementa correctamente:
- Autenticación JWT
- Protección de rutas por usuario
- CRUD completo
- Persistencia en MongoDB
- Arquitectura MVC
- Manejo centralizado de errores

Todos los endpoints fueron verificados localmente.

---
### despedida


desde registrum esperamos que tu experiencia haya sido satisfactoria y vualvas a elegir a Registrum,

Registrum; registra, organiza, avanza.