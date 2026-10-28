# Reflexión final

## ¿Qué diferencia hay entre una imagen y un contenedor? ¿Y entre un volumen y la capa de escritura del contenedor?

La **imagen** es una plantilla de solo lectura hecha de capas: `friendlyhello` contiene Python, las
dependencias y `app.py`, pero no hace nada por sí sola. El **contenedor** es un proceso aislado que
se ejecuta a partir de esa imagen; de una misma imagen salieron las 5 réplicas del Paso 6, cada una
con su propio *hostname*.

Cada contenedor tiene encima de la imagen una **capa de escritura** propia. Lo que se escribe ahí
desaparece al eliminar el contenedor (por eso `docker run --rm` no deja rastro). Un **volumen** vive
fuera del contenedor: en el Paso 5 el contador de visitas sobrevive a `docker compose down` porque
Redis guarda en `./data`. En Minecraft 2 pasa lo mismo con los mundos: sin el volumen
`/data/worlds`, cada mundo creado se perdería al cerrar el contenedor.

## ¿Por qué el orden de las instrucciones del Dockerfile afecta el tiempo de construcción?

Docker reutiliza una capa solo si su instrucción y todas las anteriores no cambiaron. Si el código
se copia antes de instalar dependencias, cualquier cambio en `app.py` invalida la instalación y las
dependencias se descargan otra vez. Con las dependencias primero, un cambio de código solo rehace
las capas finales: en el Paso 4 la misma reconstrucción tardó 3 s con el orden correcto y 17 s con
el orden invertido. En Minecraft 2 el efecto es mayor: `COPY pom.xml` y `dependency:go-offline` van
antes de `COPY src`, así LibGDX y sus binarios nativos no se descargan en cada cambio de código.

## ¿Por qué 5 réplicas en una sola máquina no dan alta disponibilidad?

Porque comparten el mismo punto de falla. Si la máquina se apaga, se queda sin memoria o Docker se
reinicia, caen las 5 réplicas a la vez, y también Traefik y Redis, que son instancias únicas. Las
réplicas reparten la carga y toleran que falle un proceso, pero la alta disponibilidad exige
réplicas en varios nodos, un balanceador redundante y datos replicados, que es lo que hace un
orquestador como Kubernetes.

## ¿Qué riesgos de seguridad tiene una imagen que corre como `root` o que incluye herramientas de compilación?

Si alguien explota una vulnerabilidad de la aplicación y el proceso corre como `root`, obtiene
permisos de administrador dentro del contenedor: puede modificar archivos del sistema, instalar
herramientas y aprovechar cualquier fallo de aislamiento para llegar al anfitrión. Con `USER app`
el atacante queda limitado a lo que puede hacer un usuario sin privilegios.

Las herramientas de compilación (JDK, Maven, compiladores, gestores de paquetes) agrandan la imagen
y la superficie de ataque: más paquetes con posibles vulnerabilidades y más herramientas para que
un atacante compile o descargue código. Con *multi-stage*, la imagen final de Minecraft 2 solo tiene
el JRE y el `.jar`; Maven y el código fuente se quedan en la etapa de compilación.

## Aprendizajes y conexión con el proyecto

- Contenerizar un juego de escritorio obligó a separar lo que sí se puede ejecutar sin pantalla.
  Minecraft 2 ya tenía un modo consola (`-Dmc2.console=true`) y una propiedad para la carpeta de
  mundos (`-Dmc2.worlds.dir`); gracias a eso no hubo que cambiar código para llevarlo a un
  contenedor.
- El ejemplo del taller no se puede copiar sin revisarlo: el proyecto usa Java 17, carpetas no
  estándar y `maven-shade-plugin` genera dos `.jar`. Probar la etapa de compilación por separado
  mostró que `cp target/*.jar` habría fallado.
- Fijar versiones (imágenes base, dependencias de Python, `pom.xml`) es lo que hace que la misma
  imagen se pueda reconstruir después, y es la base para escanearla con Trivy y construirla en el
  pipeline de CI del proyecto.
