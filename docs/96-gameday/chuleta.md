---
title: Chuleta para la final del AWS GameDay 2026
description: Orden de ataque, tabla de síntomas y comandos de CloudShell para la final del AWS GameDay, también en PDF de dos caras.
status: new
---

# Chuleta para la final del AWS GameDay 2026

PDF de dos caras A4: [chuleta-aws-gameday-2026.pdf](chuleta-aws-gameday-2026.pdf). Detalle de cada reto en la [preparación para la final](preparacion-final.md).

## Cara A: orden de ataque y síntomas

1. Región `us-east-1`. Pulsa **Listo** y lee qué piden (nombre, ID o ARN, Amazon Resource Name).
2. Preguntas de quiz primero: respóndelas con lo que hay dentro del bucket (cubo).
3. Rol comprometido en S3 (Simple Storage Service): bloquéalo el primero, porque cada minuto sin bloquearlo resta puntos.
4. Retos de un comando, como Object Lock (bloqueo de objetos) o una restauración, y comprobaciones que tardan un minuto: lánzalos y sigue con otro.
5. Sigue con los retos de redes y el resto, de menos a más pasos. Si te atascas, pasa al siguiente y vuelve.

| Síntoma | Dónde mirar | Arreglo |
|---|---|---|
| Rol de IAM (gestión de identidades y accesos) borra objetos o mete señuelos | CloudTrail del bucket `unicorn-cloudtrail-<ACCOUNT_ID>`, `userIdentity.arn` | Revoke active sessions y *Deny* solo a ese rol. Nunca `"Principal": "*"` |
| Pregunta de quiz | `aws s3 ls`, `aws s3 cp bucket/fichero -` | Dato literal. Cuenta solo ficheros originales, no `chaos_file_…` |
| Bucket «seguro» no bloquea | `cat secure.json` antes de aplicar | `Action` `"s3:*"` con `printf '\052'`. No confundir `secure-unicorn-crew` con `unicorn-crew` |
| Bucket no se borra (Object Lock) | Properties, Object Lock en GOVERNANCE | boto3 con `BypassGovernanceRetention=True`. Si `AccessDenied`, quita el *Deny* |
| Pila CloudFormation en `CREATE_FAILED` | Events, primera fila roja | Revisa ID y CIDR (rango de direcciones) en IPAM (gestor de direcciones IP). Borra la pila y recrea con tus ID |
| IPAM rechaza el CIDR | Provision CIDR, máscaras mín. y máx. | **Netmask length**. Mínima = red más grande (23, 24, 25 / 24, 25, 27) |
| Pool (grupo) regional de IPAM demasiado pequeño | Tamaño frente a crecimiento pedido | `/15` si el 35 % sobre 65 536 no cabe en `/16` |
| Producción no sale a Internet (Transit Gateway, TGW) | Route tables (tablas de rutas) del TGW, Public RT (route table pública) de compartidos | Dos route tables: spokes con `0.0.0.0/0` a `att-shared`; shared sin `0.0.0.0/0`. Public RT: `0.0.0.0/0` a IGW (Internet Gateway) |
| Bucle de rutas en el TGW | Una sola route table compartida | Separar spokes y shared. *Attachments* en subredes TGW |
| Dos VPC (Virtual Private Cloud) con el mismo CIDR | VPC, rangos | PrivateLink (conexión privada entre VPC): NLB (Network Load Balancer), endpoint service, endpoint de interfaz. Peering no vale |
| URL de PrivateLink no valida | Destinos del NLB, security group (grupo de seguridad) del endpoint | *healthy*; TCP 80 desde `10.0.0.0/8`; aceptar conexión; `enforce… off` |
| Restaurar objetos | AWS Backup, Restore jobs | Restore al bucket con el rol de Backup. Espera `Completed` |
| Resilience Hub | Aplicación y evaluación | Política, aplicación desde la pila, `Automatically assess daily`, Assess. Entrega el nombre |
| Base de datos abierta | RDS (Relational Database Service), Connectivity y SG | Quita `0.0.0.0/0`. Origen: SG de las instancias |
| Inyección SQL en la web | WAF (Web Application Firewall, cortafuegos de aplicaciones web), Web ACL, región del ALB | Regla administrada SQL database en *Block*, asociada al ALB (Application Load Balancer) |
| ALB devuelve 502 o 503 | Target Groups, Targets, Health checks | Corrige ruta y puerto del health check, SG de instancias, arranca el servicio |
| Auto Scaling no escala | Auto Scaling Groups, Activity | Mínimo 2, dos zonas, *Target tracking* CPU 50 % |
| Hay que avisar de un error | CloudWatch, Logs Insights, Alarms | Alarma y SNS topic (tema SNS, Simple Notification Service) con suscripción confirmada |
| `AccessDenied` | Mensaje (acción y recurso), `aws sts get-caller-identity` | Permiso concreto en el rol. Un *Deny* gana a un *Allow* |
| Lambda falla o *timed out* | Monitor, logs. Configuration | Sube *Timeout*, permiso del rol de ejecución, salida de red |
| Restaurar RDS o DynamoDB | Snapshots y backups, PITR (recuperación a un momento dado) | Restore crea recurso **nuevo**. Cambia endpoint o nombre de tabla en la aplicación |
| Instancia privada sin Internet o sin S3 | Route table de la subred | `0.0.0.0/0` a NAT (traducción de direcciones). Endpoint Gateway de S3 en las route tables privadas |
| Bucket o disco sin cifrar, `kms:Decrypt` denegado | Default encryption, política de la clave de KMS (gestión de claves) | SSE-KMS o SSE-S3. Permisos `kms:Decrypt` y `GenerateDataKey` al rol |
| Gasto alto | Cost Explorer por servicio | Borra o reduce lo que no se usa. Budgets si lo piden |

