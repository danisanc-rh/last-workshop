# Workshop: Creación de Helm Charts desde cero e integración con Argo CD

## Descripción

Este laboratorio tiene como propósito aprender a construir un Helm Chart desde cero, comprender el funcionamiento de las plantillas Go y utilizar las principales funcionalidades de parametrización de Helm.

Posteriormente, se realizará un ejercicio independiente de integración con Red Hat OpenShift GitOps (Argo CD), utilizando un repositorio Git existente para desplegar recursos en OpenShift.

**Importante:** durante este laboratorio no se realizarán commits ni modificaciones en el repositorio Git utilizado por Argo CD. El Helm Chart desarrollado se trabajará localmente.

## Objetivos

Al finalizar el laboratorio, el participante podrá:

- Crear un Helm Chart desde cero.
- Eliminar las plantillas predeterminadas.
- Construir plantillas reutilizables mediante `_helpers.tpl`.
- Configurar valores por defecto en `values.yaml`.
- Implementar condiciones con `if`, `else` y `and`.
- Implementar ciclos mediante `range`.
- Generar manifiestos Kubernetes con `helm template`.
- Validar Charts mediante `helm lint`.
- Crear una aplicación desde la interfaz de Argo CD.
- Conectar Argo CD a un repositorio Git existente.
- Configurar Auto-Sync, Prune y Self Heal.
- Validar el despliegue y la reconciliación de recursos.

## Arquitectura del laboratorio

El laboratorio se divide en dos ejercicios independientes:

### Ejercicio 1: Helm

```text
Equipo local
    |
    v
Creación Helm Chart
    |
    +-- Chart.yaml
    +-- values.yaml
    +-- templates/
          |
          +-- _helpers.tpl
          +-- deployment.yaml
          +-- service.yaml
          +-- hpa.yaml
    |
    v
helm lint
    |
    v
helm template
    |
    v
Validación de manifiestos
```

### Ejercicio 2: Argo CD

```text
Repositorio Git existente
https://github.com/danisanc-rh/workshop-argo.git
              |
              v
           Argo CD
              |
              v
       OpenShift Cluster
              |
              +-- Deployment
              +-- Service
              +-- Pods
```

El segundo ejercicio utiliza los recursos que ya se encuentran en el repositorio. No se publicará el Helm Chart desarrollado en el primer ejercicio.

---

# PARTE I. PRERREQUISITOS

## 1. Herramientas necesarias

Antes de comenzar, debemos verificar que contamos con las herramientas necesarias.

| Herramienta | Propósito |
|---|---|
| Helm 3 | Crear y validar Helm Charts |
| Git | Consultar el repositorio |
| oc CLI | Interactuar con OpenShift |
| OpenShift | Clúster de Kubernetes |
| OpenShift GitOps | Administración mediante Argo CD |

### 1.1. Validar Helm

Ejecutar:

```bash
helm version
```

Resultado esperado: visualizar la versión instalada de Helm.

### 1.2. Validar Git

```bash
git --version
```

### 1.3. Validar conexión con OpenShift

```bash
oc whoami
oc cluster-info
```

El comando `oc whoami` debe mostrar el usuario autenticado.

---

# PARTE II. CREACIÓN DEL HELM CHART

## 2. Crear un Helm Chart

Helm proporciona el comando `helm create` para generar automáticamente la estructura de un Chart.

Ejecutamos:

```bash
helm create backend-chart
```

Este comando crea un directorio denominado `backend-chart` con los archivos y plantillas predeterminadas.

Inspeccionamos su contenido:

```bash
tree backend-chart
```

Explicación de los archivos:

| Archivo | Descripción |
|---|---|
| Chart.yaml | Metadatos del Chart |
| values.yaml | Valores configurables |
| templates/ | Plantillas Kubernetes |
| charts/ | Dependencias de otros Charts |
| _helpers.tpl | Funciones y plantillas reutilizables |

**Actividad:** identificar qué archivos fueron creados automáticamente y qué función cumple cada uno.

## 3. Eliminar las plantillas predeterminadas

En este ejercicio no utilizaremos las plantillas generadas automáticamente.

Eliminamos su contenido:

```bash
rm -rf backend-chart/templates/*
```

Verificamos:

```bash
tree backend-chart
```

La carpeta `templates` debe quedar vacía.

**¿Por qué hacemos esto?**

Queremos comprender cómo se construyen los manifiestos utilizando las funciones de Helm, sin depender de ejemplos preconstruidos.

## 4. Configurar Chart.yaml

Abrimos el archivo:

```bash
vi backend-chart/Chart.yaml
```

Reemplazamos su contenido:

```yaml
apiVersion: v2
name: backend-chart
description: Helm Chart para desplegar una aplicación backend
type: application
version: 0.1.0
appVersion: "1.0.0"
```

