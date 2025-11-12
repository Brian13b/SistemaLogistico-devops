# SistemaLogistico - DevOps (Infraestructura)

Este módulo contiene la orquestación y configuración necesaria para desplegar localmente todos los microservicios del Sistema Logístico utilizando Docker Compose.

---

## 🚀 Características
- Despliegue unificado de todos los servicios del sistema logístico
- Base de datos PostgreSQL con inicialización automática
- Servicios incluidos:
  - PostgreSQL Database
  - Backend principal (puerto 8001)
  - Facturación AFIP (puerto 8003)
  - Tracking Backend (puerto 8002)
  - TCP Server
  - API Gateway
  - Frontend (puerto 5173)

---

## 📋 Prerrequisitos
- Docker y Docker Compose instalados.
- Acceso a los siguientes módulos (rutas relativas):
  - ../SistemaLogistico-backend/Backend
  - ../SistemaLogistico-tracking/*
  - ../SistemaLogistico-gateway
  - ../SistemaLogistico-frontend/sistema_gestion_frontend
  - ../SistemaLogistico-facturacion 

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

  # Facturación (AFIP)
  AFIP_CUIT=20123456789
  AFIP_CERT_PATH=/app/certs/certificado.crt
  AFIP_KEY_PATH=/app/certs/clave_privada.key
  AFIP_TESTING=True
  DEFAULT_SALES_POINT=1
  DATABASE_URL_FACTURACION=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/facturacion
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
  docker compose logs -f facturacion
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

### Health Check
El servicio de base de datos incluye health check. Los demás servicios esperan a que PostgreSQL esté "healthy" antes de iniciar.

## 📋 Configuración de Facturación

Para que el servicio de facturación funcione correctamente, necesitas:

1. **Certificados AFIP**: Coloca tus certificados en la carpeta `facturacion-certs/` (se crea automáticamente):
   - `certificado.crt`: Certificado de AFIP
   - `clave_privada.key`: Clave privada

2. **Variables de entorno**: Asegúrate de tener configuradas en tu `.env`:
   - `AFIP_CUIT`: Tu CUIT
   - `AFIP_CERT_PATH`: Ruta al certificado (en Docker: `/app/certs/certificado.crt`)
   - `AFIP_KEY_PATH`: Ruta a la clave privada (en Docker: `/app/certs/clave_privada.key`)
   - `AFIP_TESTING`: `True` para homologación, `False` para producción

3. **Volúmenes**: El docker-compose monta automáticamente:
   - `./facturacion-certs:/app/certs:ro` - Certificados (solo lectura)
   - `./facturacion-logs:/app/logs` - Logs de facturación
   - `./facturacion-cache:/app/cache` - Cache de tokens AFIP

**Nota**: Los directorios `facturacion-certs`, `facturacion-logs` y `facturacion-cache` se crean automáticamente en la carpeta `SistemaLogistico-devops/` al iniciar los servicios.

## 🌐 URLs de los Servicios

Una vez desplegado, los servicios estarán disponibles en:

- **Frontend**: http://localhost:5173
- **API Gateway**: http://localhost:${GATEWAY_PORT}
- **Backend Principal**: http://localhost:8001
- **Facturación**: http://localhost:8003
- **Tracking Backend**: http://localhost:8002
- **Documentación API Facturación**: http://localhost:8003/docs

---

## Contribuciones
Documentar cambios en este README y en `docker-compose.yml`. Abrir issues/PRs en el repositorio principal para coordinar cambios de infraestructura.
