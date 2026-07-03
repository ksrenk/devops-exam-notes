# devops-exam-notes

Below is a **LO4 + LO5 exam cheat sheet** focused on the commands, checks, and explanations you are likely to need. LO4 is mostly Kubernetes practical work, while LO5 is troubleshooting and “find the mistake, fix it, explain it.”  

---

# LO4 Cheat Sheet — Kubernetes Practical Commands

## Exam answer structure

For practical Kubernetes tasks, answer like this:

```text
1. Create/apply the resource.
2. Verify it with kubectl get / describe / logs.
3. Explain what the resource does.
```

For troubleshooting tasks, answer like this:

```text
Symptom → command to diagnose → root cause → fix → explanation
```

---

# 1. Deployments

LO4 starts with creating, scaling, updating, rolling back, and explaining Deployments. 

## Create a Deployment imperatively

```bash
kubectl create deployment web --image=nginx:1.25 --replicas=3
```

Verify:

```bash
kubectl get deployments
kubectl get pods -l app=web
kubectl get rs
```

Explanation:

```text
A Deployment manages ReplicaSets, and ReplicaSets manage Pods.
The Deployment keeps the desired number of replicas running.
```

---

## Export generated YAML

```bash
kubectl create deployment web \
  --image=nginx:1.25 \
  --replicas=3 \
  --dry-run=client \
  -o yaml > web-deployment.yaml
```

Explanation:

```text
--dry-run=client creates the manifest without applying it.
-o yaml outputs the resource definition as YAML.
```

---

## Apply YAML

```bash
kubectl apply -f web-deployment.yaml
```

Verify:

```bash
kubectl get deploy web
kubectl describe deploy web
```

---

## Scale a Deployment

Method 1 — command:

```bash
kubectl scale deployment web --replicas=5
```

Method 2 — edit YAML:

```yaml
spec:
  replicas: 5
```

Then:

```bash
kubectl apply -f web-deployment.yaml
```

Verify:

```bash
kubectl get deploy web
kubectl get pods -l app=web
kubectl get rs
```

Explanation:

```text
Scaling changes the desired number of Pods. The Deployment creates or removes Pods through its ReplicaSet.
```

---

# 2. Rolling updates and rollback

## Update image

```bash
kubectl set image deployment/web nginx=nginx:1.27
```

Watch rollout:

```bash
kubectl rollout status deployment/web
```

Check history:

```bash
kubectl rollout history deployment/web
```

Rollback:

```bash
kubectl rollout undo deployment/web
```

Verify:

```bash
kubectl describe deployment web
kubectl get pods -l app=web
```

Explanation:

```text
A rolling update gradually replaces old Pods with new Pods.
Rollback returns the Deployment to the previous revision.
```

---

## Add a change cause

```bash
kubectl annotate deployment web \
  kubernetes.io/change-cause="Updated nginx from 1.25 to 1.27"
```

Then:

```bash
kubectl rollout history deployment/web
```

Explanation:

```text
The CHANGE-CAUSE column explains why a rollout revision was created.
```

---

## RollingUpdate strategy

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

Explanation:

```text
maxSurge: 1 allows one extra Pod above the desired replica count during update.
maxUnavailable: 0 means Kubernetes keeps all required replicas available during the update.
```

---

## Recreate strategy

```yaml
strategy:
  type: Recreate
```

Explanation:

```text
Recreate stops old Pods before starting new Pods.
Use it when two versions cannot run at the same time, for example when using a database migration that is not backward compatible.
```

---

## Revision history limit

```yaml
spec:
  revisionHistoryLimit: 3
```

Explanation:

```text
Kubernetes keeps only 3 old ReplicaSets for rollback.
Lower values save resources but reduce rollback options.
```

---

## Broken image rollout

```bash
kubectl set image deployment/web nginx=nginx:does-not-exist
kubectl rollout status deployment/web
kubectl get pods
kubectl describe pod <pod-name>
```

Explanation:

```text
The rollout gets stuck because the new image cannot be pulled.
Old Pods continue serving traffic because the new Pods never become ready.
```

Fix:

```bash
kubectl set image deployment/web nginx=nginx:1.27
```

---

# 3. Image pull secrets

LO4 asks what resource is needed to pull from Docker Hub as an authenticated user. 

## Create Docker registry Secret

```bash
kubectl create secret docker-registry regcred \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=<username> \
  --docker-password=<password> \
  --docker-email=<email>
```

Use in Pod/Deployment:

```yaml
spec:
  imagePullSecrets:
    - name: regcred
```

Or patch default ServiceAccount:

```bash
kubectl patch serviceaccount default \
  -p '{"imagePullSecrets":[{"name":"regcred"}]}'
```

Explanation:

```text
The needed resource is a docker-registry Secret.
It stores registry credentials so Kubernetes can pull private or authenticated images.
```

---

# 4. Labels and selectors

## List Pods belonging to a Deployment