Explicación:

- `apiVersion`: identifica la versión del formato del Chart.
- `name`: nombre del Chart.
- `description`: descripción del proyecto.
- `type`: indica que se trata de una aplicación.
- `version`: versión del Helm Chart.
- `appVersion`: versión de la aplicación que se despliega.

**Validación:**

```bash
helm show chart ./backend-chart
```

Este comando permite consultar los metadatos definidos en `Chart.yaml`.

## 5. Configurar values.yaml

El archivo `values.yaml` permite separar la configuración de la aplicación de las plantillas.

Abrimos:

```bash
vi backend-chart/values.yaml
```

Definimos:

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

Explicación de las secciones:

- `nameOverride`: permite modificar el nombre utilizado por las plantillas.
- `deployment`: controla la creación del Deployment y sus réplicas.
- `image`: define la imagen del contenedor.
- `service`: controla la creación y configuración del Service.
- `resources`: define los recursos de CPU y memoria.
- `autoscaling`: configura el comportamiento del HPA.
- `labels`: contiene etiquetas personalizadas.
- `env`: contiene las variables de entorno.

**Actividad:** identificar qué valores pueden modificarse sin necesidad de cambiar los archivos de templates.

## 6. Crear el archivo _helpers.tpl

Los helpers permiten reutilizar fragmentos de plantillas y evitar duplicar código.

Creamos el archivo:

```bash
touch backend-chart/templates/_helpers.tpl
```

Agregamos:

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

Explicación:

- `define`: permite declarar una plantilla reutilizable.
- `include`: invoca una plantilla definida anteriormente.
- `default`: establece un valor alternativo.
- `trunc`: limita la longitud de una cadena.
- `trimSuffix`: elimina un sufijo.
- `replace`: reemplaza caracteres.
- `quote`: agrega comillas.

En este ejemplo creamos tres helpers:

1. `backend-chart.name`: obtiene el nombre del Chart o el valor personalizado.
2. `backend-chart.fullname`: genera un nombre utilizando el nombre de la instalación y el nombre del Chart.
3. `backend-chart.labels`: centraliza las etiquetas comunes.

**Actividad:** identificar qué sucede cuando `nameOverride` tiene un valor y cuando está vacío.

## 7. Crear la plantilla Deployment

El Deployment será responsable de administrar los Pods de nuestra aplicación.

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

Explicación:

1. `if`: controla si se crea el Deployment.
2. `include`: reutiliza los helpers.
3. `.Values`: obtiene los valores configurados.
4. `range`: recorre las etiquetas y variables de entorno.
5. `toYaml`: convierte estructuras a formato YAML.
6. `nindent`: aplica la indentación necesaria.
7. `not`: permite comprobar que el autoscaling está deshabilitado.

Cuando el autoscaling está habilitado, no se genera `spec.replicas`, para permitir que el HPA controle el número de réplicas.

## 8. Crear la plantilla Service

El Service permite exponer la aplicación dentro del clúster.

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

Explicación:

La condición:

```yaml
{{- if and .Values.deployment.enabled .Values.service.enabled }}
```

Indica que el Service solamente será generado cuando ambas condiciones sean verdaderas.

**Actividad:** cambiar `service.enabled` a `false` y verificar que el recurso desaparezca del renderizado.

## 9. Utilizar range para recorrer variables de entorno

En el Deployment utilizamos:

```yaml
env:
  {{- range .Values.env }}
  - name: {{ .name }}
    value: {{ .value | quote }}
  {{- end }}
```

Este ciclo permite recorrer todos los elementos de la lista definida en `values.yaml`.

Agregamos una nueva variable:

```yaml
env:
  - name: APP_NAME
    value: backend
  - name: APP_ENV
    value: development
  - name: LOG_LEVEL
    value: INFO
  - name: JAVA_OPTS
    value: "-Xms256m -Xmx512m"
```

Al ejecutar `helm template`, todas las variables deben aparecer en el manifiesto generado.

## 10. Utilizar range para etiquetas personalizadas

En el Deployment también utilizamos:

```yaml
{{- range $key, $value := .Values.labels }}
{{ $key }}: {{ $value | quote }}
{{- end }}
```

Esto permite generar etiquetas dinámicamente.

Ejemplo:

```yaml
labels:
  environment: dev
  project: helm-workshop
  owner: middleware
  application: backend
```

El resultado será un conjunto de etiquetas dentro del manifiesto.

Las etiquetas personalizadas no deben reemplazar las etiquetas utilizadas por el selector del Deployment.

## 11. Crear la plantilla HorizontalPodAutoscaler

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

El clúster debe disponer de métricas de CPU y los contenedores deben definir sus solicitudes de CPU para que el HPA pueda calcular la utilización.

---

# PARTE III. VALIDACIÓN DEL HELM CHART

