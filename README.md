<div align="center">

# 🛒 Tienda Sol

**Plataforma de E-commerce**

Tienda online desarrollada como Trabajo Práctico Integrador para la materia Desarrollo de Software (DDS) de UTN FRBA. Implementa un catálogo de productos, carrito de compras, gestión de pedidos con seguimiento de estados y notificaciones, con un backend REST en Node.js/Express + MongoDB y un frontend en React.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Material-UI](https://img.shields.io/badge/MUI-007FFF?style=flat&logo=mui&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat&logo=jest&logoColor=white)
![UTN FRBA](https://img.shields.io/badge/UTN%20FRBA-DDS-0A66C2)

[📋 Tabla de contenidos](#-tabla-de-contenidos) • [🎯 Sobre el proyecto](#-sobre-tienda-sol) • [✨ Funcionalidades](#-funcionalidades-principales) • [🏗️ Arquitectura](#-arquitectura-del-sistema) • [🧰 Stack](#-stack-tecnológico) • [🔌 API](#-api--endpoints-principales) • [📁 Estructura](#-estructura-del-repositorio) • [🚀 Puesta en marcha](#-puesta-en-marcha-y-pruebas)

</div>

---

## 📋 Tabla de contenidos

- [🎯 Sobre Tienda Sol](#-sobre-tienda-sol)
- [✨ Funcionalidades principales](#-funcionalidades-principales)
- [🏗️ Arquitectura del sistema](#-arquitectura-del-sistema)
- [🧰 Stack tecnológico](#-stack-tecnológico)
- [🔌 API / Endpoints principales](#-api--endpoints-principales)
- [📁 Estructura del repositorio](#-estructura-del-repositorio)
- [🚀 Puesta en marcha y pruebas](#-puesta-en-marcha-y-pruebas)

---

## 🎯 Sobre Tienda Sol

Tienda Sol es una plataforma de e-commerce desarrollada como trabajo práctico grupal para la materia **Desarrollo de Software** de **UTN FRBA** (cuatrimestre 2C 2025). El objetivo es modelar un marketplace donde distintos vendedores publican productos y los compradores realizan pedidos con seguimiento de estado y notificaciones.

El dominio maneja tres tipos de usuario (definidos en el enum `tipo` del modelo `Usuario`):

| Rol | Descripción |
|---|---|
| `COMPRADOR` | Usuario que realiza pedidos de productos |
| `VENDEDOR` | Usuario que publica y gestiona productos propios |
| `ADMIN` | Usuario con rol administrativo |

> ⚠️ **Nota:** el campo `tipo` existe en el modelo y la validación, pero el proyecto **no implementa autenticación** (no hay login ni JWT); los endpoints son públicos.

---

## ✨ Funcionalidades principales

### 🛍️ Catálogo y productos
- Listado de productos con **paginación, filtros y ordenamiento** (`sort`, ej. `most_sold` para destacados).
- Búsqueda de productos desde el frontend (`/productos?filtros`).
- Detalle de producto con otros productos del mismo vendedor.
- Carruseles de categorías y productos destacados en la home.

### 🛒 Carrito de compras (frontend)
- Carrito global con `CartProvider` (React Context).
- Drawer lateral del carrito, dropdown en la navbar y notificaciones toast (`react-toastify`) al agregar/quitar items.

### 📦 Pedidos
- Creación de pedidos con items, moneda (`PESO_ARG`, `DOLAR_USA`, `REAL`) y dirección de entrega.
- **Verificación de stock** por item antes de crear el pedido y reducción de stock al confirmarse.
- **Historial de estados** del pedido: `PENDIENTE → CONFIRMADO → EN_PREPARACION → ENVIADO → ENTREGADO` (o `CANCELADO`), registrando quién y por qué cambió el estado.
- Al pasar a `ENVIADO` se incrementa `cantidad_vendida` de los productos.

### 🔔 Notificaciones
- Notificaciones persistidas en MongoDB generadas al crear un pedido y al cambiar su estado.
- Endpoint para marcar una notificación como leída y consulta de notificaciones por usuario.

### 🔧 Calidad y arquitectura backend
- Arquitectura por capas: `routes → controllers → services → repositories → models`.
- Validación de entrada con **Zod** (schemas por entidad) y **DTOs** de salida.
- Middlewares de manejo centralizado de errores y de parseo de query params.
- Documentación de la API en `Backend/api_docs.yaml` (OpenAPI 3.0).

---

## 🏗️ Arquitectura del sistema

Monorepo con **backend REST** y **frontend SPA** independientes, orquestados desde la raíz con `concurrently`:

```mermaid
flowchart LR
    subgraph Frontend["Frontend (React)"]
        UI[Componentes + Features]
        Cart[CartContext]
        Svc[ProductosService - axios]
    end
    subgraph Backend["Backend (Express)"]
        Routes[Routes]
        Ctrl[Controllers + Zod]
        Serv[Services]
        Repo[Repositories]
    end
    DB[(MongoDB)]

    UI --> Svc -->|HTTP/JSON| Routes --> Ctrl --> Serv --> Repo --> DB
    Cart -.estado global.-> UI
```

El backend sigue una arquitectura en capas con separación de responsabilidades: los controllers validan y delegan, los services concentran la lógica de negocio (stock, estados, notificaciones) y los repositories encapsulan el acceso a MongoDB vía Mongoose.

---

## 🧰 Stack tecnológico

| Capa | Tecnologías |
|---|---|
| **Backend** | Node.js, Express 5, Mongoose (MongoDB), Zod, CORS, dotenv, Axios |
| **Frontend** | React 19, React Router 6, Material-UI (MUI), Emotion, Axios, react-toastify, FontAwesome |
| **Base de datos** | MongoDB (local, `mongodb://localhost:27017/TiendaSol`) |
| **Testing** | Jest + Babel (backend), React Testing Library (frontend) |
| **Herramientas** | concurrently (scripts raíz), react-scripts (CRA), cross-env |

---

## 🔌 API / Endpoints principales

Base URL: `http://localhost:3000` · Documentación completa: [`Backend/api_docs.yaml`](Backend/api_docs.yaml)

| Recurso | Método | Endpoint | Descripción |
|---|---|---|---|
| Health | GET | `/health-check` | Verifica que la API esté activa |
| Usuarios | POST | `/usuarios` | Crea un usuario (`nombre`, `email`, `telefono`, `tipo`) |
| Usuarios | GET | `/usuarios/:id` | Obtiene un usuario por ID |
| Usuarios | GET | `/usuarios/:id/pedidos` | Pedidos de un usuario |
| Usuarios | GET | `/usuarios/:id/productos` | Productos de un vendedor (paginado/filtrado) |
| Usuarios | GET | `/usuarios/:id/notificaciones` | Notificaciones de un usuario |
| Productos | GET | `/productos` | Listado paginado con filtros y `sort` |
| Productos | GET | `/productos/:id` | Detalle de un producto |
| Productos | POST | `/productos` | Crea un producto |
| Pedidos | POST | `/pedidos` | Crea un pedido (valida stock, descuenta inventario) |
| Pedidos | GET | `/pedidos/:id` | Obtiene un pedido |
| Pedidos | PATCH | `/pedidos/:id` | Actualiza el estado del pedido |
| Notificaciones | POST | `/notificaciones/:id/leerNotificacion` | Marca una notificación como leída |

<details>
<summary>Ejemplo: crear un pedido</summary>

**Request** `POST /pedidos`
```json
{
  "compradorId": "651234abcd5678ef9012",
  "items": [{ "productoId": "...", "cantidad": 2 }],
  "moneda": "PESO_ARG",
  "direccionEntrega": { "...": "..." }
}
```

**Response** `201`
```json
{
  "id": "...",
  "comprador": "...",
  "items": [ { "producto": "...", "cantidad": 2, "precio": 1500, "subtotal": 3000 } ],
  "total": 3000,
  "moneda": "PESO_ARG",
  "estado": "PENDIENTE",
  "historial_estados": [ { "estado": "PENDIENTE", "motivo": "Creacion del pedido" } ]
}
```
</details>

<details>
<summary>Ejemplo: listar productos destacados</summary>

**Request** `GET /productos?sort=most_sold&page=1`

**Response** `200` — array paginado de productos con `vendedor`, `titulo`, `precio`, `moneda`, `stock`, `fotos`, `categorias`, `cantidad_vendida`.
</details>

---

## 📁 Estructura del repositorio

<details>
<summary>Ver árbol de carpetas</summary>

```
Tienda-Sol/
├── package.json                 # Script raíz: npm run dev (backend + frontend)
├── Backend/
│   ├── server.js                # Entry point Express + conexión Mongo
│   ├── api_docs.yaml            # Documentación OpenAPI 3.0
│   ├── changelog.md
│   ├── clients/mongoClient.js   # Conexión Mongoose
│   ├── routes/                  # Routers por recurso + routes.js
│   ├── controllers/             # Controllers + schemas/ (validación Zod)
│   ├── services/                # Lógica de negocio + validators/
│   ├── repositories/            # Acceso a datos (Mongoose)
│   ├── models/entities/         # Modelos: Usuario, Producto, Pedido, etc.
│   ├── models/enums/            # EstadoPedido, etc.
│   ├── DTOs/                    # Objetos de salida por recurso
│   ├── mappers/                 # Mapeo JSON → entidades
│   ├── middlewares/             # errorHandler, queryParamsHandler
│   ├── errors/                  # Errores de dominio
│   ├── tests/                   # Tests Jest de services + testUnitarios/
│   └── docs/                    # Enunciado del TP (PDF)
└── Frontend/client/
    ├── package.json             # react-scripts (CRA)
    ├── public/
    └── src/
        ├── App.js               # Rutas de la aplicación
        ├── components/          # UI: navBar, footer, carruseles, carrito, etc.
        ├── features/            # Páginas: home, productDetail, searchResult, etc.
        ├── contexts/cart/       # Estado global del carrito
        ├── services/            # ProductosService (axios → API)
        └── mockdata/
```
</details>

---

## 🚀 Puesta en marcha y pruebas

### Requisitos previos

- **Node.js** (compatible con `react-scripts` 5 y Express 5; se recomienda Node 18+)
- **MongoDB** corriendo localmente en `mongodb://localhost:27017` (la base `TiendaSol` se crea sola al conectar)

### Variables de entorno

**Backend** (`Backend/.env.development` para dev, `.env.production` para prod):

| Variable | Descripción | Ejemplo |
|---|---|---|
| `NODE_ENV` | Entorno de ejecución | `development` |
| `PORT` | Puerto del backend | `3000` |
| `API_BASE_URL` | URL base de API externa (usada por el client axios interno) | `https://jsonplaceholder.typicode.com` |
| `ALLOWED_ORIGINS` | Orígenes permitidos por CORS (separados por coma) | `http://localhost:3001` |

**Frontend** (`Frontend/client/.env`):

| Variable | Descripción | Ejemplo |
|---|---|---|
| `REACT_APP_API_URL` | URL del backend | `http://localhost:3000` |
| `PORT` | Puerto del frontend | `3001` |

### Instalación y ejecución

```bash
# Instalar dependencias (raíz + backend + frontend)
npm install
cd Backend && npm install && cd ..
cd Frontend/client && npm install && cd ../..

# Desde la raíz: levanta backend y frontend en paralelo
npm run dev
```

O por separado:

```bash
# Backend (http://localhost:3000)
cd Backend
npm install
npm run dev        # desarrollo
npm run start:prod # producción

# Frontend (http://localhost:3001)
cd Frontend/client
npm install
npm start
```

### Pruebas

```bash
# Tests del backend (Jest)
cd Backend
npm test           # o npm run test:watch

# Tests del frontend (React Testing Library)
cd Frontend/client
npm test
```

---

<div align="center">

Desarrollo de Software — UTN FRBA

</div>