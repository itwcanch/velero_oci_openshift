# Velero en OpenShift sobre OCI
## Instalación con OADP, prueba de recuperación y operación
Edición de laboratorio · 15 diciembre 2026 · Bash en Linux · São Paulo

**Objetivo.** Proteger los objetos de una aplicación y el contenido de un PVC de OCI Block Volume. El plugin AWS apunta a la API S3 de OCI. CSI toma el snapshot y el Data Mover con Kopia transfiere los datos a Object Storage. Para este flujo se usa BackupStorageLocation (BSL) y una VolumeSnapshotClass, sin VolumeSnapshotLocation nativa de OCI.

**Evidencia previa.** Con OADP 1.6.2 se observó BSL Available, Backup Completed y DataUpload Completed de 15 bytes. La consola indicó Incompatible. La restauración y los bloques revisados de esta guía aún requieren ejecución en el clúster. La versión observada no constituye una recomendación de soporte.

**Uso.** Ejecuta los bloques en orden en la misma terminal. Revisa la salida de cada paso. Detente ante errores. Los YAML del ZIP son plantillas con variables Bash, usa los bloques completos de la guía para expandirlas. Los recursos de OCI generan costes.

### 1 · Identificar el destino antes de modificarlo

Necesitas oc autenticado con permisos de administración, OCI CLI con perfil DATASTAR si usas las verificaciones CLI, Bash y sha256sum. Helm y OpenSSL se usan únicamente en el anexo VUI.

```bash
umask 077
mkdir -p "$HOME/velero-oci"
cd "$HOME/velero-oci"
N=openshift-adp
REGION=sa-saopaulo-1
BUCKET=ocp-velero
PROFILE=DATASTAR
SNAP=oci-bv-snapclass
oc whoami
oc whoami --show-server
oc get clusterversion version
oc get nodes -L topology.kubernetes.io/region
oc get sc
oc get csidriver
oc get volumesnapshotclass -L velero.io/csi-volumesnapshot-class
oc get csv,subscription -n "$N"
OSNS=$(oci os ns get --profile "$PROFILE" --region "$REGION" --query data --raw-output)
echo "$OSNS"
```

Confirma el API esperado, los nodos Ready y el namespace de Object Storage en Tenancy Details. El perfil DEFAULT del laboratorio apuntaba a Santiago y a otra tenancy. Si no usas OCI CLI, asigna OSNS manualmente con el valor de la consola. No continúes con un valor vacío. Elige una StorageClass cuyo provisioner sea blockvolume.csi.oraclecloud.com.

```bash
read -rp 'StorageClass OCI Block Volume: ' SC
oc get sc "$SC" -o jsonpath='{.provisioner}{"\\n"}'
oc get volumesnapshotclass "$SNAP" -o jsonpath='{.driver}{"\\n"}'
S3URL="https://${OSNS:?}.compat.objectstorage.${REGION}.oraclecloud.com"
echo "$S3URL"
```

Ambos drivers deben coincidir. Compara el endpoint con el disponible para tu región. Esta URL reproduce el laboratorio. Verifica acceso HTTPS desde el clúster a Object Storage, cuotas para volúmenes temporales y snapshots y permisos del CSI para crearlos.

### 2 · Preparar OCI una sola vez

1. En São Paulo abre Storage → Buckets. En Infra_Compartment crea ocp-velero, privado, Standard, con cifrado administrado por Oracle. Si existe, verifica propietario y contenido antes de reutilizarlo.
2. En Identity & Security → Domains → Default crea el grupo y el usuario de servicio velero-oadp. Agrega el usuario al grupo y habilita Customer secret keys. Evita credenciales interactivas para esa cuenta.
3. En Policies crea las siguientes dos sentencias en el compartimento correspondiente o en un ancestro. Ajusta nombres si cambian. La lectura de buckets cubre el compartimento y la gestión de objetos se limita al bucket. Esta última incluye borrado.
   
```text
Allow group 'Default'/'velero-oadp' to read buckets in compartment Infra_Compartment
Allow group 'Default'/'velero-oadp' to manage objects in compartment Infra_Compartment where target.bucket.name='ocp-velero'
```

