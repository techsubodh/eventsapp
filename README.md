# eventsappstart
This is a simple events app

# GIT Command

These commands copy the files from a separate repository’s `main` branch into your current repository.

1. **Add a remote**
   ```bash
   git remote add eventsapp-start https://github.com/courserepos/eventsappstart
   ```
   Adds a named Git remote called `eventsapp-start` pointing to the starter repository.

   - `eventsapp-start` is just a local nickname.
   - It does not download anything yet.

2. **Fetch the remote repository**
   ```bash
   git fetch eventsapp-start
   ```
   Downloads the remote repository’s branches and commit objects.

   In particular, it creates/updates a remote-tracking reference named:
   ```text
   eventsapp-start/main
   ```
   This reference represents the remote’s `main` branch.

3. **Copy files from that branch**
   ```bash
   git checkout eventsapp-start/main -- .
   ```
   Copies every file from `eventsapp-start/main` into the current directory and stages those files in the current index.

   Important details:

   - `--` separates the source revision from pathspecs.
   - `.` means “all files under the current directory.”
   - It **does not switch branches**.
   - It **does not create a commit**.
   - It overwrites matching files in your current working tree and stages the replacements.
   - Files that exist in your current repository but are absent from the starter repository are not automatically deleted.
   - Existing uncommitted changes to matching files can be overwritten.

A modern equivalent is:

```bash
git restore --source=eventsapp-start/main --staged --worktree -- .
```

So, in practice, this sequence imports the starter repository’s `main` branch contents into your current branch without changing which branch you are on.

# Building Docker Images

## Use aws public image
FROM public.ecr.aws/docker/library/node:slim
## Copy application code.
COPY . /app/
## Change the working directory
WORKDIR /app
## Install dependencies.
RUN npm install
## Start the Express app
CMD ["node", "server.js"]

## Events app api and website build
```
cd /workspaces/eventsapp/events-api/
docker build . -t events-api:v1.0

cd /workspaces/eventsapp/events-website/
docker build . -t events-website:v1.0
```
## View docker image @techsubodh ➜ 
```
/workspaces/eventsapp/events-website (main) $ docker images
```
                                                                                                                           
IMAGE                 ID             DISK USAGE   CONTENT SIZE   EXTRA
events-api:v1.0       53d0f1a0419a        466MB          110MB        
events-website:v1.0   3de26db43bf1        472MB          109MB   

## run docker image 
```
docker run -d -p 8082:8082 events-api:v1.0

docker run -d -p 8080:8080 -e SERVER='http://localhost:8082' --network="host" events-website:v1.0
```

## Docker other command
```
○ docker images
○ docker ps -a
○ docker stop <ContainerID>
○ docker rm <ContainerID> --force
○ docker container prune -f
```
# Lab 4 - Using Docker Hub Container Registry
## build docker image using my id 
```
cd /workspaces/eventsapp/events-api/
docker build -t dockersubodhpit/events-api:v1.0 .

cd /workspaces/eventsapp/events-website/
docker build -t dockersubodhpit/events-website:v1.0 .
```
## From a terminal, authenticate to Docker Hub with:
docker login -u dockersubodhpit
○ Provide your Docker Hub password when prompted
## Push the containers to Docker Hub with:
```
docker push dockersubodhpit/events-api:v1.0
docker push dockersubodhpit/events-website:v1.0
```
## Reload the browser logged into Docker Hub and verify the images were
pushed
## Remove All Local Containers
○ List all Docker processes with: docker ps -a
○ Stop and remove all Docker processes:
```
docker stop <container_id>
docker rm <container_id>
```

# Running the Containers from the Registry

● Run the case study directly from the container registry
○ The Docker run commands are the same as the last lab except the image
name contains your docker hub ID
```
docker run -d -p 8082:8082 dockersubodhpit/events-api:v1.0
docker run -d -p 8080:8080 -e SERVER='http://localhost:8082' --network="host" \
dockersubodhpit/events-website:v1.0
```

## Creating Another Version
From the events-website folder, run the following commands:
```
docker build -t dockersubodhpit/events-website:v2.0 .
docker push dockersubodhpit/events-website:v2.0
```

## run version 2 app
```
docker run -d -p 8080:8080 -e SERVER='http://localhost:8082' --network="host" \
dockersubodhpit/events-website:v2.0
```

# Creating Kubernetes Clusters
● You will be using Minikube to run your Kubernetes cluster
○ Minikube is already installed in the codespaces environment
● In the terminal, start the Kubernetes cluster with:
```
sudo iptables-legacy -P FORWARD ACCEPT
minikube start
```
## Explanation of command

