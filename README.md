# Workshop: Creación de Helm Charts desde cero e integración con Argo CD

## 1. Descripción del laboratorio

En este laboratorio aprenderemos a construir un Helm Chart desde cero, utilizando plantillas Go, valores parametrizables, condiciones y ciclos.

Posteriormente, integraremos el Helm Chart con Git y Red Hat OpenShift GitOps (Argo CD) para desplegar los recursos en un clúster de OpenShift mediante GitOps.

## 2. Objetivos

Al finalizar el laboratorio, el participante estará en capacidad de:

- Crear un Helm Chart desde cero.
- Identificar y eliminar las plantillas predeterminadas.
- Construir y utilizar archivos `_helpers.tpl`.
- Definir valores configurables mediante `values.yaml`.
- Implementar condiciones utilizando `if` y `else`.
- Implementar ciclos utilizando `range`.
- Generar manifiestos Kubernetes mediante `helm template`.
- Validar Charts mediante `helm lint`.
- Publicar un Helm Chart en un repositorio Git.
- Crear aplicaciones en Argo CD utilizando Helm.
- Configurar sincronización automática, Prune y Self Heal.
- Validar el despliegue y la reconciliación de recursos.

## 3. Arquitectura del laboratorio

El flujo de trabajo será:

```text
Developer
    |
    v
Helm Chart
    |
    | helm lint
    | helm template
    v
Git Repository
    |
    v
Argo CD
    |
    | Auto Sync
    | Prune
    | Self Heal
    v
OpenShift Cluster
    |
    +-- Deployment
    +-- ReplicaSet
    +-- Pods
    +-- Service
    +-- HorizontalPodAutoscaler
```

## 4. Prerrequisitos

Herramientas necesarias:

| Herramienta | Propósito |
|---|---|
| Helm 3 | Construcción y validación de Charts |
| Git | Control de versiones |
| oc CLI | Interacción con OpenShift |
| OpenShift | Clúster Kubernetes |
| OpenShift GitOps | Administración de aplicaciones mediante Argo CD |

Verificar las instalaciones:

```bash
helm version
git --version
oc version
```

Se requiere acceso al clúster de OpenShift y permisos para crear recursos en el namespace de destino.

---

# PARTE I. CREACIÓN DEL HELM CHART

## 5. Crear un Helm Chart

Ejecutamos el comando:

```bash
helm create backend-chart
```

Inspeccionamos la estructura:

```bash
tree backend-chart
```

Helm genera automáticamente diferentes plantillas y archivos de ejemplo.

## 6. Eliminar las plantillas predeterminadas

Eliminamos el contenido de `templates`:

```bash
rm -rf backend-chart/templates/*
```

Verificamos:

```bash
tree backend-chart
```

El objetivo es construir nuestras propias plantillas sin depender de los ejemplos predeterminados.

## 7. Configurar Chart.yaml

Editamos el archivo `backend-chart/Chart.yaml`:

```yaml
apiVersion: v2
name: backend-chart
description: Helm Chart para desplegar una aplicación backend
type: application
version: 0.1.0
appVersion: "1.0.0"
```

Conceptos:

- `apiVersion`: versión del formato del Chart.
- `name`: nombre del Chart.
- `description`: descripción.
- `type`: tipo de Chart.
- `version`: versión del Chart.
- `appVersion`: versión de la aplicación.

## 8. Configurar values.yaml

Reemplazamos el contenido de `backend-chart/values.yaml`:

```yaml
nameOverride: ""

deployment:
  enabled: true
  replicaCount: 2

image:
  repository: nginx
  tag: "1.27"
  pullPolicy: IfNotPresent

service:
  enabled: true
  type: ClusterIP
  port: 80
  targetPort: 80

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 256Mi

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 80

labels:
  environment: dev
  project: helm-workshop

env:
  - name: APP_NAME
    value: backend
  - name: APP_ENV
    value: development
```

Este archivo centraliza los valores que pueden ser modificados sin necesidad de cambiar las plantillas.

## 9. Crear el archivo _helpers.tpl

Creamos el archivo:

```bash
touch backend-chart/templates/_helpers.tpl
```

Contenido:

```yaml
{{- define "backend-chart.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{- define "backend-chart.fullname" -}}
{{- printf "%s-%s" .Release.Name (include "backend-chart.name" .) | trunc 63 | trimSuffix "-" }}
{{- end }}

{{- define "backend-chart.labels" -}}
helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version | replace "+" "_" }}
app.kubernetes.io/name: {{ include "backend-chart.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}
```

