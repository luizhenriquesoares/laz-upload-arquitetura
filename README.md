# De la subida del LAZ al enlace compartido

Un cliente sube un fichero `.laz` de 8 a 80 GB y un tercero abre la nube de puntos en el navegador a través de un enlace.

Dos tramos son críticos porque el tamaño cambia la naturaleza del problema: la **subida** (horas de envío, cortes de conexión) y la **conversión** (el LAZ hay que reorganizarlo para que el navegador pueda leer solo una parte).

## 1. La arquitectura

![Arquitectura en AWS](docs/arquitectura-aws.png)

- **Subida (1 a 3):** el navegador envía el fichero por partes directamente a S3. La API solo firma URLs y cierra la subida.
- **Procesamiento (4 a 9):** la API guarda el job en PostgreSQL y publica su id en SQS. Un worker convierte el LAZ en un octree y guarda el resultado en S3.
- **Visualización (10 a 12):** el tercero entra por CloudFront, la API valida el enlace y el visor Potree pide solo los trozos visibles.
- **Dónde corre:** una región de AWS en la UE. API, base de datos y workers en una VPC privada con 2 zonas.

## 2. Las decisiones por el camino

### Subida (crítico)
- **Problema:** 80 GB tardan horas (unas 3,5 h a 50 Mbit/s) y la conexión se va a cortar en algún momento. Si los bytes pasaran por la API, sería el cuello de botella.
- **Elección:** subida multiparte a S3 con URLs prefirmadas. Partes de 64 MiB (unas 1.200 para 80 GB), de 4 a 6 en paralelo, con checksum.
- **Reintentos:** automáticos por parte. Para reanudar, la API pregunta a S3 qué partes han llegado y el navegador envía solo las que faltan.
- **Cierre:** la API llama a `CompleteMultipartUpload` y comprueba partes y tamaño en S3. Después, en una transacción de PostgreSQL, marca la subida como completa y crea el job. S3 y PostgreSQL no comparten transacción: si el segundo paso falla, el cierre se puede repetir sin daño.
- **Limpieza:** una regla de ciclo de vida (`AbortIncompleteMultipartUpload`) borra las subidas abandonadas.
- **Por qué:** un fallo cuesta una parte, no el fichero. La API escala por peticiones pequeñas, no por ancho de banda.
- **Descartado:** subir a través de la API, un servidor tus propio, gRPC-Web, una app de escritorio.
- **Sacrifico:** la lógica de reanudación vive en el cliente, y la validación completa solo llega después del envío.

### Conversión (crítico)
- **Problema:** el LAZ está comprimido y sin orden espacial: para mostrar una esquina habría que leer el fichero entero. Reorganizar miles de millones de puntos lleva horas y puede fallar a mitad.
- **Elección:** cola SQS + workers (ECS sobre EC2 con NVMe) que ejecutan PotreeConverter 2.
- **Flujo del worker:** toma el job con un update condicional (EN COLA, o PROCESANDO con el plazo vencido), descarga el LAZ al NVMe, convierte renovando su plazo en el job y en el mensaje mientras trabaja, sube el octree, marca LISTO y solo entonces borra el mensaje.
- **Fallos:** si el worker muere, el mensaje reaparece y otro lo rehace. Hasta 3 intentos, después cola de mensajes fallidos con alarma. Un reconciliador vuelve a publicar los jobs que se quedaron sin mensaje.
- **Evidencia:** 84 GB de LAZ en aproximadamente 1h15 con 8 núcleos y SSD NVMe (Schütz et al., 2020). Cabe en una máquina, y el cuello de botella es el disco.
- **Disco:** en ese mismo artículo la salida sin comprimir ocupa unas 6 veces el LAZ. Para 80 GB, el worker necesita del orden de 600 GB entre original y octree; hay que medirlo con un fichero real.
- **Por qué:** aísla el trabajo pesado, escala con la cola y el fallo de un job no tumba el resto.
- **Descartado:** convertir en la API, Lambda (límite de 15 min), Spark/HDFS, Fargate (tope de 200 GiB de disco, no cabe), COPC (sin mediciones publicadas a este tamaño).
- **Sacrifico:** horas de espera, una salida varias veces mayor que el original y ningún punto de reanudación a mitad de la conversión.

![Octree en 3D](docs/octree.png)

El octree es un formato, no un servicio: 3 ficheros estáticos (`metadata.json`, `hierarchy.bin`, `octree.bin`). Cada cubo se divide en 8 mientras haya puntos dentro, y cada nivel añade detalle.

### Entrega al navegador
- **Elección:** el octree en S3 detrás de CloudFront. Potree lee los metadatos, luego el índice, y pide por rangos de bytes solo los nodos visibles. El bucket es privado: solo CloudFront puede leerlo (OAC).
- **Un solo dominio:** la página del enlace, la API y los ficheros salen por el mismo CloudFront con dominio propio, así que las cookies firmadas funcionan sin CORS ni cookies entre dominios.
- **Sacrifico:** sin servidor en el camino, el control de acceso tiene que hacerse en el borde.

### Saber que ha terminado
- **Elección:** la pantalla consulta el estado del job a la API cada pocos segundos y habilita el botón de compartir cuando pasa a LISTO. Un correo lo complementa.
- **Descartado:** WebSocket, para una actualización que ocurre una vez cada hora.

### Enlace compartido
- **Elección:** token aleatorio de 128 bits guardado como hash, con caducidad y revocación. La API cambia el token por cookies firmadas de corta duración, válidas solo para ese proyecto.
- **Sacrifico:** revocar tarda unos minutos en tener efecto, y quien tiene el enlace, lo ve.

### Estados
S3 guarda los bytes y PostgreSQL guarda el estado del negocio. Cada transición es un update condicional, lo que hace inofensivos los mensajes repetidos.

![Máquinas de estado](docs/maquinas-de-estado.png)

## 3. Suposiciones y temas abiertos

**He dado por hecho:** decenas de subidas al día, que esperar horas es aceptable si el estado es visible, y que la v1 es solo de visualización.

**Preguntaría antes de construirlo:** ¿cuánto tiempo hay que guardar el original? ¿La revocación de un enlace tiene que ser inmediata? ¿Hay requisitos sobre dónde se guardan los datos?

**Con más tiempo:** convertir un fichero real de 80 GB y medir; compararlo con COPC; repartir la conversión entre varias máquinas para nubes más grandes.

## Referencias
- Schütz, Ohrhallinger, Wimmer. *Fast Out-of-Core Octree Generation for Massive Point Clouds*. Computer Graphics Forum, 2020.
- Martinez-Rubi et al. *Taming the beast: Free and open-source massive point cloud web visualization*. 2015.
- [Potree y PotreeConverter](https://github.com/potree) · [Subida multiparte en S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
