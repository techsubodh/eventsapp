# Kubernetes Crash Course: Components, Roles, and How Everything Works

This guide explains Kubernetes in plain language. It is designed for someone who knows Kubernetes runs containers but wants to understand:

- the control plane;
- `etcd`;
- the API server;
- the scheduler;
- controllers;
- kubelet;
- containerd;
- CNI;
- kube-proxy;
- CoreDNS;
- Services;
- EndpointSlices;
- Ingress;
- AWS Load Balancer Controller;
- worker nodes;
- and what Amazon EKS manages.

The goal is to understand the conversation between components, not memorize names.

---

## 1. The simplest mental model

Think of Kubernetes as a **cluster operating system for containers**.

```mermaid
flowchart LR

    User["You / CI / application"]
    Control["Control plane\nCluster brain"]
    Workers["Worker nodes\nWhere containers run"]
    Pods["Pods\nApplication containers"]

    User -->|"Describe desired state"| Control
    Control -->|"Choose nodes and coordinate"| Workers
    Workers -->|"Start containers"| Pods
    Pods -->|"Application traffic"| Pods
```

The control plane:

- receives requests;
- stores desired state;
- decides where workloads should run;
- watches for problems;
- and repairs differences.

Worker nodes:

- run workloads;
- start containers;
- provide networking;
- report status;
- and keep applications running.

The central Kubernetes loop is:

```text
You describe desired state
  -> control plane stores it
  -> scheduler chooses a node
  -> kubelet starts the Pod
  -> CNI gives the Pod network access
  -> kubelet reports status
  -> controllers repair differences
```

---

## 2. Desired state versus actual state

Kubernetes normally works from desired state.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: example/api:v1
          ports:
            - containerPort: 8080
```

The desired state is:

```text
I want three copies of the api container.
```

The actual state might be:

```text
two Pods running
one Pod pending
one Pod failed
```

Controllers compare desired state with actual state and take action.

If one Pod fails, the Deployment/ReplicaSet controller creates another Pod. If a node dies, the scheduler may place replacement Pods on another node.

> Kubernetes continuously compares what you asked for with what exists, then takes actions to close the gap.

---

## 3. Kubernetes objects

Kubernetes stores objects, not direct container commands.

| Object | Plain-language role |
|---|---|
| Pod | One or more containers that run together |
| Deployment | Keeps a desired number of Pod copies running |
| ReplicaSet | Ensures a requested number of identical Pods exist |
| StatefulSet | Runs stateful Pods with stable identities/order |
| DaemonSet | Runs one selected Pod on matching nodes |
| Job | Runs a task to completion |
| CronJob | Runs Jobs on a schedule |
| Service | Stable virtual access to selected Pods |
| Ingress | HTTP(S) host/path routing rules |
| ConfigMap | Non-secret configuration |
| Secret | Sensitive configuration |
| PersistentVolume | Storage available to the cluster |
| PersistentVolumeClaim | A workload's request for storage |
| Namespace | Logical grouping/isolation boundary |
| NetworkPolicy | Pod-to-Pod traffic rules |
| Node | A worker or control-plane machine |
| EndpointSlice | Real Pod IP and port endpoints for a Service |

The API server stores these objects. Controllers read them and act.

---

## 3A. Workload object definitions and YAML specs

A Kubernetes workload object definition is a YAML or JSON document that asks the Kubernetes API to create or change an object.

The object definition has four common top-level parts:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
```

| Top-level field | Meaning |
|---|---|
| `apiVersion` | Which Kubernetes API and version understands this object |
| `kind` | Which object type this is |
| `metadata` | Object name, namespace, labels, annotations, and other identity data |
| `spec` | Desired state for the object |
| `status` | Current observed state, normally written by controllers |

You normally write `apiVersion`, `kind`, `metadata`, and `spec`. Kubernetes/controllers normally write `status`.

The important rule is:

> `spec` describes what you want. `status` describes what Kubernetes currently observes.

### 3A.1 `apiVersion`

`apiVersion` tells Kubernetes which API schema to use.

Examples:

```text
v1                     core API, used by Pods and Services
apps/v1                Deployments, StatefulSets, DaemonSets
batch/v1               Jobs and CronJobs
networking.k8s.io/v1   Ingress and NetworkPolicy
```

The same kind name can change across API versions. Use the version supported by your Kubernetes/EKS version.

### 3A.2 `kind`

`kind` tells Kubernetes what object you are creating.

Examples:

```text
Pod
Deployment
Service
Ingress
ConfigMap
Secret
PersistentVolumeClaim
NetworkPolicy
```

The API server validates the object according to the `apiVersion` and `kind`.

### 3A.3 `metadata`

`metadata` identifies the object.

```yaml
metadata:
  name: api
  namespace: production
  labels:
    app: api
    tier: backend
  annotations:
    example.com/owner: platform-team
```

| Field | Meaning |
|---|---|
| `name` | Object name in its namespace |
| `namespace` | Logical Kubernetes namespace |
| `labels` | Key/value labels used by selectors and grouping |
| `annotations` | Non-identifying metadata, often controller configuration |
| `generateName` | Prefix for a server-generated name |
| `ownerReferences` | Which object owns/controls this object |

