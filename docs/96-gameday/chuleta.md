---
title: Chuleta para la final del AWS GameDay 2026
description: Resumen de estudio para la final presencial del 17 de diciembre en el CIPFP Mislata, también en PDF de dos caras.
status: new
---

# Chuleta para la final del AWS GameDay 2026

Esta página concentra lo esencial para estudiar en poco tiempo y, si la organización lo permite, llevar en papel el 17 de diciembre. El texto completo, con el orden de estudio y la explicación de cada servicio, está en la [preparación para la final](preparacion-final.md). Los diez primeros minutos, los roles, la tabla «si te piden esto» y las reglas de oro siguen en la [guía de la clasificación](gameday-2026.md).

Puedes descargar la misma chuleta en [PDF de dos caras A4](chuleta-aws-gameday-2026.pdf). Las bases no dicen si se pueden llevar apuntes a la sala: confírmalo con la organización. Mientras tanto, el equipo tiene que saber hacer las tareas, no depender solo del papel. Los nombres de recursos del 26 de noviembre no se reutilizan. Aquí no hay identificadores de cuenta ni datos de alumnado.

La final es el jueves 17 de diciembre de 2026, de 9:00 a 14:30 (Europa/Madrid), en el CIPFP Mislata. Es una edición nueva y avanzada, con otra cuenta y otro tablero. La región no está publicada.

## Cómo se juega y se puntúa

Un GameDay se resuelve por retos en una cuenta ya preparada. No hay un manual paso a paso: hay que explorar, experimentar y entregar exactamente lo que pregunta el reto. En el formato habitual, abrir una pista resta parte de la puntuación. Arreglar lo que no se pide gasta reloj y puede romper lo que otro reto ya daba por bueno.

Según el apartado 4 de las bases, puntúan los retos completados correctamente, según las métricas del sistema y la dificultad; el bonus por rapidez; la eficiencia de la solución (servicios, seguridad, costes, arquitectura y buenas prácticas); el trabajo en equipo y la estrategia, observados durante la jornada final; y las penalizaciones por errores o mal funcionamiento. El *leaderboard* es en tiempo real. Los desempates miran el tiempo total, la completitud y la calidad. Se premia a los tres primeros equipos. Hay certificados de participación para todos.

El apartado 8 de las bases prohíbe las herramientas externas y la comunicación entre equipos, y restringe el uso de recursos externos, incluido cualquier asistente o inteligencia artificial (IA). Pueden exigirte una explicación de la prueba para darla por válida. Una infracción puede descalificar al equipo.

La organización pone dos ordenadores por equipo, Internet y cuentas oficiales de Amazon Web Services (AWS). No hace falta equipo propio ni cuentas personales. Hay expertos de AWS y un canal de soporte para incidencias de acceso. El contacto es `d.montalvafurio@edu.gva.es`. La hora exacta de llegada, antes de las 9:00, no está publicada.

Los diez primeros minutos sirven para entrar, comprobar que la sesión es la del equipo y que la región de la barra es la del evento, escuchar el *kickoff*, leer todos los retos, anotar qué se entrega y cuántos puntos vale cada uno, y repartir el trabajo en los dos ordenadores **antes de modificar nada**. Arranca CloudShell y localiza el canal de soporte.

## Servicios clave

La organización anuncia escalabilidad, seguridad, resiliencia, monitorización, costes, arquitecturas (también contenedores), automatización e incidencias ante fallos simulados. Eso no es el enunciado de la final; es la lista que ponen por delante. Recomiendan laboratorios de Amazon Elastic Compute Cloud (EC2), AWS Lambda, Amazon Simple Storage Service (S3), Amazon DynamoDB y AWS CloudFormation.

Amazon S3 guarda objetos en cubos (*buckets*). En un reto suele pedirte versionado, una política del cubo, el bloqueo de acceso público u Object Lock. Un *Deny* explícito gana a un *Allow*.

AWS Identity and Access Management (IAM) gestiona roles y políticas. Se usa el rol que ya viene en la cuenta o el que nombre el enunciado; no hace falta inventar uno si ya existe.

AWS Backup es el servicio de copias de seguridad. El recorrido habitual es bóveda, punto de recuperación, rol de Restore o Backup, y destino, que a menudo es el cubo original.

AWS Resilience Hub evalúa si una aplicación cumple una política de resiliencia (copia de seguridad, alta disponibilidad y recuperación). Recorre aplicación, política y evaluación, y entrega lo que pida el enunciado.

Una Amazon Virtual Private Cloud (VPC) es una red aislada con su rango CIDR (*Classless Inter-Domain Routing*). Si dos VPC comparten el mismo CIDR, el *peering* no sirve. AWS PrivateLink expone un servicio de una VPC a otra sin mezclar las tablas de rutas: el proveedor publica un *endpoint service* detrás de un Network Load Balancer (NLB) y el consumidor crea un *interface endpoint*.

