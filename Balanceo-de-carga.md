# Balanceo de carga

## Paso 6: 5 réplicas detrás de Traefik

`friendlyhello/docker-compose.traefik.yaml` agrega `traefik:v3.7` como balanceador. El servicio `web`
ya no publica puertos: solo Traefik recibe tráfico en el 4000 y lo reparte entre las réplicas que
tienen la etiqueta `traefik.enable=true` y están `healthy`.

```bash
docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5
docker compose -f docker-compose.traefik.yaml ps
```

## Hostnames distintos

Tres recargas seguidas de http://localhost:4000, cada una atendida por una réplica distinta. El
contador sigue aumentando porque todas comparten el mismo Redis:

![Réplica 0abe55fe7cd2](imagenes/06-hostname-1.png)
![Réplica 87e1b94ca3ea](imagenes/06-hostname-2.png)
![Réplica a11db8186107](imagenes/06-hostname-3.png)

Con 15 peticiones seguidas aparecen los 5 *hostnames*, y coinciden con la columna `CONTAINER ID` de
`docker ps`. Traefik reparte con *round robin* ponderado (`wrr`): cada réplica atiende 3 de las 15.

![15 peticiones y docker ps](imagenes/06-hostnames-docker-ps.png)

## Dashboard de Traefik

http://localhost:8080 muestra el *entrypoint* `web` en el puerto 4000 y los routers y servicios sin
errores:

![Dashboard de Traefik](imagenes/06-dashboard-traefik.png)

El servicio `web@docker` tiene los 5 servidores en `UP` y el router con la regla
``Host(`localhost`)``:

![Servicio web con 5 servidores](imagenes/06-traefik-servicio-web.png)

Se usa `http://localhost:4000` y no `127.0.0.1`: la regla del router es ``Host(`localhost`)`` y
con la IP Traefik responde `404 page not found`.

## Alcance

Las 5 réplicas corren en la misma máquina, así que reparten la carga pero no dan alta
disponibilidad (ver [Reflexión final](Reflexion-final)). Además, `--api.insecure=true` deja el
dashboard sin autenticación y montar `docker.sock` le da a Traefik control sobre Docker: solo es
aceptable en un entorno local de pruebas.
