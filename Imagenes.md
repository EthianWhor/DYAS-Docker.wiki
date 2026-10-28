# Imágenes

## Paso 1: primer Dockerfile

`hello-world/Dockerfile` parte de `busybox:1.37`, copia el archivo `hello` y lo imprime durante la
construcción con `RUN cat /hello`. Con `--progress=plain` se ve el `hello` que imprime `cat` en el
paso `[3/3]`, y la imagen queda instalada como `helloapp:v1` con 6.79 MB.

![docker build de hello-world](imagenes/01-hello-world.png)

## Dockerfile de `friendlyhello`

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --system --no-create-home app
USER app
ENV NAME=World
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --start-interval=2s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)"
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

| Instrucción | Por qué |
|-------------|---------|
| `FROM python:3.14-slim` | Imagen base oficial con versión fija; la variante `slim` es más pequeña que la completa. |
| `COPY requirements.txt` antes de `COPY . .` | Las dependencias quedan en su propia capa y se reutilizan mientras `requirements.txt` no cambie (ver [Caché de capas](Cache-de-capas)). |
| `requirements.txt` con `==` | `Flask==3.1.3`, `redis==8.1.0` y `gunicorn==26.2.0`: la imagen se construye igual hoy y dentro de un año. |
| `.dockerignore` | Deja fuera `data/` (los datos de Redis), los archivos de Compose, `__pycache__/` y `.git`. |
| `USER app` | El proceso no corre como `root`. |
| `EXPOSE 8000` | Un usuario sin privilegios no puede abrir puertos menores a 1024. |
| `HEALTHCHECK` sobre `/health` | `/health` no depende de Redis: si Redis cae, la aplicación sigue `healthy` y Docker no la reinicia sin motivo. |
| `CMD gunicorn` | Servidor de producción; el servidor de Flask es solo para desarrollo. |

## `docker build --check`

El Dockerfile no tiene advertencias:

![docker build --check sin advertencias](imagenes/03-build-check.png)

La imagen `friendlyhello` ocupa 215 MB en disco (51.5 MB comprimida).

## Ejecución (Paso 3)

```bash
docker run --rm -p 4000:8000 friendlyhello
```

Sin Redis, la página responde con el mensaje `cannot connect to Redis, counter disabled`. El
*hostname* es el identificador del contenedor.

![La aplicación sin Redis](imagenes/03-hola-sin-redis.png)

`docker ps` muestra el contenedor como `(healthy)` gracias al `HEALTHCHECK`, y `docker exec ... id`
confirma que el proceso corre como el usuario `app` (`uid=999`), no como `root`:

![docker ps healthy y usuario app](imagenes/03-ps-usuario.png)
