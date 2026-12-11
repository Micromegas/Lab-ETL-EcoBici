# Laboratorio EcoBici: ETL, análisis y consultas por Telegram

Laboratorio local para practicar procesamiento de datos con **PostgreSQL**, **n8n** y **Metabase**, con **Ollama** como servicio opcional de IA. La tabla analítica consolidada contiene recorridos de EcoBici de 2023, 2024 y 2025.

## Componentes

| Servicio | Dirección local | Uso |
| --- | --- | --- |
| n8n | <http://localhost:5679> | Orquestación y consultas por Telegram |
| Metabase | <http://localhost:3000> | Preguntas, gráficos y dashboards |
| PostgreSQL | `localhost:5435` | Base `etl_lab`; desde Docker, host `postgres`, puerto `5432` |
| Ollama | `localhost:11434` | Modelo local para tareas de IA |

Los puertos se pueden configurar en `.env`. PostgreSQL, n8n, Metabase y Ollama quedan enlazados a `127.0.0.1`, no a toda la red local.

## Funcionalidades del laboratorio

- Datos normalizados en `public.ecobici_trips`, con recorridos de 2023–2025.
- Gráficos en Metabase de viajes por mes y comparación por año.
- Consultas por Telegram: resumen general, top de estaciones de origen, resumen mensual, comparación anual y top 5 de orígenes por año.
- El respaldo público distribuye la tabla normalizada `public.ecobici_trips`; no incluye los CSV originales ni las tablas raw.

## Capturas

### Workflow de consultas por Telegram

![Workflow de n8n con consultas de EcoBici por Telegram](capturas/N8N/Consultas%20EcoBici%20por%20Telegram.png)

### Dashboard de Metabase

![Dashboard de EcoBici 2023–2025 en Metabase](capturas/Metabase/Metabase.png)

### Respuestas de Telegram

![Resumen anual de viajes y variación porcentual](capturas/Telegram/Captura_1.png)

![Comparativa entre los semestres de 2025](capturas/Telegram/Captura_2.png)

![Resumen mensual de octubre de 2025](capturas/Telegram/Captura_3.png)

> Los CSV originales no se incluyen en el repositorio porque ocupan varios GB. El workflow principal de Telegram está exportado en `workflows/Consultas_EcoBici_por_Telegram.json` sin referencias a credenciales de la instancia. Al importarlo, hay que seleccionar las credenciales propias de PostgreSQL, Telegram y Ollama.

## Respaldo de la base de datos

Descargá [ecobici_trips_2023_2025.backup](https://github.com/Micromegas/Lab-ETL-EcoBici/releases/download/v1.0.0/ecobici_trips_2023_2025.backup) desde la Release `v1.0.0`. El archivo contiene únicamente la tabla `public.ecobici_trips` con los viajes de 2023–2025; no contiene tablas internas de n8n.

Para restaurarlo, iniciá los servicios con `docker compose up -d`. En DBeaver, conectate a `etl_lab`, elegí **Tools → Restore**, seleccioná el formato **Custom** y abrí el archivo descargado.

## Inicio

1. Copiá `.env.example` como `.env`.
2. Reemplazá `POSTGRES_PASSWORD` y `N8N_ENCRYPTION_KEY` por valores aleatorios propios. Conservá la clave de cifrado de n8n entre reinicios, ya que n8n la usa para proteger sus credenciales.
3. Desde esta carpeta, ejecutá:

   ```powershell
   docker compose up -d
   ```

4. Abrí n8n en <http://localhost:5679> y creá el usuario propietario.
5. Abrí Metabase en <http://localhost:3000>. Al agregar PostgreSQL como fuente de datos, usá host `postgres`, puerto `5432`, base `etl_lab` y las credenciales de PostgreSQL configuradas en `.env`.

Los datos de PostgreSQL, n8n, Ollama y Metabase se conservan en volúmenes de Docker.

## Telegram Trigger y Cloudflare Tunnel

El Telegram Trigger necesita una URL HTTPS pública. Para probarlo localmente, iniciá un Quick Tunnel hacia n8n:

```powershell
cloudflared tunnel --url http://localhost:5679
```

Dejá abierta la consola de `cloudflared` y copiá su URL `https://…trycloudflare.com` en `N8N_WEBHOOK_URL` dentro de `.env`. Luego aplicá el cambio:

```powershell
docker compose up -d n8n
```

La URL Quick Tunnel es temporal y puede cambiar al reiniciar `cloudflared`; actualizá `.env` con la URL vigente.

## Modelo local de Ollama

Para descargar el modelo usado durante las pruebas:

```powershell
docker exec -it lab-etl-ollama ollama pull qwen3.5:9b
```

El uso de GPU NVIDIA depende de que Docker tenga acceso a la GPU. En equipos sin GPU compatible, se puede ajustar la reserva de dispositivo del servicio `ollama` en `compose.yaml` para ejecutarlo por CPU.

## Detener los servicios

- `docker compose stop` detiene los servicios y conserva los datos.
- `docker compose down` elimina los contenedores y conserva los volúmenes.
- `docker compose down -v` también elimina los volúmenes y sus datos.