## Cara B: CloudShell

**Leer buckets** (`<B>` bucket, `<F>` fichero)

```bash
aws s3 ls
aws s3 ls s3://<B>/
aws s3 cp s3://<B>/<F> -
```

**CloudTrail: quién toca el bucket**

```bash
mkdir -p ~/ct
aws s3 cp s3://unicorn-cloudtrail-<ACCOUNT_ID>/ ~/ct --recursive
find ~/ct -name "*.json.gz" -exec zcat {} \; | jq -r '.Records[]? | select(.requestParameters.bucketName=="<B>") | select(.eventName|test("Put|Delete|Copy")) | [.eventTime,.eventName,.userIdentity.arn,.sourceIPAddress] | @tsv' | sort | tail -30
```

El rol sale en `assumed-role/<ROL>/…`. Añade `| cut -f3 | sort | uniq -c` para contarlos.

**Bloquear un rol.** IAM (Identity and Access Management), Roles, `<ROL>`, Revoke active sessions. Después, el *Deny* (Permissions, Bucket policy). Cambia `<ACCOUNT_ID>` por el número de 12 dígitos de tu cuenta (arriba a la derecha en la consola) y `<ROL>` por el nombre del rol que has encontrado en CloudTrail:

```json
{ "Version": "2012-10-17", "Statement": [ {
  "Sid": "BloquearRol", "Effect": "Deny",
  "Principal": { "AWS": "arn:aws:iam::<ACCOUNT_ID>:role/<ROL>" },
  "Action": "s3:*",
  "Resource": [ "arn:aws:s3:::<B>", "arn:aws:s3:::<B>/*" ] } ] }
```

**Aplicar con `printf` (el asterisco) y leer antes**

```bash
S=$(printf '\052')
cat > p.json <<EOF
{"Version":"2012-10-17","Statement":[{"Effect":"Deny","Principal":{"AWS":"arn:aws:iam::<ACCOUNT_ID>:role/<ROL>"},"Action":"s3:${S}","Resource":["arn:aws:s3:::<B>","arn:aws:s3:::<B>/${S}"]}]}
EOF
cat p.json
aws s3api put-bucket-policy --bucket <B> --policy file://p.json
aws s3api get-bucket-policy --bucket <B> --query Policy --output text
```

Si ya había política, añade el *Statement* al existente. No la sustituyas.

**Borrar bucket con Object Lock (saltar GOVERNANCE)**

```bash
python3 -c "
import boto3
b=boto3.resource('s3').Bucket('<B>')
b.object_versions.delete(BypassGovernanceRetention=True)
b.delete()
print('Bucket borrado')
"
```

**AWS Backup: restaurar** (`<VAULT>` backup vault (almacén de copias), `<ARN>` recovery point (punto de recuperación), `<ROLE_ARN>` rol de Backup, `<JSON>` salida de get-recovery-point-restore-metadata)

```bash
export AWS_PAGER=""
aws backup list-backup-vaults
aws backup list-recovery-points-by-backup-vault --backup-vault-name <VAULT>
aws backup get-recovery-point-restore-metadata --backup-vault-name <VAULT> --recovery-point-arn <ARN>
aws backup start-restore-job --recovery-point-arn <ARN> --iam-role-arn <ROLE_ARN> --metadata '<JSON>'
```

**PrivateLink: endpoint y ajuste del NLB** (`<VPC>` VPC de producción, `<SERVICE>` service name, `<S1>` y `<S2>` subredes, `<SG>` SG del endpoint; `<NLB_ARN>` ARN del NLB, `<SG_NLB>` su SG)

```bash
aws ec2 create-vpc-endpoint --vpc-endpoint-type Interface --vpc-id <VPC> --service-name <SERVICE> --subnet-ids <S1> <S2> --security-group-ids <SG>
aws elbv2 set-security-groups --load-balancer-arn <NLB_ARN> --security-groups <SG_NLB> --enforce-security-group-inbound-rules-on-private-link-traffic off
```

La entrega es `http://<DNS_DEL_ENDPOINT>:80`: cambia `<DNS_DEL_ENDPOINT>` por el primer nombre de dominio (DNS) del endpoint.

**Comprobar** (`<ALARMA>` nombre de la alarma, `<ALB_DNS>` DNS del ALB)

```bash
aws sts get-caller-identity
aws cloudwatch set-alarm-state --alarm-name <ALARMA> --state-value ALARM --state-reason prueba
curl -s -o /dev/null -w "%{http_code}\n" "http://<ALB_DNS>/?id=1%27%20OR%20%271%27=%271"
```