4. En el usuario genera una Customer Secret Key. Guarda Access Key y Secret Key en un gestor de secretos. El OCID de la credencial no sirve como Access Key. Sustituye las claves expuestas en el historial. Tras comprobar la nueva clave con una escritura, revoca la anterior. Si sospechas uso indebido revócala de inmediato.
5. Verifica el bucket con el perfil administrativo. Este comando confirma el destino. La autenticación S3 se prueba después desde Velero.

```bash
oci os bucket get --profile "$PROFILE" --region "$REGION" -ns "$OSNS" -bn "$BUCKET" --query 'data.name'
```

### 3 · Instalar o conservar OADP

En la consola abre Ecosystem → Software Catalog y busca **OADP Operator**, proveedor Red Hat. Revisa la matriz para tu versión exacta de OpenShift y el soporte del backend. Si aparece Incompatible, detén la instalación nueva y revisa los detalles antes de elegir canal y versión. Succeeded solo informa del estado del CSV. No se ha confirmado una combinación soportada para el clúster 5.0.4 del laboratorio.

Si ya existe una suscripción, revisa su canal y estado. Evita instalar otro operador. Para una instalación nueva selecciona Install, el namespace openshift-adp y aprobación manual. Revisa y aprueba el InstallPlan. Espera a que el CSV quede Succeeded.

```bash
oc get csv,installplan,pods -n "$N"
oc get dpa -A
oc get backupstoragelocations.velero.io -A
oc explain dpa.spec.configuration.velero.defaultSnapshotMoveData
oc explain dpa.spec.configuration.nodeAgent
```

**Reinstalación.** Si existe una DPA, conserva su nombre, Secret, bucket, prefijo y configuración. Guarda una referencia local antes de cambiarla con el comando siguiente, solo si se llama dpa-oci.

```bash
oc get dpa dpa-oci -n "$N" -o yaml > "dpa-previa-$(date +%s).yaml"
```

Si ya funciona y no hay que rotar claves, pasa al paso 6. Para recuperar copias en otro clúster conserva también la contraseña original del repositorio Kopia (Secret velero-repo-credentials si corresponde) en una bóveda externa. Restituye la contraseña antes del primer acceso. No cambies la contraseña de un repositorio existente. Usa un único escritor por bucket/prefijo. En un segundo clúster de recuperación usa accessMode: ReadOnly dentro de backupLocations[].velero y comprueba la sincronización con oc get backups.velero.io -n openshift-adp. Para ensayos independientes usa otro prefijo. No borres el namespace, las CRD ni los backups para reinstalar.

### 4 · Crear o rotar cloud-credentials

El siguiente bloque reemplaza las credenciales del Secret indicado. Confirma primero que pertenece a esta DPA. Lee ambos valores sin mostrarlos, evita archivos temporales y no los guarda en los argumentos del comando. No ejecutes con trazas activas.

```bash
(
  set +x
  set -euo pipefail
  read -rsp 'OCI Access Key: ' AK; echo
  read -rsp 'OCI Secret Key: ' SK; echo
  test -n "$AK" && test -n "$SK" || exit 1
  printf '[default]\\naws_access_key_id=%s\\naws_secret_access_key=%s\\n' "$AK" "$SK" |
    oc create secret generic cloud-credentials -n "$N" --from-file=cloud=/dev/stdin --dry-run=client -o yaml |
    oc apply --server-side -f -
)
oc describe secret cloud-credentials -n "$N"
```

Espera una clave cloud con tamaño no nulo. Si hay conflicto de propiedad del Secret, actualiza su fuente de gestión. En una rotación verifica que Velero use la nueva clave antes de retirar la anterior. Si la configuración montada no se actualiza, programa el reinicio del Deployment sin operaciones en curso.

### 5 · Asociar CSI y crear la DPA

Comprueba que solo haya una clase etiquetada para este driver. Si ya hay otra, revisa su uso antes de modificar etiquetas globales. Para una instalación nueva o una actualización revisada ejecuta lo siguiente.

