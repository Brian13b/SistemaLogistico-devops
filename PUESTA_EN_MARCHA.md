# Puesta en marcha

## Local, con Docker

Los repositorios tienen que estar clonados como carpetas hermanas. Desde `SistemaLogistico-devops`:

```powershell
Copy-Item .env.example .env
```

Completar `POSTGRES_PASSWORD`, `JWT_SECRET_KEY` y `TRACKER_API_KEY`, y después:

```powershell
docker compose up -d --build
```

Crear el primer administrador (una sola vez):

```powershell
docker compose exec backend python crear_admin.py
```

La aplicación queda en <http://localhost:5173> y el gateway en <http://localhost:8000>.

### GPS con el simulador

1. Registrar el equipo (con sesión de administrador): `POST /api/dispositivos/` con `{"imei": "358000000000002", "vehiculo_id": <id del vehículo>}`.
2. Desde `SistemaLogistico-tracking`:

```powershell
python tracker_sim.py --imei 358000000000002
```

El simulador genera datos inventados. No reemplaza la prueba con un equipo real.

## Variables por servicio

| Servicio | Obligatorias | Opcionales |
|---|---|---|
| Gestión | `DATABASE_URL_BACKEND`, `JWT_SECRET_KEY`, `JWT_EXPIRE_MINUTES`, `FRONTEND_URL` | `ALLOWED_ORIGINS`, `EMAIL_PASSWORD`, `GOOGLE_*` |
| Gateway | `GESTION_SERVICE_URL`, `TRACKING_SERVICE_URL`, `FACTURACION_SERVICE_URL`, `JWT_SECRET_KEY` | `ALLOWED_ORIGINS`, `LOGIN_MAX_ATTEMPTS`, `LOGIN_WINDOW_SECONDS` |
| Tracking API | `DATABASE_URL`, `JWT_SECRET_KEY` (**nueva**), `TRACKER_API_KEY` (**nueva**) | `DB_SSL=disable` (solo local), `ALLOWED_ORIGINS` |
| Servidor TCP | `BACKEND_URL_TRACKING`, `API_KEY` (igual a `TRACKER_API_KEY`) | `ALLOWED_DEVICES`, `TCP_PORT` |
| Facturación | `DATABASE_URL`, `JWT_SECRET_KEY` (**nueva**), `AFIP_CUIT`, certificado y clave | `AFIP_TESTING`, `AFIP_CERT_PATH`, `AFIP_KEY_PATH` |
| Frontend | `VITE_API_URL` | `VITE_FACTURACION_API_URL` |

`JWT_SECRET_KEY` tiene que ser **la misma** en gestión, gateway, tracking y facturación.

## Antes de desplegar estos cambios a producción

En este orden. Si se saltea el 1 o el 2, el sistema deja de funcionar al desplegar.

1. Cargar `JWT_SECRET_KEY` en tracking y facturación, `TRACKER_API_KEY` en tracking y `API_KEY` en el servidor TCP (Fly.io).
2. Ejecutar `SistemaLogistico-tracking/backend/migrations/001_dispositivos_vehiculo_id.sql` en la base de tracking. Solo agrega una columna e índices y permite nulos en otra; hacer igual un respaldo.
3. Confirmar que `VITE_API_URL` en Vercel apunta al gateway.
4. Desplegar: tracking y facturación, gestión, gateway, servidor TCP y frontend.

La tabla `emisiones` de facturación se crea sola al iniciar.

## Verificación en producción (sin emitir comprobantes)

1. `GET <gateway>/health` informa los tres servicios como `healthy`.
2. `GET <gestión>/api/conductores/`, `<tracking>/api/tracker/tiempo-real` y `<facturación>/api/facturas/` sin token devuelven 401.
3. Iniciar sesión, ver conductores, vehículos, viajes y el mapa.
4. Con un equipo real en movimiento, confirmar que la posición del mapa coincide y se actualiza.

## Facturación: si una emisión queda a medias

`GET /api/facturas/emisiones/pendientes` lista las emisiones sin resolver y `POST /api/facturas/emisiones/{id}/recuperar` consulta a ARCA y completa o descarta. Mientras haya una sin resolver no se puede emitir otra.

La protección contra dos emisiones simultáneas supone **una sola instancia** de facturación con un solo proceso.


## Clientes y facturas vinculadas (rama feature/clientes-facturacion)

Antes de desplegar esta rama:

1. Respaldo de las dos bases.
2. Base de gestión: ejecutar `SistemaLogistico-backend/backend/migrations/sql/001_clientes.sql`.
3. Base de facturación: ejecutar `SistemaLogistico-facturacion/migrations/001_datos_receptor.sql`.
4. Después de desplegar, cargar en **Facturación → Datos de mi empresa** la razón social, el domicilio, Ingresos Brutos y el inicio de actividades. Sin ellos el PDF responde error 503.
5. En facturación, cargar también `GESTION_SERVICE_URL` (la misma URL de gestión que usa el gateway). Sin ella no se pueden registrar cobros.
6. Desplegar facturación, gestión, gateway y frontend en la misma ventana: la versión anterior del frontend no puede emitir contra la facturación nueva (faltan razón social y domicilio).
