# Proyecto: Minecraft 2 en un contenedor

El proyecto del equipo es [Minecraft 2](https://github.com/MarshallGomez1103/Mc2), un juego voxel
en Java 17 con LibGDX. Los archivos están en `proyecto-mc2/` y se copian a la carpeta `Minecraft2/`
del proyecto, junto al `pom.xml`.

## Dockerfile *multi-stage*

```dockerfile
# syntax=docker/dockerfile:1

# Etapa 1: compilar el .jar con Maven (las pruebas ya corren en el pipeline de CI)
FROM maven:3.9.16-eclipse-temurin-17-noble AS build
WORKDIR /src
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q dependency:go-offline
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q package -Dmaven.test.skip=true \
 && cp target/minecraft2-0.1.0-SNAPSHOT.jar /app.jar

# Etapa 2: imagen final solo con el JRE y el .jar
FROM eclipse-temurin:17.0.20.1_1-jre-noble
RUN groupadd --system app && useradd --system --gid app --no-create-home app \
 && mkdir -p /data/worlds && chown -R app:app /data
WORKDIR /app
COPY --from=build --chown=app:app /app.jar app.jar
USER app
VOLUME ["/data/worlds"]
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-Dmc2.console=true", "-Dmc2.worlds.dir=/data/worlds", "-jar", "/app/app.jar"]
```

## Adaptaciones respecto al ejemplo del taller

El ejemplo del taller es una aplicación Spring Boot con base de datos. Minecraft 2 no lo es:

| Ejemplo del taller | Minecraft 2 | Motivo |
|--------------------|-------------|--------|
| Java 21 | Java 17 | El `pom.xml` compila con `maven.compiler.release=17`. |
| `COPY src` estándar | `COPY src` sin `test/` | El proyecto tiene fuentes en `src/` y pruebas en `test/`. `-Dmaven.test.skip=true` no compila las pruebas, así que no hacen falta en la imagen. |
| `cp target/*.jar` | `cp target/minecraft2-0.1.0-SNAPSHOT.jar` | `maven-shade-plugin` deja dos `.jar` en `target/` y `cp` con comodín falla. |
| Servidor web en el 8080 | Menú de consola | Un contenedor no tiene pantalla ni GPU. `-Dmc2.console=true` abre el menú de consola del juego (crear, listar, guardar y eliminar mundos). |
| PostgreSQL + `.env` | Volumen para `/data/worlds` | El juego guarda los mundos en JSON; `-Dmc2.worlds.dir` los saca de la capa de escritura del contenedor. |
| `HEALTHCHECK` con Actuator | Sin `HEALTHCHECK` | No es un servidor: no hay endpoint que consultar. |

El `.dockerignore` deja fuera `target/`, `worlds/`, `test/`, `docs/`, `perf/`, los archivos del IDE,
`graphics.properties` y los archivos de Docker.

## Ejecución

```bash
docker build --check .
docker build -t mc2:dev .
docker compose run --rm mc2
```

> **Evidencia pendiente:** captura del menú de Minecraft 2 corriendo en el contenedor, con un mundo
> creado y listado.

> **Evidencia pendiente:** `docker run --rm --entrypoint id mc2:dev` (usuario `app`) y
> `docker images mc2` (tamaño de la imagen final).

## Verificación previa sin Docker

Se reprodujo la etapa de compilación con los mismos comandos sobre un directorio con solo `pom.xml`
y `src/`: `dependency:go-offline` y `package -Dmaven.test.skip=true` terminan bien y generan
`minecraft2-0.1.0-SNAPSHOT.jar` y `original-minecraft2-0.1.0-SNAPSHOT.jar`. El `.jar` corrió con
`-Dmc2.console=true -Dmc2.worlds.dir=<dir>`, creó el mundo `prueba-docker` y lo guardó como
`prueba-docker.json` en ese directorio, sin abrir ninguna ventana.