```bash
oc label volumesnapshotclass "$SNAP" velero.io/csi-volumesnapshot-class=true --overwrite
cat > dpa.yaml <<EOF
apiVersion: oadp.openshift.io/v1alpha1
kind: DataProtectionApplication
metadata:
  name: dpa-oci
  namespace: ${N}
spec:
  configuration:
    velero:
      defaultPlugins: [openshift, aws, csi]
      defaultSnapshotMoveData: true
    nodeAgent:
      enable: true
      uploaderType: kopia
  backupLocations:
    - name: oci-default
      velero:
        provider: aws
        default: true
        objectStorage:
          bucket: ${BUCKET:?}
          prefix: velero
        config:
          region: ${REGION:?}
          s3Url: "${S3URL:?}"
          s3ForcePathStyle: "true"
          checksumAlgorithm: ""
          profile: default
        credential:
          name: cloud-credentials
          key: cloud
EOF
oc apply --dry-run=server -f dpa.yaml
oc diff -f dpa.yaml
```

El código 1 de oc diff indica diferencias. Revisa especialmente que no desaparezcan ubicaciones, plugins ni ajustes existentes. Los parámetros de path style y checksum reproducen la configuración probada en este entorno. Vuelve a validarlos si cambia el plugin.

```bash
oc apply -f dpa.yaml
oc get dpa dpa-oci -n "$N" -o yaml
oc get deploy,ds,pods -n "$N" -o wide
oc get backupstoragelocations.velero.io -n "$N"
```

### 6 · Comprobar disponibilidad

Espera a que el operador cree los recursos. Si la BSL tiene otro nombre, ajusta BSL antes de continuar.

```bash
BSL=oci-default
oc rollout status deploy/velero -n "$N" --timeout=5m
oc rollout status ds/node-agent -n "$N" --timeout=5m
oc wait -n "$N" "backupstoragelocations.velero.io/$BSL" --for=jsonpath='{.status.phase}'=Available --timeout=5m
oc get backuprepositories.velero.io -n "$N"
```

Comprueba condiciones de reconciliación de la DPA, agentes Ready en los nodos elegibles y BSL Available. Puede que aún no haya repositorios antes de la primera copia. Corrige la DPA si hay errores en la ubicación, porque el operador administra la BSL.

### 7 · Crear una aplicación de prueba aislada

Usa una ubicación de escritura. Cada ejecución genera nombres nuevos. Guarda los nombres y el hash fuera del clúster. Si el proyecto ya existe, genera otro identificador. La aplicación solo espera y nunca regenera datos al arrancar.

```bash
ID=$(date -u +%Y%m%d%H%M%S)
SRC=vt-$ID
DST=vr-$ID
BK=b-$ID
RS=r-$ID
mkdir "$ID" && cd "$ID"
declare -p N ID SRC DST BK RS BSL SC > sesion.sh
oc new-project "$SRC"
cat > app.yaml <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: datos
  namespace: ${SRC}
spec:
  storageClassName: ${SC:?}
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 50Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  namespace: ${SRC}
spec:
  replicas: 1
  selector:
    matchLabels: {app: prueba}
  template:
    metadata:
      labels: {app: prueba}
    spec:
      containers:
        - name: app
          image: registry.access.redhat.com/ubi9/ubi-minimal
          command: ["sleep", "infinity"]
          volumeMounts:
            - name: datos
              mountPath: /data
      volumes:
        - name: datos
          persistentVolumeClaim:
            claimName: datos
EOF
oc apply -f app.yaml
oc rollout status deployment/app -n "$SRC" --timeout=10m
oc get pod,pvc -n "$SRC"
```

Espera PVC Bound y pod Ready. Genera 100 MiB desde Linux y escríbelos una sola vez. Conservar el archivo local permite comprobar también la escritura inicial.

```bash
dd if=/dev/urandom of=prueba.bin bs=1M count=100
sha256sum prueba.bin > original.sha256
oc exec -i -n "$SRC" deploy/app -- sh -c 'cat > /data/prueba.bin && sync' < prueba.bin
oc exec -n "$SRC" deploy/app -- cat /data/prueba.bin > lectura.bin &&
  cmp prueba.bin lectura.bin && echo 'Escritura verificada'
```

### 8 · Respaldar el namespace y comprobar la transferencia