El Application Load Balancer (ALB) reparte tráfico HTTP o HTTPS. El NLB reparte tráfico TCP (*Transmission Control Protocol*) y es el que se usa en PrivateLink. Hay que comprobar que los destinos están *healthy*. Los grupos de seguridad (*security groups*) son el cortafuegos del recurso o del balanceador. El *endpoint* necesita una regla de entrada al puerto del servicio. El WAF (AWS Web Application Firewall) hay que asociarlo al balanceador correcto.

EC2 es el cómputo con máquina virtual y Lambda, el cómputo sin servidor. Auto Scaling cambia el número de instancias, casi siempre detrás de un balanceador. Los contenedores son ampliación: si el tiempo es corto, no hace falta recorrerlos enteros. DynamoDB es la base de datos NoSQL que recomiendan ensayar junto a S3. CloudFormation y Terraform describen la infraestructura como código; CloudFormation es el laboratorio que recomiendan.

Amazon CloudWatch recoge métricas, registros y alarmas de los recursos. AWS CloudTrail registra las llamadas a la API (*Application Programming Interface*). No son lo mismo. AWS Key Management Service (KMS) y Secrets Manager cubren el cifrado y los secretos. Los costes entran en la eficiencia de la solución.

## Patrones de reto que salieron el 26 de noviembre

Los nombres de aquella cuenta no servirán el 17. Retén el servicio, la idea y el tipo de orden. Quedó documentado el trabajo sobre una de las cuentas de aquella mañana; no está confirmado, reto a reto, qué se llegó a entregar.

En el reto de AWS Backup, los objetos no estaban en el cubo, o no estaban utilizables, pero existía una copia. Había que restaurar al cubo original, con el rol de Restore o Backup que ya venía en la cuenta. Localiza bóveda, punto de recuperación y trabajo, lanza la restauración al destino del enunciado, espera a que termine y comprueba el contenido. Las órdenes exactas de `start-restore-job` no quedaron recopiladas: en el ensayo, recorre la consola y entiende bóveda, rol y destino.

En el cubo a prueba de futuro pedían versionado, a menudo Object Lock en modo GOVERNANCE, bloqueo de acceso público en los cuatro apartados, y una política que deniega las acciones de S3 a un rol concreto de la cuenta. Si el cubo ya tiene política, no la sustituyas a ciegas: incorpora el *Statement* nuevo y guarda antes el JSON anterior. Object Lock exige versionado.

También hubo que copiar las versiones buenas desde un cubo origen, el que todavía tenía historial, hacia el cubo seguro. Si hay varias versiones, elige la que el enunciado considera buena, a menudo la no eliminada o la del contenido original, no la primera que salga sin mirarla.

Para vaciar o borrar un cubo con Object Lock GOVERNANCE, el `delete` normal falla. En GOVERNANCE se puede bypassar el bloqueo si la identidad tiene permiso, pasando `BypassGovernanceRetention`. En modo COMPLIANCE no se puede saltar. Solo se borra un cubo cuando el enunciado lo pide con claridad, y después de haber copiado lo que haya que conservar. Quien vaya a borrar un recurso lo dice antes y anota cómo estaba, porque un borrado no avisado puede dejar sin puntuar otro reto.

Las trivias son preguntas cortas, con puntos rápidos. El enunciado y las respuestas de noviembre no quedaron recopilados. No las dejes para el final.

En Resilience Hub el servicio evalúa la política de resiliencia. Los pasos exactos de entrega no quedaron cerrados. No inventes un procedimiento: recorre aplicación, política y evaluación, y entrega lo que pida el enunciado.

PrivateLink con CIDR solapado aparece cuando dos VPC tienen el mismo CIDR. El *peering* y una tabla de rutas clásica no sirven. Comprueba el NLB del proveedor (oyente, por ejemplo TCP 80) y que el destino, el ALB o el grupo de destino, está *healthy*. Comprueba o crea el *endpoint service* y copia el nombre de servicio completo, de la forma `com.amazonaws.vpce.<region>.vpce-svc-...`. En la VPC consumidora, crea el *interface endpoint* en las subredes del enunciado, con un grupo de seguridad que admita el puerto del servicio desde el rango interno de la aplicación; en noviembre se abrió desde `10.0.0.0/8`. Sin esa regla, el *endpoint* existe pero no responde. Acepta la conexión si el proveedor no la acepta automáticamente. Entrega lo que pida el reto, casi siempre una URL o un nombre DNS (*Domain Name System*) del *endpoint*, no un arreglo extra.

