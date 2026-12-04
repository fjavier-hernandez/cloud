---
title: Preparación para la final del 17 de diciembre
description: Guía de estudio para la final presencial del AWS GameDay 2026 en el CIPFP Mislata.
status: new
---

# Preparación para la final del 17 de diciembre

Para la clasificación virtual del 26 de noviembre ya tienes la [guía de aquel día](gameday-2026.md). Ahí están los diez primeros minutos, el reparto de roles, la tabla «si te piden esto» y las reglas de oro. Esta página recoge lo que vimos aquella mañana y lo que anuncia la organización para la final presencial del 17 de diciembre, en el CIPFP Mislata, de 9:00 a 14:30 (Europa/Madrid). Está pensada para que la puedas seguir en los días que quedan, entendiendo cada servicio antes de ponerte a pulsar.

Si quieres algo más corto para estudiar o, si la organización lo permite, llevar en papel, usa la [chuleta](chuleta.md). También puedes descargarla en [PDF de dos caras](chuleta-aws-gameday-2026.pdf). Las bases no dicen si se pueden llevar apuntes a la sala, así que conviene confirmarlo; mientras tanto, el equipo tiene que saber hacer las tareas, no depender solo del papel.

La final no es la misma cuenta ni el mismo tablero de noviembre. Se reutiliza la forma de trabajar, no los nombres de los recursos ni los identificadores de aquella mañana. La región de la final no está publicada: el 17, lo primero que harás será mirar la barra de la consola, como ya se explica en la guía.

## Qué se juega el 17