Labels are used for selection. Annotations are normally used by controllers or tools.

### 3A.4 `spec`

`spec` is the desired state.

Each kind has a different `spec` schema.

The `spec` for a Deployment is not the same as the `spec` for a Service. Kubernetes validates the fields for that specific kind.

### 3A.5 `status`

`status` is current observed state.

Example Deployment status might include:

```text
available replicas
ready replicas
updated replicas
conditions
```

You normally do not write `status`. Controllers write it.

---

## 3A.6 Deployment spec

A Deployment manages a ReplicaSet, and the ReplicaSet creates Pods.

Complete example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: production
  labels:
    app: api
spec:
  replicas: 3
  revisionHistoryLimit: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      serviceAccountName: api
      containers:
        - name: api
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/api:v1
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          env:
            - name: LOG_LEVEL
              value: info
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 256Mi
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 20
```

### Deployment fields

| Field | Meaning |
|---|---|
| `spec.replicas` | Desired number of Pod copies |
| `spec.revisionHistoryLimit` | Number of old ReplicaSets kept for rollback |
| `spec.strategy.type` | How updates happen |
| `spec.strategy.rollingUpdate.maxUnavailable` | Maximum unavailable Pods during update |
| `spec.strategy.rollingUpdate.maxSurge` | Maximum extra Pods during update |
| `spec.selector` | Labels that identify Pods managed by this Deployment |
| `spec.template` | Pod template used to create Pods |
| `spec.template.metadata.labels` | Labels applied to each created Pod |
| `spec.template.spec` | Pod specification |

The Deployment selector must match the Pod template labels.

Example:

```yaml
selector:
  matchLabels:
    app: api
template:
  metadata:
    labels:
      app: api
```

This tells Kubernetes:

```text
This Deployment owns Pods labeled app=api.
```

The Deployment controller creates a ReplicaSet. The ReplicaSet creates Pods from `spec.template`.

### Pod template fields

| Field | Meaning |
|---|---|
| `serviceAccountName` | Kubernetes identity used by the Pod |
| `containers` | Containers that run in the Pod |
| `name` | Container name within the Pod |
| `image` | Container image |
| `imagePullPolicy` | When Kubernetes pulls the image |
| `ports` | Declared container ports, mainly documentation/discovery |
| `containerPort` | Port the container listens on |
| `protocol` | TCP, UDP, or SCTP |
| `env` | Environment variables |
| `resources.requests` | Minimum resources requested for scheduling |
| `resources.limits` | Maximum resources the container should use |
| `readinessProbe` | Determines whether the Pod is ready for traffic |
| `livenessProbe` | Determines whether the container should restart |

`containerPort` does not open a firewall port. It declares that the container listens on that port.

`resources.requests` helps the scheduler choose a node.

`resources.limits` constrains container resource use.

The readiness probe controls whether a Pod endpoint is considered ready. A Pod that is not ready is normally removed from Service EndpointSlices.

---

## 3A.7 Pod spec

A Pod is the smallest deployable unit.

A Pod can contain:

- one application container;
- multiple containers that share networking/storage;
- init containers;
- sidecars;
- volumes;
- and a service account.

Minimal Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api
  labels:
    app: api
spec:
  containers:
    - name: api
      image: example/api:v1
      ports:
        - containerPort: 8080
```

Important Pod fields:

| Field | Meaning |
|---|---|
| `spec.containers` | Application containers in the Pod |
| `spec.initContainers` | Containers that run before application containers |
| `spec.restartPolicy` | Always, OnFailure, or Never |
| `spec.nodeSelector` | Simple node label requirement |
| `spec.affinity` | Advanced scheduling affinity/anti-affinity |
| `spec.tolerations` | Allows scheduling onto tainted nodes |
| `spec.serviceAccountName` | Kubernetes service account identity |
| `spec.volumes` | Volumes available to containers |
| `spec.securityContext` | Pod-level security settings |
| `spec.imagePullSecrets` | Credentials for private images |
| `spec.hostNetwork` | Use the node network namespace |
| `spec.dnsPolicy` | DNS behavior |

All containers in a Pod share:

- the Pod network namespace;
- the Pod IP;
- localhost networking;
- and, when configured, volumes.

Containers in the same Pod communicate over `localhost`.

Containers in different Pods communicate by Pod IP or Kubernetes Service.

---

## 3A.8 Service spec

A Service exposes selected Pods through a stable virtual address.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: production
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

| Field | Meaning |
|---|---|
| `spec.type` | ClusterIP, NodePort, LoadBalancer, or ExternalName |
| `spec.selector` | Labels used to find backend Pods |
| `spec.ports` | Port mappings exposed by the Service |
| `spec.ports[].port` | Port clients connect to on the Service |
| `spec.ports[].targetPort` | Port on the selected Pod/container |
| `spec.ports[].protocol` | TCP, UDP, or SCTP |
| `spec.clusterIP` | Requested/assigned ClusterIP |
| `spec.clusterIPs` | Dual-stack ClusterIP list |
| `spec.externalTrafficPolicy` | Preserve or cluster-route external traffic |
| `spec.internalTrafficPolicy` | Internal traffic routing behavior |
| `spec.loadBalancerIP` | Requested load balancer IP, provider dependent |
| `spec.loadBalancerSourceRanges` | Allowed external source ranges |