El último escollo de aquella mañana fue este. El NLB puede tener un grupo de seguridad que, por defecto, sigue aplicando sus reglas al tráfico de PrivateLink y lo bloquea aunque el destino esté sano. Si el NLB tiene grupo de seguridad, hay que dejar de forzar esas reglas con `--enforce-security-group-inbound-rules-on-private-link-traffic off`. Si no tiene grupo de seguridad, esa orden no aplica. Después, espera un minuto y vuelve a enviar la URL. Este paso se dejó propuesto al cierre; no está confirmado si llegó a puntuar. Un vídeo de *VPC Peering* no es la solución cuando los CIDR se solapan.

## CloudShell, consola y órdenes

Estos fallos aparecieron el 26 de noviembre al copiar órdenes y al usar la interfaz de línea de comandos (CLI, *command line interface*) en CloudShell. El 17 no se podrá preguntar a un asistente.

El asterisco se pierde a veces al copiarlo. Un `*` pegado desde el correo o el chat puede llegar vacío, y un `cat` llegó a mostrar `"Action":"s3:"` sin asterisco. Genera el carácter en la propia shell. El signo de exclamación dispara «event not found», porque CloudShell usa la expansión del historial de bash: una expresión con `!=` puede romperse. Aquel día se evitó el `!` y se usó una comparación del estilo `== false`. Si hace falta el carácter, cita la orden o cambia la condición.

El paginador de la AWS CLI v2, de tipo `less`, deja la terminal como colgada. Se sale con `q`, y se evita del todo con `export AWS_PAGER=""` al empezar la sesión. Si la consola no deja elegir el recurso porque el desplegable sale gris o vacío, se usa la CLI. En PrivateLink, el nombre largo del servicio no siempre aparece bien: se pasa entero a `aws ec2 create-vpc-endpoint`, o al comando que pida el enunciado. Después de escribir un JSON, un `cat` del fichero tiene que mostrar los `*` y el texto completo. Si falta un carácter, no lances el `put-bucket-policy` ni el cambio equivalente.

Arranque de CloudShell, política *Deny* y bloqueo de acceso público. Sustituye `$ACCOUNT`, `$ROLE` y `$B` por la cuenta, el rol y el cubo del enunciado:

```bash
export AWS_PAGER=""
S=$(printf '\052')
echo "$S"    # tiene que pintar un solo *

cat > secure.json << EOF
{"Version":"2012-10-17","Statement":[{"Effect":"Deny","Principal":{"AWS":"arn:aws:iam::${ACCOUNT}:role/${ROLE}"},"Action":"s3:${S}","Resource":["arn:aws:s3:::${B}","arn:aws:s3:::${B}/${S}"]}]}
EOF
cat secure.json    # tiene que mostrar s3:* y el ARN del cubo con /*

aws s3api put-public-access-block --bucket "$B" \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-policy --bucket "$B" --policy file://secure.json
```

Copia de una versión concreta desde el cubo origen `$ORIG` hacia el cubo seguro `$B`:

```bash
for K in objeto1.txt objeto2.txt objeto3.txt; do
  V=$(aws s3api list-object-versions --bucket "$ORIG" --prefix "$K" \
    --query "Versions[?Key=='$K'].VersionId" --output text)
  aws s3api copy-object --bucket "$B" --key "$K" \
    --copy-source "${ORIG}/${K}?versionId=${V}"
done
```

Borrado de versiones y del cubo en Object Lock GOVERNANCE, solo si el enunciado lo pide:

```bash
python3 -c "
import boto3
b=boto3.resource('s3').Bucket('NOMBRE-DEL-CUBO')
b.object_versions.delete(BypassGovernanceRetention=True)
b.delete()
"
```

Dejar de aplicar las reglas de entrada del NLB al tráfico de PrivateLink, solo si el NLB tiene grupo de seguridad:

```bash
export AWS_PAGER=""
NLB=$(aws elbv2 describe-load-balancers --names NOMBRE-DEL-NLB \
  --query "LoadBalancers[0].LoadBalancerArn" --output text)
SG=$(aws elbv2 describe-load-balancers --names NOMBRE-DEL-NLB \
  --query "LoadBalancers[0].SecurityGroups" --output text)
echo "SG del NLB: $SG"
if [ -n "$SG" ]; then
  aws elbv2 set-security-groups --load-balancer-arn "$NLB" \
    --security-groups $SG \
    --enforce-security-group-inbound-rules-on-private-link-traffic off
fi
```

En la consola, estas son las rutas que más se usaron. En S3: el cubo, Permissions (Block public access y Bucket policy), Properties (Versioning y Object Lock), Objects y Versions. En IAM: Roles. En AWS Backup: Vaults, Recovery points y Restore jobs. En Resilience Hub: Applications, la política y Assessment. En VPC: Endpoints y Endpoint services. En EC2: Load Balancers, Target Groups y Security Groups. En CloudWatch: Alarms, Logs y Metrics. En CloudTrail: Event history. En WAF, la asociación al recurso correcto. En CloudFormation: Stacks.

