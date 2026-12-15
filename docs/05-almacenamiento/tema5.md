---
title: Tema 5 — Almacenamiento
description: S3, EBS, EFS, FSx, clases de almacenamiento y movimiento de datos (Foundations Módulo 7).
---

# Tema 5. Almacenamiento

En el Tema 4 decidiste dónde se ejecuta la API de tu proyecto; en este tema decides **dónde viven sus datos**. Una aplicación web maneja cinco tipos de datos con necesidades distintas: el sistema operativo (SO) y el código de la máquina virtual, los ficheros que suben los usuarios, el front estático, los registros (*logs*) y las copias de seguridad de la base de datos. Para todo ello AWS no ofrece un único «disco en la nube», sino tres formas de almacenar que se comportan de manera diferente: el **bloque**, que el SO ve como un disco; el **archivo**, una carpeta de red que comparten varias máquinas; y el **objeto**, un fichero completo al que se llega por HTTP (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto).

Elegir bien entre ellas evita el error más frecuente en los proyectos de DAW: guardar las fotos de los usuarios en la carpeta `uploads/` de la propia instancia [EC2](../04-computo-serverless/tema4.md#ec2) y descubrir, al añadir una segunda instancia o al terminar la primera, que las fotos ya no están. Por eso a lo largo del tema verás tres servicios principales, [S3](#s3) (*Simple Storage Service*, servicio simple de almacenamiento) para objetos, [EBS](#ebs) (*Elastic Block Store*, almacenamiento de bloques elástico) para bloques y [EFS](#efs) (*Elastic File System*, sistema de ficheros elástico) para archivos. Este tema corresponde al **Módulo 7** de *AWS Academy Cloud Foundations*, y los términos clave están en el [glosario](#glosario).

!!! tip "Al empezar"
    Empieza por el [cuestionario inicial](#cuestionario-inicial). En el Tema 4 viste que el disco de una EC2 es un volumen EBS que puede borrarse al terminar la instancia; aquí aprendes qué datos van en ese disco, cuáles van en S3 y qué ocurre con los datos cuando la instancia desaparece.

## Propuesta didáctica

> **RA4.** *Gestiona servicios de almacenamiento y bases de datos en la nube, seleccionando tecnologías adecuadas para casos específicos, y diseña arquitecturas escalables y resilientes utilizando herramientas de monitoreo y optimización para mejorar el rendimiento.*

### Criterios de evaluación (RA4)

* **a)** Se ha realizado la diferenciación entre tecnologías de almacenamiento en la nube.
* **c)** Se ha trabajado en la resolución de problemas prácticos sobre almacenamiento y bases de datos.

Las bases de datos, que también forman parte del RA4, se desarrollan en el [Tema 6](../06-bases-de-datos/tema6.md). En este tema te centras en el almacenamiento de ficheros y discos, que es la base sobre la que después se apoyan esas bases de datos gestionadas.

### Contenidos