## 12. Ejecutar helm lint

Ejecutamos:

```bash
helm lint ./backend-chart
```

Este comando analiza la estructura del Chart y detecta problemas comunes en las plantillas.

Resultado esperado:

```text
==> Linting ./backend-chart

1 chart(s) linted, 0 chart(s) failed
```

Si existen errores, debemos revisar los archivos YAML y las expresiones de Go Templates.

## 13. Ejecutar helm template

El comando `helm template` permite generar los manifiestos Kubernetes sin necesidad de desplegarlos.

Ejecutamos:

```bash
helm template backend-dev ./backend-chart
```

El primer parámetro representa el nombre de la instalación.

El segundo parámetro representa la ubicación local del Helm Chart.

Para guardar el resultado:

```bash
helm template backend-dev ./backend-chart \
  > rendered.yaml
```

Consultamos:

```bash
cat rendered.yaml
```

## 14. Validar condiciones

Modificamos:

```yaml
service:
  enabled: false
```

Ejecutamos:

```bash
helm template backend-dev ./backend-chart
```

Validamos que el Service no aparezca.

Posteriormente, restauramos:

```yaml
service:
  enabled: true
```

## 15. Validar valores por defecto

Modificamos:

```yaml
deployment:
  replicaCount: 4
```

Ejecutamos:

```bash
helm template backend-dev ./backend-chart
```

Validamos que el Deployment tenga cuatro réplicas.

## 16. Validar autoscaling

Modificamos:

```yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 80
```

Ejecutamos:

```bash
helm template backend-dev ./backend-chart
```

Validamos:

- Se genera el HPA.
- El Deployment no contiene `spec.replicas`.
- El HPA referencia el Deployment correcto.

## 17. Validar el Chart completo

Ejecutamos:

```bash
helm lint ./backend-chart

helm template backend-dev ./backend-chart
```

Al finalizar, debemos tener un Chart funcional y validado localmente.

---

# PARTE IV. INTEGRACIÓN CON ARGO CD

## 18. Identificar el repositorio Git

Para este ejercicio utilizaremos el siguiente repositorio:

**Repositorio:**

https://github.com/danisanc-rh/workshop-argo.git

Este repositorio será la fuente de configuración que consumirá Argo CD.

No realizaremos commits, modificaciones ni publicaciones desde el laboratorio.

Antes de crear la aplicación debemos identificar:

- La rama principal del repositorio.
- El directorio que contiene los manifiestos o el Helm Chart.
- El namespace de destino.
- Los recursos que serán desplegados.

El campo Path de Argo CD debe apuntar al directorio correcto.

Si el repositorio contiene manifiestos Kubernetes, Argo CD los detectará como recursos YAML.

Si contiene un Helm Chart, debemos apuntar al directorio que contiene `Chart.yaml`.

## 19. Ingresar a Argo CD

Accedemos a la consola de OpenShift.

Navegamos a:

**Operators → Installed Operators → Red Hat OpenShift GitOps**

Ingresamos a la instancia de Argo CD.

También podemos consultar la ruta mediante CLI:

```bash
oc get routes -n openshift-gitops
```

Identificamos la ruta de Argo CD y accedemos desde el navegador.

Nos autenticamos utilizando las credenciales correspondientes.

## 20. Crear una aplicación en Argo CD

En la consola de Argo CD:

1. Ingresar a Applications.
2. Seleccionar New App.
3. Configurar los parámetros de la aplicación.

| Parámetro | Valor |
|---|---|
| Application Name | backend-dev |
| Project | default |
| Sync Policy | Automatic |
| Repository URL | https://github.com/danisanc-rh/workshop-argo.git |
| Revision | Rama principal del repositorio |
| Path | Directorio que contiene los recursos |
| Cluster URL | https://kubernetes.default.svc |
| Namespace | backend-dev |

**Importante:** los valores de Revision y Path deben corresponder con la estructura real del repositorio. No debemos asumir que la rama se llama `main` ni que los manifiestos están en la raíz.

Si el repositorio es privado, primero debemos registrar sus credenciales en Argo CD.

## 21. Configurar sincronización automática

En la sección SYNC POLICY habilitamos:

### Automatic Sync

Permite que Argo CD sincronice automáticamente los cambios detectados en Git.

### Prune

Permite eliminar los recursos que ya no se encuentran definidos en el repositorio.

### Self Heal

Permite corregir modificaciones manuales realizadas directamente sobre los recursos del clúster.

### Create Namespace

Permite crear automáticamente el namespace de destino cuando todavía no existe.

Se configura mediante la opción de sincronización:

```yaml
CreateNamespace=true
```

Finalmente, hacemos clic en Create.

## 22. Desplegar los recursos

Ingresamos a la aplicación `backend-dev`.

Verificamos que Argo CD haya identificado los recursos.

