# Sistema Logístico · DevOps

Entorno local completo de la plataforma con Docker Compose.

Parte de [Sistema Logístico](https://github.com/Brian13b/SistemaLogistico), una plataforma de gestión de flotas basada en microservicios.

## Servicios

| Servicio | Acceso desde el equipo |
| :--- | :--- |
| Aplicación web | http://localhost:5173 |
| API Gateway | http://localhost:8000 |
| Servidor GPS (TCP) | puerto 5023 |
| PostgreSQL | `127.0.0.1:5432` |
| Gestión, facturación y tracking | solo dentro de la red de Docker, a través del gateway |

Los puertos se pueden cambiar en `.env`.

## Puesta en marcha

Los demás repositorios deben estar clonados como carpetas hermanas de esta.

```bash
cp .env.example .env   # completar las variables
docker compose up -d --build
docker compose ps
docker compose logs -f facturacion
docker compose down
```

Para facturar en homologación, colocá `certificado.crt` y `clave_privada.key` en `facturacion-certs/`.

La [guía de puesta en marcha](PUESTA_EN_MARCHA.md) explica las variables, el primer usuario y las actualizaciones.

---

## Autor

**Brian Battauz** · [GitHub](https://github.com/Brian13b)

Un desarrollo de **GB Soluciones Digitales** · Instagram: [@gbsolucionesdigitales](https://www.instagram.com/gbsolucionesdigitales)