```bash
kubectl get pods -l app=web
```

Show labels:

```bash
kubectl get pods --show-labels
```

Explain relationship:

```text
Deployment selector matches ReplicaSet selector.
ReplicaSet selector matches Pod labels.
If selectors and labels do not match, the controller cannot manage the Pods correctly.
```

Example selector:

```yaml
selector:
  matchLabels:
    app: web
template:
  metadata:
    labels:
      app: web
```

---

# 5. Expose a Deployment

LO4 includes exposing Deployments and explaining Services. 

```bash
kubectl expose deployment web --port=80 --target-port=80
```

Verify:

```bash
kubectl get svc
kubectl describe svc web
kubectl get endpoints web
```

Explanation:

```text
kubectl expose creates a Service.
The Service selector is derived from the Deployment’s Pod labels.
```

---

# 6. Sidecar container

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sidecar-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: sidecar-demo
  template:
    metadata:
      labels:
        app: sidecar-demo
    spec:
      containers:
        - name: main
          image: nginx
        - name: sidecar
          image: busybox
          command: ["sh", "-c", "while true; do echo sidecar; sleep 10; done"]
```

Explanation:

```text
Containers in the same Pod share the same network namespace.
They can communicate over localhost and can share volumes.
```

---

# 7. Basic Pod

LO4 asks about bare Pods and how they differ from Deployment-managed Pods. 

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: busybox-pod
spec:
  containers:
    - name: busybox
      image: busybox
      command: ["sleep", "1d"]
```

Apply:

```bash
kubectl apply -f pod.yaml
```

Verify:

```bash
kubectl get pod busybox-pod
kubectl describe pod busybox-pod
```

Explanation:

```text
A bare Pod is not recreated when deleted.
A Deployment-managed Pod is recreated by the ReplicaSet.
```

---

# 8. StatefulSet

LO4 includes StatefulSets, stable Pod names, headless Services, and PVC behavior. 

## Headless Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis-headless
spec:
  clusterIP: None
  selector:
    app: redis
  ports:
    - port: 6379
```

## StatefulSet

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
spec:
  serviceName: redis-headless
  replicas: 3
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7
          ports:
            - containerPort: 6379
```

Verify:

```bash
kubectl get pods
kubectl get svc redis-headless
```

Expected Pod names:

```text
redis-0
redis-1
redis-2
```

Explanation:

```text
StatefulSets provide stable Pod names and ordered creation/deletion.
They are used for stateful applications.
```

---

# 9. DaemonSet

LO4 asks why exactly one Pod runs per node. 

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels:
      app: node-agent
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      containers:
        - name: agent
          image: busybox
          command: ["sleep", "1d"]
```

Verify:

```bash
kubectl get daemonset
kubectl get pods -o wide
```

Explanation:

```text
A DaemonSet runs one Pod on every matching node.
It is useful for log collectors, monitoring agents, or node-level services.
```

---

# 10. Job

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: compute-job
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: compute
          image: busybox
          command: ["sh", "-c", "echo result: $((2+2))"]
```

Verify:

```bash
kubectl get jobs
kubectl get pods
kubectl logs job/compute-job
```

Explanation:

```text
A Job runs a task until it completes successfully.
```

---

# 11. CronJob

LO4 includes CronJobs, suspending them, and manually running Jobs from them. 

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: date-job
spec:
  schedule: "* * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: date
              image: busybox
              command: ["date"]
```

Verify:

```bash
kubectl get cronjobs
kubectl get jobs
```

Suspend:

```bash
kubectl patch cronjob date-job -p '{"spec":{"suspend":true}}'
```

Resume:

```bash
kubectl patch cronjob date-job -p '{"spec":{"suspend":false}}'
```

Run manually:

```bash
kubectl create job manual-date-job --from=cronjob/date-job
```

Explanation:

```text
A CronJob creates Jobs on a schedule.
Suspending stops new Jobs from being created.
```

---

# 12. ConfigMaps

LO4 includes mounting ConfigMaps as volumes and using `subPath`. 

## Create ConfigMap

```bash
kubectl create configmap app-config \
  --from-literal=APP_MODE=prod \
  --from-literal=LOG_LEVEL=info
```

Check:

```bash
kubectl get configmap app-config -o yaml
```

## Use ConfigMap as environment variables

```yaml
envFrom:
  - configMapRef:
      name: app-config
```

## Mount ConfigMap as files

```yaml
volumes:
  - name: config-vol
    configMap:
      name: app-config
containers:
  - name: app
    image: busybox
    command: ["sleep", "1d"]
    volumeMounts:
      - name: config-vol
        mountPath: /config
```

Verify inside Pod:

```bash
kubectl exec -it <pod> -- ls /config
kubectl exec -it <pod> -- cat /config/APP_MODE
```

Explanation:

```text
When mounted as a volume, each ConfigMap key becomes a file.
```

---

## Mount one ConfigMap key with subPath

```yaml
volumeMounts:
  - name: config-vol
    mountPath: /app/config.txt
    subPath: APP_MODE