Si Auto-Sync está habilitado, esperamos la sincronización automática.

También podemos ejecutar Sync manualmente.

El resultado esperado es:

| Recurso | Estado |
|---|---|
| Deployment | Healthy |
| ReplicaSet | Healthy |
| Pods | Running |
| Service | Healthy |
| HPA | Healthy, si existe |

Consultamos desde OpenShift:

```bash
oc get applications -n openshift-gitops
```

Consultamos los recursos:

```bash
oc get all -n backend-dev
```

---

# PARTE V. VALIDACIÓN DE GITOPS

## 23. Prueba de Self Heal

**Objetivo:** comprobar que Argo CD restaura el estado definido en Git cuando se realiza una modificación manual en OpenShift.

### Procedimiento

Primero consultamos los Deployments:

```bash
oc get deployments -n backend-dev
```

Identificamos el nombre del Deployment.

Modificamos manualmente el número de réplicas:

```bash
oc scale deployment <DEPLOYMENT_NAME> \
  --replicas=5 -n backend-dev
```

Ingresamos a Argo CD.

Observamos cómo detecta la diferencia entre el estado deseado y el estado real.

Con Self Heal habilitado, Argo CD debe restaurar el estado definido en Git.

### Resultado esperado

El número de réplicas vuelve a coincidir con la configuración del repositorio.

Nota: la prueba debe realizarse sobre un recurso que esté definido en Git y cuyo campo modificado esté controlado por Argo CD.

## 24. Prueba de Prune

**Objetivo:** comprobar que Argo CD elimina recursos que fueron retirados de la configuración Git.

### Procedimiento

Para esta prueba seleccionamos un recurso que ya exista en el repositorio y que sea seguro retirar durante el laboratorio.

Eliminamos temporalmente su definición del repositorio utilizando la interfaz de GitHub o un cambio previamente preparado por el responsable del workshop.

No realizamos esta modificación desde el equipo local ni publicamos nuestro Helm Chart.

Esperamos que Argo CD detecte el cambio.

Con Prune habilitado, el recurso debe ser eliminado del clúster.

Validamos:

```bash
oc get all -n backend-dev
```

### Resultado esperado

El recurso retirado de Git deja de existir en OpenShift.

**Importante:** esta prueba requiere que exista un recurso que podamos retirar de la fuente Git. Si no se permite modificar el repositorio compartido, podemos observar la funcionalidad con una aplicación de demostración preparada previamente.

## 25. Criterios de aprobación

| Actividad | Criterio de aprobación |
|---|---|
| Creación del Chart | Chart creado correctamente |
| Limpieza | Plantillas predeterminadas eliminadas |
| Helpers | Plantillas reutilizables funcionales |
| Values | Valores configurables correctamente |
| Condiciones | Recursos habilitados y deshabilitados |
| Ciclos | Variables y etiquetas generadas |
| Helm Template | Manifiestos renderizados |
| Helm Lint | Chart validado sin errores |
| Argo CD | Aplicación creada correctamente |
| Git | Repositorio configurado como fuente |
| Auto-Sync | Sincronización automática habilitada |
| Prune | Eliminación de recursos obsoletos |
| Self Heal | Reconciliación de modificaciones manuales |
| OpenShift | Recursos desplegados correctamente |

## 26. Comandos de referencia

| Comando | Descripción |
|---|---|
| `helm create` | Crear Helm Chart |
| `helm lint` | Validar Chart |
| `helm template` | Renderizar plantillas |
| `helm show values` | Consultar valores |
| `helm show chart` | Consultar metadatos |
| `helm install` | Instalar Chart localmente |
| `helm upgrade` | Actualizar instalación |
| `oc get applications` | Consultar aplicaciones Argo CD |
| `oc get pods` | Consultar Pods |
| `oc get deployments` | Consultar Deployments |
| `oc get services` | Consultar Services |

## 27. Documentación oficial

- https://helm.sh/docs/
- https://helm.sh/docs/chart_template_guide/
- https://helm.sh/docs/chart_best_practices/
- https://helm.sh/docs/helm/helm_lint/
- https://helm.sh/docs/helm/helm_template/
- https://argo-cd.readthedocs.io/en/stable/
- https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/

## Resultado final

Al completar el laboratorio, el participante habrá construido un Helm Chart desde cero y comprendido el uso de las principales funcionalidades de las plantillas Helm.

Adicionalmente, habrá creado una aplicación en Argo CD utilizando un repositorio Git existente, configurado políticas de sincronización automática y validado los mecanismos de Prune y Self Heal.

El laboratorio permite comprender dos capacidades complementarias:

- Helm como herramienta de empaquetado y parametrización de aplicaciones Kubernetes.
- Argo CD como herramienta de despliegue declarativo y reconciliación continua mediante GitOps.