El campeonato es el Campeonato Nacional AWS GameDay 2026, organizado por el CIPFP Mislata con Amazon Web Services (AWS). Según las [bases](https://gameday2026.org/bases) y la página de [fases](https://gameday2026.org/fases), la final es una edición nueva y avanzada, con un escenario al estilo de una situación real de negocio, retos más complejos y puntuación en tiempo real. La organización pone dos ordenadores por equipo, conexión a Internet y cuentas oficiales de AWS de la jornada. No hace falta llevar equipo propio ni usar cuentas personales. Habrá expertos de AWS y un canal de soporte en tiempo real para incidencias de acceso. El contacto de la organización es `d.montalvafurio@edu.gva.es`. La hora exacta de llegada, antes de las 9:00, no está publicada; conviene confirmarla.

Un GameDay se resuelve por retos dentro de una cuenta ya preparada. No hay un manual paso a paso: hay que explorar, experimentar y entregar exactamente lo que pregunta el reto. En el formato habitual, abrir una pista resta parte de la puntuación. Arreglar lo que no se pide gasta reloj y puede romper lo que otro reto ya daba por bueno. Los diez primeros minutos sirven para entrar, comprobar la región, leer todos los retos y repartir el trabajo en los dos ordenadores antes de modificar nada. Ese arranque está detallado en la [guía de la clasificación](gameday-2026.md#los-diez-primeros-minutos); el 17 cambia la cuenta, no la forma de empezar.

Según el apartado 4 de las bases, la puntuación se basa en los retos completados correctamente, según las métricas del sistema y la dificultad; en un bonus por rapidez; en la eficiencia de la solución (uso adecuado de servicios, seguridad, costes, arquitectura y buenas prácticas); en el trabajo en equipo y la estrategia, que se observa durante la jornada final; y en las penalizaciones por errores o mal funcionamiento. El *leaderboard* es en tiempo real. Los jueces pueden aplicar bonificaciones o penalizaciones, y los desempates miran el tiempo total, la completitud y la calidad. Se premia a los tres primeros equipos; el detalle de los premios está por anunciar. Hay certificados de participación para todos.

El apartado 8 de las bases es claro y conviene ensayarlo ya. Se espera un comportamiento respetuoso y colaborativo. No se permite el uso de herramientas externas ni la comunicación entre equipos. Queda restringido el uso de recursos externos, incluido cualquier asistente o inteligencia artificial (IA). Además de las herramientas de detección, se podrá exigir a cualquiera una explicación de la prueba para darla por válida. Una infracción puede descalificar al equipo.

## Cómo organizar los días que quedan

Hoy es el 4 de diciembre y la final es el 17. No hace falta montar un laboratorio largo cada tarde. Lo útil es un orden de estudio que puedas seguir a solas, porque el 17 no podrás preguntar a un asistente. Empieza por lo que ya te bloqueó el 26 de noviembre y, si te queda tiempo, sigue con lo que la organización pone por delante para la final.

En la primera pasada, dedica un rato a Amazon Simple Storage Service (S3) y a CloudShell: políticas del cubo, versionado, la idea de Object Lock y los fallos que aparecen al copiar órdenes. En una segunda pasada, revisa la red: grupos de seguridad, el balanceador de aplicación y el esquema de AWS PrivateLink cuando dos VPC (*Amazon Virtual Private Cloud*, nube privada virtual) comparten el mismo rango CIDR (*Classless Inter-Domain Routing*). Aunque el laboratorio no te deje montar el servicio completo, sí puedes entender el dibujo y las comprobaciones. Si te queda un tercer rato, abre AWS Backup y AWS Resilience Hub, o repasa costes y registros.

Cuando te acerques al 17, ensaya una «mañana de competición» sin asistente de IA: lee los retos de esta página, arranca CloudShell con `export AWS_PAGER=""`, decidid quién toca cada tipo de servicio y no os piséis. Revisad la checklist del día y la logística que aún hay que confirmar con la organización. El sitio natural para practicar es el Learner Lab de AWS Academy, no una cuenta personal. Cómo se arranca está en [Acceso](../00-acceso/acceso.md#2-entrar-al-learner-lab-desde-el-curso). En ese laboratorio no se pueden crear usuarios, grupos ni roles de IAM (*Identity and Access Management*, gestión de identidades y accesos): se usa **LabRole** y **LabInstanceProfile**. Al terminar, termina las instancias (*terminate*) y borra los balanceadores, porque pararlas (*stop*) deja el crédito corriendo.

## CloudShell y la línea de comandos

CloudShell es la terminal que AWS abre en el navegador, ya autenticada en la cuenta. En un GameDay resuelve casi todo junto con la consola, y el 26 de noviembre varios fallos salieron al copiar órdenes o al usar la interfaz de línea de comandos (CLI, *command line interface*). Conviene arrancar cada ensayo con ellos en mente.

El asterisco se pierde a veces al pegarlo desde el correo o el chat. En la política de un cubo, un `cat` llegó a mostrar `"Action":"s3:"` sin el `*`, y la orden no hacía lo que debía. Genera el carácter en la propia shell, compruébalo con `echo` y úsalo en variables, en lugar de confiar en lo que has pegado. El signo de exclamación también da guerra, porque CloudShell usa la expansión del historial de bash: una condición con `!=` puede romperse con el mensaje «event not found». Aquel día se evitó el `!` y se usó una comparación del estilo `== false`. Si hace falta el carácter, cita la orden o cambia la condición.

La AWS CLI v2 abre un paginador tipo `less` que deja la terminal como colgada. Se sale con `q`, y se evita del todo si al empezar la sesión ejecutas `export AWS_PAGER=""`. Si la consola no te deja elegir un recurso porque el desplegable sale gris o vacío, pasa a la CLI. En PrivateLink, el nombre largo del servicio no siempre aparece bien en la interfaz; tiene la forma `com.amazonaws.vpce.<region>.vpce-svc-...` y se pasa entero a `aws ec2 create-vpc-endpoint`, o al comando que pida el enunciado. Después de escribir un JSON, un `cat` del fichero tiene que mostrar los `*` y el texto completo. Si falta un carácter, no lances el `put-bucket-policy` ni el cambio equivalente.

```bash
export AWS_PAGER=""
S=$(printf '\052')
echo "$S"    # tiene que pintar un solo *
```

## Almacenamiento en S3, políticas y Object Lock

S3 guarda objetos en cubos (*buckets*). En un GameDay no suele pedirte que «conozcas S3» en abstracto: te pide dejar un cubo en un estado concreto, recuperar una versión o impedir que un rol haga algo que hasta entonces podía hacer. Antes de tocar nada, lee qué se entrega: a veces es una política, a veces una copia de unos objetos y a veces el borrado de un cubo, y esas tres cosas no se improvisan en el mismo orden.

Un *Deny* explícito en la política del cubo gana a un permiso de escritura o de borrado que ese rol ya tuviera. El bloqueo de acceso público tiene cuatro apartados, y el enunciado suele pedir que estén los cuatro activos. El versionado conserva el historial de cada objeto, y Object Lock impide borrar o sobrescribir durante un tiempo. Object Lock exige versionado. En modo **GOVERNANCE** se puede saltar el bloqueo si la identidad tiene permiso para ello, pasando `BypassGovernanceRetention`. En modo **COMPLIANCE** no se puede saltar, y no debes tratarlos igual.

El 26 de noviembre salió un cubo «a prueba de futuro»: versionado, a menudo con Object Lock en modo GOVERNANCE, bloqueo de acceso público y una política que denegaba las acciones de S3 a un rol concreto de la cuenta. Si el cubo ya tiene una política, no la sustituyas a ciegas: guarda el JSON anterior e incorpora el *Statement* nuevo. También hubo que copiar las versiones buenas desde un cubo origen, el que todavía tenía historial, hacia el cubo seguro. Si un objeto tiene varias versiones, elige la que el enunciado considera buena, a menudo la que no está eliminada o la que tiene el contenido original, no la primera que salga sin mirarla.

En otro reto había que vaciar o borrar un cubo con Object Lock GOVERNANCE. Borrar desde la consola, o con un `delete` normal, falla. Solo se borra un cubo cuando el enunciado lo pide con claridad, y después de haber copiado lo que haya que conservar. Quien vaya a borrar un recurso lo dice antes al equipo y anota cómo estaba, porque un borrado no avisado puede dejar sin puntuar otro reto.

Para practicar, en el Learner Lab crea un cubo, activa el versionado, prueba una política *Deny* sobre un recurso que el laboratorio te deje usar y recorre en la consola Permissions (Block public access y Bucket policy), Properties (Versioning y Object Lock) y la lista de versiones de un objeto. Las órdenes concretas, ya adaptadas, están en la [chuleta](chuleta.md). Un vídeo útil de partida es [ATTA AWS Academy 02 S3](https://www.youtube.com/watch?v=OkGNAHtVCq8), de Profe Santos Cloud. En el canal no hay un vídeo de Object Lock; el procedimiento es el que queda recogido aquí y en la chuleta.

```bash
export AWS_PAGER=""
S=$(printf '\052')
echo "$S"

cat > secure.json << EOF
{"Version":"2012-10-17","Statement":[{"Effect":"Deny","Principal":{"AWS":"arn:aws:iam::${ACCOUNT}:role/${ROLE}"},"Action":"s3:${S}","Resource":["arn:aws:s3:::${B}","arn:aws:s3:::${B}/${S}"]}]}
EOF

# Obligatorio: el cat tiene que mostrar s3:* y el ARN del cubo con /*
cat secure.json

aws s3api put-public-access-block --bucket "$B" --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

aws s3api put-bucket-policy --bucket "$B" --policy file://secure.json
```

```bash
for K in objeto1.txt objeto2.txt objeto3.txt; do
  V=$(aws s3api list-object-versions --bucket "$ORIG" --prefix "$K" --query "Versions[?Key=='$K'].VersionId" --output text)
  aws s3api copy-object --bucket "$B" --key "$K" --copy-source "${ORIG}/${K}?versionId=${V}"
done
```

```bash
python3 -c "
import boto3
b=boto3.resource('s3').Bucket('NOMBRE-DEL-CUBO')
b.object_versions.delete(BypassGovernanceRetention=True)
b.delete()
"
```

## AWS Backup y Resilience Hub

AWS Backup es el servicio de copias de seguridad. Sirve para restaurar datos cuando los objetos no están en el cubo, o no están utilizables, pero existe un punto de recuperación. El 26 de noviembre había que restaurar al cubo original, no a uno nuevo, con el rol de Restore o Backup que ya venía en la cuenta. No hace falta inventar un rol si ya existe uno de Backup. El recorrido es localizar la bóveda, el punto de recuperación y el trabajo de restauración, lanzarlo hacia el destino que pida el enunciado, esperar a que termine y comprobar que los objetos están en el cubo con el contenido pedido.

Las órdenes exactas de `start-restore-job` de aquella mañana no quedaron recopiladas. En el ensayo, lo útil es abrir la consola de AWS Backup y entender bóveda, punto de recuperación, rol y destino, sin inventar un procedimiento de entrega. La documentación oficial parte de [qué es AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html). En el canal de Santos no hay un vídeo con ese título.

AWS Resilience Hub evalúa si una aplicación cumple una política de resiliencia: copia de seguridad, alta disponibilidad y recuperación. El 26 de noviembre apareció con una aplicación de inventario. Los pasos exactos que pedía el reto (alta de la aplicación, política, evaluación, publicación del resultado, o solo un dato) no quedaron cerrados. No inventes un procedimiento: abre el servicio, recorre aplicación, política y evaluación, y entrega lo que pida el enunciado. La documentación de partida es [qué es AWS Resilience Hub](https://docs.aws.amazon.com/resilience-hub/latest/userguide/what-is.html). Tampoco hay en el canal de Santos un vídeo de este servicio; hay vídeos de «resiliencia de una red» en otro contexto, que no son este producto.

## Red, CIDR solapado y PrivateLink

Una VPC es la red aislada de tu cuenta, con un rango de direcciones CIDR. El *peering* une dos VPC para que se enruten entre sí, y funciona cuando esos rangos no se pisan. Si dos VPC comparten el mismo CIDR, el *peering* y una tabla de rutas clásica no sirven, porque las direcciones se solapan y no hay forma limpia de decidir a qué red va cada paquete. AWS PrivateLink resuelve ese caso: expone un servicio de una VPC a otra sin mezclar las tablas de rutas.

El dibujo es este. La VPC proveedora coloca un Network Load Balancer (NLB, balanceador de carga de red) delante del servicio, que el 26 de noviembre era el Application Load Balancer (ALB, balanceador de carga de aplicación) de la aplicación, y publica un *endpoint service*. La VPC consumidora crea un *interface endpoint* que apunta a ese servicio. El tráfico entra por el *endpoint*, en las subredes que indique el enunciado, y llega al NLB del proveedor. El ALB reparte tráfico HTTP o HTTPS; el NLB, tráfico TCP (*Transmission Control Protocol*), y es el que se usa en PrivateLink. Antes de seguir, comprueba que los destinos del NLB están *healthy*.

Los pasos que se siguieron, ya sin los identificadores de aquella cuenta, son estos. Primero se comprueba el NLB del proveedor: nombre, oyente (allí, TCP 80) y que el destino está sano. Después se comprueba o se crea el *endpoint service* asociado a ese NLB y se copia el nombre de servicio completo, de la forma `com.amazonaws.vpce.<region>.vpce-svc-...`. En la VPC consumidora se crea el *interface endpoint* en las subredes del enunciado, con un grupo de seguridad (*security group*) que admite el puerto del servicio desde el rango interno que use la aplicación; en noviembre se abrió desde `10.0.0.0/8`. Sin esa regla de entrada, el *endpoint* existe pero no responde. Si el proveedor no acepta la conexión automáticamente, hay que aceptarla en el *endpoint service*. Lo que se entrega es casi siempre una URL o un nombre DNS (*Domain Name System*) del *endpoint*, no un arreglo extra que no se haya pedido.

Quedó un último escollo. El NLB puede tener un grupo de seguridad que, por defecto, sigue aplicando sus reglas al tráfico que llega por PrivateLink y lo bloquea aunque el destino esté sano. Si el NLB tiene grupo de seguridad, hay que dejar de forzar esas reglas sobre ese tráfico. El nombre de la opción en la CLI es `--enforce-security-group-inbound-rules-on-private-link-traffic off`. Si el NLB no tiene grupo de seguridad, esa orden no aplica. Después conviene esperar un minuto y volver a enviar la URL. Este paso se dejó propuesto al final de la sesión del 26; no está confirmado aquí si el envío llegó a puntuar.

Santos tiene un vídeo de [VPC Peering](https://www.youtube.com/watch?v=3Ar4aylRoIQ) y otro de [VPC Endpoint hacia S3](https://www.youtube.com/watch?v=0LGGCKAWZYo). El *peering* no era la solución el 26 de noviembre, precisamente por el CIDR solapado. No apliques un vídeo de *peering* a un reto de PrivateLink sin leer el enunciado. El de *VPC Endpoint* hacia S3 es lo más cercano que hay en el canal, pero no es un *endpoint service* de NLB entre dos VPC. Para entender la red de partida sirven [VPC](https://www.youtube.com/watch?v=u0Kh0JRK4zk) y [VPC Networking](https://www.youtube.com/watch?v=2J14fVuWvoI). La documentación oficial parte de [qué es AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html).

```bash
export AWS_PAGER=""
NLB=$(aws elbv2 describe-load-balancers --names NOMBRE-DEL-NLB --query "LoadBalancers[0].LoadBalancerArn" --output text)
SG=$(aws elbv2 describe-load-balancers --names NOMBRE-DEL-NLB --query "LoadBalancers[0].SecurityGroups" --output text)
echo "SG del NLB: $SG"
# Si SG sale vacío, no hay nada que tocar en este paso
if [ -n "$SG" ]; then
  aws elbv2 set-security-groups \
    --load-balancer-arn "$NLB" \
    --security-groups $SG \
    --enforce-security-group-inbound-rules-on-private-link-traffic off
fi
```

## Escalabilidad, seguridad, monitorización y costes

La web del campeonato no publica el enunciado de la final. Sí anuncia las competencias que pone por delante: escalabilidad, seguridad, resiliencia, monitorización y optimización de costes, además del diseño de arquitecturas (también contenedores y bases de datos), la resolución de incidencias ante fallos simulados y la automatización con infraestructura como código, AWS CloudFormation o Terraform. Recomiendan laboratorios de EC2 (*Elastic Compute Cloud*, cómputo con máquina virtual), Lambda, S3, DynamoDB y CloudFormation. Eso no es el enunciado; es la lista sobre la que conviene tener las ideas claras si te queda tiempo después de S3, Backup, Resilience Hub y PrivateLink.

La escalabilidad, en la práctica, suele ser un Auto Scaling Group detrás de un ALB: el balanceador reparte el tráfico y el grupo cambia el número de instancias según la carga. Lo que hay que comprobar es que los destinos están *healthy* y que el grupo de seguridad del balanceador y el de las instancias se entienden. En el Learner Lab puedes montar un balanceador con dos máquinas y ver la comprobación de estado en verde, como ya dice la [guía](gameday-2026.md#si-te-sobra-tiempo). De Santos sirven [ALB ASG PublicSubnet](https://www.youtube.com/watch?v=GqRMAwo6QRA) y [ALB ASG PrivateSubnet](https://www.youtube.com/watch?v=n7y_bhgNEJA).

En seguridad, además de las políticas de S3, vuelve a IAM, al cifrado y al WAF (*Web Application Firewall*, cortafuegos de aplicaciones web). El WAF inspecciona la petición antes de que llegue a los servidores, y hay que asociarlo al balanceador correcto. CloudWatch recoge métricas, registros y alarmas de los recursos; CloudTrail registra las llamadas a la API (*Application Programming Interface*). No son lo mismo: CloudWatch responde a qué ha pasado en el servicio, y CloudTrail, a quién ha llamado a la API de AWS. Esa diferencia ya está en la [guía](gameday-2026.md#si-te-piden-esto-mira-aqui). Un vídeo de conjunto es [CloudWatch, CloudTrail y EventBridge](https://www.youtube.com/watch?v=T_Pz1ksb9ng). Los costes entran en la eficiencia de la solución: no se trata de gastar lo mínimo a ciegas, sino de usar el servicio adecuado y no dejar recursos de más.

Si aún te queda tiempo, Lambda ejecuta código cuando ocurre un evento, DynamoDB es la base de datos NoSQL que recomiendan ensayar junto a S3, y CloudFormation permite describir la infraestructura como código. Los contenedores son ampliación: no hace falta recorrerlos enteros si el tiempo es corto. De Santos, [Lambda 101](https://www.youtube.com/watch?v=TIeUbq4bCOU), [DynamoDB](https://www.youtube.com/watch?v=j1VL7ctuerw) y [Cloudformation 101](https://www.youtube.com/watch?v=Ff1lzmHuW_M) bastan como primera pasada.

## Lo que salió el 26 de noviembre, además de S3, Backup y PrivateLink

Los nombres de aquella cuenta (aplicaciones, cubos, objetos) no servirán el 17. Lo que hay que retener es el servicio, la idea y el tipo de orden. Quedó documentado el trabajo sobre una de las cuentas de aquella mañana; no está confirmado, reto a reto, qué se llegó a entregar.

Además de los patrones de S3, Backup, Resilience Hub y PrivateLink que ya has leído, en la clasificación hubo preguntas tipo trivia: puntos rápidos si se conoce el servicio o el dato. El enunciado y las respuestas no quedaron recopilados. No las dejes para el final de la mañana; suelen resolverse en poco tiempo si alguien las lee en cuanto salen.

## Cómo organizaros el 17

Las bases dicen que el trabajo en equipo se observa durante la jornada final: hay que verse coordinados, no solo acertar el clic. El reparto de la [guía](gameday-2026.md#roles-de-cada-equipo) sigue valiendo, y quien lea los retos puede cambiarlo cuando vea el tablero. La diferencia es que el 17 hay que encajar ese reparto en dos máquinas.

Si sois cuatro personas, IESMADAWS, una persona lee cada reto entero, apunta la pregunta literal, lleva el reloj y la hoja de cambios. Otra se queda con los registros: CloudWatch y, si el enunciado habla de llamadas a la API, CloudTrail. Otra lleva la red, los balanceadores, los grupos de seguridad, el WAF y PrivateLink. La cuarta se queda con los datos y los cubos (S3, Backup, Object Lock) y con el entorno de desarrollo solo si el enunciado habla de código. En la práctica, cada ordenador lo comparten dos roles que se hablen, por ejemplo red con registros, y cubos con quien lleva la hoja.

Si sois dos personas, IESMAWSMIR, una lleva la seguridad y la red (VPC, grupos de seguridad, balanceadores y PrivateLink). La otra, la monitorización, los registros y los cubos. Os turnáis la lectura en voz alta de cada reto. El recurso lo toca una sola persona; la otra comprueba y anota. Si una lleva un cuarto de hora atascada, la otra echa una mano y vuelve a su lista.

Quien toque S3 o Backup y quien toque PrivateLink conviene que hayan practicado las órdenes de la [chuleta](chuleta.md) al menos una vez antes del 17, aunque los nombres cambien. Durante la mañana, quien vaya a borrar un recurso lo dice antes y anota cómo estaba. Después de cada cambio, alguien comprueba el recurso o carga la web. Si un reto lleva un cuarto de hora sin avanzar, se anota dónde se ha quedado y se pasa a otro; la pista se valora entonces, no al primer atasco. Si un juez pide una explicación, el equipo tiene que poder darla.

## El día 17, al entrar

Cierra otras cuentas de AWS del navegador antes de abrir la del evento, si usas una máquina que no sea de la organización o si el navegador trae otra sesión. Comprueba que la sesión es la del equipo y que la región de la barra es la del evento. Escucha el *kickoff*, lee todos los retos, anota qué se entrega en cada uno y cuántos puntos vale, y repartid el trabajo en los dos ordenadores antes de modificar nada. Arranca CloudShell con `export AWS_PAGER=""` y `S=$(printf '\052')` a mano, para no volver a perder el asterisco. Localiza el canal de soporte de la organización por si falla el acceso.

Siguen pendientes de confirmar con la organización la hora de llegada, la identificación o las autorizaciones, si se puede llevar esta guía o la chuleta en papel, y si se puede llevar un portátil de reserva. Llevarlo no es un requisito oficial. El mapa de la sede está en la [web del campeonato](https://gameday2026.org/). Las credenciales se quedan en el equipo: no se reenvían por el móvil ni se pegan en un repositorio.

## Material de apoyo

La [guía de la clasificación](gameday-2026.md) sigue siendo el material de roles, primeros minutos, tabla «si te piden esto» y reglas de oro. La [chuleta](chuleta.md) concentra órdenes, trampas y la checklist. La web oficial del campeonato está en [gameday2026.org](https://gameday2026.org/), con las [fases](https://gameday2026.org/fases), las [bases](https://gameday2026.org/bases) y la página [qué es una GameDay](https://gameday2026.org/gameday).

Los vídeos de apoyo del canal [Profe Santos Cloud](https://www.youtube.com/@ProfeSantosCloud) están, para el arranque, en la [lista de la guía](gameday-2026.md#videos-de-apoyo). Hay que filtrar: buena parte del contenido reciente del canal es de Azure, Foundry e IA, y no sirve para este campeonato. El material de AWS está sobre todo en las listas de reproducción, no en los vídeos de la portada del canal. No se ha encontrado en el canal ningún vídeo cuyo título sea PrivateLink, AWS Backup u Object Lock, ni ninguno que trate AWS Resilience Hub.

Para ensayar, además del Learner Lab, la organización recomienda [AWS Educate](https://aws.amazon.com/es/education/awseducate/), [AWS Academy](https://aws.amazon.com/es/training/awsacademy/), [AWS Skill Builder](https://skillbuilder.aws/) y la documentación oficial. Lo que no sea gratuito hay que comprobarlo en la propia plataforma antes de abrirlo.