- `sudo runs` the command with root privileges.
- `iptables-legacy` is the legacy implementation/backend of iptables. It is used explicitly instead of the system’s default iptables, which might use the newer nftables backend.
- `-P` means set the default policy for a chain.
- `FORWARD` is the iptables chain used for packets being routed through the machine from one network interface to another.
- `ACCEPT` sets that chain’s default policy to accept packets.

So, this command changes the fallback behavior of the FORWARD chain to allow forwarded packets.
Together, the commands first loosen the host’s packet-forwarding policy, then start Minikube. The forwarding-policy change helps Kubernetes/Minikube containers and virtual networks route traffic through the host, especially on systems where the legacy iptables backend is required.

## check minikeube status 
```
minikube status
```
**Display**
```
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

# Lab 6- Testing kubectl Cluster Access

● Open your codespace if it has closed
● Verify minikube is running with: minikube status
○ If it is not, start minikube: minikube start
● Test the access to your cluster by using kubectl commands:
```
○ kubectl cluster-info
```
■ This will return information about the cluster
```
○ kubectl get services 
```
■ This should return a single service named Kubernetes
```
○ kubectl get nodes
```
■ This should return a single minikube node
```
○ kubectl get pods
```
■ This should not return any pods

# Deploying a Pod with kubectl
From the terminal, make a new folder
```
cd /workspaces/eventsapp/
mkdir kubernetes-config
```

● Run the following commands:
```
kubectl apply -f kubernetes-config/mario-pod.
yaml
kubectl get pods
```
● You should see the following output:
```
NAME             READY   STATUS              RESTARTS   AGE
supermario-pod   0/1     ContainerCreating   0          17s
```
● Run the following command to get more details on the pod:
```
kubectl describe pod supermario-pod

```
# Exposing a Pod
Execute the following single command to expose the pod on port 80:
```
kubectl expose pod supermario-pod --type=LoadBalancer \
--name=supermario-svc --port=80 --target-port=8080
```
Verify the load balancer service was created:
```kubectl get service```
○ Notice the name of the service is supermario-svc
# Testing the Application
● If Minikube was running on a local system, you could test the app locally
○ Since you are running it on a remote environment (codespaces), you must create
a port forward to be able to test the app
● Open a new terminal (+ button) and run the following command:
```
○  minikube tunnel & kubectl port-forward service/supermario-svc 8080:80
```


# How to Stop the Port Forward
● In the terminal window running the port forward, press CTRL+C to stop it
● Then run the following command to stop the tunnel:
pkill -f "minikube tunnel"

# Investigating the Pod
● Switch back to the terminal that is not running the port forward
● View the pod logs
kubectl logs supermario-pod
● Perform a directory listing of the pod’s WORKDIR
kubectl exec supermario-pod -- ls -l
● Open a bash session inside the pod
kubectl exec -i -t supermario-pod -- /bin/bash
● Inside the bash session, try to access a site on the internet
curl http://cheat.sh
● Inside the bash session, view running processes in the container
ps ax
● Exit the bash session
exit

# Clean Up
● Delete the pod
kubectl delete pod supermario-pod
kubectl get pods
● The pod should terminate (it may take a few seconds to delete)
● Delete the service
kubectl delete service supermario-svc
kubectl get svc
● The supermario-svc service should now be deleted
○ The Kubernetes service should still be running—that is required by
Kubernetes

# Lab 07: Creating Kubernetes Deployments

● In this lab, you will be deploying the container images you created earlier
   ○ events-api and events-website
● You need to know the location of these images in Docker Hub
○ They should be in this form:
   ○ dockersubodhpit/events-api:v1.0
   ○ dockersubodhpit/events-website:v1.0
○ In the kubernetes-config folder, create a new file named
api-deployment.yaml

## Deploying the api-deployment.yaml
```
● Deploy the events-api deployment, run:

   kubectl apply -f api-deployment.yaml

● Verify it was deployed:

   kubectl get deployments
   kubectl get pods

● You can retrieve more information about a pod (i.e. what node it is on)

   kubectl describe pod <pod-name>
   kubectl describe pod events-api-79db4bd679-ss5vc
   
