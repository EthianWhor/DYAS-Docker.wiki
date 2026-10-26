# Taller de Docker

**Curso:** Diseño y Arquitectura de Software · Universidad de La Sabana · 2026

## Integrantes

| Nombre | Correo |
|--------|--------|
| Ethian White | ethianwhor@unisabana.edu.co |

## Propósito del taller

Aprender a crear imágenes propias, ejecutar contenedores y componer aplicaciones de varios servicios
con Docker y Docker Compose, aplicando las prácticas que exige una imagen para producción: versiones
fijas, capas ordenadas, *build context* limpio con `.dockerignore`, usuario sin privilegios,
*healthcheck* e imágenes *multi-stage*. Al final se aplica lo aprendido al proyecto del equipo,
[Minecraft 2](https://github.com/MarshallGomez1103/Mc2).

## Contenido

| Página | Qué contiene |
|--------|--------------|
| [[Imágenes|Imagenes]] | Dockerfile de `friendlyhello` explicado y `docker build --check` sin advertencias. |
| [[Caché de capas|Cache-de-capas]] | Capa de dependencias en `CACHED` y comparación con el orden invertido. |
| [[Compose|Compose]] | Aplicación web + Redis con el contador de visitas. |
| [[Balanceo de carga|Balanceo-de-carga]] | 5 réplicas detrás de Traefik. |
| [[Registro|Registro]] | Imagen publicada en Docker Hub y ejercicios de la Parte 3. |
| [[Proyecto|Proyecto]] | Dockerfile *multi-stage* de Minecraft 2. |
| [[Reflexión final|Reflexion-final]] | Respuestas a las preguntas del taller. |

## Repositorio

| Carpeta | Contenido |
|---------|-----------|
| `hello-world/` | Paso 1. |
| `friendlyhello/` | Pasos 2 a 6 y ejercicios de la Parte 3. |
| `proyecto-mc2/` | Parte 4. |
| `evidencias/` | Script que ejecuta los Pasos 1 a 6 y guarda la salida de los comandos. |
