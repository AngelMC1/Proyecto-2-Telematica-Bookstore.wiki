
# Documentación Técnica Completa  
## Proyecto Bookstore  
**Plataforma basada en microservicios**

**Fecha:** Noviembre 4, 2025  
**Versión:** 1.0.0  
**Estado:** Funcional y Desplegado  

---

## 1. Descripción General del Proyecto

**Bookstore** es una aplicación de comercio electrónico desarrollada con arquitectura de microservicios.  
Permite registrar usuarios, consultar catálogos de libros, gestionar carritos de compra, realizar checkout y recibir notificaciones.

### Objetivos Principales
- Implementar un sistema modular y escalable.  
- Aplicar comunicación síncrona y asíncrona (REST, gRPC, RabbitMQ).  
- Desplegar servicios de manera independiente con Docker.  

---

## 2. Arquitectura del Sistema

<img width="930" height="792" alt="image" src="https://github.com/user-attachments/assets/57c09e67-0597-4ebd-887b-ddc2fa34938d" />


### Microservicios Principales

| Servicio             | Puerto | Tecnología | Función Principal             |
|----------------------|--------|-------------|-------------------------------|
| User Service         | 5002   | Node.js     | Gestión de usuarios y auth    |
| Catalog Service      | 5001   | Node.js     | Catálogo de libros            |
| Cart Service         | 5004   | Python      | Carrito de compras            |
| Notification Service | 5003   | Node.js     | Sistema de notificaciones     |
| Frontend             | 3000   | React       | Interfaz de usuario           |
| RabbitMQ             | 5672   | Mensajería  | Comunicación asíncrona        |
| MongoDB              | Atlas  | NoSQL       | Base de datos principal       |

---

## 3. Comunicación Entre Servicios

### Protocolos Utilizados
- **HTTP/REST:** Comunicación estándar entre frontend y microservicios.  
- **gRPC:** Comunicación interna eficiente (por ejemplo, entre User y Catalog Service).  
- **RabbitMQ (AMQP):** Comunicación basada en eventos para procesos asíncronos.  

### Flujo de Datos
1. El usuario interactúa con el frontend React.  
2. Las peticiones REST son enviadas a los servicios backend.  
3. Los servicios se comunican entre sí usando gRPC.  
4. RabbitMQ maneja eventos como compras o registros de usuario.  
5. MongoDB almacena los datos de manera persistente.

---

## 4. Tecnologías Principales

### Node.js Services
- **Framework:** Express.js  
- **Base de Datos:** Mongoose  
- **Mensajería:** amqplib  
- **Autenticación:** bcryptjs  
- **Configuración:** dotenv  
- **gRPC:** @grpc/grpc-js  

### Python Service
- **Framework:** Flask  
- **DB:** PyMongo  
- **Mensajería:** Pika  
- **HTTP Client:** Requests  
- **CORS:** flask-cors  

### Frontend (React)
- React 19  
- React Router DOM  
- React Bootstrap  
- Axios  

### Infraestructura
- **Contenedores:** Docker + Docker Compose  
- **Base de datos:** MongoDB Atlas  
- **Mensajería:** RabbitMQ Management UI  
- **Servidor Web:** Nginx  

---

## 5. Estructura del Proyecto

```

Proyecto-2-Telematica-Bookstore-main/
├── docker-compose.yml
├── .env
├── README.md
├── user-service/
├── catalog-service/
├── cart-service/
├── notification-service/
└── frontend/

```

Ejemplo interno (User Service):

```

user-service/
├── Dockerfile
├── server.js
├── controllers/
├── models/
├── routes/
├── grpc/
├── proto/
└── rabbitmq.js

````

---

## 6. Configuración de Entorno

### Archivo `.env`
```env
MONGO_URI=mongodb+srv://usuario:password@cluster.mongodb.net/bookstore

USER_SERVICE_URL=http://localhost:5002
CATALOG_SERVICE_URL=http://localhost:5001
CART_SERVICE_URL=http://localhost:5004
NOTIFICATION_SERVICE_URL=http://localhost:5003