```

# Investigating ReplicaSets
● Kubernetes deployments use ReplicaSets to manage pods
○ Even if there is only one pod
● From the list of running pods, copy one of the pod names
● Try deleting that pod:
kubectl delete pod <paste pod name here>
● View the pods again:
kubectl get pods
● You should see a new pod was started to replace the deleted one

```
@techsubodh ➜ /workspaces/eventsapp (main) $ kubectl get pods
NAME                          READY   STATUS        RESTARTS   AGE
events-api-79db4bd679-ss5vc   1/1     Terminating   0          14m
events-api-79db4bd679-zndxt   1/1     Running       0          22s
events-web-59dc764458-g6twp   1/1     Running       0          5m38s
```

● Edit the web-deployment.yaml
○ Change the replicas to 3 and re apply the file:
kubectl apply -f web-deployment.yaml
● View the pods again:
kubectl get pods
● You should see two new pods were started to make a total of three
● Edit the web-deployment.yaml and change the replicas back to 2
```
events-api-79db4bd679-zndxt   1/1     Running       0          4m38s
events-web-59dc764458-5llkg   1/1     Terminating   0          2m17s
events-web-59dc764458-g6twp   1/1     Running       0          9m54s
events-web-59dc764458-gx5hh   1/1     Running       0          2m17s
```
○ Apply the file:
kubectl apply -f web-deployment.yaml
● View the pods again:
kubectl get pods

# Lab 08: Creating a ClusterIP and Load Balancer
```
minikube status
minikube start
// verify your deployments are running:
kubectl get deploy

If your deployments are not running, change into your kubernetes-config folder and apply the two yaml files:

cd /workspaces/eventsapp/kubernetes-config
kubectl apply -f api-deployment.yaml
kubectl apply -f web-deployment.yaml

```

## Creating the api-service.yaml

> **Note**: In the kubernetes-config folder, create a new file named api-service.yaml

● Deploy the events-api service:
   ```
   kubectl apply -f api-service.yaml
   ```
● Verify it was deployed:
   ```
   kubectl get service
   ```

   NAME             TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
   events-api-svc   ClusterIP   10.110.57.225   <none>        8082/TCP   6s
   kubernetes       ClusterIP   10.96.0.1       <none>        443/TCP    34m

## Modify the web-deployment.yaml
● Remember, the events-website service uses an environment variable
(called SERVER) to know where to connect for the events-api service
○ Environment variables can be set on a Kubernetes deployment
○ In this case, the hostname can be set to the name of the events-api-svc
● Edit your web-deployment.yaml file
○ At the end of the file, add the three highlighted lines shown here:
○ Be sure to note the indentation
● Then reapply the file:
kubectl apply -f web-deployment.yaml

## Deploying the web-service.yaml
● Deploy the events-web service:
kubectl apply -f web-service.yaml
● Verify it was deployed:
kubectl get service

   ```
      NAME             TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
      events-api-svc   ClusterIP      10.110.57.225   <none>        8082/TCP       6m39s
      events-web-svc   LoadBalancer   10.102.60.183   <pending>     80:30668/TCP   5s
   ```

## Clean Up
● Stop the port forward:
○ In the terminal window running the port forward, press CTRL+C to stop it
○ Then run the following command to stop the tunnel:
pkill -f "minikube tunnel"
● There is no need to clean up the deployments, services, or pods
○ Leave them running on your cluster

# Lab:Adding Resource Requests and Limits, and Autoscaling
## Introduction
● In this lab, you will deploy a simple Node.js demo container to demonstrate resource limits and scaling
○ The events app case study will not be used
## Kubernetes Metrics Server
● The Kubernetes Metrics Server collects resource usage metrics (CPU and
memory) from nodes and pods exposes them via the Metrics API
○ Required for features like Horizontal Pod Autoscaling (HPA)
● Minikube does not have a metrics server by default but is available as an
add-on
● Run the following command to enable the metrics server
 ```minikube addons enable metrics-server``

## Open the Deployment Example HPA-demo
● In your codespaces terminal, change into the HPA-demo folder
cd /workspaces/eventsapp/HPA-demo/
○ This folder was created when the Git repo was pulled earlier in the
course
● Open the deployment.yaml file in the editor and answer the questions
on the following slide

## Deploying the deployment.yaml
● Deploy the deployment:
kubectl apply -f deployment.yaml
● Verify it was deployed and wait for all replicas to be ready:
kubectl get deployments
kubectl get pods
● View the current resource usage for each pod:
   ```
   kubectl top pods

   NAME                          CPU(cores)   MEMORY(bytes)   
   events-api-79db4bd679-zndxt   1m           51Mi            
   events-web-69d9dd59c8-dtjkb   1m           58Mi         
   ```