```

Explanation:

```text
subPath mounts one key to one specific path.
Caveat: subPath mounts do not receive automatic updates like normal ConfigMap volume mounts.
```

---

# 13. Secrets

LO4 includes generic Secrets, file Secrets, TLS Secrets, image pull Secrets, and Secret mounts. 

## Create generic Secret

```bash
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=secret123
```

Check:

```bash
kubectl get secret db-secret -o yaml
```

Explanation:

```text
Secret values are base64-encoded, not automatically encrypted.
```

Decode value:

```bash
echo '<base64-value>' | base64 -d
```

---

## Use Secret as environment variables

```yaml
envFrom:
  - secretRef:
      name: db-secret
```

Or one key:

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: password
```

---

## Mount Secret as volume

```yaml
volumes:
  - name: secret-vol
    secret:
      secretName: db-secret
containers:
  - name: app
    image: busybox
    command: ["sleep", "1d"]
    volumeMounts:
      - name: secret-vol
        mountPath: /secret
        readOnly: true
```

Verify:

```bash
kubectl exec -it <pod> -- ls -l /secret
kubectl exec -it <pod> -- cat /secret/password
```

Explanation:

```text
Secret volume mounts are usually safer than environment variables because env vars can be exposed through process inspection or logs.
```

---

## Create Secret from files

```bash
kubectl create secret generic cert-secret \
  --from-file=cert.pem \
  --from-file=key.pem
```

Explanation:

```text
The resulting Secret keys are the file names: cert.pem and key.pem.
```

---

## Create TLS Secret

```bash
kubectl create secret tls tls-secret \
  --cert=tls.crt \
  --key=tls.key
```

Explanation:

```text
A kubernetes.io/tls Secret is commonly used by Ingress controllers for HTTPS certificates.
```

---

## Mount only one Secret key

```yaml
volumes:
  - name: secret-vol
    secret:
      secretName: db-secret
      items:
        - key: password
          path: db-password.txt
```

Explanation:

```text
items allows only selected Secret keys to be mounted.
```

---

# 14. Volumes and storage

LO4 includes StorageClasses, PVs, PVCs, emptyDir, read-only mounts, and PVC behavior. 

## List storage resources

```bash
kubectl get storageclass
kubectl get pv
kubectl get pvc
```

---

## Create PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

Apply:

```bash
kubectl apply -f pvc.yaml
kubectl get pvc
```

Use in Pod:

```yaml
volumes:
  - name: data
    persistentVolumeClaim:
      claimName: data-pvc
```

Explanation:

```text
A PVC requests persistent storage.
The Pod uses the PVC without needing to know the actual storage backend.
```

---

## emptyDir shared volume

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-volume-pod
spec:
  volumes:
    - name: shared-data
      emptyDir: {}
  containers:
    - name: writer
      image: busybox
      command: ["sh", "-c", "echo hello > /data/file.txt && sleep 1d"]
      volumeMounts:
        - name: shared-data
          mountPath: /data
    - name: reader
      image: busybox
      command: ["sleep", "1d"]
      volumeMounts:
        - name: shared-data
          mountPath: /data
```

Verify:

```bash
kubectl exec -it shared-volume-pod -c reader -- cat /data/file.txt
```

Explanation:

```text
emptyDir is created when the Pod starts and deleted when the Pod is removed.
Containers in the same Pod can share it.
```

---

## emptyDir size limit

```yaml
volumes:
  - name: cache
    emptyDir:
      sizeLimit: 500Mi
```

Explanation:

```text
If the container exceeds the sizeLimit, writes may fail or the Pod may be evicted depending on node pressure and configuration.
```

---

## Read-only volume mount

```yaml
volumeMounts:
  - name: config-vol
    mountPath: /config
    readOnly: true
```

Test:

```bash
kubectl exec -it <pod> -- sh
echo test > /config/test.txt
```

Expected:

```text
Write is rejected because the mount is read-only.
```

---

# 15. initContainer

LO4 asks about using an initContainer to prepare data before the main container starts. 

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  volumes:
    - name: data
      emptyDir: {}
  initContainers:
    - name: init
      image: busybox
      command: ["sh", "-c", "echo prepared > /data/file.txt"]
      volumeMounts:
        - name: data
          mountPath: /data
  containers:
    - name: app
      image: busybox
      command: ["sleep", "1d"]
      volumeMounts:
        - name: data
          mountPath: /data
```

Verify:

```bash
kubectl exec -it init-demo -- cat /data/file.txt
```

Explanation:

```text
initContainers run before the main container.
They must complete successfully before the app starts.
```

---

# 16. Services and networking

LO4 includes ClusterIP, NodePort, LoadBalancer, headless Services, EndpointSlices, DNS, and Service troubleshooting. 

## ClusterIP Service

