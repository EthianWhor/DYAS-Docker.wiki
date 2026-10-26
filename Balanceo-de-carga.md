# Balanceo de carga

## Paso 6: 5 réplicas detrás de Traefik

`friendlyhello/docker-compose.traefik.yaml` agrega `traefik:v3.7` como balanceador. El servicio `web`
ya no publica puertos: solo Traefik recibe tráfico en el 4000 y lo reparte entre las réplicas que
tienen la etiqueta `traefik.enable=true` y están `healthy`.

```bash
docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5
docker compose -f docker-compose.traefik.yaml ps
```

> **Evidencia pendiente:** capturas de http://localhost:4000 con al menos 3 *hostnames* distintos.
> El contador sigue aumentando porque todas las réplicas comparten el mismo Redis.

> **Evidencia pendiente:** salida de `docker ps` para relacionar los *hostnames* con la columna
> `CONTAINER ID`.

> **Evidencia pendiente:** captura del dashboard de Traefik (http://localhost:8080) con el servicio
> `web` y sus 5 servidores.

Se usa `http://localhost:4000` y no `127.0.0.1`: la regla del router es ``Host(`localhost`)`` y
con la IP Traefik responde `404 page not found`.

## Alcance

Las 5 réplicas corren en la misma máquina, así que reparten la carga pero no dan alta
disponibilidad (ver [[Reflexión final|Reflexion-final]]). Además, `--api.insecure=true` deja el
dashboard sin autenticación y montar `docker.sock` le da a Traefik control sobre Docker: solo es
aceptable en un entorno local de pruebas.