## Deploying the autoscale.yaml
● Deploy the horizontal pod autoscaler (HPA):
kubectl apply -f autoscale.yaml
● Verify it was deployed and wait for the target % to be known:
   ```
   kubectl get hpa

   NAME                REFERENCE                  TARGETS        MINPODS   MAXPODS   REPLICAS   AGE
   autoscale-app-hpa   Deployment/autoscale-app   cpu: 14%/60%   2         6         2          11s
   ```
● View the current resource usage for each pod:
kubectl top pods

## Creating a Service to Test Autoscaling
● A service is needed to be able to route traffic to the pods
○ The service will automatically route traffic to any new pod created by the
HPA
● Investigate the service.yaml file in the HPA-demo folder
○ Ensure you understand it
● Apply the service.yaml:
kubectl apply -f service.yaml
● Open a new terminal (+ button) and create the port forward and tunnel:
minikube tunnel & kubectl port-forward service/autoscale-app-svc 8080:80

## Creating a Service to Test Autoscaling
● Try reloading the page
○ You may notice the page does not
load instantly; it takes a second
or so to load
● This application contains logic to
cause it to utilize CPU resources
○ It is written in Node.js and we will now investigate the code
● Switch back to the first terminal session and view the service
kubectl get service
● Record the External IP of the autoscale-app-svc service
○ You will need it several times in this lab

## Investigating the Demo App
● Retrieve the list of pods:
   ```
   kubectl get pods
   NAME                             READY   STATUS    RESTARTS      AGE
   autoscale-app-5d5df59d78-8nrw7   1/1     Running   0             6m35s
   autoscale-app-5d5df59d78-frsbf   1/1     Running   0             6m35s
   ```
○ From the list, copy one of the autoscale-app pod names
● Exec inside that pod and list the files:
   ```
   kubectl exec -i -t autoscale-app-5d5df59d78-8nrw7 -- /bin/bash
   ls
   ```
● View the app.js file
   ```
   cat app.js
   ```
● Investigate the code and locate the for loop
○ This loop performs some simple math operations 4,000,000 times
● When done, exit the pod:
exit

## Autoscaling the App
● In a codespaces terminal, run the following command to keep requesting the
app’s page in a loop:
```
while true; do curl https://cuddly-carnival-569jq7q5vr2vxrv-8080.app.github.dev/; done;
```
● Open another terminal session (you will have three now) and investigate the
HPA, and pods using the following commands:
kubectl get hpa
kubectl top pods
kubectl get pods
● Keep executing these commands and watch for changes
○ The application should start to scale

## Clean Up
● Stop the port forward:
○ In the terminal window running the port forward, press CTRL+C to stop it
○ Then run the following command to stop the tunnel:
pkill -f "minikube tunnel"
● Delete the autoscale demo with the following commands:
kubectl delete deployment autoscale-app
kubectl delete hpa autoscale-app-hpa
kubectl delete service autoscale-app-svc

# Lab 12: Using Helm to Install a Database
## Configuring Helm
● In this lab, you will install MariaDB on your cluster with Helm

## Verify Minikube Is Running

● From a codespaces terminal, check if Minikube is still running with:
minikube status
● If it is stopped, start it again with:
minikube start

## Viewing the MariaDB Installation
● Run the following to view the installation:

@techsubodh ➜ /workspaces/eventsapp (main) $ kubectl get pods
NAME                          READY   STATUS     RESTARTS       AGE
database-server-mariadb-0     0/1     Init:0/1   0              35s
events-api-79db4bd679-zndxt   1/1     Running    2 (109s ago)   5h14m
events-web-69d9dd59c8-dtjkb   1/1     Running    2 (109s ago)   5h
@techsubodh ➜ /workspaces/eventsapp (main) $ kubectl get statefulsets
NAME                      READY   AGE
database-server-mariadb   0/1     42s
@techsubodh ➜ /workspaces/eventsapp (main) $ kubectl get service
NAME                               TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)        AGE
database-server-mariadb            ClusterIP      10.98.43.158    <none>          3306/TCP       55s
database-server-mariadb-headless   ClusterIP      None            <none>          3306/TCP       55s
events-api-svc                     ClusterIP      10.110.57.225   <none>          8082/TCP       5h6m
events-web-svc                     LoadBalancer   10.102.60.183   10.102.60.183   80:30668/TCP   4h59m
kubernetes                         ClusterIP      10.96.0.1       <none>          443/TCP        5h40m