The example means:

```text
Clients connect to Service api port 80.
The Service selects Pods labeled app=api.
Traffic is sent to selected Pod port 8080.
```

The Service selector and Pod labels connect the objects:

```yaml
Service selector:
  app: api

Pod template labels:
  app: api
```

The Service does not directly know the Pod IP. EndpointSlice controller records ready Pod IP:port endpoints.

### `port` versus `targetPort`

```text
port: 80
targetPort: 8080
```

The client connects to:

```text
Service ClusterIP:80
```

The backend receives:

```text
Pod IP:8080
```

`targetPort` can be a number or named container port.

### `type: LoadBalancer`

```yaml
spec:
  type: LoadBalancer
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 8080
```

AWS Load Balancer Controller can provision an AWS NLB.

The Kubernetes Service remains a Service object. AWS Load Balancer Controller creates/configures the AWS load balancer.

---

## 3A.9 Ingress spec

An Ingress describes HTTP(S) host/path routing.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
spec:
  ingressClassName: alb
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app
                port:
                  number: 80
```

| Field | Meaning |
|---|---|
| `spec.ingressClassName` | Which Ingress controller should handle the object |
| `spec.rules` | Host/path routing rules |
| `spec.rules[].host` | DNS host to match |
| `spec.rules[].http.paths[]` | URL paths |
| `spec.rules[].http.paths[].path` | URL path pattern |
| `spec.rules[].http.paths[].pathType` | Exact, Prefix, or ImplementationSpecific |
| `spec.rules[].http.paths[].backend.service.name` | Backend Kubernetes Service |
| `spec.rules[].http.paths[].backend.service.port.number` | Backend Service port |
| `spec.tls` | TLS hosts and Secret name |
| `metadata.annotations` | Controller-specific configuration |

The Ingress object does not receive traffic. AWS Load Balancer Controller reads it and configures AWS ALB resources.

---

## 3A.10 StatefulSet spec

A StatefulSet is for stateful applications that need stable identity and ordered lifecycle.

Key fields:

| Field | Meaning |
|---|---|
| `spec.serviceName` | Governing headless Service for stable DNS |
| `spec.replicas` | Desired StatefulSet replicas |
| `spec.selector` | Labels identifying managed Pods |
| `spec.template` | Pod template |
| `spec.volumeClaimTemplates` | PVC template per replica |
| `spec.podManagementPolicy` | Ordered or parallel Pod creation |
| `spec.updateStrategy` | RollingUpdate or OnDelete |

StatefulSet Pods normally receive stable names:

```text
db-0
db-1
db-2
```

Each replica can receive its own PersistentVolumeClaim.

---

## 3A.11 DaemonSet spec

A DaemonSet ensures one selected Pod runs on matching nodes.

Key fields:

| Field | Meaning |
|---|---|
| `spec.selector` | Labels identifying managed Pods |
| `spec.template` | Pod template |
| `spec.updateStrategy` | RollingUpdate or OnDelete |
| `spec.minReadySeconds` | Minimum ready time before considered available |

DaemonSets are commonly used for:

- log collectors;
- monitoring agents;
- network plugins;
- security agents;
- and node-level telemetry.

---

## 3A.12 Job and CronJob specs

A Job runs a task to completion.

Key fields:

| Field | Meaning |
|---|---|
| `spec.template` | Pod template for the task |
| `spec.parallelism` | Number of Pods running concurrently |
| `spec.completions` | Number of successful completions required |
| `spec.backoffLimit` | Failed retries before Job failure |
| `spec.ttlSecondsAfterFinished` | Cleanup delay after completion |
| `spec.activeDeadlineSeconds` | Maximum active duration |

A CronJob creates Jobs on a schedule.

Key fields:

| Field | Meaning |
|---|---|
| `spec.schedule` | Cron expression |
| `spec.jobTemplate` | Job definition to create |
| `spec.concurrencyPolicy` | Allow, Forbid, or Replace |
| `spec.successfulJobsHistoryLimit` | Successful Jobs retained |
| `spec.failedJobsHistoryLimit` | Failed Jobs retained |

---

## 3A.13 ConfigMap, Secret, and PersistentVolumeClaim specs

### ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  LOG_LEVEL: info
  APP_MODE: production
```

`data` contains string configuration. Pods can consume it through environment variables or mounted files.

### Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: api-secret
type: Opaque
stringData:
  DB_PASSWORD: example-password
```

`stringData` is convenience input. Kubernetes stores it as encoded Secret data.

Secrets require RBAC/IAM/encryption design.

### PersistentVolumeClaim

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: api-data
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 20Gi
```

| Field | Meaning |
|---|---|
| `spec.accessModes` | How the volume may be mounted |
| `spec.storageClassName` | Which storage provisioner/class |
| `spec.resources.requests.storage` | Requested storage size |
| `spec.volumeName` | Bind to a specific PersistentVolume |

The PVC requests storage. A CSI/storage controller provisions/binds the PersistentVolume.

---

## 3A.14 NetworkPolicy spec

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-policy
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: web
      ports:
        - protocol: TCP
          port: 8080