Conceptos:

| Función | Descripción |
|---|---|
| define | Define una plantilla reutilizable |
| include | Invoca otra plantilla |
| default | Establece un valor por defecto |
| trunc | Limita la longitud de un texto |
| trimSuffix | Elimina un sufijo |
| quote | Agrega comillas |
| replace | Reemplaza caracteres |

## 10. Crear la plantilla Deployment

Creamos:

```bash
touch backend-chart/templates/deployment.yaml
```

Contenido:

```yaml
{{- if .Values.deployment.enabled }}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "backend-chart.fullname" . }}
  labels:
    {{- include "backend-chart.labels" . | nindent 4 }}
    {{- range $key, $value := .Values.labels }}
    {{ $key }}: {{ $value | quote }}
    {{- end }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.deployment.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      app.kubernetes.io/name: {{ include "backend-chart.name" . }}
      app.kubernetes.io/instance: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app.kubernetes.io/name: {{ include "backend-chart.name" . }}
        app.kubernetes.io/instance: {{ .Release.Name }}
        {{- range $key, $value := .Values.labels }}
        {{ $key }}: {{ $value | quote }}
        {{- end }}
    spec:
      containers:
        - name: backend
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: 80
              protocol: TCP
          env:
            {{- range .Values.env }}
            - name: {{ .name }}
              value: {{ .value | quote }}
            {{- end }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
{{- end }}
```

Conceptos:

- `.Values`: acceso a los valores configurados.
- `.Release.Name`: nombre de la instalación.
- `include`: reutilización de plantillas.
- `toYaml`: conversión de estructuras a YAML.
- `nindent`: salto de línea e indentación.
- `if`: ejecución condicional.
- `range`: iteración sobre listas y mapas.

La condición del Deployment evita crearlo cuando `deployment.enabled` sea `false`.

También evitamos definir `spec.replicas` cuando el autoscaling está habilitado, para no competir con el HorizontalPodAutoscaler.

## 11. Crear la plantilla Service

Creamos:

```bash
touch backend-chart/templates/service.yaml
```

Contenido:

```yaml
{{- if and .Values.deployment.enabled .Values.service.enabled }}
apiVersion: v1
kind: Service
metadata:
  name: {{ include "backend-chart.fullname" . }}
  labels:
    {{- include "backend-chart.labels" . | nindent 4 }}
spec:
  type: {{ .Values.service.type }}
  ports:
    - name: http
      port: {{ .Values.service.port }}
      targetPort: {{ .Values.service.targetPort }}
      protocol: TCP
  selector:
    app.kubernetes.io/name: {{ include "backend-chart.name" . }}
    app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

La condición permite controlar la creación del Service.

Si `service.enabled` es `false`, Helm no genera este recurso.

## 12. Implementar ciclos con range

En el Deployment utilizamos:

```yaml
env:
  {{- range .Values.env }}
  - name: {{ .name }}
    value: {{ .value | quote }}
  {{- end }}
```

Esto permite recorrer los elementos definidos en `values.yaml`.

Ejemplo:

```yaml
env:
  - name: APP_NAME
    value: backend
  - name: APP_ENV
    value: development
  - name: LOG_LEVEL
    value: INFO
```

También utilizamos `range` para recorrer las etiquetas personalizadas:

```yaml
{{- range $key, $value := .Values.labels }}
{{ $key }}: {{ $value | quote }}
{{- end }}
```

## 13. Crear la plantilla HorizontalPodAutoscaler

Creamos:

```bash
touch backend-chart/templates/hpa.yaml
```

Contenido:

```yaml
{{- if and .Values.deployment.enabled .Values.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "backend-chart.fullname" . }}
  labels:
    {{- include "backend-chart.labels" . | nindent 4 }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "backend-chart.fullname" . }}
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetCPUUtilizationPercentage }}
{{- end }}
```

El HPA solamente se genera cuando:

```yaml
autoscaling:
  enabled: true
```

Importante: el clúster debe disponer de métricas de recursos funcionales para que el HPA pueda calcular el consumo de CPU. En OpenShift se debe validar la disponibilidad de las métricas del clúster.

---

# PARTE II. VALIDACIÓN DEL HELM CHART

## 14. Ejecutar helm template

Este comando permite renderizar las plantillas sin desplegar los recursos.

```bash
helm template backend-dev ./backend-chart
```

Para utilizar un archivo de valores específico:

```bash
helm template backend-dev ./backend-chart \
  -f backend-chart/values.yaml
