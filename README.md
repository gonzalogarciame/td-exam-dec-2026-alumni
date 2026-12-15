# Despliegue de la API de notas en Kubernetes

Este repositorio despliega en Google Kubernetes Engine (GKE) una API HTTP para
crear, consultar y borrar notas. La API se ejecuta en dos pods y utiliza Redis
como almacén: un pod principal recibe las escrituras y una réplica proporciona
lecturas.
 
## Despliegue automático
 
El workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) se
ejecuta al hacer `push` a la rama `main`. Sus pasos son:

1. Obtiene el código y se autentica en Google Cloud con el secreto
   `GCP_SA_KEY`.
2. Usa las variables de GitHub `GCP_PROJECT_ID`, `GKE_CLUSTER` y `GKE_ZONE`
   para configurar el acceso al clúster.
3. Construye la imagen de la API y publica las etiquetas del commit y `latest`
   en Google Container Registry (`gcr.io`).
4. Aplica los manifiestos de `k8s/` y reinicia el Deployment `api-gw`.

Los pods Redis utilizan directamente `redis:7-alpine`.


## Recursos de Kubernetes y puertos

| Recurso | Réplicas / tipo | Puerto | Función |
| --- | --- | --- | --- |
| `Deployment/api-gw` | 2 pods | `8080/TCP` en el contenedor | Ejecuta la API FastAPI. Sus sondas consultan `/health` (readiness) y `/live` (liveness). |
| `Service/api-gw-svc` | `TBD` | `80/TCP` → `8080/TCP` | Expone la API fuera del clúster mediante un balanceador de GCP. |
| `StatefulSet/redis` | 2 pods | `TBD/TCP` en cada contenedor | Ejecuta Redis. `redis-0` es el principal y recibe escrituras; el segundo pod replica al principal. Cada pod solicita un volumen persistente de `500Mi`. |
| `Service/redis-svc` | `TBD` | `TBD/TCP` → `TBD/TCP` | Acceso interno al servicio Redis para lecturas. El tráfico se distribuye entre los pods seleccionados. |
| `Service/redis-hl-svc` | Headless (`TBD`) | `TBD/TCP` → `TBD/TCP` | Proporciona DNS estable para los pods Redis. |
| `ConfigMap/api-gw-config` | Configuración | — | Define el puerto HTTP `TBD`, los destinos Redis de lectura y escritura y el puerto Redis `TBD`. |
| `Secret/redis-secret` | Credencial | — | Proporciona la contraseña de Redis a los contenedores mediante un fichero montado. |

La API recibe las escrituras de `POST /notes` y `DELETE /notes/{note_id}` a
través del DNS headless del principal. Las lecturas de `GET /notes` y
`GET /notes/{note_id}` usan `redis-svc`. La aplicación también ofrece
`GET /health`, `GET /live` y `GET /info`. El fichero
[`test/tests.http`](test/tests.http) contiene ejemplos de peticiones HTTP.

## Ficheros de Terraform para GKE

Los ficheros Terraform están en `terraform/`. Crean la infraestructura GKE; la
instalación de los recursos Kubernetes se hace después mediante el workflow de
GitHub Actions.

| Fichero | Descripción |
| --- | --- |
| [`terraform/main.tf`](terraform/main.tf) | Declara el clúster GKE y un pool de nodos. El clúster usa la red y subred `default`, elimina el pool predeterminado y desactiva la protección contra borrado. El pool define el tipo y número de nodos, discos de `20 GB` y el scope OAuth `cloud-platform`. |
| [`terraform/providers.tf`](terraform/providers.tf) | Fija el proveedor Google de HashiCorp en la versión `6.5.0` y configura proyecto, región, zona y credenciales. El JSON de credenciales se espera en una ruta relativa fuera del repositorio (`../../tucertificado.json`). |
| [`terraform/variables.tf`](terraform/variables.tf) | Declara las entradas para proyecto, red, región, zona, nombre del clúster, número de nodos y tipo de máquina. |
| [`terraform/terraform.tfvars`](terraform/terraform.tfvars) | Proporciona los valores del entorno incluidos en el repositorio: proyecto `TBD`, zona `europe-west4-a`, región `europe-west4`, clúster `TBD`, 2 nodos y tipo `e2-small`. Ajústalos al entorno antes de aplicar Terraform. |
| [`terraform/outputs.tf`](terraform/outputs.tf) | Expone el nombre del clúster y su endpoint Kubernetes. |


Para aprovisionar el clúster se requiere Terraform/OpenTofu, acceso al proyecto
de GCP y un fichero de credenciales de cuenta de servicio en la ruta indicada
por `providers.tf`. El workflow de Actions, por separado, necesita las
variables y el secreto de GitHub indicados arriba. No almacenes claves privadas
ni contraseñas en el repositorio.
