# Caché de capas

## Paso 4

1. Se cambió `Hello` por `Hola` en `app.py`.
2. Se reconstruyó con `docker build --progress=plain -t friendlyhello .`.
3. La capa `RUN pip install` aparece como `CACHED` porque `requirements.txt` no cambió: solo se
   rehace la capa de `COPY . .` y las siguientes.

> **Evidencia pendiente:** captura de la salida con `CACHED` en el paso de `pip install`
> (`evidencias/logs/04-cache-orden-correcto.txt`).

## Pregunta de discusión: `COPY . .` antes de `pip install`

Para comparar se usó `friendlyhello/Dockerfile.orden-invertido`, idéntico al Dockerfile pero con
`COPY . .` antes de `RUN pip install`. En los dos casos se hizo el mismo cambio en `app.py` y se
reconstruyó.

| Orden | ¿`pip install` en caché? | Tiempo de reconstrucción |
|-------|--------------------------|--------------------------|
| Dependencias, después código (Dockerfile) | Sí, `CACHED` | *pendiente* |
| Código, después dependencias (orden invertido) | No, se reinstala | *pendiente* |

> **Evidencia pendiente:** tiempos de `evidencias/logs/04-cache-orden-correcto.txt` y
> `evidencias/logs/04-cache-orden-invertido.txt`.

**Por qué pasa.** Docker reutiliza una capa solo si la instrucción y todo lo anterior son iguales.
`COPY . .` cambia cada vez que cambia cualquier archivo del código; si va antes de `pip install`,
esa capa y todas las que siguen se invalidan, y las dependencias se descargan e instalan de nuevo
aunque `requirements.txt` sea el mismo. Por eso primero va lo que cambia poco (dependencias) y
después lo que cambia mucho (código).