```bash
cat > backup.yaml <<EOF
apiVersion: velero.io/v1
kind: Backup
metadata:
  name: ${BK}
  namespace: ${N}
spec:
  includedNamespaces: [${SRC}]
  storageLocation: ${BSL}
  snapshotMoveData: true
  csiSnapshotTimeout: 30m
  ttl: 720h0m0s
EOF
oc create -f backup.yaml
oc wait -n "$N" "backups.velero.io/$BK" --for=jsonpath='{.status.phase}'=Completed --timeout=60m
oc get backups.velero.io "$BK" -n "$N" -o yaml > resultado-backup.yaml
oc get datauploads.velero.io -n "$N" -l "velero.io/backup-name=$BK" -o wide
oc get backuprepositories.velero.io -n "$N"
```

Exige Backup y DataUpload Completed, transferencia no vacía y repositorio Ready. Revisa warnings y errors del YAML. Si el filtro no devuelve filas, lista todos los DataUpload y comprueba su asociación. El TTL equivale a 30 días. El timeout de espera local no cancela un trabajo. En otra terminal puedes seguir la operación con los comandos de diagnóstico del paso 10.

### 9 · Restaurar en un proyecto nuevo y comparar

Para retomar desde otra terminal entra en el directorio de la prueba y ejecuta source ./sesion.sh después de revisar su contenido y el contexto de oc. Confirma que el destino es nuevo. Crea el proyecto para que OpenShift le asigne sus propios valores de seguridad. Si ya existe, detente y selecciona un destino vacío nuevo.

```bash
oc new-project "$DST"
cat > restore.yaml <<EOF
apiVersion: velero.io/v1
kind: Restore
metadata:
  name: ${RS}
  namespace: ${N}
spec:
  backupName: ${BK}
  includedNamespaces: [${SRC}]
  namespaceMapping:
    ${SRC}: ${DST}
  restorePVs: true
EOF
oc create -f restore.yaml
oc wait -n "$N" "restores.velero.io/$RS" --for=jsonpath='{.status.phase}'=Completed --timeout=60m
oc get restores.velero.io "$RS" -n "$N" -o yaml > resultado-restore.yaml
oc get datadownloads.velero.io -n "$N" -o wide
oc rollout status deployment/app -n "$DST" --timeout=10m
oc get pods,pvc -n "$DST"
oc get pvc datos -n "$SRC" -o custom-columns=ORIGEN:.spec.volumeName
oc get pvc datos -n "$DST" -o custom-columns=DESTINO:.spec.volumeName
mkdir recuperado
oc exec -n "$DST" deploy/app -- cat /data/prueba.bin > recuperado/prueba.bin &&
  (cd recuperado && sha256sum -c ../original.sha256)
```

**Aceptación.** Restore y su DataDownload Completed, PVC Bound en otro PV, pod Ready y prueba.bin OK. Inspecciona advertencias del proyecto preexistente. Nunca regeneres el archivo en destino. Si falla, conserva evidencias y repite con otro nombre de Restore y otro destino. Esta prueba valida un fichero estático. Las bases de datos requieren pruebas de consistencia propias.

**Limpieza opcional.** Revisa los dos proyectos y los PV y sus reclaim policies. Solo cuando ya no necesites los datos, elimina exclusivamente los proyectos temporales desde la consola y verifica en OCI la liberación de discos y snapshots. Conserva los resultados y el hash. Deja que Velero gestione la expiración de las copias. No elimines objetos individuales de Kopia.

### 10 · Diagnóstico por etapa

```bash
oc get dpa,backupstoragelocations.velero.io -n "$N" -o yaml
oc logs -n "$N" deploy/velero -c velero --since=30m
oc get datauploads.velero.io,datadownloads.velero.io -n "$N" -o wide
oc get volumesnapshot -A
oc get volumesnapshotcontent
oc get events -n "$N" --sort-by=.lastTimestamp | tail -30
oc describe backups.velero.io "$BK" -n "$N"
oc describe restores.velero.io "$RS" -n "$N"
```

