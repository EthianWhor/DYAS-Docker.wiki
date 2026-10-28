# Registro

## Publicación en Docker Hub

Imagen publicada: **https://hub.docker.com/r/ethianwhor/friendlyhello**

```bash
docker login -u ethianwhor
cd friendlyhello
docker build -t ethianwhor/friendlyhello:0.1.0 -t ethianwhor/friendlyhello:latest .
docker push ethianwhor/friendlyhello:0.1.0
docker push ethianwhor/friendlyhello:latest
```

El inicio de sesión se hizo con un *Personal Access Token* de Docker Hub en lugar de la contraseña.

Las dos etiquetas apuntan a la misma imagen (mismo *digest*). Al subir `latest`, Docker Hub responde
`Layer already exists` para todas las capas, porque ya se habían subido con `0.1.0`:

![docker push de 0.1.0 y latest](imagenes/07-dockerhub-push.png)

En Docker Hub aparecen las etiquetas `latest` y `0.1.0`, ambas con el mismo *digest* y 49.14 MB
comprimida:

![Etiquetas en Docker Hub](imagenes/07-dockerhub-tags.png)

En la siguiente versión se publica `0.2.0` y `latest` pasa a apuntar a ella; `0.1.0` sigue
disponible para volver atrás.

## Ejercicios

### 1. Usar la imagen publicada en lugar de `build: .`

`friendlyhello/docker-compose.hub.yaml` reemplaza `build: .` por la imagen de Docker Hub:

```yaml
services:
  web:
    image: ${DOCKERHUB_USER:?Defina DOCKERHUB_USER con su usuario de Docker Hub}/friendlyhello:0.1.0
```

Para comprobar que la imagen viene del registro y no de una copia local, primero se borraron las
imágenes `ethianwhor/friendlyhello` del equipo. Al levantar la aplicación, Compose la descarga
(`Pulling` → `Pulled`) y `docker compose ps` muestra el servicio `web` corriendo con
`ethianwhor/friendlyhello:0.1.0`:

```bash
DOCKERHUB_USER=ethianwhor docker compose -f docker-compose.hub.yaml up -d
```

![Compose con la imagen publicada](imagenes/07-ejercicio1-compose.png)

![La aplicación desde la imagen de Docker Hub](imagenes/07-ejercicio1-navegador.png)

Así se despliega en un servidor: allí no está el código fuente, solo se descarga la imagen.

### 2. Usar la imagen de un compañero

`friendlyhello/docker-compose.companero.yaml` recibe la imagen completa en una variable:

```yaml
services:
  web:
    image: ${COMPANERO_IMAGE:?Defina COMPANERO_IMAGE con la imagen del compañero, p. ej. usuario/friendlyhello:0.1.0}
```

```bash
COMPANERO_IMAGE=<usuario-del-companero>/friendlyhello:0.1.0 docker compose -f docker-compose.companero.yaml up -d
```

> **Pendiente:** imagen de un compañero para ejecutar este ejercicio y tomar la captura.