* Almacenamiento de objetos ([S3](#s3)), de bloques ([EBS](#ebs)) y de archivos ([EFS](#efs) y [FSx](#fsx)).
* Clases de almacenamiento de S3, ciclo de vida, versionado y *Block Public Access*.
* Instantáneas, *instance store*, copias de seguridad y movimiento de datos hacia AWS (Storage Gateway, DataSync y Snow Family).

### Programación de aula (orientativa)

| Quincena | En tutoría | Trabajo autónomo / evidencias |
| --- | --- | --- |
| **Q7** | S3 frente a EBS y EFS; ciclo de vida | **PR501**; Autocheck del tema |

---

<a id="cuestionario-inicial"></a>

## Cuestionario inicial

!!! question "Responde con lo que sepas"
    1. ¿**S3** es el disco del sistema operativo de una EC2 o un almacén de **objetos** al que se accede por API (*Application Programming Interface*, interfaz de programación de aplicaciones) o por HTTP?
    2. ¿Cuándo usarías un volumen **EBS** en lugar de subir los ficheros a un *bucket* (cubo) de S3?
    3. Dos EC2 en **zonas de disponibilidad** (AZ, *Availability Zone*) distintas necesitan montar la **misma carpeta**: ¿EBS o **EFS**?
    4. Si terminas la instancia, ¿qué ocurre con los datos que solo estaban en el disco raíz y de los que no hiciste ninguna instantánea?
    5. ¿Por qué la **transferencia de datos de salida** (lo que AWS llama *egress*) puede disparar la factura aunque el almacenamiento parezca barato?

Este cuestionario es solo para ti: te ayuda a ver qué dominas ya y qué te falta antes o mientras lees el tema. No se entrega en Aules; respóndelo con lo que sepas y, cuando quieras contrastar, abre el bloque **Soluciones (autoevaluación)** debajo o el índice en [Soluciones](../90-soluciones/soluciones.md).

<details markdown="1">
<summary>Soluciones (autoevaluación)</summary>

1. S3 es un **almacén de objetos**: la aplicación guarda y descarga ficheros completos mediante la API o una URL, pero el SO de la EC2 no lo ve como un disco. El disco del sistema de una EC2 es un volumen **EBS**.

2. Usas **EBS** cuando el sistema operativo (SO) o un programa necesitan un disco montado en esa máquina virtual, como el disco del sistema o datos que solo usa esa instancia. Los ficheros que suben los usuarios y que deben verse desde cualquier instancia van mejor en un *bucket*.

3. **EFS**, porque es una carpeta de red que pueden montar a la vez varias instancias, incluso en AZ distintas de la región. Un volumen EBS, en cambio, se adjunta a una instancia de su misma AZ.

4. El volumen raíz trae activado por defecto *DeleteOnTermination*, así que se borra con la instancia y los datos **se pierden** si no hay una instantánea o una AMI (*Amazon Machine Image*, imagen de máquina de Amazon) que los conserve.

5. Porque AWS cobra el tráfico que sale hacia internet. Un *bucket* que sirve cientos de gigabytes al mes directamente a los usuarios puede costar más en transferencia que en almacenamiento. Poner delante una CDN (*Content Delivery Network*, red de distribución de contenidos) como CloudFront reduce ese coste, porque la transferencia de S3 a CloudFront no se cobra y CloudFront incluye en su capa gratuita 1 TB de salida al mes.

</details>

---

## Bloque Foundations (Módulo 7)

Antes de estudiar los servicios uno a uno, conviene fijar la idea que los ordena todos: **cómo accede la aplicación a los datos**. Piensa otra vez en la API de tu proyecto. En primer lugar, necesita un disco donde vivan el SO, Node o PHP y el propio código; el SO ve ese disco como un dispositivo, igual que el SSD de tu portátil, y eso es [almacenamiento de bloques](#almacenamiento-de-bloques). En segundo lugar, guarda las fotos de perfil y los PDF que suben los usuarios, que la aplicación escribe y lee como ficheros completos a través de una API; eso es [almacenamiento de objetos](#almacenamiento-de-objetos).

Por último, cuando varias instancias necesitan trabajar a la vez sobre la misma carpeta, igual que los equipos de una oficina comparten una carpeta del servidor de la red local, se usa [almacenamiento de archivos](#almacenamiento-de-archivos). Cada una de estas tres necesidades apunta a un servicio distinto, y la tabla siguiente las compara.

| Estilo | Unidad | Servicio | Cómo se accede | ¿Se comparte entre instancias? | Ámbito | Caso del proyecto de DAW |
| --- | --- | --- | --- | --- | --- | --- |
| **Objeto** | Objeto con sus metadatos | **S3** | API, SDK o URL por HTTP; no se monta como disco | Sí, todas las instancias usan el mismo *bucket* | Región | Fotos de usuario, front estático, copias exportadas de la base de datos |
| **Bloque** | Volumen | **EBS** | Disco montado en el SO de **una** EC2 | No, una instancia de la misma AZ | Una AZ | Disco del sistema, datos locales de esa máquina virtual |
| **Archivo** | Ficheros en una carpeta de red (NFS o SMB) | **EFS**, **FSx** | Carpeta de red montada | Sí, varias EC2 a la vez | Región (varias AZ) | Carpeta `uploads/` compartida si la aplicación no puede usar S3 |

La tabla resume las diferencias, pero el criterio que decide es si el dato pertenece a **una máquina** o a **la aplicación**. El disco del sistema pertenece a una instancia concreta y puede desaparecer con ella; las fotos de los usuarios, en cambio, pertenecen a la aplicación y tienen que sobrevivir aunque cambies, multipliques o borres las instancias. Por eso el disco del sistema va en EBS y los ficheros de los usuarios, en S3, mientras que EFS se reserva para los programas que requieren una carpeta compartida montada en el sistema de ficheros.

<figure markdown="span">
![Almacenamiento: S3 (objeto), EBS (bloque) y EFS (archivo)](../img/diagramas/almacenamiento-opciones.svg){ width="800" }
<figcaption>Tres estilos de acceso: API de objetos, disco de la máquina virtual o carpeta de red compartida.</figcaption>
</figure>

**Ejemplo del proyecto DAW.** Imagina que guardas las fotos de perfil en `public/uploads` dentro de la EC2. Mientras hay una sola instancia todo funciona, pero en cuanto pones dos detrás del ALB (*Application Load Balancer*, balanceador de carga de aplicaciones) cada una tiene su propio disco: el usuario sube la foto a la instancia A y la petición siguiente llega a la B, que no la tiene. La solución es que el controlador suba el fichero a S3 con el SDK (*Software Development Kit*, kit de desarrollo de software) y que la base de datos guarde solo la clave del objeto. Este es el cambio que más falla en el proyecto intermodular, con la frase «en mi instancia sí se veía la foto».

<figure markdown="span">
![Dos EC2 detrás de un ALB: con las fotos en el disco de cada una, la foto subida a A no aparece en B; con las fotos en S3, ambas leen del mismo bucket](img/diagramas/uploads-ec2-frente-s3.svg){ width="800" }
<figcaption>Las fotos de los usuarios pertenecen a la aplicación, no a una instancia: por eso van a S3.</figcaption>
</figure>

| Examen **CLF** (*AWS Certified Cloud Practitioner*, CLF-C02) | Clase DAW / empresa |
| --- | --- |
| Hay que distinguir almacenamiento de objetos, de bloques y de archivos. | En el proyecto decides dónde van las fotos, el disco de la máquina virtual y una carpeta compartida. |
| S3 no es el disco del sistema operativo. | No montes S3 como si fuera el directorio de datos de MySQL (`/var/lib/mysql`). |
| Un volumen EBS vive en una AZ; EFS sirve a varias EC2 de la región. | Piensa en el **ASG** (*Auto Scaling group*, grupo de autoescalado) antes de dejar una carpeta solo en el disco local. |

### Amazon S3

**[Amazon S3](#s3)** es el servicio de almacenamiento de objetos de AWS. Un **[objeto](#objeto)** es un fichero completo, como una foto, un PDF o un ZIP, junto con sus metadatos (tipo de contenido, fecha o etiquetas), y se identifica con una **[clave](#clave-s3)** (*key*), un nombre del estilo `uploads/user-42/avatar.jpg` que parece una ruta aunque no haya carpetas reales. Los objetos se guardan dentro de un **[bucket](#bucket)** (cubo), que se crea en una región concreta y cuyo nombre es único en todo AWS. Además, el *bucket* no tiene un tamaño que debas reservar: crece con lo que guardas y pagas por lo que ocupa.

La diferencia con un disco está en cómo se accede a los datos. A S3 no le pides «abre el fichero y escribe en la línea 20», sino que guardas o descargas el objeto completo mediante peticiones HTTP (`PUT`, `GET` o `DELETE`), a través del SDK de tu lenguaje de programación o de una URL. Por eso S3 no se monta como la unidad `C:` ni como un `/mnt` de Linux, ni ofrece los permisos y bloqueos de fichero que espera un programa de tipo Unix (POSIX, *Portable Operating System Interface*). Para Foundations la idea es clara: S3 es un servicio regional al que se habla por API, no el disco del SO.

<figure markdown="span">
![Cada objeto de un bucket tiene una URL; CloudFront lo sirve desde una ubicación perimetral a los usuarios](img/salvador/s3_18.png){ width="640" }
<figcaption>Cada objeto tiene su URL dentro del <em>bucket</em>; CloudFront puede servirlo desde una ubicación perimetral cercana al usuario.</figcaption>
</figure>

**En la práctica.** En un proyecto de DAW el flujo de subida es el siguiente: el formulario envía la foto en una petición *multipart/form-data*, el controlador la recibe y la sube con `PutObject`, y en la base de datos se guarda solo la clave o la URL. Si mañana hay dos instancias detrás del ALB, ambas hablan con el mismo *bucket* y no existen dos carpetas `uploads/` distintas. Del mismo modo, en S3 encajan el front estático (HTML, CSS y JavaScript), que puedes servir con [CloudFront](../03-redes-entrega-contenido/tema3.md#cloudfront) como viste en el Tema 3, y los volcados (*dumps*) de la base de datos o los registros antiguos que ya no caben en el disco de la instancia.

Según la documentación de AWS, S3 está diseñado para una **[durabilidad](#durabilidad)** del 99,999999999 % (once nueves): los objetos se guardan de forma redundante en varios dispositivos y, salvo en las clases One Zone, en un mínimo de tres AZ de la región, de modo que perder uno es extremadamente improbable. Ahora bien, la durabilidad no debe confundirse con la **disponibilidad**, que es la posibilidad de leer el objeto en el momento en que lo pides. Como verás a continuación, las clases de archivo como Glacier mantienen la promesa de no perder el objeto, pero cambian cuánto cuesta y cuánto tarda recuperarlo.

Además, S3 ofrece **consistencia fuerte de lectura tras escritura**: en cuanto un `PutObject` responde que ha ido bien, cualquier lectura posterior de ese objeto devuelve ya la versión nueva, y lo mismo ocurre al sobrescribirlo o al borrarlo. En clase no hace falta, por tanto, «esperar unos segundos» a que el objeto se propague antes de comprobar que la subida ha funcionado.

<figure markdown="span">
![Secuencia en el tiempo: PutObject de avatar.jpg, respuesta 200 OK y GetObject que devuelve ya la versión nueva](img/diagramas/s3-consistencia.svg){ width="800" }
<figcaption>Consistencia fuerte: tras la confirmación de la escritura, la lectura devuelve el dato nuevo.</figcaption>
</figure>

#### Clases de almacenamiento y ciclo de vida

No todos los objetos se leen igual: la foto de perfil se abre cada vez que alguien entra en la aplicación, mientras que la copia de seguridad del curso pasado solo se abre si hay que restaurar la base de datos. Por eso S3 ofrece varias **[clases de almacenamiento](#clase-de-almacenamiento)**, que se diferencian en tres aspectos: el precio por gigabyte guardado cada mes, el precio por gigabyte leído y el tiempo que tarda en devolverse el objeto. En AWS se llama «calientes» a las clases pensadas para datos que se leen con frecuencia y «frías» a las pensadas para datos que se leen menos de una vez al mes. Una clase caliente cobra más por guardar y no cobra por leer; una clase fría cobra menos por guardar, pero cobra cada lectura y, en las clases de archivo, tarda de minutos a horas en devolver el objeto.

No hace falta memorizar los céntimos; lo importante es entender ese equilibrio y elegir la clase según la frecuencia con que se lee el objeto. A continuación se describen las clases que aparecen en Foundations y en el CLF-C02.

- **[S3 Standard](#s3-standard)** es la clase por defecto, pensada para datos de acceso frecuente, como las fotos que muestra la aplicación o el front que se abre cada día. No cobra por recuperar los datos.
- **[S3 Standard-IA](#s3-standard-ia)** (*Infrequent Access*, acceso poco frecuente) guarda más barato los objetos que se conservan durante meses y se leen menos de una vez al mes, pero cobra cada recuperación; por eso no conviene para un objeto que se lee a diario.
- **[S3 One Zone-IA](#s3-one-zone-ia)** es parecida, pero guarda los datos en una sola AZ. Es más barata y, a cambio, si esa zona falla los datos pueden perderse, así que solo encaja con datos que puedes volver a generar.
- **[S3 Intelligent-Tiering](#s3-intelligent-tiering)** mueve automáticamente cada objeto entre capas según cómo se use, y encaja cuando no sabes, o no quieres decidir manualmente, qué datos se quedarán fríos.
- **[S3 Glacier](#glacier)** agrupa las clases de archivo, pensadas para conservar datos durante años con el menor coste. Glacier Instant Retrieval permite leer en milisegundos, aunque cada lectura es cara; Glacier Flexible Retrieval tarda de minutos a horas, y Glacier Deep Archive, la más barata, puede tardar hasta 48 horas. Ninguna sirve para la foto que aparece en la página de inicio de sesión.

<figure markdown="span">
![Clases de almacenamiento de S3: Standard, Standard-IA, One Zone-IA, Glacier y Deep Archive, e Intelligent-Tiering](img/salvador/s3_17.png){ width="720" }
<figcaption>Clases de S3, de la más caliente (Standard) a las de archivo (Glacier y Deep Archive).</figcaption>
</figure>

Elegir la clase manualmente, objeto por objeto, no es práctico, y para eso existe el **[ciclo de vida](#ciclo-de-vida)** (*lifecycle*): un conjunto de reglas que, pasado un tiempo, cambian los objetos de clase o los eliminan. Por ejemplo, una regla puede pasar los vídeos de un curso a Standard-IA a los 30 días, a Glacier a los 60 y borrarlos al cabo de un año, de modo que el *bucket* se va «enfriando» solo. Sin reglas, en cambio, la costumbre de dejarlo todo en Standard «por si acaso» hace que el *bucket* de prácticas acumule coste mes tras mes.

<figure markdown="span">
![Regla de ciclo de vida: un vídeo pasa de S3 Estándar a Estándar-Acceso poco frecuente a los 30 días, a Glacier a los 60 y se elimina a los 365](img/salvador/s3_20.png){ width="720" }
<figcaption>Regla de ciclo de vida: el objeto se enfría por etapas y, al final, se elimina.</figcaption>
</figure>

#### Web estática en S3

Una **web estática** es aquella cuyos ficheros (HTML, CSS, JavaScript e imágenes) llegan al navegador tal como están guardados, sin que el servidor genere nada en cada petición. Como S3 ya guarda y entrega ficheros, basta con activar en el *bucket* el alojamiento de sitios web estáticos para que lo sirva como un sitio web.

##### Cómo se activa

1. Abre el *bucket* y entra en la pestaña **Propiedades** (*Properties*).
2. En el apartado **Alojamiento de sitios web estáticos** (*Static website hosting*), pulsa **Editar** y elige **Habilitar**.
3. Indica el **documento de índice**, normalmente `index.html`, y, si quieres, un documento de error para cuando el fichero pedido no exista.
4. Guarda los cambios. Al final de la pestaña **Propiedades** aparece el **[punto de enlace web](#punto-de-enlace-web)** (*website endpoint*) del *bucket*.

El punto de enlace web es la **URL pública del sitio**: la dirección que escribes en el navegador para ver la web alojada en el *bucket*. AWS la forma con el nombre del *bucket* y la región, por ejemplo `http://fotos-daw.s3-website-us-east-1.amazonaws.com`. Al abrirla, S3 devuelve el documento de índice, y, si pides un fichero que no existe, el documento de error.

<figure markdown="span">
![Consola de S3: Static website hosting activado y punto de enlace web del bucket](img/salvador/s3_21.png){ width="800" }
<figcaption>Alojamiento de web estática activado: el <em>bucket</em> obtiene un punto de enlace web propio de la región.</figcaption>
</figure>

##### Qué puede servir y qué no

Este patrón encaja con el *front-end* de una SPA (*Single Page Application*, aplicación de una sola página) hecha con React o Vue. En una SPA, el navegador descarga una única página HTML junto con el JavaScript de la aplicación, y ese JavaScript cambia el contenido de la pantalla sin recargarla, pidiendo los datos a una API. Sin embargo, S3 solo entrega ficheros y no ejecuta código del servidor, lo que marca el límite de lo que puede alojar:

| Parte de la aplicación | ¿Puede alojarse en S3? | Dónde se aloja |
| --- | --- | --- |
| *Front-end* de una SPA (HTML, CSS, JavaScript) | Sí, porque son ficheros estáticos. | En un *bucket* de S3 |
| API de la aplicación | No, porque necesita ejecutar código en el servidor. | En EC2, un contenedor o API Gateway con Lambda, como en el [Tema 4](../04-computo-serverless/tema4.md#ec2-lambda-y-contenedor-la-misma-api-tres-formas) |
| Gestor de contenidos (CMS, *Content Management System*) como WordPress | No, porque genera cada página con PHP a partir de una base de datos MySQL. | En una EC2, con la base de datos en la misma instancia o en RDS |

##### Para pruebas, el punto de enlace; en un proyecto real, CloudFront

El punto de enlace web tiene dos limitaciones: exige que el *bucket* permita la lectura pública, lo que obliga a desactivar el bloqueo de acceso público que se explica más abajo, en la [seguridad de S3](#seguridad-en-s3-enlace-con-el-tema-2), y solo sirve HTTP. Por eso se reserva para pruebas y prácticas, mientras que en un proyecto real el *front-end* se sirve con [CloudFront](../03-redes-entrega-contenido/tema3.md#cloudfront):

| | Punto de enlace web de S3 | CloudFront delante del *bucket* |
| --- | --- | --- |
| Acceso al *bucket* | Público | Privado: solo CloudFront puede leerlo |
| Protocolo | Solo HTTP | HTTPS |
| Caché cerca del usuario | No | Sí, en las ubicaciones perimetrales |
| Uso adecuado | Pruebas y prácticas | Proyecto real |

#### Versionado y borrados

El **[versionado](#versionado)** es una opción del *bucket* que conserva las versiones anteriores de cada objeto cuando lo sobrescribes o lo borras. Sirve para deshacer errores: si un script de despliegue sobrescribe `avatar/user-42.jpg` con un fichero vacío, o alguien borra la clave «para limpiar», la versión buena sigue guardada. Al borrar un objeto versionado, S3 no destruye nada, sino que añade un **marcador de borrado** (*delete marker*) que oculta el objeto y que se puede quitar para recuperarlo.

<figure markdown="span">
![Cuatro estados de la clave avatar/user-42.jpg: subida de v1, sobrescritura con v2, borrado con un marcador que oculta el objeto y recuperación al eliminar el marcador](img/diagramas/s3-versionado.svg){ width="800" }
<figcaption>Con el versionado, sobrescribir y borrar no destruyen la versión anterior.</figcaption>
</figure>

##### Cómo se activa

El versionado viene desactivado y se activa en cada *bucket* por separado, desde la consola de S3:

1. Abre el *bucket* y entra en la pestaña **Propiedades** (*Properties*).
2. En el apartado **Control de versiones de buckets** (*Bucket Versioning*), pulsa **Editar**.
3. Elige **Habilitar** y guarda los cambios.

A partir de ese momento, cada objeto que subes o sobrescribes recibe un identificador de versión.

!!! note "Activar es para siempre"
    Una vez activado, el versionado no se puede desactivar, solo **suspender**. Al suspenderlo, S3 deja de crear versiones nuevas, pero conserva las que ya existen.

##### Cómo se recupera un objeto

1. En la pestaña **Objetos** (*Objects*), activa el interruptor **Mostrar versiones** (*Show versions*). Verás todas las versiones de cada clave y los marcadores de borrado.
2. Si el objeto **se borró**, elimina su marcador de borrado y el objeto vuelve a aparecer con su última versión.
3. Si el objeto **se sobrescribió**, elimina la versión nueva y la anterior pasa a ser la versión actual.

Ten en cuenta que eliminar una versión concreta, a diferencia de borrar el objeto, sí es definitivo.

##### Cuánto cuesta y cómo se limita

Cada versión ocupa espacio y se factura hasta que se elimina. Si un script sobrescribe la misma foto cada día, el *bucket* acumula una versión nueva diaria aunque el número de objetos no cambie. Por eso el versionado se combina con una regla de ciclo de vida:

1. En la pestaña **Administración** (*Management*), crea una regla de ciclo de vida.
2. Elige la acción de eliminar permanentemente las versiones no actuales de los objetos.
3. Indica los días que se conservan, por ejemplo 30, como en el ejemplo del proyecto DAW del apartado siguiente.

En Foundations basta con que reconozcas el mecanismo y el equilibrio entre lo que ganas, la posibilidad de recuperar, y lo que pagas, el espacio de las versiones que se acumulan.

#### Seguridad en S3 (enlace con el Tema 2)

Un *bucket* mal configurado es una de las causas más habituales de fugas de datos en la nube, y por eso AWS lo crea privado por defecto. Para mantenerlo protegido y, a la vez, poder mostrar sus objetos a quien corresponde, S3 ofrece cuatro mecanismos:

| Mecanismo | Qué resuelve | Dónde se configura |
| --- | --- | --- |
| Block Public Access | Impide que el *bucket* o sus objetos se hagan públicos. | Pestaña **Permisos** del *bucket* |
| Política de *bucket* | Define quién puede hacer qué sobre el *bucket*. | Pestaña **Permisos** del *bucket* |
| URL prefirmada | Da acceso temporal a un objeto privado concreto. | La genera la API con su rol de IAM |
| Punto de enlace de VPC | Lleva el tráfico de la VPC a S3 sin pasar por internet. | En la VPC, sobre la tabla de rutas |

##### Block Public Access

**[Block Public Access](#block-public-access)** (bloqueo de acceso público) es un conjunto de opciones que impiden que el *bucket* o sus objetos se hagan públicos, aunque alguien lo intente con una política. Viene activado al crear el *bucket* y se consulta en la pestaña **Permisos** (*Permissions*), en el apartado **Bloquear acceso público (configuración del bucket)**.

Si abres la URL de un objeto y recibes un error 403 con el bloqueo activado, no es un fallo del lab, sino la prueba de que la protección funciona.

##### Política de bucket

La **[política de bucket](#politica-de-bucket)** es un documento JSON (*JavaScript Object Notation*) asociado al *bucket* que permite o deniega acciones sobre él. Usa la misma sintaxis que las [políticas de IAM](../02-seguridad-iam/tema2.md#politica) del Tema 2; la diferencia está en dónde se asigna:

| | Política de IAM | Política de *bucket* |
| --- | --- | --- |
| Se asigna a | Una identidad: usuario o rol | Un recurso: el *bucket* |
| Responde a | ¿Qué puede hacer esta identidad? | ¿Quién puede hacer qué sobre este *bucket*? |

AWS evalúa ambas a la vez y, como viste en el Tema 2, una denegación explícita siempre gana.

##### URL prefirmada

¿Cómo muestras entonces una foto privada sin abrir el *bucket* al mundo? Con una **[URL prefirmada](#url-prefirmada)** (*presigned URL*), un enlace firmado que da acceso a un único objeto durante un tiempo limitado:

1. El navegador pide la foto a la API.
2. La API, que tiene permisos sobre el *bucket* mediante su rol de IAM, genera un enlace firmado que caduca en el tiempo que ella fije, por ejemplo 15 minutos.
3. El navegador descarga la foto directamente de S3 con ese enlace. Cuando caduca, S3 responde con un error 403.

<figure markdown="span">
![El navegador pide la foto a la API, la API devuelve una URL firmada con su rol de IAM y el navegador descarga la foto del bucket privado](img/diagramas/s3-url-prefirmada.svg){ width="800" }
<figcaption>La API firma el enlace; el <em>bucket</em> sigue siendo privado.</figcaption>
</figure>

Cuando hay muchos usuarios, en lugar de URL prefirmadas se usa CloudFront con un origen privado, de modo que solo CloudFront puede leer el *bucket*.

!!! warning "No abras el *bucket* «para la demo»"
    Hacer público el *bucket* para que una foto se vea durante una prueba o una presentación es un error, aunque sea de forma temporal. Cualquier persona que conozca la dirección puede descargar todos sus objetos, y los programas que rastrean internet en busca de *buckets* abiertos pueden copiarlos o indexarlos en buscadores. Este fallo es responsabilidad tuya y no de AWS, como se explica en el apartado [Cuándo NO echar la culpa a AWS](../02-seguridad-iam/tema2.md#cuando-no-echar-la-culpa-a-aws) del Tema 2.

##### Punto de enlace de VPC

Una EC2 de una subred privada que quiere hablar con S3 sale, si no configuras nada más, por el NAT Gateway hacia internet, aunque S3 esté en la misma región. Esto tiene un coste, porque el NAT Gateway cobra por cada gigabyte que procesa. El **[punto de enlace de VPC](../03-redes-entrega-contenido/tema3.md#vpc-endpoint)** (*VPC endpoint*) de tipo *gateway* para S3 lo evita: añade una ruta en la tabla de rutas de la subred y el tráfico hacia S3 viaja por la red de AWS, sin pasar por internet ni por el NAT. En Foundations basta con que reconozcas el concepto, que ya apareció en el Tema 3.

<figure markdown="span">
![EC2 en una subred privada que llega a S3 por un punto de enlace de VPC de tipo gateway, frente al camino por el NAT Gateway e internet](img/diagramas/s3-endpoint-vpc.svg){ width="800" }
<figcaption>Con un punto de enlace de tipo <em>gateway</em>, el tráfico hacia S3 no sale de la red de AWS.</figcaption>
</figure>

**Ejemplo del proyecto DAW.** El proyecto usa dos *buckets* privados, uno para las fotos que suben los usuarios y otro para los ficheros del *front-end*, y en cada uno se aplica una medida con un objetivo concreto:

| *Bucket* | Medida | Para qué |
| --- | --- | --- |
| Fotos | Block Public Access activado | Nadie puede leer ni listar las fotos desde fuera de la cuenta. |
| Fotos | Versionado activado | Una foto borrada o sobrescrita por error se puede recuperar. |
| Fotos | Regla de ciclo de vida que elimina las versiones no actuales a los 30 días | El versionado no acumula coste indefinidamente. |
| *Front-end* | Privado y servido por CloudFront | Los usuarios reciben la web por HTTPS y solo CloudFront puede leer el *bucket*. |

La API es el único componente que accede al *bucket* de fotos, y lo hace así:

1. Para **subir** una foto, usa los permisos de su rol de IAM, de modo que no hay claves de acceso escritas en el código.
2. Para **mostrarla**, genera una URL prefirmada y se la entrega al navegador.
3. El navegador **descarga** la foto directamente de S3 con esa URL, hasta que caduca.

!!! warning "Errores frecuentes"
    - Abrir el *bucket* a todo internet para la demo, en lugar de servir la foto con una URL prefirmada o con CloudFront.
    - Montar S3 como si fuera el directorio de datos de MySQL o esperar de él los bloqueos de fichero de un disco.
    - Tratar Glacier como un almacenamiento barato con acceso inmediato: recuperar un objeto archivado cuesta más y puede tardar horas.
    - Activar el versionado sin ninguna regla de ciclo de vida, de modo que las versiones antiguas se acumulan y se facturan.

### Amazon EBS

**[Amazon EBS](#ebs)** es el almacenamiento de bloques de EC2. Un **[volumen EBS](#volumen-ebs)** es un disco virtual que se adjunta a una instancia y que el SO ve como un dispositivo más, igual que un disco SATA o NVMe en un servidor físico: puedes darle formato, montarlo y crear en él carpetas y ficheros. Como viste en el [Tema 4](../04-computo-serverless/tema4.md#disco-ebs-frente-a-instance-store), el disco raíz de cada EC2 es un volumen EBS, y en él se guardan el sistema operativo, cuyas actualizaciones de seguridad instalas tú, el entorno de ejecución (por ejemplo, Node.js o PHP) y el código de la aplicación.

#### Características de un volumen

| Característica | Qué significa en la práctica |
| --- | --- |
| Vive en **una sola AZ** | AWS lo replica dentro de esa AZ frente al fallo de un componente, y la instancia tiene que estar en la **misma AZ**: un volumen de `us-east-1b` no se puede adjuntar a una instancia de `us-east-1a`. |
| Se adjunta a **una instancia** a la vez | La opción *Multi-Attach* de algunos tipos queda fuera de este módulo. |
| Se puede **ampliar**, pero no reducir | La ampliación se hace sin detener la instancia. |
| Se puede **cifrar** | El cifrado se elige al crear el volumen. |
| Se paga por los **GB aprovisionados** | Se factura mientras el volumen exista, aunque nadie lo monte; un volumen suelto tras terminar una instancia sigue costando. |
| ***DeleteOnTermination*** | Detener la instancia conserva el volumen; terminarla lo borra solo si esta opción está activada, como ocurre por defecto con el volumen raíz. |

#### Tipos de volumen

Los volúmenes se dividen en dos grupos. Los respaldados por SSD (*Solid State Drive*, unidad de estado sólido) están pensados para un gran número de lecturas y escrituras aleatorias, que se miden en [IOPS](#iops) (*Input/Output Operations Per Second*, operaciones de entrada/salida por segundo). Los respaldados por HDD (*Hard Disk Drive*, disco duro) ofrecen un alto rendimiento en lecturas y escrituras secuenciales a menor precio.

| Tipo | Disco | Pensado para | ¿Sirve de disco de arranque? |
| --- | --- | --- | --- |
| **[gp3](#gp3)** | SSD | Propósito general; es el tipo por defecto en los labs y el adecuado para la mayoría de cargas. | Sí |
| **[io2](#io2)** | SSD | IOPS aprovisionadas para bases de datos exigentes. | Sí |
| **st1** | HDD | Rendimiento secuencial, por ejemplo registros de gran tamaño. | No |
| **sc1** | HDD | Datos fríos al menor coste. | No |

<figure markdown="span">
![Tipos de volumen EBS: SSD de propósito general y con IOPS aprovisionadas; HDD optimizado para rendimiento y HDD para datos fríos](img/salvador/s3_2.jpg){ width="720" }
<figcaption>Tipos de volumen EBS: SSD (gp3, io2) para el disco del sistema y las bases de datos; HDD (st1, sc1) para datos secuenciales o fríos.</figcaption>
</figure>

#### Instantáneas

La **[instantánea](#instantanea)** (*snapshot*) es una copia del volumen en un momento concreto. Tiene tres propiedades que conviene distinguir:

1. **Se guarda en S3**, de forma gestionada por AWS, aunque no la veas en tus *buckets*.
2. **No depende de la AZ del volumen**: a partir de ella puedes crear un volumen nuevo en cualquier AZ de la región, o copiarla a otra región.
3. **Es incremental**: la primera copia todo el volumen y las siguientes, solo los bloques que han cambiado, lo que reduce el coste de guardar varias.

!!! note "Una instantánea no es un plan de copias de seguridad"
    Si MySQL estaba a mitad de una escritura cuando hiciste la instantánea, la copia refleja ese estado a medias. Por eso, antes de una instantánea importante, conviene detener la escritura o la instancia. Para programar y centralizar las copias de varios servicios existe **[AWS Backup](#aws-backup)**, que verás junto con el movimiento de datos.

#### EBS frente a instance store

El **[instance store](#instance-store)** es un disco local del servidor físico donde corre la instancia, y solo lo ofrecen algunos tipos. Las diferencias con EBS deciden para qué sirve cada uno:

| | Volumen EBS | *Instance store* |
| --- | --- | --- |
| Dónde está | En la red de la AZ | En el servidor físico de la instancia |
| Latencia | Baja | La más baja, porque no viaja por la red |
| Al detener, hibernar o terminar la instancia | Se conserva (salvo *DeleteOnTermination* al terminar) | Se pierde, igual que si falla ese hardware |
| Uso adecuado | Disco del sistema y datos que deben persistir | Cachés y datos temporales que se pueden regenerar |

**Ejemplo del proyecto DAW.** Cada dato del proyecto se guarda donde no se pierde nada que no se pueda reconstruir:

| Dato | Dónde se guarda | Por qué |
| --- | --- | --- |
| SO, Node.js y código de la API | Disco raíz EBS de la EC2 | Se puede volver a desplegar en cualquier momento. |
| Fotos de los usuarios | S3 | No dependen de la instancia y las sirve la API con URL prefirmadas. |
| Datos de la aplicación | La base de datos del [Tema 6](../06-bases-de-datos/tema6.md) | Necesitan consultas y transacciones. |
| Registros de gran tamaño de esa máquina | Un volumen gp3 extra en la misma AZ, con instantáneas periódicas | Son propios de la instancia y conviene poder recuperarlos. |

| Examen CLF | Clase DAW / empresa |
| --- | --- |
| Un volumen EBS vive en una AZ y se adjunta a una instancia de esa misma AZ. | En el lab creas el volumen en la AZ de la EC2 que vas a usar. |
| La instantánea es una copia del volumen, no un plan completo de copias de la aplicación. | Haz la instantánea con la aplicación en un estado coherente o asume el riesgo de datos a medias. |
| El *instance store* es efímero. | No uses el *instance store* como única copia de un entregable o de un volcado. |

!!! warning "Errores frecuentes"
    - Crear el volumen en una AZ distinta de la de la instancia y no poder adjuntarlo.
    - Dejar volúmenes e instantáneas sueltos al terminar el lab, que siguen facturando aunque nadie los use.
    - Guardar en el *instance store* la única copia de un dato que no se puede regenerar.

### EFS, FSx y movimiento de datos

#### Amazon EFS

**[Amazon EFS](#efs)** es el almacenamiento de archivos gestionado de AWS: un sistema de ficheros en red que las instancias Linux montan con el protocolo **[NFS](#nfs)** (*Network File System*, sistema de ficheros en red), igual que montarías una carpeta compartida de un servidor de la red local. Sus dos rasgos principales son estos:

1. **Es compartido**: varias instancias pueden montar el mismo sistema de ficheros a la vez, incluso desde AZ distintas de la región, y todas ven los mismos ficheros.
2. **Es elástico**: crece y decrece según lo que guardas, sin reservar un tamaño fijo, y pagas por los gigabytes que usas.

EFS encaja cuando la aplicación requiere una carpeta compartida con rutas y permisos de tipo Unix (POSIX), por ejemplo un CMS que escribe en su carpeta `uploads/` y que no puedes adaptar a S3. En cambio, no sustituye a S3 para servir objetos por HTTP a escala web, con CDN, URL y políticas de *bucket*.

!!! note "Puerto de NFS"
    Como cualquier otro recurso de la VPC, el sistema de ficheros tiene su *security group*, que debe permitir el puerto de NFS (2049) desde el de las instancias.

Al igual que S3, EFS tiene clases de almacenamiento, de modo que los ficheros que nadie abre pueden pasar a una clase de acceso poco frecuente o de archivo, más barata de guardar y más cara de leer. La idea es la misma que viste con S3: cuanto menos se lee un dato, más barato conviene guardarlo.

<figure markdown="span">
![Tabla de precios de EFS: almacenamiento estándar, acceso poco frecuente y archivo por GB al mes, y cargos por lectura y escritura](img/salvador/s3_9.png){ width="800" }
<figcaption>Clases de EFS con precios orientativos por GB al mes; consulta los actuales en la página de precios de AWS.</figcaption>
</figure>

#### Amazon FSx

**[Amazon FSx](#fsx)** agrupa sistemas de ficheros gestionados para cuando EFS no encaja, porque la carga necesita otro protocolo o un software concreto:

| Variante | Para qué sirve |
| --- | --- |
| FSx for Windows File Server | Carpetas compartidas de Windows con el protocolo **[SMB](#smb)** (*Server Message Block*) e integración con Active Directory. |
| FSx for Lustre | Alto rendimiento para cálculo intensivo. |
| FSx for NetApp ONTAP y FSx for OpenZFS | Los sistemas de ficheros de esos fabricantes, gestionados por AWS. |

En el CLF basta con reconocer el caso: «necesito un servidor de ficheros Windows en AWS» lleva a FSx, no a un EBS compartido configurado manualmente.

#### Migración y entornos híbridos

Hasta ahora has visto dónde guardar los datos de una aplicación nueva. Sin embargo, una empresa que migra a AWS ya tiene sus datos, que pueden sumar decenas de terabytes, en su propio centro de proceso de datos (CPD), y necesita moverlos o mantenerlos conectados. Para esos escenarios, que forman parte del temario del CLF-C02, AWS ofrece estos servicios:

| Servicio | Qué hace | Cuándo encaja |
| --- | --- | --- |
| **[Storage Gateway](#storage-gateway)** | Una máquina virtual instalada en el CPD presenta a los servidores locales una carpeta, un disco o una cinta virtual, mientras guarda los datos en AWS. | La empresa sigue trabajando en sus instalaciones (*on-premises*), pero quiere llevar a la nube sus copias o sus ficheros. |
| **[DataSync](#datasync)** | Automatiza y acelera la copia de datos por la red entre los almacenes locales y AWS (S3, EFS o FSx). | Migraciones o sincronizaciones periódicas. |
| **[Snow Family](#snow-family)** | Dispositivos físicos que AWS envía a la empresa, que esta llena en su CPD y devuelve por mensajería. | Hay tantos datos que transferirlos por la red, incluso por una VPN (*Virtual Private Network*, red privada virtual), tardaría semanas. |
| **[AWS Backup](#aws-backup)** | Centraliza y programa las copias de seguridad de varios servicios (EBS, EFS, RDS…) con políticas de retención. | Sustituir las instantáneas manuales por copias programadas. |

AWS ha ido limitando los dispositivos de la Snow Family en favor de la transferencia por red, pero el concepto sigue apareciendo en el examen.

**Ejemplo del proyecto DAW.** En un proyecto de DAW sobre Linux y Node.js, S3 y EBS cubren las necesidades de almacenamiento, y EFS solo se añade si una aplicación heredada exige una carpeta compartida. FSx, Storage Gateway o la Snow Family aparecen cuando el cliente mantiene un entorno Windows o un CPD propio, como ocurre en empresas en las que puedes hacer la formación en empresa.

!!! warning "Errores frecuentes"
    - Usar EFS para servir las fotos de una web a los usuarios de internet, cuando S3 con CloudFront ofrece caché en ubicaciones perimetrales y un coste menor.
    - Olvidar abrir el puerto de NFS en el *security group* del EFS y no poder montarlo desde las instancias.
    - Elegir la Snow Family para unas decenas de gigabytes que se transfieren por la red en minutos.

### Relación con otros temas

El almacenamiento se cruza con casi todo el módulo:

| Tema | Relación con el almacenamiento |
| --- | --- |
| [Tema 2](../02-seguridad-iam/tema2.md): IAM | Decide quién puede hacer `s3:GetObject` o adjuntar un volumen. |
| [Tema 3](../03-redes-entrega-contenido/tema3.md): redes y CloudFront | S3 y CloudFront sirven el *front-end* y los ficheros estáticos. |
| [Tema 4](../04-computo-serverless/tema4.md): cómputo | EBS nace con cada EC2 y comparte su AZ. |
| [Tema 6](../06-bases-de-datos/tema6.md): bases de datos | No se sustituyen por un *bucket*, porque S3 guarda objetos completos y no transacciones SQL, aunque las bases de datos gestionadas usan EBS y S3 por debajo para sus discos y sus copias. |

### El lab del Módulo 7: Ejercicio de laboratorio 4 — Trabajo con EBS

En tu clase de *Cloud Foundations*, el lab del **Módulo 7** se llama **Ejercicio de laboratorio 4 — Trabajo con EBS**, y trabajas en la **región que indique el lab**. El hilo es de **bloque**, no de S3: creas un volumen, lo adjuntas a una EC2, le das formato, lo montas y, por último, creas una **instantánea** y restauras a partir de ella.

<figure markdown="span">
![Pasos del lab de EBS: crear el volumen en la AZ de la instancia, adjuntarlo, darle formato, montarlo y crear y restaurar una instantánea](img/diagramas/ebs-lab-flujo.svg){ width="800" }
<figcaption>Los cuatro primeros pasos ocurren dentro de una AZ; la instantánea, en cambio, se puede restaurar en cualquier AZ de la región.</figcaption>
</figure>

Debajo de cada paso tienes el fragmento correspondiente de [AWS Storage EBS](https://www.youtube.com/watch?v=PoHK1iBaVHI), una clase grabada de Profe Santos Cloud (YouTube). Es de 2021, así que la consola tiene otro aspecto y usa volúmenes gp2 en lugar de gp3, pero los pasos son los mismos. Cada reproductor empieza y se detiene en el minuto del paso.

**Paso 1. Crea el volumen** en la **misma AZ** que la instancia; si eliges otra, el adjunto falla, porque el volumen EBS no cruza zonas. Para saber cuál es, consulta la columna *Availability Zone* de la instancia en la consola de EC2. Elige el tipo gp3, salvo que el enunciado indique otro, y el tamaño que fije el enunciado.

<figure markdown="span">
![Formulario de creación de un volumen EBS: tipo gp3, tamaño, IOPS, rendimiento, AZ, instantánea de origen, cifrado y etiqueta](img/salvador/s3_3.png){ width="720" }
<figcaption>Crear un volumen gp3: tipo, tamaño en GiB, IOPS, rendimiento y AZ, que debe coincidir con la de la instancia.</figcaption>
</figure>

<iframe src="https://www.youtube-nocookie.com/embed/PoHK1iBaVHI?start=2940&end=3660" title="Paso 1, crear el volumen — AWS Storage EBS, Profe Santos Cloud" style="width:100%;max-width:640px;aspect-ratio:16/9;border:0;display:block;margin:0.6em auto 1.2em" allow="accelerometer;clipboard-write;encrypted-media;gyroscope;picture-in-picture" allowfullscreen loading="lazy"></iframe>

**Paso 2. Adjunta** (*attach*) el volumen a la instancia. AWS conecta el dispositivo, pero el sistema operativo aún no tiene en él un sistema de ficheros que pueda usar.

<iframe src="https://www.youtube-nocookie.com/embed/PoHK1iBaVHI?start=3660&end=3780" title="Paso 2, adjuntar el volumen — AWS Storage EBS, Profe Santos Cloud" style="width:100%;max-width:640px;aspect-ratio:16/9;border:0;display:block;margin:0.6em auto 1.2em" allow="accelerometer;clipboard-write;encrypted-media;gyroscope;picture-in-picture" allowfullscreen loading="lazy"></iframe>

**Paso 3. Da formato** al volumen, es decir, crea en él el sistema de ficheros, y **móntalo** en una ruta del SO. Sin formato, el SO no puede guardar ficheros en el volumen; sin montaje, el dispositivo existe, pero no se usa en ninguna ruta. Crea un fichero de prueba para comprobar que el disco extra funciona aparte del disco raíz.

<iframe src="https://www.youtube-nocookie.com/embed/PoHK1iBaVHI?start=4770&end=5120" title="Paso 3, formato y montaje — AWS Storage EBS, Profe Santos Cloud" style="width:100%;max-width:640px;aspect-ratio:16/9;border:0;display:block;margin:0.6em auto 1.2em" allow="accelerometer;clipboard-write;encrypted-media;gyroscope;picture-in-picture" allowfullscreen loading="lazy"></iframe>

**Paso 4. Haz el montaje permanente.** Un montaje hecho a mano se pierde al reiniciar la instancia; para que el volumen se monte solo en cada arranque, se añade una línea al fichero `/etc/fstab`.

<iframe src="https://www.youtube-nocookie.com/embed/PoHK1iBaVHI?start=5120&end=5370" title="Paso 4, montaje permanente con fstab — AWS Storage EBS, Profe Santos Cloud" style="width:100%;max-width:640px;aspect-ratio:16/9;border:0;display:block;margin:0.6em auto 1.2em" allow="accelerometer;clipboard-write;encrypted-media;gyroscope;picture-in-picture" allowfullscreen loading="lazy"></iframe>

**Paso 5. Crea una instantánea** del volumen y **restaura** a partir de ella. La instantánea no se aplica sobre el volumen original, sino que a partir de ella se crea un volumen nuevo, que adjuntas y montas para comprobar que contiene los ficheros.

<iframe src="https://www.youtube-nocookie.com/embed/PoHK1iBaVHI?start=6440&end=6930" title="Paso 5, instantánea y volumen nuevo — AWS Storage EBS, Profe Santos Cloud" style="width:100%;max-width:640px;aspect-ratio:16/9;border:0;display:block;margin:0.6em auto 1.2em" allow="accelerometer;clipboard-write;encrypted-media;gyroscope;picture-in-picture" allowfullscreen loading="lazy"></iframe>

La instantánea sirve para recuperar un punto en el tiempo si borras datos o para clonar el volumen. No sustituye un plan de copias de seguridad completo de la aplicación, pero en Foundations es la pieza que debes saber explicar.

Respecto al diseño del proyecto de DAW (fotos en S3, disco de la máquina virtual en EBS y carpeta compartida en EFS), este lab practica de verdad EBS: AZ, formato, montaje e instantánea. Ahora bien, **no** sustituye el diseño de las subidas en S3, así que en el `.md` de **PR501** deja claro qué estilo de almacenamiento has practicado y por qué el volumen no es el sitio donde guardar las fotos de los usuarios si mañana hay dos instancias.

---

## Bloque Ampliación Practitioner (CLF-C02)

El examen premia elegir el **estilo** de almacenamiento (objeto, bloque o archivo) según cómo accede la aplicación, y no olvidar la **salida de datos** al estimar la factura. Para elegir el servicio, fíjate en lo que describe el enunciado:

| Si el enunciado describe… | La respuesta es… |
| --- | --- |
| Compartir ficheros entre varias instancias Linux | EFS |
| Carpetas compartidas de Windows | FSx for Windows File Server |
| El disco de una instancia o una base de datos instalada en ella | EBS |
| Ficheros de usuario, copias o un *front-end* estático | S3 |
| Datos que se leen una o dos veces al año y deben guardarse durante años | Una clase de Glacier, a la que se llega con una regla de ciclo de vida |
| Una migración masiva o un entorno híbrido | Storage Gateway, DataSync o la Snow Family |

Ten en cuenta que Glacier es un conjunto de clases de archivo de S3, no un disco del sistema operativo, y que su coste de recuperación es parte de la respuesta. Del mismo modo, Storage Gateway, DataSync y la Snow Family no son la respuesta cuando solo hay que subir una foto desde la API.

!!! tip "Para el CLF"
    S3 no sustituye al EBS del sistema operativo, y EFS no es lo mismo que el volumen de una sola máquina virtual. Si sirves un volumen alto de tráfico desde un *bucket* sin CDN, el coste que más crece es la salida de datos. Tienes ampliación y **autocheck de certificación** en [Certificación § Tema 5](../99-certificacion/certificacion.md#tema-5).

---

## Videotutorial

**Principal (Foundations).** [ATTA AWS Academy 02 S3](https://www.youtube.com/watch?v=OkGNAHtVCq8) (~12 min).

<iframe src="https://www.youtube.com/embed/OkGNAHtVCq8" title="ATTA AWS Academy 02 S3 — Profe Santos Cloud" style="width:100%;max-width:840px;aspect-ratio:16/9;border:0;display:block;margin:0.8em auto" allow="accelerometer;clipboard-write;encrypted-media;gyroscope;picture-in-picture" allowfullscreen loading="lazy"></iframe>

Vídeo: Profe Santos Cloud (YouTube). Muestra cómo se crea un *bucket*, se suben los ficheros de una web y se publica en tres pasos: activar el alojamiento de sitios web estáticos, desbloquear el acceso público y añadir una política de *bucket* que permite leer los objetos. Ten en cuenta que abrir el *bucket* solo es aceptable para practicar, como se explica en el apartado [Web estática en S3](#web-estatica-en-s3).

**Para el lab de EBS.** Los fragmentos de la clase grabada [AWS Storage EBS](https://www.youtube.com/watch?v=PoHK1iBaVHI) (Profe Santos Cloud) están debajo de cada paso, en el apartado [El lab del Módulo 7](#el-lab-del-modulo-7-ejercicio-de-laboratorio-4-trabajo-con-ebs).

**Extra (opcional).** [S3 Static Web](https://www.youtube.com/watch?v=GMsD5XIfRLc) (~8 min), que muestra el alojamiento estático mínimo. Vídeo: Profe Santos Cloud (YouTube).

**Extra.** [S3 WebEstatica](https://www.youtube.com/watch?v=HTmkUgp3XdY) (~20 min). Vídeo: Salva Serrano Pérez (YouTube). Además de publicar la web estática, activa el versionado, crea reglas de ciclo de vida para las versiones antiguas y configura la réplica del *bucket* en otra región.

<iframe src="https://www.youtube.com/embed/HTmkUgp3XdY" title="S3 WebEstatica — Salva Serrano Pérez" style="width:100%;max-width:840px;aspect-ratio:16/9;border:0;display:block;margin:0.8em auto" allow="accelerometer;clipboard-write;encrypted-media;gyroscope;picture-in-picture" allowfullscreen loading="lazy"></iframe>

---

## Actividad / práctica

### PR501 — Objetos y bloques

* :simple-neutralinojs: **PR501**. (RA4 // a, c // **PR 0–10**). Completas el lab Academy del Módulo 7 (**Ejercicio de laboratorio 4 — Trabajo con EBS**) y explicas en el `.md` la diferencia entre el almacenamiento de **bloques**, que es lo que has montado, y el de **objetos**, que es donde irían las fotos de la API en un buen diseño.

  **Tareas:** crea el volumen en la misma AZ que la instancia, adjúntalo, dale formato y móntalo; después crea y restaura una instantánea según el enunciado. En el desarrollo, explica la diferencia entre objeto y bloque y por qué las fotos de los usuarios no deberían vivir solo en ese volumen si mañana hay dos EC2. Al terminar, elimina los recursos del lab.

  **Vídeo de apoyo:** cada paso del lab tiene su fragmento de vídeo en el apartado [El lab del Módulo 7](#el-lab-del-modulo-7-ejercicio-de-laboratorio-4-trabajo-con-ebs).

  **Entrega:** según [Cómo entregar las prácticas](../index.md#entrega), un fichero `PR501.md` (o un ZIP con `img/` si hay capturas).

  Guía de apoyo (no sustituye el enunciado): [Soluciones · PR501](../90-soluciones/pr/PR501.md).

| Criterio | Descripción | Puntos |
| --- | --- | --- |
| Lab EBS | Volumen, attach, formato/montaje, instantánea | 0–4 |
| Concepto (objeto/bloque) | Explicación coherente en el `.md` | 0–3 |
| Limpieza | Recursos de lab eliminados | 0–2 |
| Claridad | Capturas con leyenda / `.md` ordenado | 0–1 |
| **Total** | | **/10** |

---

## Autocheck del tema

Comprueba lo que has aprendido sobre almacenamiento en este tema. Para el CLF-C02 tienes más preguntas en [Certificación § Tema 5](../99-certificacion/certificacion.md#tema-5).

1. El disco del sistema operativo de una EC2 es…  
   a) S3 Standard · b) **EBS** · c) Glacier Deep Archive
2. **V/F.** EFS puede montarse a la vez en varias EC2 de la misma región.
3. Una foto que casi nadie abre en un año, ¿va mejor en una clase **caliente** o en una clase **fría o de archivo**?
4. **V/F.** Una instantánea de EBS solo existe en la AZ del volumen y no sirve para crear un volumen en otra AZ de la región.
5. Empareja **S3**, **EBS** y **salida de datos** con: (a) objetos por API o HTTP · (b) volumen de bloque · (c) tráfico de salida que se factura.

<details markdown="1">
<summary>Soluciones</summary>

1. **b**, un volumen EBS.

2. **Verdadero**: varias instancias, incluso en AZ distintas, pueden montar el mismo sistema de ficheros EFS.

3. En una clase **fría o de archivo**, como Standard-IA o Glacier, que es más barata de guardar; lo importante es la idea, no el precio exacto.

4. **Falso**: la instantánea se guarda en la región, no en la AZ, y permite crear un volumen nuevo en cualquier AZ de esa región.

5. **S3** encaja con (a), objetos por API o HTTP; **EBS**, con (b), el volumen de bloque; y la **salida de datos**, con (c), el tráfico de salida que se factura.

</details>

---


## Glosario

**almacenamiento de objetos**{: #almacenamiento-de-objetos}
Modelo en el que los ficheros se guardan como objetos completos (datos y metadatos) a los que se accede por API o HTTP, no como bloques de un disco montado. En AWS, el servicio principal es S3.

**almacenamiento de bloques**{: #almacenamiento-de-bloques}
Modelo en el que el almacenamiento se presenta como un volumen que el sistema operativo monta como un disco. En EC2, el servicio es EBS.

**almacenamiento de archivos**{: #almacenamiento-de-archivos}
Sistema de ficheros en red (NFS o SMB) que pueden montar una o varias instancias a la vez. En AWS se ofrece con EFS o con FSx, según el caso.

**S3**{: #s3}
*Simple Storage Service* (servicio simple de almacenamiento): almacenamiento de objetos al que se accede por API o HTTP. Encaja con ficheros de usuario, copias de seguridad y front estático, pero no sustituye al disco del sistema de una máquina virtual.

**bucket**{: #bucket}
Cubo o contenedor de objetos en S3. Se crea en una región y su nombre es único en todo AWS.

**objeto**{: #objeto}
Unidad que se guarda en S3, formada por los datos y sus metadatos e identificada por una clave dentro del *bucket*.

**clave S3**{: #clave-s3}
*Key*: identificador del objeto dentro del *bucket*, con forma de ruta lógica, por ejemplo `uploads/user-42/foto.jpg`.

**durabilidad**{: #durabilidad}
Probabilidad de que un objeto guardado no se pierda. S3 está diseñado para once nueves (99,999999999 %); no debe confundirse con la disponibilidad, que es poder leerlo en un momento dado.

**clase de almacenamiento**{: #clase-de-almacenamiento}
Nivel de S3 que equilibra la frecuencia de acceso, el coste de guardar y el coste o el tiempo de recuperar: Standard, Standard-IA, One Zone-IA, Intelligent-Tiering y Glacier, entre otras.

**S3 Standard**{: #s3-standard}
Clase de acceso frecuente y la que se usa por defecto, adecuada para los objetos que la aplicación lee a diario.

**S3 Standard-IA**{: #s3-standard-ia}
*Infrequent Access* (acceso poco frecuente): clase más barata para datos que se leen menos de una vez al mes, que cobra cada recuperación.

**S3 One Zone-IA**{: #s3-one-zone-ia}
Clase de acceso poco frecuente que guarda los datos en una sola AZ; es más barata, pero solo conviene para datos que se pueden regenerar.

**S3 Intelligent-Tiering**{: #s3-intelligent-tiering}
Clase que mueve automáticamente los objetos entre capas según su patrón de acceso, sin que tengas que decidir cada cambio.

**Glacier**{: #glacier}
Conjunto de clases de archivo de S3 (Instant Retrieval, Flexible Retrieval y Deep Archive) para conservar datos durante años; cuanto más barata es la clase, más tarda o más cuesta recuperar.

**ciclo de vida**{: #ciclo-de-vida}
*Lifecycle*: reglas que, pasado un tiempo, cambian los objetos y sus versiones de clase o los eliminan.

**versionado**{: #versionado}
Función de S3 que conserva las versiones anteriores de un objeto cuando se sobrescribe o se borra; los borrados se registran con marcadores de borrado.

**URL prefirmada**{: #url-prefirmada}
*Presigned URL*: enlace temporal y firmado que permite leer o escribir un objeto privado sin abrir el *bucket* al público.

**punto de enlace web**{: #punto-de-enlace-web}
*Website endpoint*: URL pública que S3 asigna a un *bucket* con el alojamiento de sitios web estáticos activado, formada con el nombre del *bucket* y la región, por ejemplo `http://fotos-daw.s3-website-us-east-1.amazonaws.com`. Solo sirve HTTP y exige que el *bucket* permita la lectura pública.

**política de bucket**{: #politica-de-bucket}
Documento JSON asociado al *bucket* que permite o deniega acciones sobre él; AWS lo evalúa junto con las políticas de IAM.

**Block Public Access**{: #block-public-access}
Conjunto de controles que impiden el acceso público a un *bucket* o a toda la cuenta; con ellos activos, la URL pública de un objeto devuelve un error 403.

**EBS**{: #ebs}
*Elastic Block Store* (almacenamiento de bloques elástico): volúmenes de bloque para instancias EC2, que se montan en el sistema operativo y viven en una sola AZ.

**volumen EBS**{: #volumen-ebs}
Disco de bloque concreto, con su tamaño, su tipo y su AZ, que se adjunta a una instancia.

**gp3**{: #gp3}
Tipo de volumen EBS en SSD de propósito general, el tipo por defecto en los labs y el adecuado para la mayoría de cargas.

**io2**{: #io2}
Tipo de volumen EBS en SSD con IOPS aprovisionadas, pensado para cargas de disco exigentes como las bases de datos.

**IOPS**{: #iops}
*Input/Output Operations Per Second* (operaciones de entrada/salida por segundo): medida del rendimiento de un disco.

**instantánea**{: #instantanea}
*Snapshot*: copia incremental de un volumen EBS en un momento concreto, guardada en la región, a partir de la cual se restauran o se crean volúmenes nuevos.

**instance store**{: #instance-store}
Disco local del servidor físico donde corre la instancia; es rápido, pero efímero, porque sus datos se pierden al detener, hibernar o terminar la instancia.

**EFS**{: #efs}
*Elastic File System* (sistema de ficheros elástico): sistema de ficheros NFS gestionado que pueden montar a la vez varias instancias de la región.

**NFS**{: #nfs}
*Network File System* (sistema de ficheros en red): protocolo con el que las instancias Linux montan EFS.

**FSx**{: #fsx}
Familia de sistemas de ficheros gestionados (Windows File Server, Lustre, NetApp ONTAP y OpenZFS) para cargas que EFS no cubre.

**SMB**{: #smb}
*Server Message Block*: protocolo de carpetas compartidas propio de los entornos Windows, que se usa con FSx for Windows File Server.

**AWS Backup**{: #aws-backup}
Servicio que centraliza y programa las copias de seguridad de varios servicios de AWS, como EBS, EFS o RDS, con políticas de retención.

**Storage Gateway**{: #storage-gateway}
Servicio híbrido que presenta almacenamiento de AWS (ficheros, volúmenes o cintas virtuales) a los servidores de las instalaciones propias de la empresa (*on-premises*).

**Snow Family**{: #snow-family}
Dispositivos físicos de AWS para transferir grandes volúmenes de datos por envío, cuando la red no basta.

**DataSync**{: #datasync}
Servicio que automatiza y acelera la copia de datos por la red entre los almacenes locales y AWS.