```bash
kubectl expose deployment web --name=web-svc --port=80 --target-port=80
```

Verify:

```bash
kubectl get svc web-svc
kubectl get endpoints web-svc
```

Explanation:

```text
ClusterIP exposes the app only inside the cluster.
Other Pods can reach it by Service name.
```

---

## DNS test from debug Pod

```bash
kubectl run tmp --rm -it --image=busybox -- sh
```

Inside:

```sh
nslookup web-svc
wget -qO- http://web-svc
```

FQDN format:

```text
web-svc.<namespace>.svc.cluster.local
```

Cross-namespace example:

```sh
wget http://web-svc.default.svc.cluster.local
```

Explanation:

```text
Short Service names work in the same namespace.
For another namespace, use the full DNS name.
```

---

## NodePort Service

```bash
kubectl expose deployment web \
  --name=web-nodeport \
  --type=NodePort \
  --port=80 \
  --target-port=80
```

Verify:

```bash
kubectl get svc web-nodeport
```

Access with Minikube:

```bash
minikube service web-nodeport --url
```

Or:

```bash
minikube ip
curl http://<minikube-ip>:<nodePort>
```

Explanation:

```text
NodePort exposes the Service on a port of every node.
```

---

## LoadBalancer Service on Minikube

```bash
kubectl expose deployment web \
  --name=web-lb \
  --type=LoadBalancer \
  --port=80 \
  --target-port=80
```

Check:

```bash
kubectl get svc web-lb
```

On Minikube, run:

```bash
minikube tunnel
```

Explanation:

```text
On cloud Kubernetes, LoadBalancer creates a cloud load balancer.
On Minikube, EXTERNAL-IP stays pending unless minikube tunnel is used.
```

---

## Headless Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis-headless
spec:
  clusterIP: None
  selector:
    app: redis
  ports:
    - port: 6379
```

Explanation:

```text
A headless Service has no virtual ClusterIP.
It returns individual Pod DNS records, useful for StatefulSets.
```

---

## Service ports explained

```yaml
ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080
```

Explanation:

```text
port = Service port inside the cluster.
targetPort = container port where the app listens.
nodePort = external node port used by NodePort Services.
```

---

## Port-forward

Forward to Service:

```bash
kubectl port-forward svc/web-svc 8080:80
```

Forward to Pod:

```bash
kubectl port-forward pod/<pod-name> 8080:80
```

Explanation:

```text
Port-forward to a Service routes through the Service.
Port-forward to a Pod connects directly to that specific Pod.
```

---

## Inspect Endpoints / EndpointSlices

```bash
kubectl get endpoints web-svc
kubectl get endpointslice
kubectl describe svc web-svc
```

Explanation:

```text
Endpoints are populated from Pods that match the Service selector and are Ready.
If endpoints are empty, the Service will not route traffic.
```

---

## Service troubleshooting order

Memorize this:

```text
Pod running → Service exists → endpoints populated → DNS resolves → correct port
```

Commands:

```bash
kubectl get pods --show-labels
kubectl get svc
kubectl describe svc <service>
kubectl get endpoints <service>
kubectl run tmp --rm -it --image=busybox -- sh
nslookup <service>
wget http://<service>:<port>
```

---

# 17. Probes

LO4 includes liveness, readiness, startup probes, and default probe behavior. 

## HTTP liveness probe

```yaml
livenessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 5
  periodSeconds: 10
```

Explanation:

```text
If liveness fails, Kubernetes restarts the container.
```

---

## TCP readiness probe

```yaml
readinessProbe:
  tcpSocket:
    port: 6379
  initialDelaySeconds: 5
  periodSeconds: 10
```

Explanation:

```text
If readiness fails, the Pod keeps running but is removed from Service endpoints.
```

---

## Startup probe

```yaml
startupProbe:
  httpGet:
    path: /
    port: 80
  failureThreshold: 24
  periodSeconds: 5
```

Explanation:

```text
24 × 5 seconds = 120 seconds startup budget.
Startup probe protects slow-starting apps from being killed too early.
```

---

## No probes defined

```text
If no probes are defined, Kubernetes assumes the container is healthy as long as the process is running.
It does not know whether the application is actually ready to serve traffic.
```

---

# 18. Resource requests and limits

LO4 includes CPU/memory requests and limits. 

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

Verify:

```bash
kubectl describe pod <pod>
kubectl get pod <pod> -o yaml
```

Explanation:

```text
requests are used for scheduling.
limits are maximum resources the container may use.
If memory limit is exceeded, the container may be OOMKilled.
```

---

# LO5 Cheat Sheet — Troubleshooting

LO5 asks you to identify mistakes, fix them, and explain what was wrong. 

---

# A. Podman command troubleshooting

## 1. Wrong port mapping

Broken:

```bash
podman run -d --name web -p 80:8080 docker.io/library/nginx
```

Problem:

```text
Nginx listens on container port 80.
Port format is hostPort:containerPort.
```

Fix:

```bash
podman run -d --name web -p 8080:80 docker.io/library/nginx
```

Verify:

```bash
podman ps
curl http://localhost:8080
```

---

## 2. Missing MySQL password value

Broken:

```bash
podman run -d --name db -e MYSQL_ROOT_PASSWORD docker.io/library/mysql
```

Problem:

```text
MYSQL_ROOT_PASSWORD is set without a value.
MySQL requires a root password during initialization.
```

Fix:

```bash
podman run -d --name db \
  -e MYSQL_ROOT_PASSWORD=secret123 \
  docker.io/library/mysql
