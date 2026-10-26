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

> **Evidencia pendiente:** captura de http://localhost:4000 con el contador de visitas aumentando.

> **Evidencia pendiente:** captura de `docker compose ps` con `friendlyhello-web-1` y
> `friendlyhello-redis-1` (`healthy`).

Los datos de Redis quedan en `friendlyhello/data/`, que está en el `.gitignore` y en el
`.dockerignore`: no se suben al repositorio ni entran en la imagen. Después de
`docker compose down` y un nuevo `up`, el contador continúa donde iba.