```

| Field | Meaning |
|---|---|
| `spec.podSelector` | Pods to which the policy applies |
| `spec.policyTypes` | Ingress, Egress, or both |
| `spec.ingress` | Allowed inbound rules |
| `spec.egress` | Allowed outbound rules |
| `spec.ingress[].from` | Allowed sources |
| `spec.ingress[].ports` | Allowed protocols/ports |
| `spec.egress[].to` | Allowed destinations |

NetworkPolicy is allow-list behavior for selected Pods. The CNI/network plugin enforces it.

---

## 3A.15 Which object owns which responsibility

| Object | Owns/defines | Does not own |
|---|---|---|
| Deployment | Desired replica count and Pod template | Container runtime execution |
| ReplicaSet | Exact number of Pod copies | Node selection |
| Pod | Containers, volumes, service account, and Pod-level settings | Stable application DNS |
| Service | Selector, virtual ClusterIP, and port mapping | Backend container process |
| EndpointSlice | Real ready Pod IP:port endpoints | Pod IP assignment |
| Ingress | HTTP host/path routing specification | AWS ALB creation |
| AWS Load Balancer Controller | AWS ALB/NLB creation/configuration | Kubernetes Service ClusterIP |
| ConfigMap | Non-secret configuration data | Secret encryption |
| Secret | Sensitive object data | Automatic secure encryption/rotation |
| PVC | Storage request | Physical storage creation |
| CSI driver | Storage provisioning/mounting | Pod IP assignment |
| NetworkPolicy | Allowed Pod traffic rules | AWS security-group rules |

The architecture becomes easier when you ask:

```text
Who creates this object?
Who watches it?
Who changes the actual state?
Who owns the IP address?
Who owns the traffic rule?
```

---

## 4. Control plane architecture

```mermaid
flowchart LR

    User["kubectl / CI / controller"]
    API["API server\nCentral front door"]
    Etcd["etcd\nCluster database"]
    Scheduler["Scheduler\nChooses a node"]
    Controller["Controller manager\nRepairs desired state"]
    CCM["Cloud controller manager\nCloud integration"]
    Nodes["Worker nodes"]

    User -->|"API request"| API
    API -->|"read/write objects"| Etcd
    Scheduler -->|"watch pending Pods"| API
    Scheduler -->|"bind Pod to node"| API
    Controller -->|"watch objects and repair"| API
    CCM -->|"cloud resource integration"| API
    API -->|"object updates"| Nodes
    Nodes -->|"status / heartbeats"| API
```

| Component | Main role |
|---|---|
| API server | Central front door for Kubernetes API requests |
| etcd | Persistent database for cluster state |
| Scheduler | Chooses a node for a pending Pod |
| Controller manager | Runs controllers that repair desired state |
| Cloud controller manager | Connects Kubernetes to cloud-provider behavior |

The control plane normally does not run application containers. It decides and coordinates.

---

## 5. API server

The API server is the central front door.

Every Kubernetes operation normally passes through it:

```text
kubectl
  -> API server
  -> authentication
  -> authorization
  -> admission
  -> etcd
  -> response
```

The API server:

- accepts HTTPS/REST API requests;
- authenticates the caller;
- authorizes the action;
- runs admission plugins;
- validates objects;
- reads/writes state in etcd;
- serves watches;
- and returns responses.

It does not:

- choose a node;
- start a container;
- assign a Pod IP;
- implement a Service ClusterIP;
- or run application code.

Those jobs belong to the scheduler, kubelet, CNI, kube-proxy, and application.

### Authentication

Authentication asks:

```text
Who are you?
```

Examples include a user certificate, AWS IAM identity through EKS authentication, service account token, or CI identity.

### Authorization

Authorization asks:

```text
Are you allowed to do this?
```

RBAC normally answers:

```text
Can this identity create Pods?
Can this identity read Secrets?
Can this service account update Deployments?
```

### Admission

Admission plugins can:

- add defaults;
- inject sidecars;
- reject unsafe objects;
- enforce policies;
- or add labels.

Admission happens before the object is stored.

---

## 6. `etcd`

`etcd` is the cluster database.

It stores:

- Pods;
- Deployments;
- Services;
- Secrets;
- ConfigMaps;
- Nodes;
- Roles;
- Namespaces;
- and other Kubernetes objects.

The API server reads and writes `etcd`.

The API server is the front door. `etcd` is the database behind it.

```mermaid
flowchart LR

    Kubectl["kubectl"]
    API["API server"]
    Etcd["etcd"]
    Watch["Controller / scheduler watch"]

    Kubectl -->|"create Deployment"| API
    API -->|"validate and store"| Etcd
    Etcd -->|"object changed"| API
    API -->|"watch event"| Watch
```

`etcd` does not start containers, choose nodes, assign Pod IPs, or run application traffic.

It remembers cluster state.

In a production Kubernetes distribution, `etcd` is replicated. In Amazon EKS, AWS manages the control-plane storage and etcd behavior.

---

## 7. Scheduler

The scheduler chooses a node for a pending Pod.

It does not start the container.

```mermaid
flowchart LR

    API["API server"]
    Pending["Pending Pod\nno node assigned"]
    Scheduler["Scheduler"]
    Filter["Filter unsuitable nodes"]
    Score["Score suitable nodes"]
    Node["Chosen worker node"]
    Kubelet["kubelet"]

    API --> Pending
    Pending --> Scheduler
    Scheduler --> Filter
    Filter --> Score
    Score -->|"bind Pod to node"| API
    API --> Node
    Node --> Kubelet