```

Para sobrescribir valores:

```bash
helm template backend-dev ./backend-chart \
  --set deployment.replicaCount=3
```

Para guardar los manifiestos:

```bash
helm template backend-dev ./backend-chart \
  > rendered.yaml
```

### Actividad 1. Validar condiciones

Modificar `values.yaml`:

```yaml
service:
  enabled: false
```

Ejecutar:

```bash
helm template backend-dev ./backend-chart
```

Validar que el Service no aparezca en el resultado.

### Actividad 2. Validar valores por defecto

Modificar:

```yaml
deployment:
  replicaCount: 4
```

Ejecutar:

```bash
helm template backend-dev ./backend-chart
```

Validar que el Deployment tenga cuatro réplicas cuando el autoscaling esté deshabilitado.

### Actividad 3. Validar ciclos

Agregar nuevas variables de entorno y etiquetas.

Comprobar que todas aparezcan en el manifiesto renderizado.

### Actividad 4. Validar autoscaling

Modificar:

```yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 80
```

Validar:

- Se genera el HPA.
- El Deployment no contiene `spec.replicas`.
- El HPA referencia el Deployment correcto.

## 15. Ejecutar helm lint

Ejecutamos:

```bash
helm lint ./backend-chart
```

Resultado esperado:

```text
==> Linting ./backend-chart

1 chart(s) linted, 0 chart(s) failed
```

`helm lint` permite identificar errores de estructura y problemas comunes en el Chart.

También podemos validar la salida renderizada:

```bash
helm template backend-dev ./backend-chart
```

---

# PARTE III. INTEGRACIÓN CON GIT

## 16. Publicar el Helm Chart en Git

La estructura del repositorio será:

```text
helm-workshop/
└── backend-chart/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── _helpers.tpl
        ├── deployment.yaml
        ├── service.yaml
        └── hpa.yaml
```

Inicializamos Git si todavía no existe:

```bash
git init
git add .
git commit -m "feat: create backend Helm chart"
```

Configuramos el repositorio remoto:

```bash
git remote add origin <REPOSITORY_URL>
```

Publicamos:

```bash
git branch -M main
git push -u origin main
```

**Datos necesarios:**

- URL del repositorio.
- Rama: `main`.
- Ruta del Chart: `backend-chart`.

---

# PARTE IV. INTEGRACIÓN CON ARGO CD

## 17. Ingresar a Argo CD

Accedemos a la consola de OpenShift.

Navegamos a:

**Operators → Installed Operators → Red Hat OpenShift GitOps**

Ingresamos a la instancia de Argo CD.

También podemos consultar la ruta mediante CLI:

```bash
oc get routes -n openshift-gitops
```

Identificamos la ruta de Argo CD y accedemos desde el navegador.

## 18. Crear una aplicación en Argo CD

En la consola de Argo CD:

1. Ingresar a Applications.
2. Seleccionar New App.
3. Configurar los parámetros.

| Parámetro | Valor |
|---|---|
| Application Name | backend-dev |
| Project | default |
| Sync Policy | Automatic |
| Repository URL | `<REPOSITORY_URL>` |
| Revision | main |
| Path | backend-chart |
| Cluster URL | https://kubernetes.default.svc |
| Namespace | backend-dev |

Si el repositorio es privado, debemos configurarlo previamente en Argo CD con sus credenciales.

## 19. Configurar sincronización automática

En la configuración de la aplicación habilitamos:

### Automatic Sync

Permite que Argo CD sincronice automáticamente los cambios detectados en Git.

### Prune

Permite eliminar los recursos que ya no están definidos en el repositorio Git.

### Self Heal

Permite corregir modificaciones realizadas directamente sobre los recursos del clúster, restaurando el estado definido en Git.

### Create Namespace

Permite crear automáticamente el namespace de destino si todavía no existe.

La opción `CreateNamespace=true` se configura como un Sync Option de la aplicación.

Finalmente, hacemos clic en Create.

Nota: el controlador de Argo CD debe tener permisos para crear recursos en el namespace de destino.

## 20. Desplegar los recursos

Ingresamos a la aplicación `backend-dev`.

Verificamos los recursos detectados y esperamos la sincronización.

El resultado esperado es:

| Recurso | Estado |
|---|---|
| Deployment | Healthy |
| ReplicaSet | Healthy |
| Pods | Running |
| Service | Healthy |
| HPA | Healthy, si está habilitado |

Consultamos desde OpenShift:

```bash
oc get applications -n openshift-gitops
```

Consultamos los recursos:

```bash
oc get all -n backend-dev
```

Consultamos el Deployment:

```bash
oc get deployments -n backend-dev
```

Consultamos los Pods:

```bash
oc get pods -n backend-dev
```

---

# PARTE V. PRUEBAS DE GITOPS

## 21. Validar Self Heal

Objetivo: comprobar que Argo CD restaura el estado definido en Git cuando un recurso es modificado manualmente.

### Procedimiento

Primero consultamos el Deployment:

```bash
oc get deployments -n backend-dev
```

Identificamos su nombre y modificamos las réplicas:

```bash
oc scale deployment <DEPLOYMENT_NAME> \
  --replicas=5 -n backend-dev
