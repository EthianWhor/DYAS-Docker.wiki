# Docker Compose

## Paso 5: web + Redis

`friendlyhello/docker-compose.yaml` define dos servicios:

- `web`, construido con el Dockerfile (`build: .`) y publicado en el puerto 4000.
- `redis`, con la imagen `redis:8.8`, persistencia `--appendonly yes` y sus datos en `./data`.

`web` espera a Redis con `depends_on: condition: service_healthy`, y Redis tiene un `healthcheck`
con `redis-cli ping`. Un `depends_on` sin condición solo esperaría a que el contenedor de Redis
inicie, no a que acepte conexiones.

```bash
docker compose up -d --build
docker compose ps
```

Los dos servicios aparecen `healthy`:

![docker compose ps](imagenes/05-compose-ps.png)

El contador de visitas aumenta en cada recarga:

![Contador de visitas](imagenes/05-contador-1.png)
![Contador de visitas tras recargar](imagenes/05-contador-2.png)

El contador va por encima de 100 porque los datos de Redis persisten: la aplicación se levantó y se
bajó varias veces con `docker compose up` y `docker compose down` (también en el Paso 6, que usa el
mismo `./data`), y en cada arranque continuó donde iba.

`friendlyhello/data/` está en el `.gitignore` y en el `.dockerignore`: no se sube al repositorio ni
entra en la imagen.
