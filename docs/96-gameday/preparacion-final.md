---
title: Preparación para la final del 17 de diciembre
description: Pasos para practicar en casa los retos del 26 de noviembre y los que pueden salir en la final del AWS GameDay.
status: new
---

# Preparación para la final del 17 de diciembre

Esta guía es para practicar en casa. El 17 de diciembre trabajaréis en las cuentas del evento, no en el lab. Todos los retos siguen el mismo orden: primero qué te piden entregar, después los pasos para resolverlo, luego cómo comprobar que ha funcionado y, al final, los enlaces para repasar. La [chuleta](chuleta.md) resume lo mismo en dos caras, también en [PDF](chuleta-aws-gameday-2026.pdf).

## 0. Antes de empezar

1. **Learner Lab.** Entra desde [Acceso](../00-acceso/acceso.md): Start Lab, espera el círculo verde y abre la consola en `us-east-1`. Usa CloudShell (icono `>_`); no hace falta instalar la CLI (interfaz de línea de comandos). Si la quieres en tu equipo, mira [CLI en Academy](https://www.youtube.com/watch?v=SU2msqkU7hQ). Las claves de AWS Details caducan al cerrar el lab: copia el bloque entero, con el *session token*, en `~/.aws/credentials`.
2. **Skill Builder.** Lo que el lab no permite se practica en laboratorios guiados de Skill Builder, que no son el enunciado del evento. El enlace va en cada reto. La suscripción de 12 meses se activa desde Academy, también en [Acceso](../00-acceso/acceso.md#skill-builder). Si no está activa, esos laboratorios piden pago.
3. **Solo la receta.** IPAM, PrivateLink con CIDR (rango de direcciones) solapado y el bypass de Object Lock (bloqueo de objetos) no tienen un laboratorio que encaje: estudia los pasos de más abajo.

Cuando estés en la consola, pulsa **Listo** antes de actuar: el enunciado dice si piden nombre, ID o ARN (Amazon Resource Name). Las preguntas de quiz se responden primero y con lo que hay dentro del bucket (cubo; reto 1.10). El rol comprometido va el primero: cada minuto sin bloquearlo resta puntos.

## 1. Retos del 26 de noviembre

### 1.1 IPAM (IP Address Manager), pools (grupos) de direcciones

IPAM reparte los rangos de direcciones de tus VPC (Virtual Private Cloud). Lo que se entrega es el ID del pool superior. En el Learner Lab no está disponible: estúdialo con la receta de este apartado.

**Qué piden:** planificar `10.0.0.0/8` en `us-east-1` para producción, no producción y servicios compartidos. Entrega: el ID del pool superior, con **Enviar**.

![Pools de IPAM: superior 10.0.0.0/8, regional 10.0.0.0/15 y tres pools hijos con sus máscaras](img/gameday-ipam-pools.svg){ width="800" }

**Pasos:**

1. VPC (Virtual Private Cloud), **IPAM**, **Create IPAM**. Es IPAM, no IAM (Identity and Access Management, gestión de identidades y accesos). Región `us-east-1`.
2. Scope (ámbito) privado, **Create pool**: pool superior, sin locale (región). **Provision CIDR** (rango de direcciones) `10.0.0.0/8`.
3. Pool regional, origen el pool superior, locale (región) `us-east-1`. Si el enunciado pide un 35 % de crecimiento sobre 65 536 direcciones, no cabe en una `/16`: usa `10.0.0.0/15`.
4. Tres pools hijos del pool regional: producción `/19`, no producción `/19`, servicios compartidos `/22`.
5. Reglas de asignación (la máscara mínima es la red más grande):
    - producción y no producción: mínima 23, predeterminada 24, máxima 25.
    - servicios compartidos: mínima 24, predeterminada 25, máxima 27.
6. **Provision CIDR** en cada pool hijo con **Netmask length**, sin escribir la dirección a mano.
7. Copia el ID `ipam-pool-…` del pool superior y pégalo en el campo.

**Cómo comprobar:** los cinco pools en estado *Provisioned*; los tamaños de los pools hijos son `/19`, `/19` y `/22`.

**Enlaces:**

- Apuntes: [VPC](../03-redes-entrega-contenido/tema3.md#vpc-tu-red-virtual-en-una-region)
- Vídeo AWS: [Managing IP Pools with VPC IPAM](https://aws.amazon.com/video/watch/1343b73ea35/)
- Documentación: [Primeros pasos con IPAM](https://docs.aws.amazon.com/vpc/latest/ipam/getting-started-ipam.html)

### 1.2 Pila de CloudFormation en CREATE_FAILED

CloudFormation monta la red a partir de una plantilla. Si la pila falla, el motivo está en Events: se borra y se vuelve a crear con tus ID. En el Learner Lab puedes practicar CloudFormation, pero no la pila del evento, que depende de IPAM. Hay un laboratorio guiado en Skill Builder, que no es el enunciado del evento: [Introduction to AWS CloudFormation](https://skillbuilder.aws/learn/D29H5HEJFM/introduction-to-aws-cloudformation/485ZYHEYK2).

**Qué piden:** crear la red básica con una pila de CloudFormation que usa los ID de tus pools de IPAM.

**Pasos:**

1. Botón **Crear pila de CloudFormation** del panel del reto.
2. Nombre de la pila: `red-basica`.
3. Pega los ID de **tus** pools, copiados del IPAM. No uses los de una guía o de una foto.
4. Marca la casilla de que CloudFormation puede crear recursos de IAM.
5. Crea la pila y espera.
6. Si sale `CREATE_FAILED`: pestaña **Events**, primera fila en rojo (por ejemplo `rNonProdVPC`), lee el motivo.
7. Comprueba en IPAM que el CIDR de ese pool está en *Provisioned* y que el ID es el correcto.
8. **Delete** de la pila fallida y vuelve a crearla.

**Cómo comprobar:** estado `CREATE_COMPLETE` y tres VPC nuevas (producción, no producción y servicios compartidos).

**Enlaces:**

- Vídeo Santos: [Cloudformation 101](https://www.youtube.com/watch?v=Ff1lzmHuW_M)
- Documentación: [Solución de problemas de CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/troubleshooting.html)

### 1.3 Transit Gateway con dos route tables y salida centralizada

El Transit Gateway une varias VPC. Con dos route tables (tablas de rutas), todo el tráfico a Internet sale por servicios compartidos. En el Learner Lab no está disponible. Practícalo en este laboratorio guiado de Skill Builder, que no es el enunciado del evento: [Comparing VPC Peering and Transit Gateway](https://skillbuilder.aws/learn/TN32W85EET/comparing-amazon-virtual-private-cloud-vpc-peering-and-aws-transit-gateway/PW3BB44R1V).

**Qué piden:** unir las tres VPC con un Transit Gateway (TGW). Las instancias de las subredes privadas de servicios compartidos salen por su NAT (Network Address Translation, traducción de direcciones). Todo el tráfico a Internet de producción y no producción sale por servicios compartidos. Subredes, route tables y puertas ya las crea la pila: solo faltan rutas.

![Transit Gateway con route table de spokes y route table shared, y salida a Internet por NAT e Internet Gateway de servicios compartidos](img/gameday-tgw-dos-tablas.svg){ width="800" }

**Pasos:**

1. VPC, **Transit Gateways**: crea el Transit Gateway si no existe.
2. Crea tres *attachments* de tipo VPC: `att-shared`, `att-prod` y `att-nonprod`. Selecciona las subredes TGW de cada VPC, no otras.
3. Crea **dos** route tables del Transit Gateway: `rt-spokes` y `rt-shared`. Con una sola, la ruta `0.0.0.0/0` provoca un bucle.
4. `rt-spokes`:
    - Associations: `att-prod` y `att-nonprod`.
    - Propagations: las tres.
    - Routes: ruta estática `0.0.0.0/0` hacia `att-shared`.
5. `rt-shared`:
    - Associations: solo `att-shared`.
    - Propagations: `att-prod` y `att-nonprod`.
    - Sin `0.0.0.0/0`.
6. Route tables de las VPC de servicios compartidos:
    - privadas: `0.0.0.0/0` hacia la NAT de su zona.
    - **Public RT** (route table pública): `0.0.0.0/0` hacia el Internet Gateway (IGW) y `10.0.0.0/8` hacia el Transit Gateway.
    - subredes TGW: `0.0.0.0/0` hacia la NAT de su zona (mira antes si la pila ya lo trae).
7. Route tables de producción y no producción: `0.0.0.0/0` hacia el Transit Gateway y `10.0.0.0/8` hacia el Transit Gateway.

**Cómo comprobar:**

1. `rt-spokes`, pestaña **Routes**: `0.0.0.0/0` hacia `att-shared` y las tres redes propagadas.
2. Los tres *attachments* en `Available`.
3. Desde una instancia de una subred privada de producción: `curl -s https://checkip.amazonaws.com` devuelve una IP de las NAT.

**Enlaces:**

- Apuntes: [VPC](../03-redes-entrega-contenido/tema3.md#vpc-tu-red-virtual-en-una-region)
- Vídeo AWS: [AWS Transit Gateway reference architectures for many VPCs (re:Invent 2019)](https://www.youtube.com/watch?v=9Nikqn_02Oc)
- Documentación: [Tablas de rutas del Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-route-tables.html), [NAT Gateway para salida centralizada](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/using-nat-gateway-for-centralized-egress.html)

Hasta aquí la red. Lo que sigue es evaluar la aplicación.

### 1.4 Resilience Hub

Resilience Hub evalúa si la aplicación aguanta fallos. Se entrega el nombre de la aplicación, con la evaluación diaria hecha. En el Learner Lab no está disponible. En Skill Builder hay un curso teórico, no un laboratorio de consola: [Introduction to AWS Resilience Hub](https://skillbuilder.aws/learn/HC89BF9WQY/introduction-to-aws-resilience-hub/TFWXYAGCQ1).

**Qué piden:** que la aplicación de inventario se evalúe cada día. La carga está en una pila `gdQuests-…-TeamEnable`. Entrega: el **nombre de la aplicación**, con evaluación diaria activada y al menos una evaluación hecha.

**Pasos:**

1. **Resilience Hub**, **Resiliency policies**: crea una política (por ejemplo *Critical*) si no hay ninguna.
2. **Applications**, **Add application**: origen una pila de CloudFormation, la `gdQuests-…-TeamEnable`.
3. Asocia la política y publica la aplicación (**Publish**).
4. Activa **Automatically assess daily**.
5. Lanza **Assess application**. Espera a que termine.
6. Pega el nombre de la aplicación (no el del informe de evaluación).

**Cómo comprobar:** la aplicación sale *Published*, con al menos una evaluación y la evaluación diaria activada. *Policy breached* no impide pasar el reto. Si **Actions** solo ofrece *Delete*, estás en la lista de evaluaciones: vuelve a la ficha de la aplicación.

**Enlaces:**

- Vídeo AWS: [Manage Application Resilience with AWS Resilience Hub, Part 1](https://www.youtube.com/watch?v=Hp9waMg2258)
- Documentación: [Qué es AWS Resilience Hub](https://docs.aws.amazon.com/resilience-hub/latest/userguide/what-is.html)

El siguiente bloque es el bucket: localizar el rol, proteger el bucket seguro y borrar el expuesto.

### 1.5 Storage Security: rol comprometido

CloudTrail deja por escrito quién toca el bucket. Con esos registros localizas el rol y lo bloqueas con un Deny, sin usar `"Principal": "*"`. En el Learner Lab solo puedes practicarlo en parte: no puedes crear el rol atacante. Si pruebas el Deny, hazlo solo sobre LabRole y con cuidado.

**Qué piden:** un rol de IAM comprometido borra datos y mete señuelos en el bucket de S3 (Simple Storage Service) `unicorn-crew-<ACCOUNT_ID>` cada 60 a 120 segundos. Bloquear solo ese rol. Prohibido `"Principal": "*"`. Cada minuto sin bloquear resta puntos.

![Storage Security: CloudTrail, CloudShell con zcat y jq, rol a bloquear, revocar sesiones y Deny solo a ese rol](img/gameday-storage-security.svg){ width="800" }

**Pasos:**

1. En CloudShell, busca el bucket de registros y descárgalo. Cambia `<ACCOUNT_ID>` por el número de 12 dígitos de tu cuenta (arriba a la derecha en la consola):

    ```bash
    aws s3 ls | grep -i cloudtrail
    mkdir -p ~/ct
    aws s3 cp s3://unicorn-cloudtrail-<ACCOUNT_ID>/ ~/ct --recursive
    ```

2. Saca quién hace Put, Delete o Copy sobre el bucket (algunos JSON no traen `Records`, por eso `?`):

    ```bash
    find ~/ct -name "*.json.gz" -exec zcat {} \; | jq -r '.Records[]? | select(.requestParameters.bucketName=="unicorn-crew-<ACCOUNT_ID>") | select(.eventName|test("Put|Delete|Copy")) | [.eventTime,.eventName,.userIdentity.arn,.sourceIPAddress] | @tsv' | sort | tail -30
    ```

3. En la columna `userIdentity.arn` sale `…:assumed-role/<ROL>/…`. Ese `<ROL>` es el que hay que bloquear. Si no hay eventos aún, tardan unos 5 minutos: mientras, IAM, **Roles**, ordena por *Last activity*.
4. IAM, **Roles**, `<ROL>`, **Revoke active sessions**.
5. Bucket `unicorn-crew-<ACCOUNT_ID>`, **Permissions**, **Bucket policy**. Añade este *Statement* sin sustituir los que ya haya.

    En la plantilla, cambia `<ACCOUNT_ID>` por el número de 12 dígitos de tu cuenta (arriba a la derecha en la consola) y `<ROL>` por el nombre del rol que has encontrado en CloudTrail:

    ```json
    {
      "Sid": "BloquearRolComprometido",
      "Effect": "Deny",
      "Principal": { "AWS": "arn:aws:iam::<ACCOUNT_ID>:role/<ROL>" },
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::unicorn-crew-<ACCOUNT_ID>",
        "arn:aws:s3:::unicorn-crew-<ACCOUNT_ID>/*"
      ]
    }
    ```

6. Guarda y espera un minuto.

**Cómo comprobar:** repite el comando del paso 2: no aparecen eventos nuevos de ese rol. Revisa que el `Principal` es el rol, no `"*"`.

**Enlaces:**

- Apuntes: [IAM](../02-seguridad-iam/tema2.md#iam-quien-puede-hacer-que), [S3](../05-almacenamiento/tema5.md#amazon-s3)
- Vídeo Santos (CloudTrail): [CloudWatch - CloudTrail - EventBridge](https://www.youtube.com/watch?v=T_Pz1ksb9ng)
- Documentación: [Revocar sesiones de un rol](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html), [Guía de usuario de CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)

### 1.6 Future-proof: bucket seguro

El bucket seguro se protege igual: un Deny solo a ese rol, comprobando que el asterisco no se haya comido al pegar. Se puede practicar en el Learner Lab. No confundas el bucket seguro con el expuesto, y no bloquees LabRole si aún lo necesitas.

**Qué piden:** dejar el bucket `secure-unicorn-crew-<ACCOUNT_ID>` protegido con un *Deny* al mismo rol. No confundas su nombre con `unicorn-crew-<ACCOUNT_ID>`. Pulsa **Listo** para ver el enunciado exacto.

**Pasos:**

1. CloudShell: guarda el carácter asterisco en una variable (evita que se pierda al pegar):

    ```bash
    S=$(printf '\052')
    ```

2. Crea la política *Deny* al rol. Usa el mismo `<ACCOUNT_ID>` y el mismo `<ROL>` del reto 1.5:

    ```bash
    cat > secure.json <<EOF
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "BloquearRol",
          "Effect": "Deny",
          "Principal": { "AWS": "arn:aws:iam::<ACCOUNT_ID>:role/<ROL>" },
          "Action": "s3:${S}",
          "Resource": [
            "arn:aws:s3:::secure-unicorn-crew-<ACCOUNT_ID>",
            "arn:aws:s3:::secure-unicorn-crew-<ACCOUNT_ID>/${S}"
          ]
        }
      ]
    }
    EOF
    ```

3. **Antes de aplicar**, léela y comprueba que `Action` es `"s3:*"` y no `"s3:"`:

    ```bash
    cat secure.json
    ```

4. Aplícala:

    ```bash
    aws s3api put-bucket-policy --bucket secure-unicorn-crew-<ACCOUNT_ID> --policy file://secure.json
    ```

**Cómo comprobar:** `aws s3api get-bucket-policy --bucket secure-unicorn-crew-<ACCOUNT_ID>` muestra `s3:*` y los dos recursos, con y sin `/*`.

**Enlaces:**

- Apuntes: [S3](../05-almacenamiento/tema5.md#amazon-s3)
- Vídeo Santos: [ATTA AWS Academy 02 S3](https://www.youtube.com/watch?v=OkGNAHtVCq8)

### 1.7 Trash the Tainted Bucket: borrar un bucket con Object Lock

Object Lock en modo GOVERNANCE impide un borrado normal. Hay que saltarse la retention (retención) y luego borrar el bucket. No está confirmado que esto funcione en el Learner Lab. En Skill Builder hay un curso teórico, que no es el enunciado del evento: [S3 Business Continuity and Disaster Recovery](https://skillbuilder.aws/learn/PS5FF6JM8X/amazon-simple-storage-service-amazon-s3-business-continuity-and-disaster-recovery/YVFDT8PZ8W). Estudia el bypass de GOVERNANCE con la receta de este apartado.

**Qué piden:** eliminar del todo `unicorn-crew-<ACCOUNT_ID>`, que tiene Object Lock en modo GOVERNANCE. Un `delete` normal falla. El sistema comprueba el resultado cada minuto, no hace falta pulsar nada.

**Pasos:**

1. En CloudShell, borra las versiones saltando la retention y borra el bucket. Usa el mismo `<ACCOUNT_ID>` de los retos anteriores:

    ```bash
    python3 -c "
    import boto3
    b=boto3.resource('s3').Bucket('unicorn-crew-<ACCOUNT_ID>')
    b.object_versions.delete(BypassGovernanceRetention=True)
    b.delete()
    print('Bucket borrado')
    "
    ```

2. Si sale `AccessDenied`, quita antes el *Deny* de la política del bucket (reto 1.5) y repite.

**Cómo comprobar:** sale `Bucket borrado` y `aws s3 ls | grep unicorn-crew` ya no lo lista. El reto se pone en verde en un minuto.

**Enlaces:**

- Vídeo AWS: [Amazon S3 Object Lock Tutorial](https://aws.amazon.com/video/watch/dd121646b7c/)
- Documentación: [Bloqueo de objetos de S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)

Volvemos a la red: unir dos VPC que tienen el mismo rango.

### 1.8 PrivateLink con CIDR solapado

Si dos VPC tienen el mismo CIDR, un peering no sirve. PrivateLink publica el servicio detrás de un NLB (Network Load Balancer) y se consume por un endpoint. No está confirmado que se pueda crear el endpoint service en el Learner Lab. Estúdialo con la receta de este apartado.

**Qué piden:** unir la VPC de producción y la de Mystique, que tienen el mismo CIDR (`10.0.34.0/23`). Un peering no sirve. Entrega: la URL `http://<DNS_DEL_ENDPOINT>:80`.

![PrivateLink: endpoint de interfaz en la VPC de producción hacia el endpoint service y el NLB de la VPC de Mystique](img/gameday-privatelink.svg){ width="800" }

**Pasos:**

1. EC2 (Elastic Compute Cloud), **Load Balancers**, **Create**: tipo Network Load Balancer (NLB) en la VPC de Mystique, nombre `mystique-nlb`.
2. Listener TCP 80. Grupo de destino de tipo ALB (Application Load Balancer), con el ALB de Mystique como destino. Espera a que salga *healthy*.
3. VPC, **Endpoint services**, **Create**: elige ese NLB y marca **Acceptance required**. Copia el *Service name*.
4. VPC, **Endpoints**, **Create**: tipo servicio, pega el *Service name* y **Verify**. VPC de producción, subredes privadas. Si la consola se queda bloqueada, usa la CLI. Cambia `<VPC_PROD>` por el ID de la VPC de producción, `<SERVICE_NAME>` por el nombre del servicio que has copiado, `<SUBNET_1>` y `<SUBNET_2>` por los ID de las subredes privadas de producción y `<SG_ENDPOINT>` por el ID del security group (grupo de seguridad) del endpoint:

    ```bash
    aws ec2 create-vpc-endpoint --vpc-endpoint-type Interface --vpc-id <VPC_PROD> --service-name <SERVICE_NAME> --subnet-ids <SUBNET_1> <SUBNET_2> --security-group-ids <SG_ENDPOINT>
    ```

5. Security group (SG) del endpoint: entrada TCP 80 desde `10.0.0.0/8`.
6. Endpoint service, **Endpoint connections**: **Accept** la conexión. El endpoint pasa de `pendingAcceptance` a `available`.
7. Endpoint, **Details**, **DNS names** (nombres de dominio): copia el primero. Ese nombre es el `<DNS_DEL_ENDPOINT>` de la entrega: `http://<DNS_DEL_ENDPOINT>:80`.
8. Si no valida, revisa por orden: destinos *healthy* del NLB, SG del endpoint con el puerto 80, conexión aceptada. Último ajuste, solo si el NLB tiene security group. Cambia `<NLB_ARN>` por el ARN del NLB y `<SG_NLB>` por el ID de su security group:

    ```bash
    aws elbv2 set-security-groups --load-balancer-arn <NLB_ARN> --security-groups <SG_NLB> --enforce-security-group-inbound-rules-on-private-link-traffic off
    ```

**Cómo comprobar:** `curl -s http://<DNS_DEL_ENDPOINT>:80` desde CloudShell o desde una instancia de producción devuelve la web de Mystique.

**Enlaces:**

- Apuntes: [VPC](../03-redes-entrega-contenido/tema3.md#vpc-tu-red-virtual-en-una-region)
- Vídeo AWS: [Best Practices for AWS PrivateLink (re:Invent 2018)](https://www.youtube.com/watch?v=85DbVGLXw3Y)
- Documentación: [Qué es AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html), [Grupos de seguridad del NLB](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-security-groups.html)

Por último, restaurar objetos y responder las preguntas de quiz.

### 1.9 Restaurar con AWS Backup

AWS Backup restaura objetos o volúmenes desde un recovery point (punto de recuperación). El trabajo tarda unos minutos y hay que esperar a *Completed*. En el Learner Lab no está disponible. Practícalo en este laboratorio guiado de Skill Builder, que no es el enunciado del evento: [Creating and Automating Backups With AWS Backup](https://skillbuilder.aws/learn/2YX386UG7E/creating-and-automating-backups-with-aws-backup/TTFCEH9AZU). Ese laboratorio restaura un volumen, no un bucket.

**Qué piden:** restaurar las historias (objetos) que faltan o no se pueden usar.

**Pasos:**

1. **AWS Backup**, **Backup vaults**, abre el backup vault (almacén de copias) y elige el recovery point más reciente del bucket.
2. **Restore**: destino el bucket original y el rol de Backup que ya existe en la cuenta.
3. **Jobs**, **Restore jobs**: espera a `Completed` (unos 4 minutos).
4. Comprueba los objetos en S3.

Por la CLI, cambia `<VAULT>` por el nombre del backup vault, `<ARN>` por el ARN del recovery point, `<ROLE_ARN>` por el ARN del rol de Backup y `<JSON_DEL_PASO_ANTERIOR>` por la salida de `get-recovery-point-restore-metadata`:

```bash
export AWS_PAGER=""
aws backup list-backup-vaults
aws backup list-recovery-points-by-backup-vault --backup-vault-name <VAULT>
aws backup get-recovery-point-restore-metadata --backup-vault-name <VAULT> --recovery-point-arn <ARN>
aws backup start-restore-job --recovery-point-arn <ARN> --iam-role-arn <ROLE_ARN> --metadata '<JSON_DEL_PASO_ANTERIOR>'
```

`get-recovery-point-restore-metadata` te da la plantilla del `--metadata`.

**Cómo comprobar:** el trabajo sale `Completed` y `aws s3 ls s3://<BUCKET>/` lista los objetos restaurados. Cambia `<BUCKET>` por el nombre del bucket restaurado.

**Enlaces:**

- Vídeo AWS: [AWS On Air ft. AWS Backup for S3 (re:Invent 2021)](https://www.youtube.com/watch?v=LC9iqPlUPFc)
- Documentación: [Restaurar S3 con AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/restoring-s3.html)

### 1.10 Preguntas de quiz

Las preguntas de quiz se responden con un dato que está dentro del bucket o de los registros. Se pega tal cual aparece. Se puede practicar en el Learner Lab: lista un bucket y lee los objetos.

**Qué piden:** responder con un dato exacto que está dentro del bucket o de los registros.

**Pasos:**

1. Pulsa **Listo** y lee la pregunta entera.
2. Lista el bucket y lee los ficheros sin descargarlos. Cambia `<ACCOUNT_ID>` por el de tu cuenta y `<FICHERO>` por el nombre del objeto que te interese, el que sale al listar el bucket:

    ```bash
    aws s3 ls s3://unicorn-crew-<ACCOUNT_ID>/
    aws s3 cp s3://unicorn-crew-<ACCOUNT_ID>/<FICHERO> -
    ```

3. Para contar ficheros, cuenta solo los originales. Los `chaos_file_…` son señuelos del atacante.
4. Si la pregunta va de los registros, usa el comando del reto 1.5.
5. Pega el dato tal cual aparece, sin añadir texto.

**Cómo comprobar:** el dato sale literal en el fichero o en el registro. Hazlo pronto: cada minuto del reto del rol cuenta.

## 2. Retos probables

Cada reto probable sigue el mismo orden: primero qué ves, después dónde miras y luego qué tocas.

### 2.1 Base de datos expuesta o sin acceso

El security group de la base de datos solo debe aceptar el tráfico de las instancias web, no de Internet. Se puede practicar en el Learner Lab: elige un tipo pequeño, porque consume créditos.

- **Qué ves:** RDS (Relational Database Service) con `0.0.0.0/0` en su security group, accesible desde Internet, o la aplicación que no conecta.
- **Dónde miras:** RDS, **Connectivity & security**: security group y *Publicly accessible*. EC2, **Security Groups**, entrada.
- **Qué tocas:**
    1. Borra la regla `0.0.0.0/0` del puerto del motor (3306 MySQL, 5432 PostgreSQL).
    2. Añade una regla con origen el security group de las instancias web, no una IP.
    3. Si lo piden, **Modify**, *Publicly accessible* en No.
- **Comprobar:** la aplicación sigue conectando y desde Internet ya no.

![Cadena de security groups: ALB, instancias y base de datos, cada uno acepta solo al anterior](img/gameday-cadena-sg.svg){ width="800" }

- Apuntes: [Security Groups y NACL](../03-redes-entrega-contenido/tema3.md#security-groups-frente-a-nacl), [RDS](../06-bases-de-datos/tema6.md#relacionales-rds-y-aurora)
- Vídeo Santos: [RDSPrivateSubnet EC2LInux](https://www.youtube.com/watch?v=4X1f23RpBG0)
- Documentación: [Grupos de seguridad de la VPC](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)

### 2.2 Inyección SQL: WAF

WAF (Web Application Firewall) se asocia al ALB y bloquea la inyección SQL con un grupo de reglas administradas. No está confirmado que WAF esté permitido en el Learner Lab. Practícalo en este laboratorio guiado de Skill Builder, que no es el enunciado del evento: [Secure Web Applications with AWS WAF](https://skillbuilder.aws/learn/XACP1DFC8X/lab--secure-web-applications-with-aws-waf/RWANA1EX1F).

- **Qué ves:** una URL como `?id=1' OR '1'='1` devuelve datos.
- **Dónde miras:** WAF (Web Application Firewall, cortafuegos de aplicaciones web) & Shield, **Web ACLs**, scope *Regional* y la región del ALB.
- **Qué tocas:**
    1. **Create web ACL**, recurso: el ALB.
    2. **Add rules**, *AWS managed rule groups*, **SQL database** (`AWSManagedRulesSQLiRuleSet`), acción *Block*.
    3. Acción por defecto: *Allow*.
- **Comprobar:** cambia `<ALB_DNS>` por el nombre DNS del ALB (EC2, Load Balancers, el balanceador). `curl -s -o /dev/null -w "%{http_code}\n" "http://<ALB_DNS>/?id=1%27%20OR%20%271%27=%271"` devuelve 403.
- Vídeo Santos: [WAF](https://www.youtube.com/watch?v=AdsIP9P6wT8)
- Documentación: [Grupos de reglas administradas por caso de uso](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-use-case.html)

### 2.3 ALB con error 502 o 503

El ALB reparte el tráfico hacia las instancias. Un 502 o un 503 casi siempre es el destino o su security group, no el balanceador. Se puede practicar en el Learner Lab.

- **Qué ves:** 502 (el destino responde mal) o 503 (no hay destinos sanos).
- **Dónde miras:** EC2, **Target Groups**, pestaña **Targets** (estado) y **Health checks** (ruta y puerto).
- **Qué tocas:**
    1. Corrige la ruta o el puerto del health check.
    2. En el SG de las instancias, entrada del puerto de la aplicación desde el SG del ALB.
    3. Entra en la instancia y arranca el servicio: `sudo systemctl status nginx` y `sudo systemctl start nginx`.
- **Comprobar:** los destinos pasan a *healthy* y `curl http://<ALB_DNS>` devuelve la web. El `<ALB_DNS>` es el nombre DNS del ALB.
- Apuntes: [Elastic Load Balancing](../08-escalado-monitoreo-cierre/tema8.md#elastic-load-balancing)
- Vídeo Santos: [ALB EC2](https://www.youtube.com/watch?v=GnUVpchf4Q0)
- Documentación: [Solución de problemas del ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)

### 2.4 Auto Scaling

Auto Scaling mantiene el número de instancias según la carga. Hacen falta un mínimo de dos y subredes en dos zonas. Se puede practicar en el Learner Lab.

- **Qué ves:** una sola instancia, la aplicación cae con carga o el grupo no escala.
- **Dónde miras:** EC2, **Auto Scaling Groups**, pestañas **Activity**, **Monitoring** y **Details** (mínimo, deseado, máximo).
- **Qué tocas:**
    1. Mínimo 2 y subredes en dos zonas.
    2. **Automatic scaling**, política *Target tracking* sobre CPU al 50 %.
    3. Plantilla de lanzamiento correcta y grupo de destino del ALB asociado.
- **Comprobar:** en **Activity** aparece una instancia nueva al subir la carga y el grupo mantiene el mínimo.
- Apuntes: [Auto Scaling](../08-escalado-monitoreo-cierre/tema8.md#auto-scaling)
- Vídeo Santos: [ALB ASG PublicSubnet](https://www.youtube.com/watch?v=GqRMAwo6QRA)
- Documentación: [Target tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)

### 2.5 Registros, alarma y aviso

CloudWatch concentra los registros y las métricas. La alarma avisa por un SNS topic (tema SNS) cuando se cruza el umbral. Se puede practicar en el Learner Lab.

- **Qué ves:** piden encontrar un error en los registros o avisar cuando algo pase.
- **Dónde miras:** CloudWatch, **Logs**, **Log groups**, **Logs Insights**.
- **Qué tocas:**
    1. Logs Insights, elige el grupo y ejecuta:

        ```
        fields @timestamp, @message
        | filter @message like /ERROR/
        | sort @timestamp desc
        | limit 20
        ```

    2. **Alarms**, **Create alarm**: elige la métrica y el umbral.
    3. Acción: SNS topic (Simple Notification Service). Crea una suscripción de correo y confirma el correo recibido.
- **Comprobar:** fuerza la alarma y mira que llega el aviso. Cambia `<ALARMA>` por el nombre de la alarma que acabas de crear:

    ```bash
    aws cloudwatch set-alarm-state --alarm-name <ALARMA> --state-value ALARM --state-reason prueba
    ```

- Apuntes: [Monitorización](../08-escalado-monitoreo-cierre/tema8.md#monitorizacion)
- Vídeo Santos: [CloudWatch - CloudTrail - EventBridge](https://www.youtube.com/watch?v=T_Pz1ksb9ng)
- Documentación: [Analizar registros con Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html), [Alarmas de CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ConsoleAlarms.html)

### 2.6 AccessDenied

AccessDenied sale cuando el rol no tiene la acción o hay un Deny en el recurso. Un Deny gana siempre a un Allow. En el Learner Lab solo puedes practicarlo en parte: no puedes crear usuarios; sí puedes chocar con las denegaciones de LabRole.

- **Qué ves:** `is not authorized to perform: <acción> on resource: <recurso>`.
- **Dónde miras:** quién eres (`aws sts get-caller-identity`), IAM, el rol, **Permissions**, y la política del recurso (bucket).
- **Qué tocas:**
    1. Añade al rol solo la acción y el recurso que dice el mensaje.
    2. Si hay un `Deny` en la política del recurso, quítalo o limítalo: un `Deny` gana siempre.
- **Comprobar:** repite el mismo comando y ya no da error.
- Apuntes: [IAM](../02-seguridad-iam/tema2.md#iam-quien-puede-hacer-que)
- Documentación: [Solucionar errores de acceso denegado](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_access-denied.html)

### 2.7 Lambda que falla

Lambda ejecuta código sin servidor. Si falla, el motivo está en los registros: tiempo, permiso o red. Se puede practicar en el Learner Lab; el rol de la función es LabRole.

- **Qué ves:** error en la ejecución o *Task timed out*.
- **Dónde miras:** Lambda, la función, pestaña **Monitor**, **View CloudWatch logs**. Pestaña **Configuration**: *Timeout*, *Memory*, *Environment variables*, *Permissions*.
- **Qué tocas:**
    1. Lee la última línea de error en los registros.
    2. Sube el *Timeout* si agota el tiempo.
    3. Añade al rol de ejecución el permiso que falte.
    4. Si la función está en una VPC y no responde, falta salida: ver 2.9.
- **Comprobar:** pestaña **Test**, ejecuta y mira el resultado.
- Apuntes: [AWS Lambda](../04-computo-serverless/tema4.md#aws-lambda)
- Vídeo Santos: [Lambda 101](https://www.youtube.com/watch?v=TIeUbq4bCOU)
- Documentación: [Solución de problemas de Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-troubleshooting.html)

### 2.8 Restaurar RDS o DynamoDB

Restaurar RDS o DynamoDB crea un recurso nuevo. Hay que apuntar la aplicación al endpoint o al nombre de tabla nuevos. Se puede practicar en el Learner Lab, pero la restauración consume créditos.

- **Qué ves:** datos borrados o corruptos y piden recuperarlos.
- **Dónde miras:** RDS, **Snapshots** y **Automated backups**. DynamoDB, **Backups** y **Point-in-time recovery**.
- **Qué tocas:**
    1. RDS: **Restore snapshot** o **Restore to point in time**. Crea una instancia **nueva** con otro identificador.
    2. Asigna el mismo grupo de subredes y el SG de la original.
    3. Apunta la aplicación al endpoint nuevo.
    4. DynamoDB: **Restore** crea una tabla nueva. Cambia el nombre de la tabla en la aplicación.
- **Comprobar:** estado `Available` (RDS) o `Active` (DynamoDB) y los datos esperados.
- Apuntes: [RDS](../06-bases-de-datos/tema6.md#relacionales-rds-y-aurora)
- Documentación: [Restaurar RDS a un momento dado](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html), [DynamoDB, recuperación en un momento dado](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery.html)

### 2.9 VPC sin salida o sin acceso a S3

Una subred privada sale a Internet por una NAT, y a S3 puede ir por un endpoint de tipo gateway, sin salir a Internet. Se puede practicar en el Learner Lab.

- **Qué ves:** una instancia privada no llega a Internet o no llega a S3.
- **Dónde miras:** VPC, **Route tables** de la subred: `0.0.0.0/0` hacia NAT (privada) o IGW (pública). La NAT debe estar en una subred pública con ruta al IGW.
- **Qué tocas:**
    1. Añade la ruta que falte.
    2. Para S3 sin Internet: VPC, **Endpoints**, **Create**, servicio `com.amazonaws.us-east-1.s3`, tipo *Gateway*, marca las route tables de las subredes privadas.
- **Comprobar:** `aws s3 ls` desde la instancia funciona y la route table muestra una ruta al endpoint.
- Apuntes: [VPC](../03-redes-entrega-contenido/tema3.md#vpc-tu-red-virtual-en-una-region)
- Vídeo Santos: [VPC Endpoint - S3 - EC2](https://www.youtube.com/watch?v=0LGGCKAWZYo)
- Documentación: [Endpoints de gateway para S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)

### 2.10 Costes

Cost Explorer agrupa el gasto por servicio. No está confirmado que Cost Explorer esté disponible en el Learner Lab. Sí puedes mirar la barra de presupuesto del propio lab.

- **Qué ves:** piden reducir el gasto o encontrar qué recurso es caro.
- **Dónde miras:** Billing and Cost Management, **Cost Explorer**, agrupado por servicio. Después EC2 (instancias paradas con discos, IP elásticas libres), NAT Gateways, snapshots antiguos.
- **Qué tocas:**
    1. Termina o borra lo que no se usa.
    2. Reduce el tamaño de las instancias sobredimensionadas.
    3. Crea un presupuesto en **Budgets** si lo piden.
- **Comprobar:** el recurso desaparece de la lista y el gasto previsto baja.
- Vídeo Santos: [AWS Pricing and Cost](https://www.youtube.com/watch?v=yE_eIvXQaJw)
- Documentación: [Qué es Cost Management](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html)

### 2.11 Cifrado con KMS (Key Management Service)

KMS gestiona las claves de cifrado. Si un objeto no se lee, casi siempre falta `kms:Decrypt` o `GenerateDataKey` en el rol. Se puede practicar en el Learner Lab.

- **Qué ves:** un bucket o disco sin cifrar, o `AccessDenied` con `kms:Decrypt`.
- **Dónde miras:** S3, el bucket, **Properties**, **Default encryption**. KMS (gestión de claves), **Customer managed keys**, política de la clave.
- **Qué tocas:**
    1. Activa **Default encryption** con SSE-KMS (o SSE-S3 si no piden clave propia).
    2. Si falla por la clave: añade `kms:Decrypt` y `kms:GenerateDataKey` al rol, o al rol como usuario de la clave en su política.
- **Comprobar:** sube un objeto y mira que en sus propiedades aparece el cifrado.
- Apuntes: [S3](../05-almacenamiento/tema5.md#amazon-s3)
- Documentación: [Cifrado SSE-KMS en S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)
