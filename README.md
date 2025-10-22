# SistemaLogistico - DevOps (Infraestructura)

Este módulo contiene la orquestación y configuración necesaria para desplegar localmente todos los microservicios del Sistema Logístico utilizando Docker Compose.

---

## 🚀 Características
- Despliegue unificado de todos los servicios del sistema logístico
- Base de datos PostgreSQL con inicialización automática
- Servicios incluidos:
  - PostgreSQL Database
  - Backend principal
  - Tracking Backend
  - TCP Server
  - API Gateway
  - Frontend
  - Facturación (opcional)

---

## 📋 Prerrequisitos
- Docker y Docker Compose instalados.
- Acceso a los siguientes módulos (rutas relativas):
  - ../SistemaLogistico-backend/Backend
  - ../SistemaLogistico-tracking/*
  - ../SistemaLogistico-gateway
  - ../SistemaLogistico-frontend/sistema_gestion_frontend
  - ../SistemaLogistico-facturacion (opcional) 

---

## ⚙️ Configuración

### Variables de Entorno
  ``` bash
  # Database
  POSTGRES_USER=tu_usuario
  POSTGRES_PASSWORD=tu_password_seguro
  POSTGRES_DB=logistica_db

  # Backend Connections
  DATABASE_URL_BACKEND=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
  DATABASE_URL_TRACKING=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}

  # Gateway
  GATEWAY_HOST=gateway
  GATEWAY_PORT=3000

  # TCP Server
  TCP_SERVER_PORT=8080

  # JWT
  JWT_SECRET_KEY=tu_clave_secreta_muy_segura
  JWT_EXPIRE_MINUTES=60
  ```

---

## 🚀 Despliegue Rápido

### Iniciar todos los servicios:
  ``` powershell
  # Desde la carpeta del proyecto
  cd e:\TUP\Gestion-Flotas\SistemaLogistico-devops

  # Desplegar en segundo plano
  docker compose up -d --build
  ```

### Verificar el estado:
  ``` powershell
  # Ver logs específicos
  docker compose logs -f backend
  docker compose logs -f tracking-backend
  docker compose logs -f tcp-server

  # Ver estado de todos los servicios
  docker compose ps
  ```

### Detener servicios:
  ```powershell
  # Detener y eliminar contenedores
  docker compose down

  # Detener y eliminar contenedores + volúmenes
  docker compose down -v
  ```

---

## 🗄️ Base de Datos

Los scripts dentro de `init-db/` se ejecutan automáticamente la primera vez que se crea el volumen de Postgres (`db_data`). Revisar y modificar esos scripts si necesita cargar datos iniciales o esquemas adicionales.

---

### Health Check
El servicio de base de datos incluye health check. Los demás servicios esperan a que PostgreSQL esté "healthy" antes de iniciar.

---

## Contribuciones
Documentar cambios en este README y en `docker-compose.yml`. Abrir issues/PRs en el repositorio principal para coordinar cambios de infraestructura.
