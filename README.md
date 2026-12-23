<div align="center">

# 💰 Cobranzas OP · API

**Backend REST para la gestión de finanzas personales: cuentas, ingresos, egresos y planes de suscripción.**

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%208-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel&logoColor=white)
![License](https://img.shields.io/badge/license-ISC-blue)

[Frontend](https://github.com/MatiOreiro/ObligatorioFrontEnd) · [API en producción](https://obligatorio-five.vercel.app) · [Endpoints](#-referencia-de-la-api)

</div>

---

## 📖 Tabla de contenidos

- [Sobre el proyecto](#-sobre-el-proyecto)
- [Arquitectura](#-arquitectura)
- [Tecnologías](#-tecnologías)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Primeros pasos](#-primeros-pasos)
- [Variables de entorno](#-variables-de-entorno)
- [Scripts disponibles](#-scripts-disponibles)
- [Referencia de la API](#-referencia-de-la-api)
- [Modelo de datos](#-modelo-de-datos)
- [Planes](#-planes)
- [Seguridad](#-seguridad)
- [Despliegue en Vercel](#-despliegue-en-vercel)
- [Autores](#-autores)

---

## 🧭 Sobre el proyecto

**Cobranzas OP** es una aplicación Full Stack para llevar el control de las finanzas personales. Este repositorio contiene la **API REST**, que se encarga de:

- 🔐 Registrar y autenticar usuarios con **JWT**.
- 💳 Crear automáticamente dos cuentas por usuario (**UYU** y **USD**) y permitir crear más.
- 📝 Registrar, editar, eliminar y filtrar **transacciones** (ingresos y egresos).
- 🏷️ Crear **categorías** sobre la marcha a partir del nombre que escribe el usuario.
- 📊 Calcular el **saldo** y los totales de ingresos y egresos de cada cuenta.
- ⭐ Gestionar los planes **Plus** (limitado) y **Premium** (ilimitado).

> La interfaz web vive en el repositorio [ObligatorioFrontEnd](https://github.com/MatiOreiro/ObligatorioFrontEnd).

---

## 🏗️ Arquitectura

```mermaid
flowchart LR
    FE["🖥️ Frontend<br/>React + Vite"] -- "HTTPS + Bearer JWT" --> API
    subgraph API["⚙️ API Express (/v1)"]
        direction LR
        R[Routes] --> M[Middlewares<br/>auth · validación · plan] --> C[Controllers] --> S[Services] --> MD[Models]
    end
    MD --> DB[("🍃 MongoDB")]
```

La API sigue una **arquitectura por capas**:

| Capa | Responsabilidad |
|------|-----------------|
| **Routes** | Definen los endpoints y encadenan los middlewares. |
| **Middlewares** | Autenticación JWT, validación con Joi, límite del plan, 404 y manejo de errores. |
| **Controllers** | Leen la request y arman la respuesta HTTP. |
| **Services** | Contienen la lógica de negocio (saldos, categorías, planes). |
| **Models** | Esquemas de Mongoose. |
| **Validators** | Esquemas Joi para validar los cuerpos de las requests. |

---

## 🚀 Tecnologías

| Tecnología | Uso |
|------------|-----|
| [Express 5](https://expressjs.com/) | Framework HTTP |
| [Mongoose 8](https://mongoosejs.com/) | ODM para MongoDB |
| [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) | Emisión y verificación de tokens |
| [bcryptjs](https://github.com/dcodeIO/bcrypt.js) | Hash de contraseñas |
| [Joi](https://joi.dev/) | Validación de datos |
| [express-rate-limit](https://github.com/express-rate-limit/express-rate-limit) | Límite de peticiones por IP |
| [cors](https://github.com/expressjs/cors) | Control de orígenes permitidos |
| [dotenv](https://github.com/motdotla/dotenv) | Variables de entorno |
| [nodemon](https://nodemon.io/) | Recarga automática en desarrollo |

---

## 📁 Estructura del proyecto

```text
GestorCobranzasBackEnd/
├── api/
│   └── index.js            # Entrada serverless para Vercel
├── v1/
│   ├── app.js              # Configuración de Express (CORS, rate limit, rutas)
│   ├── index.js            # Router principal /v1
│   ├── config/db.js        # Conexión a MongoDB
│   ├── controllers/        # Capa HTTP
│   ├── services/           # Lógica de negocio
│   ├── models/             # Esquemas Mongoose
│   ├── routes/             # Definición de endpoints
│   ├── middlewares/        # auth, validateBody, verificarPlan, errores
│   ├── validators/         # Esquemas Joi
│   └── data/               # Constantes (monedas, tipos, planes)
├── server.js               # Entrada para ejecución local
├── vercel.json             # Configuración de despliegue
└── package.json
```

---

## ⚡ Primeros pasos

### Requisitos previos

- **Node.js 18** o superior
- **npm**
- Una base de datos **MongoDB**: local ([MongoDB Community](https://www.mongodb.com/try/download/community)) o en la nube ([MongoDB Atlas](https://www.mongodb.com/atlas))

### Instalación

```bash
# 1. Clonar el repositorio
git clone https://github.com/MatiOreiro/GestorCobranzasBackEnd.git
cd GestorCobranzasBackEnd

# 2. Instalar dependencias
npm install

# 3. Crear el archivo .env (ver la sección siguiente)

# 4. Levantar el servidor en modo desarrollo
npm run dev
```

La API queda disponible en **http://localhost:3000**. Para comprobar que funciona:

```bash
curl http://localhost:3000
# API is running...
```

---

## 🔑 Variables de entorno

Crea un archivo `.env` en la raíz del proyecto:

```env
# Entorno: "development" usa MONGO_URI_DEV, cualquier otro valor usa MONGO_URI
NODE_ENV=development

# Puerto del servidor local (opcional, 3000 por defecto)
PORT=3000

# Conexión a MongoDB
MONGO_URI_DEV=mongodb://localhost:27017/cobranzas_op
MONGO_URI=mongodb+srv://<usuario>:<password>@<cluster>.mongodb.net/cobranzas_op

# JWT
JWT_SECRET=<cadena_larga_y_aleatoria>
JWT_EXPIRES_IN=1d
```

| Variable | Obligatoria | Descripción |
|----------|:-----------:|-------------|
| `NODE_ENV` | ✅ | `development` para usar la base local; `production` en el despliegue. |
| `PORT` | ❌ | Puerto del servidor local. Por defecto `3000`. |
| `MONGO_URI_DEV` | ✅ en desarrollo | URI de MongoDB para desarrollo. |
| `MONGO_URI` | ✅ en producción | URI de MongoDB para producción. |
| `JWT_SECRET` | ✅ | Clave para firmar los tokens. Debe ser larga y aleatoria. |
| `JWT_EXPIRES_IN` | ✅ | Duración del token (`1h`, `1d`, `7d`, …). |

> [!TIP]
> Para generar un `JWT_SECRET` seguro:
> ```bash
> node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
> ```

> [!CAUTION]
> El archivo `.env` está en `.gitignore`. **Nunca lo subas al repositorio** ni compartas sus valores.

---

## 📜 Scripts disponibles

| Comando | Descripción |
|---------|-------------|
| `npm run dev` | Inicia el servidor con **nodemon** (recarga al guardar). |
| `npm start` | Inicia el servidor con Node (modo producción). |

---

## 📡 Referencia de la API

**URL base:** `http://localhost:3000/v1` (local) · `https://obligatorio-five.vercel.app/v1` (producción)

Todas las rutas, salvo las de `/auth`, requieren el header:

```http
Authorization: Bearer <token>
```

### 🔐 Autenticación — `/v1/auth`

| Método | Endpoint | Descripción | Body |
|:------:|----------|-------------|------|
| `POST` | `/auth/register` | Registra un usuario, le crea sus cuentas en UYU y USD y devuelve un token. | `username`, `email`, `password`, `confirmPassword` |
| `POST` | `/auth/login` | Inicia sesión y devuelve un token. | `username`, `password` |

<details>
<summary><b>Ejemplo: registro</b></summary>

```bash
curl -X POST http://localhost:3000/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "mati",
    "email": "mati@example.com",
    "password": "secreto123",
    "confirmPassword": "secreto123"
  }'
```

```json
{
  "message": "User registered successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```
</details>

### 💳 Cuentas — `/v1/cuenta`

| Método | Endpoint | Descripción |
|:------:|----------|-------------|
| `POST` | `/cuenta/crear` | Crea una cuenta. Body: `nombre` (2–50 caracteres), `moneda` (`UYU` \| `USD`). |
| `GET` | `/cuenta/:cuentaId` | Devuelve la cuenta con su saldo y sus transacciones. |
| `GET` | `/cuenta/total-ingresos/:cuentaId` | Suma de los ingresos de la cuenta. |
| `GET` | `/cuenta/total-egresos/:cuentaId` | Suma de los egresos de la cuenta. |

### 📝 Transacciones — `/v1/transaccion`

| Método | Endpoint | Descripción |
|:------:|----------|-------------|
| `POST` | `/transaccion/crear` | Crea una transacción y actualiza el saldo de la cuenta. Sujeto al límite del plan. |
| `GET` | `/transaccion/recientes/:cuentaId` | Las 5 transacciones más recientes de una cuenta. |
| `GET` | `/transaccion/obtener/:transaccionId` | Detalle de una transacción con su categoría. |
| `PUT` | `/transaccion/modificar/:transaccionId` | Modifica una transacción. |
| `DELETE` | `/transaccion/eliminar/:transaccionId` | Elimina una transacción y revierte su efecto en el saldo. |
| `GET` | `/transaccion/filtrar` | Lista las transacciones del usuario con filtros opcionales. |

**Body para crear o modificar:**

| Campo | Tipo | Requerido | Notas |
|-------|------|:---------:|-------|
| `cuenta` | `string` | ✅ | ID de la cuenta. |
| `tipo` | `string` | ✅ | `ingreso` \| `egreso` |
| `monto` | `number` | ✅ | Mínimo `1`. |
| `categoria` | `string` | ✅ | Nombre de la categoría. Si no existe, se crea. |
| `fecha` | `string` (ISO 8601) | ❌ | Por defecto, la fecha actual. |
| `descripcion` | `string` | ❌ | Hasta 140 caracteres. |

**Filtros disponibles en `/transaccion/filtrar`** (todos opcionales, en el body): `cuentaId`, `tipo`, `categoria`, `fechaInicio`, `fechaFin`.

<details>
<summary><b>Ejemplo: crear una transacción</b></summary>

```bash
curl -X POST http://localhost:3000/v1/transaccion/crear \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "cuenta": "665f1c...",
    "tipo": "egreso",
    "monto": 1500,
    "categoria": "Supermercado",
    "descripcion": "Compra semanal",
    "fecha": "2025-11-03"
  }'
```
</details>

### 🏷️ Categorías — `/v1/categoria`

| Método | Endpoint | Descripción |
|:------:|----------|-------------|
| `GET` | `/categoria` | Lista las categorías creadas por el usuario. |

### 👤 Usuario — `/v1/usuario`

| Método | Endpoint | Descripción |
|:------:|----------|-------------|
| `PATCH` | `/usuario/alternar-plan` | Pasa al usuario de **Plus** a **Premium** y devuelve un token nuevo con el plan actualizado. |

### ⚠️ Respuestas de error

| Código | Significado |
|:------:|-------------|
| `400` | Body inválido (detalle de Joi en `details`) o error de negocio. |
| `401` | Falta el token o las credenciales son incorrectas. |
| `403` | Token inválido, la cuenta no pertenece al usuario o se alcanzó el límite del plan. |
| `404` | Recurso o endpoint inexistente. |
| `409` | El usuario o el email ya están registrados. |
| `429` | Demasiadas peticiones desde la misma IP. |
| `500` | Error interno del servidor. |

```json
{ "error": "Mensaje descriptivo del error" }
```

---

## 🗃️ Modelo de datos

```mermaid
erDiagram
    USUARIO ||--o{ CUENTA : tiene
    USUARIO ||--o{ CATEGORIA : crea
    CUENTA ||--o{ TRANSACCION : contiene
    CATEGORIA ||--o{ TRANSACCION : clasifica

    USUARIO {
        string username UK
        string email
        string password "hash bcrypt"
        string plan "plus | premium"
        number cantidadTransacciones
    }
    CUENTA {
        ObjectId userId FK
        string nombre
        string moneda "UYU | USD"
        number saldo
    }
    TRANSACCION {
        ObjectId userId FK
        ObjectId cuentaId FK
        string tipo "ingreso | egreso"
        number monto
        date fecha
        string descripcion
        ObjectId categoria FK
    }
    CATEGORIA {
        string nombre UK
    }
```

---

## ⭐ Planes

| | **Plus** (por defecto) | **Premium** |
|---|:---:|:---:|
| Cuentas UYU y USD | ✅ | ✅ |
| Transacciones | Hasta **10** | **Ilimitadas** |
| Dashboard y filtros | ✅ | ✅ |

El middleware `verificarPlan` bloquea la creación de transacciones con un `403` cuando un usuario Plus alcanza el límite. Al cambiar de plan, la API devuelve un **token nuevo** que el cliente debe guardar en lugar del anterior.

---

## 🛡️ Seguridad

- **Contraseñas** hasheadas con bcrypt (10 rondas de salt).
- **JWT** con expiración configurable, que incluye `id`, `username` y `plan`.
- **Rate limiting**: máximo **100 peticiones cada 30 segundos** por IP.
- **CORS** restringido a los orígenes configurados en [`v1/app.js`](v1/app.js).
- **Validación** de todos los bodies con Joi antes de llegar a la lógica de negocio.
- **Aislamiento por usuario**: cada consulta filtra por el `userId` del token.

---

## ☁️ Despliegue en Vercel

El proyecto ya incluye [`vercel.json`](vercel.json) y la entrada serverless [`api/index.js`](api/index.js).

1. Importa el repositorio en [Vercel](https://vercel.com/new).
2. En **Settings → Environment Variables**, define `NODE_ENV=production`, `MONGO_URI`, `JWT_SECRET` y `JWT_EXPIRES_IN`.
3. En MongoDB Atlas, permite el acceso desde las IPs de Vercel (**Network Access**).
4. Agrega el dominio del frontend a la lista de orígenes de CORS en `v1/app.js`.
5. Despliega. Cada push a `main` genera un despliegue nuevo.

---

## 👥 Autores

Desarrollado por **Matías Oreiro** y **Matías Pietrafesa**, estudiantes de **Universidad ORT Uruguay**, como proyecto obligatorio de la materia *Desarrollo Full Stack*.

<div align="center">

---

⚡ **Cobranzas OP** — tus finanzas, claras y bajo control.

</div>
