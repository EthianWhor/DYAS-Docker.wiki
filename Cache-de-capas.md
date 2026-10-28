# Caché de capas

## Paso 4

1. Se cambió `Hello` por `Hola` en `app.py`.
2. Se reconstruyó con `docker build --progress=plain -t friendlyhello .`.
3. La capa `RUN pip install` aparece como `CACHED` porque `requirements.txt` no cambió: solo se
   rehacen `COPY . .` y la capa siguiente.

![pip install en CACHED](imagenes/04-cache-orden-correcto.png)

## Pregunta de discusión: `COPY . .` antes de `pip install`

Para comparar se usó `friendlyhello/Dockerfile.orden-invertido`, idéntico al Dockerfile pero con
`COPY . .` antes de `RUN pip install`. En los dos casos se partió de una imagen ya construida, se
hizo un cambio en `app.py` y se reconstruyó midiendo el tiempo.

![Orden invertido: pip install se ejecuta de nuevo](imagenes/04-cache-orden-invertido.png)

| Orden | ¿`pip install` en caché? | Tiempo de reconstrucción |
|-------|--------------------------|--------------------------|
| Dependencias, después código (`Dockerfile`) | Sí, `CACHED` | **3 s** |
| Código, después dependencias (`Dockerfile.orden-invertido`) | No, se reinstala (11.6 s solo ese paso) | **17 s** |

El experimento se repitió dos veces con el mismo resultado (3 s contra 17 s). Con solo tres
dependencias la reconstrucción ya es casi 6 veces más lenta; en un proyecto con más dependencias,
como el de Maven de la [Parte 4](Proyecto), la diferencia es de minutos.

**Por qué pasa.** Docker reutiliza una capa solo si la instrucción y todo lo anterior son iguales.
`COPY . .` cambia cada vez que cambia cualquier archivo del código; si va antes de `pip install`,
esa capa y todas las que siguen se invalidan, y las dependencias se descargan e instalan de nuevo
aunque `requirements.txt` sea el mismo. Por eso primero va lo que cambia poco (dependencias) y
después lo que cambia mucho (código).