```

Check logs:

```bash
podman logs db
```

---

## 3. `--network host` with `-p`

Broken:

```bash
podman run -d --name app --network host -p 8080:80 docker.io/library/nginx
```

Problem:

```text
With host networking, the container uses the host network namespace.
Port publishing with -p is ignored.
```

Fix option 1 — use bridge networking:

```bash
podman run -d --name app -p 8080:80 docker.io/library/nginx
```

Fix option 2 — keep host networking, no `-p`:

```bash
podman run -d --name app --network host docker.io/library/nginx
```

---

## 4. Busybox exits immediately

Broken:

```bash
podman run -d --name c1 docker.io/library/busybox
```

Problem:

```text
Busybox has no long-running foreground command, so it exits with status 0.
```

Fix:

```bash
podman run -d --name c1 docker.io/library/busybox sleep 1d
```

Verify:

```bash
podman ps
```

---

## 5. `--rm` detached job disappears

Broken:

```bash
podman run --rm -d --name job docker.io/library/alpine echo hello
podman logs job
```

Problem:

```text
The container exits quickly.
--rm automatically removes it after exit, so logs cannot be read by name later.
```

Fix:

```bash
podman run -d --name job docker.io/library/alpine sh -c "echo hello && sleep 60"
podman logs job
```

Or remove `--rm`:

```bash
podman run -d --name job docker.io/library/alpine echo hello
```

---

## 6. Memory limit too low

Broken:

```bash
podman run -d -p 8080:80 --memory 8m docker.io/library/mysql
```

Problem:

```text
8 MB is far too little memory for MySQL.
The database may fail or never become healthy.
```

Fix:

```bash
podman run -d --name mysql \
  -p 8080:3306 \
  --memory 512m \
  -e MYSQL_ROOT_PASSWORD=secret123 \
  docker.io/library/mysql
```

Verify:

```bash
podman logs mysql
podman stats mysql
```

---

## 7. Container name resolution fails

Broken:

```bash
podman run -d --name a docker.io/library/alpine sleep 1d
podman run -d --name b docker.io/library/alpine sleep 1d
podman exec a ping b
```

Problem:

```text
Name-based DNS may not work on the default network.
Use a user-defined network.
```

Fix:

```bash
podman network create mynet

podman run -d --name a --network mynet docker.io/library/alpine sleep 1d
podman run -d --name b --network mynet docker.io/library/alpine sleep 1d

podman exec a ping b
```

---

## 8. SELinux bind mount issue

Broken:

```bash
podman run -d --name web \
  -v ./html:/usr/share/nginx/html \
  docker.io/library/nginx
```

Problem:

```text
On SELinux systems, the container may be denied access to the mounted files.
```

Fix private label:

```bash
podman run -d --name web \
  -v ./html:/usr/share/nginx/html:Z \
  docker.io/library/nginx
```

Fix shared label:

```bash
podman run -d --name web \
  -v ./html:/usr/share/nginx/html:z \
  docker.io/library/nginx
