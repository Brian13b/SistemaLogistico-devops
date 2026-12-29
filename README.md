# 🛠️ Sistema Logístico - DevOps e Infraestructura

![Docker](https://img.shields.io/badge/Container-Docker-blue)
![Orchestration](https://img.shields.io/badge/Orchestration-Docker%20Compose-orange)

Este repositorio centraliza la **infraestructura como código (IaC)** necesaria para orquestar y desplegar el ecosistema completo del **Sistema Logístico**. Utiliza **Docker Compose** para levantar simultáneamente todos los microservicios, bases de datos y redes necesarias para el entorno de desarrollo local.

---

## 🌟 Características

- **Despliegue Unificado:** Un solo comando para Backend, Frontend, Gateway, Facturación y Tracking.
- **Base de Datos:** Inicialización automática de PostgreSQL y sus esquemas.
- **Gestión de Volúmenes:** Persistencia de datos y montaje de certificados para facturación.
- **Configuración Centralizada:** Manejo de variables de entorno mediante `.env`.

---

## 🏗️ Servicios Orquestados

| Servicio | Puerto Interno | Puerto Expuesto | Descripción |
| :--- | :--- | :--- | :--- |
| **Frontend** | 80 | `5173` | Interfaz de usuario React. |
| **API Gateway** | 8000 | `8000` | Punto de entrada principal. |
| **Backend Core** | 8000 | `8001` | Lógica de negocio. |
| **Tracking Backend** | 8000 | `8002` | API de datos GPS. |
| **Facturación** | 8000 | `8003` | Servicio SOAP AFIP. |
| **TCP Server** | 8080 | `8080` | Recepción de tramas GPS. |
| **Base de Datos** | 5432 | `5432` | PostgreSQL. |

---

## 📋 Prerrequisitos

- Docker y Docker Compose instalados.
- Acceso a los repositorios de los módulos (Backend, Tracking, Gateway, Frontend, Facturación).

---

## ⚙️ Configuración

1. Asegúrate de tener configuradas las variables de entorno en tu archivo `.env`.
    * Ejemplos clave: `POSTGRES_USER`, `JWT_SECRET_KEY`, `AFIP_CUIT`, `TCP_SERVER_PORT`.
2. Para facturación: Coloca tus certificados (`certificado.crt`, `clave_privada.key`) en la carpeta `facturacion-certs/` que se crea automáticamente.

---

## 🚀 Despliegue Rápido

### Iniciar servicios

```bash
docker compose up -d --build
```

### Verificar estado

```bash
docker compose ps
```

### Ver logs (EJ. Facturacion)

```bash
docker compose logs -f facturacion
```

### Detener servicios

```bash
docker compose down
```

---

## 🌐 URLs de los Servicios

Una vez desplegado:

- **Frontend:** http://localhost:5173
- **API Gateway:** http://localhost:8000
- **Backend Principal:** http://localhost:8001
- **Facturación:** http://localhost:8003
- **Tracking Backend:** http://localhost:8002

---

## 👤 Autor

**Brian Battauz** *Backend & Frontend Developer* [GitHub Profile](https://github.com/Brian13b)