## Lo que suele fallar

Cuidado con copiar un JSON o una política sin hacer `cat` y perder el `*`, y con dejar el paginador de la CLI abierto y creer que la terminal no responde. No sustituyas a ciegas una política de cubo que ya existía, ni elijas la primera versión de un objeto sin comprobar cuál es la buena. No borres un cubo o un recurso si el enunciado no lo pide y no lo has avisado al equipo. Object Lock COMPLIANCE no se trata como GOVERNANCE.

Si los CIDR se solapan, el *peering* no es la vía: lo es PrivateLink. Un *interface endpoint* sin regla de entrada en su grupo de seguridad existe, pero no responde. Hay que aceptar la conexión en el *endpoint service* si el proveedor no lo hace solo, y entregar la URL o el DNS que pide el reto, no un arreglo extra. El grupo de seguridad del NLB puede bloquear el tráfico de PrivateLink. El WAF hay que asociarlo al balanceador correcto, y los destinos del ALB tienen que estar *healthy*.

No confundas CloudWatch, que dice qué hace el recurso, con CloudTrail, que dice quién llamó a la API. No uses IA ni herramientas externas, ni hables de la prueba con otro equipo. Las credenciales no se reenvían por el móvil ni se pegan en un repositorio. Antes de empezar, comprueba que no estás en la región o en la cuenta equivocada porque el navegador traía otra sesión de AWS.

## Estrategia de equipo

Las bases dicen que el trabajo en equipo se observa durante la jornada final: hay que verse coordinados, no solo acertar el clic. Quien lea los retos puede cambiar el reparto cuando vea el tablero. En la final hay que encajar los roles en dos máquinas.

Si sois cuatro personas y dos ordenadores, una persona lee cada reto entero, apunta la pregunta literal, lleva el reloj y la hoja de cambios. Otra se queda con los registros (CloudWatch y, si el enunciado habla de llamadas a la API, CloudTrail). Otra lleva la red, los balanceadores, los grupos de seguridad, el WAF y PrivateLink. La cuarta se queda con los datos y los cubos (S3, Backup, Object Lock) y con el entorno de desarrollo solo si el enunciado habla de código. En la práctica, cada ordenador lo comparten dos roles que se hablen, por ejemplo red con registros, y cubos con quien lleva la hoja.

Si sois dos personas y dos ordenadores, una lleva la seguridad y la red (VPC, grupos de seguridad, balanceadores y PrivateLink). La otra, la monitorización, los registros y los cubos. Os turnáis la lectura en voz alta de cada reto. El recurso lo toca una sola persona; la otra comprueba y anota. Si una lleva un cuarto de hora atascada, la otra echa una mano y vuelve a su lista.

Quien toque S3 o Backup y quien toque PrivateLink conviene que hayan practicado estas órdenes al menos una vez antes del 17, aunque los nombres cambien. Durante la mañana, quien vaya a borrar un recurso lo dice antes y anota cómo estaba. Después de cada cambio, alguien comprueba el recurso o carga la web. Las trivias no se dejan para el final. Si un reto lleva un cuarto de hora sin avanzar, se anota dónde se ha quedado y se pasa a otro; la pista se valora entonces, no al primer atasco. Si un juez pide una explicación, el equipo tiene que poder darla.

## Checklist del 17 de diciembre

Al entrar, cierra otras cuentas de AWS del navegador antes de abrir la del evento, si usas una máquina que no sea de la organización o si el navegador trae otra sesión. Comprueba que la sesión es la del equipo y que la región de la barra es la del evento. Escucha el *kickoff*, lee todos los retos, anota entregas y puntos, y repartid el trabajo en los dos ordenadores antes de modificar nada. Arranca CloudShell con `export AWS_PAGER=""` y `S=$(printf '\052')` a mano, para no volver a perder el asterisco. Localiza el canal de soporte por si falla el acceso.

Siguen pendientes de confirmar la hora de llegada, la identificación o las autorizaciones, si se puede llevar esta chuleta en papel y si se puede llevar un portátil de reserva. Llevarlo no es un requisito oficial. El mapa y las bases están en [gameday2026.org](https://gameday2026.org/).

Para ensayar antes del 17, el sitio natural es el Learner Lab de AWS Academy, no una cuenta personal. En el laboratorio no se pueden crear usuarios, grupos ni roles de IAM: se usa LabRole y LabInstanceProfile. Al terminar un ensayo se terminan las instancias (*terminate*) y se borran los balanceadores, porque *stop* sigue consumiendo crédito. Cómo se arranca el laboratorio está en [Acceso](../00-acceso/acceso.md#2-entrar-al-learner-lab-desde-el-curso).