```

The scheduler:

1. watches for Pods with no node;
2. filters nodes that cannot run the Pod;
3. scores suitable nodes;
4. chooses a node;
5. tells the API server to bind the Pod to that node.

It considers CPU/memory, labels, selectors, affinity, taints, tolerations, topology spread, storage, and plugins.

The scheduler chooses a node. Kubelet starts the containers.

---

## 8. Controller manager

The controller manager runs many controllers.

A controller is a loop:

```text
watch desired state
  -> compare with actual state
  -> take action
  -> watch again
```

Examples:

| Controller | What it repairs |
|---|---|
| Deployment controller | Creates/updates ReplicaSets and Pods |
| ReplicaSet controller | Keeps requested number of Pods |
| StatefulSet controller | Keeps stateful Pods ordered/stable |
| DaemonSet controller | Keeps selected Pods on matching nodes |
| Job controller | Runs Jobs to completion |
| EndpointSlice controller | Creates EndpointSlices |
| Namespace controller | Cleans namespace resources |

Example:

```text
Deployment wants 3 Pods
actual state has 2 Pods
  -> ReplicaSet controller creates 1 Pod
```

The scheduler then chooses a node for that new Pod.

---

## 9. Cloud controller manager

The cloud controller manager connects Kubernetes to cloud-provider behavior.

It handles cloud-specific functions such as:

- cloud node lifecycle;
- node metadata;
- route behavior;
- and cloud load-balancer integration.

In EKS, AWS-specific integration is also handled by AWS components and add-ons.

AWS Load Balancer Controller is a Kubernetes add-on, not the cloud controller manager. It creates AWS ALBs/NLBs for Ingress and `LoadBalancer` Services.

---

## 10. Worker node

A worker node is a machine that runs workloads.

On an EC2 worker node:

```mermaid
flowchart LR

    API["API server"]
    Kubelet["kubelet"]
    Runtime["containerd"]
    CNI["Amazon VPC CNI"]
    Proxy["kube-proxy"]
    Pod["Pod containers"]
    ENI["EC2 ENI / node IP"]

    API -->|"Pod assigned to node"| Kubelet
    Kubelet -->|"pull/start containers"| Runtime
    Runtime --> Pod
    Kubelet -->|"configure network"| CNI
    CNI --> ENI
    CNI --> Pod
    API --> Proxy
    Proxy -->|"Service rules"| Pod
    Kubelet -->|"status / heartbeat"| API
```

The worker node contains:

- kubelet;
- container runtime;
- CNI;
- kube-proxy;
- operating system;
- node IP;
- and application Pods.

In EKS, AWS manages the control plane. Customer worker nodes run in the customer's VPC.

---

## 11. Kubelet

Kubelet is the node agent.

It watches the API server for Pods assigned to its node.

For each assigned Pod, kubelet:

1. asks containerd to create containers;
2. asks the CNI to configure networking;
3. mounts volumes;
4. runs probes;
5. monitors health;
6. restarts containers when needed;
7. reports status to the API server.

```mermaid
flowchart LR

    API["API server"]
    Kubelet["kubelet"]
    Runtime["containerd"]
    CNI["CNI"]
    Volume["CSI / volume"]
    Pod["Pod"]

    API -->|"Pod assigned"| Kubelet
    Kubelet -->|"create container"| Runtime
    Runtime --> Pod
    Kubelet -->|"configure network"| CNI
    CNI --> Pod
    Kubelet -->|"mount storage"| Volume
    Volume --> Pod
    Kubelet -->|"status / health"| API
```

Kubelet does not choose a node.

Kubelet does not assign a Pod IP.

Kubelet does not implement a Service ClusterIP.

---

## 12. Container runtime

The container runtime starts and manages containers.

Modern Kubernetes nodes commonly use `containerd`.

The runtime:

- pulls images;
- unpacks images;
- creates container processes;
- manages lifecycle;
- handles logs;
- and creates container namespaces.

Kubelet tells the runtime what to run.

The runtime does not choose a node, assign a Pod IP, or implement Kubernetes Services.

---

## 13. CNI

CNI means Container Network Interface.

The CNI configures Pod networking.

In Amazon EKS, the normal CNI is Amazon VPC CNI.

```mermaid
flowchart LR

    Kubelet["kubelet"]
    CNI["Amazon VPC CNI"]
    ENI["EC2 ENI / subnet"]
    IP["Pod IP"]
    Pod["Pod network interface"]
    VPC["VPC routing"]

    Kubelet -->|"configure Pod network"| CNI
    CNI -->|"request secondary IP/prefix"| ENI
    ENI -->|"address from subnet"| IP
    IP --> Pod
    CNI --> Pod
    Pod --> VPC