RABBITMQ_HOST=localhost
RABBITMQ_PORT=5672
RABBITMQ_USER=guest
RABBITMQ_PASS=guest

NODE_ENV=development
````

### Puertos

| Servicio     | Puerto | Descripción          |
| ------------ | ------ | -------------------- |
| Frontend     | 3000   | Interfaz web         |
| Catalog      | 5001   | API Catálogo         |
| User         | 5002   | API Usuarios         |
| Notification | 5003   | API Notificaciones   |
| Cart         | 5004   | API Carrito          |
| RabbitMQ     | 5672   | Mensajería           |
| RabbitMQ UI  | 15672  | Panel de control     |
| gRPC User    | 50051  | Comunicación interna |

---

## 7. Ejecución del Proyecto

### Con Docker Compose

```bash
git clone https://github.com/AngelMC1/Proyecto-2-Telematica-Bookstore.git
cd Proyecto-2-Telematica-Bookstore-main
cp .env.example .env
docker compose up --build
```

### Ejecución Local (sin Docker)

```bash
# RabbitMQ
rabbitmq-server

# User Service
cd user-service && npm install && npm start

# Catalog Service
cd catalog-service && npm install && npm start

# Cart Service
cd cart-service && pip install -r requirements.txt && python server.py

# Notification Service
cd notification-service && npm install && npm start

# Frontend
cd frontend && npm install && npm start
```

---

## 8. Endpoints de la API

### User Service

| Método | Endpoint            | Descripción        |
| ------ | ------------------- | ------------------ |
| GET    | /api/users          | Listar usuarios    |
| POST   | /api/users/register | Registrar usuario  |
| POST   | /api/users/login    | Autenticar usuario |

Ejemplo:

```json
POST /api/users/register
{
  "name": "Juan Pérez",
  "email": "juan@example.com",
  "password": "123456"
}
```

### Catalog Service

| Método | Endpoint       | Descripción      |
| ------ | -------------- | ---------------- |
| GET    | /api/books     | Listar libros    |
| GET    | /api/books/:id | Detalle de libro |

### Cart Service

| Método | Endpoint                        | Descripción         |
| ------ | ------------------------------- | ------------------- |
| GET    | /api/cart/:userId               | Obtener carrito     |
| POST   | /api/cart/:userId/items         | Agregar producto    |
| PUT    | /api/cart/:userId/items/:bookId | Actualizar cantidad |
| DELETE | /api/cart/:userId/items/:bookId | Eliminar producto   |
| POST   | /api/cart/:userId/checkout      | Checkout            |

### Notification Service

| Método | Endpoint                | Descripción                |
| ------ | ----------------------- | -------------------------- |
| POST   | /api/notifications/send | Enviar notificación manual |

---

## 9. Comunicación Interna

### gRPC entre User y Catalog

Definición (`user.proto`):

```proto
syntax = "proto3";

package user;

service UserService {
  rpc GetUserById (UserRequest) returns (UserResponse);
}

message UserRequest {
  string id = 1;
}

message UserResponse {
  string id = 1;
  string name = 2;
  string email = 3;
}
```

### RabbitMQ

**Colas configuradas:**

* user_events
* cart_events
* notification_events

**Routing keys:**

* user.registered
* cart.checkout_completed
* notification.email

---

## 10. Testing y Debug

### Logs en Docker

```bash
docker compose logs -f cart-service
docker compose logs -f user-service
```

### Depuración Manual

```bash
docker compose exec cart-service /bin/bash
docker compose exec rabbitmq rabbitmqctl list_queues
docker compose restart catalog-service
```

### Debug MongoDB

```bash
docker compose exec cart-service python -c "from config.database import get_database; print(get_database().list_collection_names())"
```

---

## 11. Créditos  

Proyecto desarrollado como parte del curso **Tópicos de Telemática - EAFIT 2025-2**  

**Autores:**  
- Miguel Correa  
- Jose David Cardenas  
- Samuel Lenis  

**Video:**  
https://youtu.be/kx7Lrh4JJ2U