| Síntoma | Acción |
|---|---|
| BSL Unavailable o SignatureDoesNotMatch | Verifica el namespace de Object Storage, región, reloj, par de claves, perfil default del archivo y permisos. Revisa el mensaje de la BSL tras la propagación. No divulgues el Secret. |
| PVC Pending | Describe PVC y pod. Verifica StorageClass, zona, cuota y si el aprovisionamiento espera al consumidor. |
| SnapshotFinalizerError | Comprueba si hubo reintento exitoso y si quedaron recursos temporales. No retires finalizers manualmente. |
| DataUpload en Accepted | Revisa eventos de montaje, CSI, capacidad para el disco temporal y node-agent. |
| DataDownload fallido | Comprueba acceso al repositorio, contraseña original, StorageClass de destino y eventos del PVC. |
| PartiallyFailed | Examina errores por recurso antes de aceptar la prueba. oc wait puede agotar el tiempo aunque el trabajo ya haya fallado. |

### 11 · VUI opcional y separada del respaldo

Solo para instalación nueva en red de administración. Para una release existente revisa helm list -n vui y conserva los secretos de la instalación. No regeneres el token en cada actualización. El chart y la aplicación son de terceros. Revisa RBAC, acceso a Secrets de Helm y restricciones de red antes de exponer el servicio.

```bash
helm repo add seriohub https://seriohub.github.io/velero-helm --force-update
helm repo update
helm show values seriohub/vui --version 1.0.6 > defaults-vui.yaml
oc get ingressclass
oc get ingresses.config.openshift.io cluster -o jsonpath='{.spec.domain}'
H=vui.$(oc get ingresses.config.openshift.io cluster -o jsonpath='{.spec.domain}')
echo "$H"
```

Confirma el dominio de apps, la clase openshift-default y el chart de laboratorio. Crea una contraseña aleatoria alfanumérica de 24 caracteres o más en tu gestor. El bloque la lee sin imprimirla. Los valores se almacenan en el historial interno de Helm.

```bash
(
  set +x
  set -euo pipefail
  read -rsp 'Contraseña nueva de VUI: ' PASS; echo
  [[ $PASS =~ ^[A-Za-z0-9]{24,}$ ]] || exit 1
  TOKEN=$(openssl rand -hex 32)
  helm install vui seriohub/vui --version 1.0.6 -n vui --create-namespace --wait --timeout 10m -f - <<EOF
global:
  veleroNamespace: openshift-adp
auth:
  enabled: true
  mode: BUILT-IN
apiService:
  secret:
    defaultAdminUsername: admin
    defaultAdminPassword: "${PASS}"
    securityTokenKey: "${TOKEN}"
exposure:
  mode: ingress
  ingress:
    ingressClassName: openshift-default
    metadata:
      annotations:
        route.openshift.io/termination: edge
    spec:
      tls:
        - hosts: ["${H}"]
EOF
)
oc get pods,svc,ingress,route -n vui
```

Si el controlador ya creó las rutas correctas, omite el siguiente bloque. En la instalación original faltaban las tres. Si solo falta una, crea únicamente esa ruta después de comprobar host y servicio.

```bash
oc create route edge vui-ui -n vui --service=vui-ui-clusterip-svc --hostname="$H" --path=/ --insecure-policy=Redirect
oc create route edge vui-api -n vui --service=vui-api-clusterip-svc --hostname="$H" --path=/api --insecure-policy=Redirect
oc create route edge vui-ws -n vui --service=vui-api-clusterip-svc --hostname="$H" --path=/ws --insecure-policy=Redirect
oc annotate route vui-ws -n vui haproxy.router.openshift.io/timeout=1h --overwrite
oc get route -n vui
echo "https://$H"
```

Comprueba el certificado con la CA de confianza, inicio de sesión, comunicación de API y WebSocket y visibilidad del Backup y Restore. Si falla la interfaz, comprueba primero los recursos con oc. VUI es independiente del flujo de datos.

### Referencias de consulta

- [Red Hat · OADP y compatibilidad por versión](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/backup_and_restore/oadp-application-backup-and-restore). Referencia de OCP 4.22, no certifica OCP 5.0.
- [Velero · CSI Snapshot Data Movement](https://velero.io/docs/v1.18/csi-snapshot-data-movement/). Consulta la edición correspondiente a la versión que instala tu operador.
- [Oracle · Customer Secret Keys](https://docs.oracle.com/en-us/iaas/Content/Identity/access/working-with-customer-secret-keys.htm).