```

Ingresamos a Argo CD.

Verificamos que detecte la diferencia entre el estado deseado y el estado real.

Con Self Heal habilitado, Argo CD debe restaurar el número de réplicas definido en Git.

### Resultado esperado

El Deployment recupera la configuración definida en `values.yaml`.

## 22. Validar Prune

Objetivo: comprobar que Argo CD elimina recursos que fueron retirados del repositorio Git.

### Procedimiento

Eliminamos el archivo del Service:

```bash
git rm backend-chart/templates/service.yaml
```

Realizamos commit:

```bash
git commit -m "test: remove service resource"
```

Publicamos los cambios:

```bash
git push origin main
```

Esperamos la sincronización automática de Argo CD.

Consultamos los Services:

```bash
oc get services -n backend-dev
```

### Resultado esperado

El Service administrado por Argo CD desaparece del namespace.

### Restaurar el recurso

Restauramos el archivo:

```bash
git revert HEAD
git push origin main
```

Argo CD debe detectar nuevamente el recurso y desplegarlo.

**Precaución:** Prune elimina recursos del clúster. Antes de habilitarlo en producción, se deben revisar las consecuencias de eliminar cada recurso administrado.

---

# PARTE VI. CRITERIOS DE APROBACIÓN

## 23. Validación del laboratorio

| Actividad | Criterio de aprobación |
|---|---|
| Creación del Chart | Chart creado correctamente |
| Limpieza | Plantillas predeterminadas eliminadas |
| Helpers | Plantillas reutilizables funcionales |
| Values | Valores configurables correctamente |
| Condiciones | Recursos habilitados y deshabilitados |
| Ciclos | Variables y etiquetas generadas correctamente |
| Helm Template | Manifiestos renderizados correctamente |
| Helm Lint | Chart sin errores de validación |
| Git | Chart publicado correctamente |
| Argo CD | Aplicación creada desde Git |
| Auto Sync | Cambios de Git sincronizados |
| Prune | Recursos eliminados al retirarlos de Git |
| Self Heal | Cambios manuales revertidos |
| OpenShift | Recursos desplegados correctamente |

## 24. Estructura final del proyecto

```text
helm-workshop/
└── backend-chart/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── _helpers.tpl
        ├── deployment.yaml
        ├── service.yaml
        └── hpa.yaml
```

## 25. Comandos de referencia

| Comando | Descripción |
|---|---|
| `helm create` | Crear un Helm Chart |
| `helm lint` | Validar la estructura del Chart |
| `helm template` | Renderizar las plantillas |
| `helm show values` | Consultar valores |
| `helm show chart` | Consultar metadatos |
| `helm install` | Instalar un Chart |
| `helm upgrade` | Actualizar una instalación |
| `helm uninstall` | Desinstalar una aplicación |
| `oc get applications` | Consultar aplicaciones Argo CD |
| `oc get pods` | Consultar Pods |
| `oc get deployments` | Consultar Deployments |

## 26. Documentación oficial

- [Helm Documentation](https://helm.sh/docs/)
- [Helm Chart Templates](https://helm.sh/docs/chart_template_guide/)
- [Helm Best Practices](https://helm.sh/docs/chart_best_practices/)
- [Helm Lint](https://helm.sh/docs/helm/helm_lint/)
- [Helm Template](https://helm.sh/docs/helm/helm_template/)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/en/stable/)
- [Argo CD Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)

---

## Resultado final

Al completar este laboratorio, el participante habrá construido un Helm Chart desde cero, implementado funcionalidades de parametrización y reutilización de plantillas, y desplegado una aplicación en OpenShift mediante Argo CD.

Además, habrá comprobado cómo funcionan los principios fundamentales de GitOps: estado deseado, sincronización automática, eliminación de recursos obsoletos y reconciliación del estado real del clúster.