```

The CNI:

- creates Pod network interfaces;
- assigns Pod IP addresses;
- configures routes;
- connects Pods to the VPC network;
- and handles ENI/prefix behavior.

In normal EKS VPC CNI IPv4 operation, a Pod IP is normally a real VPC private address.

The CNI does not assign a Kubernetes Service ClusterIP. Kubernetes assigns ClusterIPs.

---

## 14. `kube-proxy`

`kube-proxy` implements Kubernetes Service virtual IP behavior on each node.

It watches Services and EndpointSlices.

```mermaid
flowchart LR

    API["API server"]
    Service["Service ClusterIP\n172.20.10.15"]
    Endpoint["EndpointSlice\n10.0.2.173:8080"]
    Proxy["kube-proxy"]
    Rules["iptables / IPVS / nftables"]
    Pod["Selected Pod"]

    API --> Service
    API --> Endpoint
    Service --> Proxy
    Endpoint --> Proxy
    Proxy --> Rules
    Rules -->|"DNAT virtual -> real"| Pod
```

When a Pod sends to:

```text
172.20.10.15:80
```

`kube-proxy` can translate that to:

```text
10.0.2.173:8080
```

The exact implementation may use iptables, IPVS, or nftables.

The concept is:

> A Service ClusterIP is virtual. `kube-proxy` translates it to a real selected Pod IP.

---

## 15. CoreDNS

CoreDNS provides Kubernetes cluster DNS.

It resolves:

```text
api.default.svc.cluster.local
```

to:

```text
172.20.10.15
```

```mermaid
flowchart LR

    Pod["Application Pod"]
    CoreDNS["CoreDNS\nClusterIP 172.20.0.10"]
    Service["Service api\n172.20.10.15"]
    Upstream["VPC DNS / Route53 Resolver"]

    Pod -->|"query api.default.svc.cluster.local"| CoreDNS
    CoreDNS -->|"answer 172.20.10.15"| Pod
    CoreDNS -->|"non-cluster DNS query"| Upstream
    Service -->|"ClusterIP"| Pod
```

CoreDNS:

- watches Kubernetes Services;
- creates DNS records;
- answers cluster Service names;
- and forwards external DNS queries.

CoreDNS does not assign the ClusterIP. Kubernetes assigns it.

---

## 16. Kubernetes Service

A Kubernetes Service provides stable virtual access to selected Pods.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 8080
```

The Service:

- selects Pods by labels;
- receives a ClusterIP;
- exposes a port;
- and uses EndpointSlices to find real Pod IP:port targets.

The Service object does not run a process.

The ClusterIP is virtual. `kube-proxy` implements it.

### Service types

| Type | Purpose |
|---|---|
| ClusterIP | Internal virtual Service address |
| NodePort | Exposes a port on every node |
| LoadBalancer | Requests an external load balancer |
| ExternalName | DNS alias to an external name |
| Headless | No normal ClusterIP; DNS returns Pod IPs |

In EKS:

- `LoadBalancer` Services can cause AWS Load Balancer Controller to create an NLB;
- Ingress resources can cause it to create an ALB;
- and NodePort can be a load-balancer target in instance mode.

---

## 17. EndpointSlice

An EndpointSlice contains real backend addresses for a Service.

Example:

```text
Service api ClusterIP: 172.20.10.15
EndpointSlice:
  10.0.1.143:8080
  10.0.2.173:8080
```

The EndpointSlice controller watches Services, Pods, labels, readiness, and endpoint changes.

It creates EndpointSlice objects containing real Pod IP:port targets.

`kube-proxy` reads EndpointSlices and programs Service rules.

The EndpointSlice does not assign a Pod IP. It records current ready Pod IPs.

---

## 18. Ingress

An Ingress is a Kubernetes HTTP(S) host/path routing specification.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app
spec:
  ingressClassName: alb
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app
                port:
                  number: 80
```

This says:

```text
Requests for app.example.com/
should go to Service app port 80.
```

The Ingress object does not receive traffic.

An Ingress controller reads it and configures a real entry point.

For EKS, AWS Load Balancer Controller commonly creates/configures an AWS ALB.

---

## 19. AWS Load Balancer Controller

AWS Load Balancer Controller is a Kubernetes add-on.

It watches:

- Ingress resources;
- `LoadBalancer` Services;
- and target group bindings.

It creates/configures:

- ALBs;
- NLBs;
- target groups;
- listeners;
- target registrations;
- and security groups.

The controller is automation. It is not the load balancer.

```mermaid
flowchart LR

    Ingress["Kubernetes Ingress"]
    Service["LoadBalancer Service"]
    Controller["AWS Load Balancer Controller"]
    ALB["AWS ALB"]
    NLB["AWS NLB"]
    Target["Target group"]
    Pod["Pod IP / node IP"]

    Ingress --> Controller
    Service --> Controller
    Controller --> ALB
    Controller --> NLB
    ALB --> Target
    NLB --> Target
    Target --> Pod
```

---

## 20. NetworkPolicy

NetworkPolicy controls Pod-to-Pod traffic.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-policy
spec:
  podSelector:
    matchLabels:
      app: api
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: web
      ports:
        - port: 8080
```

This says:

```text
Pods labeled app=api
accept inbound port 8080
only from Pods labeled app=web.
```