```

Explanation:

```text
:Z relabels for one container.
:z relabels for shared access by multiple containers.
```

---

# B. Containerfile / Dockerfile troubleshooting

LO5 includes finding mistakes in Containerfiles/Dockerfiles. 

---

## 1. Missing apt-get update

Broken:

```dockerfile
FROM debian:12
RUN apt-get install -y nginx
```

Fix:

```dockerfile
FROM debian:12
RUN apt-get update && apt-get install -y nginx
```

Explanation:

```text
Package lists must be updated before installing packages.
```

Better:

```dockerfile
FROM debian:12
RUN apt-get update \
    && apt-get install -y nginx \
    && rm -rf /var/lib/apt/lists/*
```

---

## 2. Shell form CMD does not handle signals well

Broken:

```dockerfile
CMD python app.py
```

Fix:

```dockerfile
CMD ["python", "app.py"]
```

Explanation:

```text
Exec form makes the application PID 1 and handles signals more correctly.
```

---

## 3. Bad Node.js layer caching

Broken:

```dockerfile
FROM node:20
COPY . /app
WORKDIR /app
RUN npm install
```

Problem:

```text
Every source code change invalidates the npm install layer.
```

Fix:

```dockerfile
FROM node:20
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
```

Explanation:

```text
Copy dependency files first so npm install is cached unless dependencies change.
```

---

## 4. PATH overwritten

Broken:

```dockerfile
FROM alpine:3.20
ENV PATH=/app/bin
RUN apk add --no-cache curl
```

Problem:

```text
PATH was overwritten, so normal system paths like /bin and /usr/bin are lost.
```

Fix:

```dockerfile
FROM alpine:3.20
ENV PATH="/app/bin:$PATH"
RUN apk add --no-cache curl
```

---

## 5. EXPOSE mismatch

Broken:

```dockerfile
FROM ubuntu:24.04
EXPOSE 8080
CMD ["python3", "-m", "http.server", "3000"]
```

Problem:

```text
The app listens on port 3000, but EXPOSE says 8080.
EXPOSE only documents the port; it does not publish it.
```

Fix option 1:

```dockerfile
EXPOSE 3000
CMD ["python3", "-m", "http.server", "3000"]
```

Run:

```bash
podman run -p 8080:3000 <image>
```

Explanation:

```text
-p hostPort:containerPort must point to the actual listening container port.
```

---

## 6. Huge image due to package cache

Broken:

```dockerfile
FROM debian:12
RUN apt-get update && apt-get install -y build-essential
```

Better:

```dockerfile
FROM debian:12
RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential \
    && rm -rf /var/lib/apt/lists/*
```

Explanation:

```text
Clean package cache in the same RUN layer.
If cleanup happens in a later layer, the old data still exists in the image history.
```

---

## 7. USER and COPY ordering problem

Broken:

```dockerfile
FROM python:3.11
USER appuser
COPY requirements.txt /app/requirements.txt
RUN pip install -r /app/requirements.txt
```

Problems:

```text
appuser may not exist.
The user may not have permission to install packages or access files.
COPY creates files as root unless ownership is changed.
```

Fix:

```dockerfile
FROM python:3.11

RUN useradd -m appuser
WORKDIR /app

COPY --chown=appuser:appuser requirements.txt /app/requirements.txt
RUN pip install -r /app/requirements.txt

USER appuser
```

Explanation:

```text
Create the user first, copy files with correct ownership, install dependencies, then switch to non-root user.
```

---

## 8. Go image too large — use multi-stage build

Broken:

```dockerfile
FROM golang:1.22
COPY . /src
WORKDIR /src
RUN go build -o app .
CMD ["/src/app"]
```

Problem:

```text
The final image includes the full Go compiler and build tools.
```

Fix:

```dockerfile
FROM golang:1.22 AS builder
WORKDIR /src
COPY . .
RUN go build -o app .

FROM debian:12-slim
COPY --from=builder /src/app /app
CMD ["/app"]
```

Explanation:

```text
Multi-stage builds copy only the final artifact into a smaller runtime image.
```

---

# C. Kubernetes troubleshooting commands

LO5 includes diagnosing Pending, ImagePullBackOff, CrashLoopBackOff, OOMKilled, readiness failures, Service failures, bad manifests, missing PVCs, and other common Kubernetes problems. 

## General troubleshooting flow

```bash
kubectl get pods
kubectl describe pod <pod>
kubectl logs <pod>
kubectl logs <pod> --previous
kubectl get events --sort-by=.lastTimestamp
kubectl get pod <pod> -o yaml
```

Explanation:

```text
get shows status.
describe shows events and scheduling errors.
logs shows current container logs.
logs --previous shows logs from the last crashed container.
events shows what happened over time.
```

---

# 1. Pod stuck Pending

Commands:

```bash
kubectl get pods
kubectl describe pod <pod>
kubectl get events --sort-by=.lastTimestamp
```

Common causes:

```text
Insufficient CPU/memory
PVC missing or unbound
nodeSelector does not match any node
taints/tolerations problem
scheduler cannot place the Pod
```

Fix examples:

```bash
kubectl describe nodes
kubectl get pvc
kubectl get nodes --show-labels
```

If nodeSelector is wrong:

```yaml
nodeSelector:
  disk: ssd
```

Either label a node:

```bash
kubectl label node <node-name> disk=ssd
```

Or remove/fix the nodeSelector.

---

# 2. Broken YAML indentation or field typo

Check before applying:

```bash
kubectl apply --dry-run=server -f file.yaml
kubectl apply --validate=true -f file.yaml
```

Common mistakes:

```text
Wrong indentation
imagePullpolicy instead of imagePullPolicy
ports nested under wrong field
wrong apiVersion/kind pair
```

Explanation:

```text
Server-side dry run validates the manifest against the Kubernetes API before creating resources.
```

---

# 3. ImagePullBackOff

Commands:

```bash
kubectl get pods
kubectl describe pod <pod>
kubectl get events --sort-by=.lastTimestamp
```

Common causes:

```text
Image name typo
Tag does not exist
Private registry needs imagePullSecret
Registry authentication failed
```

Fix image typo:

```bash
kubectl set image deployment/web nginx=nginx:1.27
```

Fix private registry:

```bash
kubectl create secret docker-registry regcred \
  --docker-server=<registry> \
  --docker-username=<username> \
  --docker-password=<password>
```

Add:

```yaml
imagePullSecrets:
  - name: regcred
```

---

# 4. CrashLoopBackOff

Commands:

```bash
kubectl logs <pod>
kubectl logs <pod> --previous
kubectl describe pod <pod>
```

Common causes:

```text
Application crashes
Bad command
Missing environment variable
Cannot connect to dependency
Config file missing
```

Fix depends on logs.

Explanation:

```text
CrashLoopBackOff means the container starts, crashes, and Kubernetes keeps restarting it with increasing delay.
```

---

# 5. OOMKilled

Commands:

```bash
kubectl describe pod <pod>
kubectl get pod <pod> -o yaml
```

Look for:

```text
lastState:
  terminated:
    reason: OOMKilled
```

Fix:

```yaml
resources:
  limits:
    memory: "512Mi"
```

Explanation:

```text
OOMKilled means the container exceeded its memory limit.
Fix by raising the limit or reducing application memory usage.
```

---

# 6. Deployment Pods never become Ready

Commands:

```bash
kubectl get pods
kubectl describe pod <pod>
kubectl get endpoints <service>
```

Common cause:

```text
Readiness probe fails.
```

Fix readiness probe:

```yaml
readinessProbe:
  httpGet:
    path: /
    port: 80
```

Explanation:

```text
If readiness fails, the Pod is not added to Service endpoints.
The container may run, but it will not receive traffic.
```

---

# 7. Service returns nothing

Commands:

```bash
kubectl get svc
kubectl describe svc <service>
kubectl get endpoints <service>
kubectl get pods --show-labels
```

Problem:

```text
The Service selector does not match Pod labels.
```

Example broken Service:

```yaml
selector:
  app: wrong-name
```

Fix:

```yaml
selector:
  app: web
```

Explanation:

```text
A Service sends traffic only to Pods matching its selector.
If endpoints are empty, no matching Ready Pods exist.
```

---

# 8. Deployment selector mismatch

Broken example:

```yaml
selector:
  matchLabels:
    app: web
template:
  metadata:
    labels:
      app: nginx
```

Problem:

```text
spec.selector.matchLabels must match spec.template.metadata.labels.
```

Fix:

```yaml
selector:
  matchLabels:
    app: web
template:
  metadata:
    labels:
      app: web
```

Explanation:

```text
The Deployment must be able to identify and manage its own Pods.
```

---

# 9. Resource requests too high

Problem:

```text
Pod stays Pending with Insufficient cpu or Insufficient memory.
```

Diagnose:

```bash
kubectl describe pod <pod>
kubectl describe nodes
```

Fix:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
```

Explanation:

```text
Requests are used by the scheduler.
If no node has enough available resources, the Pod remains Pending.
```

---

# 10. PVC does not exist

Problem:

```text
Pod is Pending or FailedMount.
```

Diagnose:

```bash
kubectl describe pod <pod>
kubectl get pvc
```

Fix:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

Apply:

```bash
kubectl apply -f pvc.yaml
```

Explanation:

```text
A Pod cannot mount a PVC that does not exist or is not bound.
```

---

# 11. Container exits because no long-running command

Problem:

```text
Ubuntu or BusyBox container starts and immediately completes.
```

Fix:

```yaml
command: ["sleep", "1d"]
```

Or:

```yaml
command: ["sh", "-c", "while true; do sleep 30; done"]
```

Explanation:

```text
Containers run while their main process runs.
If the main process exits, the container stops.
```

---

# 12. Debug DNS from inside a Pod

```bash
kubectl exec -it <pod> -- sh
cat /etc/resolv.conf
nslookup kubernetes.default
nslookup <service-name>
```

If the image has no shell, use a debug Pod:

```bash
kubectl run tmp --rm -it --image=busybox -- sh
```

Or ephemeral debug container:

```bash
kubectl debug -it <pod> --image=busybox --target=<container>
```

Explanation:

```text
Use a temporary debug container when the original container is distroless or has no shell.
```

---

# 13. Node NotReady

Commands:

```bash
kubectl get nodes
kubectl describe node <node>
kubectl get events --sort-by=.lastTimestamp
```

On Minikube:

```bash
minikube logs
```

Things to check:

```text
kubelet
disk pressure
memory pressure
network/CNI
container runtime
node conditions
```

---

# 14. Pod stuck Terminating

Commands:

```bash
kubectl describe pod <pod>
kubectl get pod <pod> -o yaml
```

Possible causes:

```text
finalizers
long grace period
node unreachable
volume detach issue
```

Force delete:

```bash
kubectl delete pod <pod> --grace-period=0 --force
```

Explanation:

```text
Force deletion removes the object immediately from the API.
Risk: the container may still be running on the node for some time.
```

---

# 15. Wrong apiVersion/kind

Broken:

```yaml
apiVersion: apps/v1
kind: Pod
```

Fix:

```yaml
apiVersion: v1
kind: Pod
```

Explanation:

```text
Pod belongs to apiVersion v1.
Deployment, StatefulSet, and DaemonSet belong to apps/v1.
Job and CronJob belong to batch/v1.
```

Memorize:

```text
Pod / Service / ConfigMap / Secret / PVC → v1
Deployment / StatefulSet / DaemonSet → apps/v1
Job / CronJob → batch/v1
```

---

# 16. Missing ConfigMap key

Problem:

```text
CreateContainerConfigError because configMapKeyRef key is missing.
```

Diagnose:

```bash
kubectl describe pod <pod>
kubectl get configmap <name> -o yaml
```

Fix:

```bash
kubectl create configmap app-config --from-literal=missing-key=value
```

Or fix YAML key name.

Explanation:

```text
The Pod references a ConfigMap key that does not exist.
```

---

# 17. Secret in different namespace

Problem:

```text
Pod cannot mount or reference a Secret from another namespace.
```

Diagnose:

```bash
kubectl get secret -A
kubectl describe pod <pod>
```

Fix:

```bash
kubectl create secret generic db-secret \
  --from-literal=password=secret123 \
  -n <same-namespace-as-pod>
```

Explanation:

```text
Secrets are namespace-scoped.
A Pod can only reference Secrets in its own namespace.
```

---

# 18. Rollout stuck with ProgressDeadlineExceeded

Commands:

```bash
kubectl rollout status deployment/<name>
kubectl describe deployment <name>
kubectl get pods
kubectl describe pod <pod>
```

Common causes:

```text
Bad image
Readiness probe failing
Insufficient resources
Pods crashing
```

Fix depends on cause:

```bash
kubectl set image deployment/<name> <container>=<working-image>
kubectl rollout undo deployment/<name>
```

Explanation:

```text
ProgressDeadlineExceeded means the Deployment failed to make progress within the allowed time.
```

---

# 19. Read restart count and last state with jsonpath

```bash
kubectl get pod <pod> \
  -o jsonpath='{.status.containerStatuses[*].restartCount}'
```

Last state:

```bash
kubectl get pod <pod> \
  -o jsonpath='{.status.containerStatuses[*].lastState}'
```

Explanation:

```text
restartCount shows how many times the container restarted.
lastState helps identify previous crash reasons such as OOMKilled or Error.
```

---

# 20. OpenShift Route vs Ingress

LO5 ends with comparing OpenShift Route and Ingress. 

| OpenShift Route                  | Kubernetes Ingress              |
| -------------------------------- | ------------------------------- |
| OpenShift-specific               | Standard Kubernetes resource    |
| Exposes Services externally      | Exposes Services externally     |
| Integrated with OpenShift router | Needs an Ingress controller     |
| Easier in OpenShift              | More portable across Kubernetes |

Exam sentence:

```text
A Route is OpenShift’s built-in way to expose Services externally, while Ingress is the standard Kubernetes resource for HTTP/HTTPS routing and requires an Ingress controller.
```

---

# Final command list to memorize

```bash
# Basic inspection
kubectl get pods
kubectl get pods -o wide
kubectl describe pod <pod>
kubectl logs <pod>
kubectl logs <pod> --previous
kubectl get events --sort-by=.lastTimestamp

# Deployments
kubectl create deployment web --image=nginx:1.25 --replicas=3
kubectl scale deployment web --replicas=5
kubectl set image deployment/web nginx=nginx:1.27
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web

# Services
kubectl expose deployment web --port=80 --target-port=80
kubectl get svc
kubectl describe svc <svc>
kubectl get endpoints <svc>

# Debug
kubectl run tmp --rm -it --image=busybox -- sh
kubectl exec -it <pod> -- sh
kubectl debug -it <pod> --image=busybox --target=<container>

# Storage/config
kubectl get sc,pv,pvc
kubectl create configmap app-config --from-literal=KEY=value
kubectl create secret generic db-secret --from-literal=password=secret
kubectl get secret db-secret -o yaml

# Validation
kubectl apply --dry-run=server -f file.yaml
kubectl apply --validate=true -f file.yaml

# Podman troubleshooting
podman ps -a
podman logs <container>
podman inspect <container>
podman stats <container>
podman network create mynet
```

# Final exam mindset

Memorize these patterns:

```text
Deployment problem? Check rollout, ReplicaSet, Pods, image, probes.
Service problem? Check selector, labels, endpoints, DNS, port.
Pending Pod? Check events, resources, PVC, nodeSelector.
CrashLoopBackOff? Check logs --previous.
ImagePullBackOff? Check image name, tag, registry secret.
OOMKilled? Check memory limits.
FailedMount? Check PVC, ConfigMap, Secret, namespace.
No traffic? Check readiness probe and endpoints.
Bad YAML? Use dry-run and validate.
```
