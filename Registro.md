# Registro

## Publicación en Docker Hub

```bash
docker login
cd friendlyhello
docker build -t <usuario>/friendlyhello:0.1.0 -t <usuario>/friendlyhello:latest .
docker push <usuario>/friendlyhello:0.1.0
docker push <usuario>/friendlyhello:latest
```

La imagen se publica con una etiqueta de versión (`0.1.0`) y con `latest`. En la siguiente versión
se publica `0.2.0` y `latest` pasa a apuntar a ella; `0.1.0` sigue disponible para volver atrás.

> **Pendiente:** enlace a la imagen publicada, `https://hub.docker.com/r/<usuario>/friendlyhello`,
> y captura de la pestaña *Tags* con `0.1.0` y `latest`.

## Ejercicios

**1. Usar la imagen publicada en lugar de `build: .`** — `friendlyhello/docker-compose.hub.yaml`:

```yaml
services:
  web:
    image: ${DOCKERHUB_USER:?Defina DOCKERHUB_USER con su usuario de Docker Hub}/friendlyhello:0.1.0
```

```bash
DOCKERHUB_USER=<usuario> docker compose -f docker-compose.hub.yaml up -d
```

**2. Usar la imagen de un compañero** — `friendlyhello/docker-compose.companero.yaml`:

```yaml
services:
  web:
    image: ${COMPANERO_IMAGE:?Defina COMPANERO_IMAGE con la imagen del compañero, p. ej. usuario/friendlyhello:0.1.0}
```

```bash
COMPANERO_IMAGE=<usuario-del-companero>/friendlyhello:0.1.0 docker compose -f docker-compose.companero.yaml up -d
```

En los dos casos Compose descarga la imagen del registro (`docker compose pull`) en lugar de
construirla, que es como se despliega en un servidor: allí no está el código, solo la imagen.

> **Evidencia pendiente:** captura de cada ejercicio funcionando en http://localhost:4000.