NetworkPolicy is enforced by the CNI/network plugin.

It is separate from:

- security groups;
- NACLs;
- route tables;
- and Kubernetes Services.

---

## 21. ConfigMap and Secret

ConfigMap stores non-secret configuration.

Secret stores sensitive configuration.

Examples:

- application configuration;
- feature flags;
- database host names;
- passwords;
- API keys;
- TLS certificates.

The API server stores the object. Kubelet or a mounted volume delivers it to the Pod.

Secrets require careful IAM, RBAC, encryption, and access design.

---

## 22. Volumes and CSI

Containers are normally ephemeral.

Volumes provide storage.

CSI means Container Storage Interface.

A CSI driver:

- connects Kubernetes to storage;
- creates volumes;
- attaches volumes;
- mounts volumes;
- and deletes volumes.

Example storage:

- Amazon EBS;
- Amazon EFS;
- other storage systems.

The CSI driver does not assign a Pod IP. It provides storage.

---

## 23. Observability components

| Component | Role |
|---|---|
| Metrics Server | CPU/memory metrics for kubectl and HPA |
| kube-state-metrics | Kubernetes object state as metrics |
| Prometheus | Collects/stores metrics |
| Grafana | Visualizes metrics |
| CloudWatch agent | Sends logs/metrics to CloudWatch |
| Fluent Bit | Collects/forwards logs |
| OpenTelemetry collector | Collects traces/metrics/logs |

These components help operators see cluster health, resource use, logs, and traces.

---

## 24. Amazon EKS shared responsibility

Amazon EKS manages the Kubernetes control plane.

AWS manages:

- API server availability;
- control-plane infrastructure;
- control-plane storage;
- Kubernetes control-plane components;
- EKS API endpoint infrastructure;
- and control-plane availability.

The customer normally manages:

- worker nodes or Fargate profiles;
- Kubernetes RBAC;
- workloads;
- Services;
- Ingress;
- add-ons;
- node IAM;
- Pod IAM;
- network configuration;
- security groups;
- route tables;
- and application observability.

The exact shared responsibility depends on EC2 managed node groups, self-managed nodes, Fargate, EKS Auto Mode, and managed add-ons.

---

## 25. A Pod from request to running container

```mermaid
flowchart LR

    User["kubectl / CI"]
    API["API server"]
    Etcd["etcd"]
    Deploy["Deployment controller"]
    RS["ReplicaSet controller"]
    PodObj["Pod object"]
    Scheduler["Scheduler"]
    Node["Worker node"]
    Kubelet["kubelet"]
    Runtime["containerd"]
    CNI["CNI"]
    Pod["Running Pod"]

    User -->|"create Deployment"| API
    API --> Etcd
    API --> Deploy
    Deploy -->|"create ReplicaSet"| API
    API --> RS
    RS -->|"create Pod object"| API
    API --> PodObj
    PodObj --> Scheduler
    Scheduler -->|"choose node and bind"| API
    API --> Node
    Node --> Kubelet
    Kubelet --> Runtime
    Runtime --> Pod
    Kubelet --> CNI
    CNI --> Pod
    Kubelet -->|"report status"| API
```

Natural-language sequence:

1. You create a Deployment.
2. The API server validates and stores it.
3. The Deployment controller creates/updates a ReplicaSet.
4. The ReplicaSet controller creates a Pod object.
5. The scheduler chooses a node.
6. The scheduler binds the Pod to that node.
7. Kubelet sees the assigned Pod.
8. Kubelet asks containerd to pull/start containers.
9. Kubelet asks the CNI to configure networking.
10. The CNI assigns a Pod IP.
11. Kubelet runs probes and reports status.
12. Controllers watch status and repair failures.

The scheduler never starts the container.

Kubelet never chooses the node.

The CNI never chooses the node.

---

## 26. Customer request from Internet to Pod

```mermaid
flowchart LR

    Customer["Customer"]
    DNS["Route53"]
    ALB["AWS ALB"]
    Ingress["Kubernetes Ingress"]
    Controller["AWS Load Balancer Controller"]
    Target["ALB target group"]
    Pod["Application Pod"]

    Customer -->|"DNS query app.example.com"| DNS
    DNS -->|"ALB DNS name"| Customer
    Customer -->|"HTTPS to ALB"| ALB
    Ingress --> Controller
    Controller -->|"configure ALB/listener"| ALB
    ALB -->|"host/path rule"| Target
    Target -->|"real Pod IP:8080"| Pod
```

Natural-language sequence:

1. The customer asks DNS for `app.example.com`.
2. Route53 returns the AWS ALB DNS name.
3. The customer resolves that name to AWS-managed addresses.
4. The customer sends HTTPS to the ALB.
5. The ALB listener receives the request.
6. AWS Load Balancer Controller has configured the ALB from the Kubernetes Ingress.
7. The ALB target group selects a real Pod IP:port target.
8. The packet reaches the application Pod.
9. The application responds.
10. The ALB sends the response to the customer.

The customer never connects to the Kubernetes Service ClusterIP in this flow.

The customer connects to the AWS load balancer.

The ALB targets a real Pod IP or node IP.

---

## 27. Internal Service request

```mermaid
flowchart LR

    PodA["Pod A\n10.0.1.143"]
    DNS["CoreDNS"]
    Service["Service api\nClusterIP 172.20.10.15"]
    Proxy["kube-proxy"]
    Endpoint["EndpointSlice\n10.0.2.173:8080"]
    PodC["Pod C\n10.0.2.173"]

    PodA -->|"query api.default.svc.cluster.local"| DNS
    DNS -->|"answer 172.20.10.15"| PodA
    PodA -->|"TCP 172.20.10.15:80"| Proxy
    Service --> Proxy
    Endpoint --> Proxy
    Proxy -->|"DNAT to 10.0.2.173:8080"| PodC
```

Natural-language sequence:

1. Pod A asks CoreDNS for `api.default.svc.cluster.local`.
2. CoreDNS answers with ClusterIP `172.20.10.15`.
3. Pod A sends to `172.20.10.15:80`.
4. `kube-proxy` sees the ClusterIP rule.
5. `kube-proxy` selects a ready endpoint.
6. `kube-proxy` performs DNAT to the selected real Pod IP:port.
7. The packet reaches Pod C.
8. Pod C responds.
9. Connection tracking/reverse DNAT returns the response to Pod A.

The ClusterIP is virtual. The Pod IP is real.

---

## 28. Combined architecture

```mermaid
flowchart TB

    User["User / CI / customer"]
    DNS["Route53 / CoreDNS"]
    Internet["Internet"]

    subgraph EKS["Amazon EKS"]

        subgraph Control["AWS-managed control plane"]
            Endpoint["EKS API endpoint"]
            API["API server"]
            Etcd["etcd"]
            Scheduler["Scheduler"]
            Controller["Controller manager"]
        end

        subgraph VPC["Customer VPC"]

            subgraph Public["Public subnet"]
                ALB["AWS ALB/NLB"]
                NAT["NAT Gateway"]
                IGW["Internet Gateway"]
            end

            subgraph Private["Private subnet"]
                Node["Worker node"]
                Kubelet["kubelet"]
                Runtime["containerd"]
                CNI["Amazon VPC CNI"]
                Proxy["kube-proxy"]
                PodA["Pod A"]
                PodB["Pod B"]
                CoreDNS["CoreDNS"]
                Service["Kubernetes Service\nClusterIP"]
                Endpoint["EndpointSlice"]
                Ingress["Kubernetes Ingress"]
                LBC["AWS Load Balancer Controller"]
            end

            RT["Route tables / security groups / NACLs"]
            VPCEndpoint["VPC endpoints"]
        end
    end

    AWS["AWS services"]
    External["External Internet service"]
    OnPrem["On-premises network"]

    User -->|"kubectl / CI HTTPS"| Endpoint
    Endpoint --> API
    API --> Etcd
    Scheduler --> API
    Controller --> API

    API -->|"assign Pod to node"| Node
    Node --> Kubelet
    Kubelet --> Runtime
    Runtime --> PodA
    Runtime --> PodB
    Kubelet --> CNI
    CNI --> PodA
    CNI --> PodB

    User -->|"customer HTTPS"| DNS
    DNS --> Internet
    Internet --> ALB
    Ingress --> LBC
    LBC -->|"configure ALB"| ALB
    ALB -->|"real Pod IP target"| PodA

    PodA -->|"Service DNS"| CoreDNS
    CoreDNS -->|"ClusterIP"| Service
    Service --> Proxy
    Endpoint --> Proxy
    Proxy -->|"DNAT to Pod IP"| PodB

    PodA --> RT
    RT --> NAT
    NAT --> IGW
    IGW --> External

    PodA --> VPCEndpoint
    VPCEndpoint --> AWS

    PodA --> RT
    RT --> OnPrem

    Node --> RT
    PodA --> RT
    PodB --> RT
    ALB --> RT
```

The combined architecture is the full conversation:

- API server receives desired state.
- `etcd` stores it.
- controllers notice differences.
- scheduler chooses a node.
- kubelet starts containers.
- CNI assigns Pod IPs.
- kube-proxy implements Service ClusterIPs.
- CoreDNS resolves Service names.
- AWS Load Balancer Controller connects Kubernetes routing to AWS load balancers.
- route tables/network filters control reachability.
- NAT provides Internet egress.
- VPC endpoints provide private AWS-service access.

---

## 29. Final mental model

Kubernetes has five main conversations:

1. **You to the API server**
   - You describe desired state.
   - The API server validates/stores it.

2. **Controllers to the API server**
   - Controllers watch desired state.
   - They create/update objects to repair differences.

3. **Scheduler to kubelet**
   - Scheduler chooses a node.
   - Kubelet starts containers.

4. **CNI to the Pod**
   - CNI assigns a real Pod IP.
   - Pod joins the VPC network.

5. **Service DNS to kube-proxy**
   - CoreDNS resolves a Service name.
   - ClusterIP is virtual.
   - kube-proxy DNATs to a real Pod IP.

The most important rule:

> The control plane remembers and coordinates. Worker nodes execute. CNI assigns Pod IPs. kube-proxy implements Service virtual IPs. AWS Load Balancer Controller connects Kubernetes routing to AWS load balancers.