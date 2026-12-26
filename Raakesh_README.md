# DevOps Capstone Project 

## Question 1: Jira

**Objective:** Plan and track the project using a Scrum board.

- Create the Scrum project Hello DevOps.
- Create the epic "Deploy Python hello app" and tasks for Docker, Compose, Kubernetes, Ansible and Jenkins.
- Add priorities and story points.
- Start a sprint 

![Backlog](screenshots/q1-jira-1.png)

![Active sprint](screenshots/q1-jira.png)

## Question 2: Docker basics

**Purpose:** Check Docker, run nginx and inspect the running container.

```bash
docker --version
docker info
docker run -d --name web-test -p 8081:80 nginx
docker ps
docker logs web-test
docker logs -f web-test
docker exec -it web-test /bin/sh
```

The commands show Docker information, run nginx in the background and open a shell. Visit http://localhost:8081. Type `exit` to leave the shell.

```bash
docker stop web-test
docker start web-test
docker stop web-test
docker rm web-test
docker rm -f web-test
```

Inspect the IP, stop, restart and remove the container. 
An image is a template; a container is an instance created from it.

![Docker basics](screenshots/q2-docker-1.png)
![Docker basics](screenshots/q2-docker-2.png)
![Docker basics](screenshots/q2-docker-3.png)
![Docker basics](screenshots/q2-docker-4.png)
![Docker basics](screenshots/q2-docker-5.png)

## Question 3: Docker pull 

**Purpose:** Download images, compare sizes and find an exact image digest.

```bash
docker pull python:3.12-slim
docker pull nginx:alpine
docker pull python:3.12
docker images
```

Compare the sizes of the full and slim Python images. Copy the digest printed above for the next command.

```bash
docker pull python@sha256:25a0ee122bb000ec1286aa01f6dd34c8e01fb1a2c730e723398c513093cdc2c8
```

A digest identifies an exact image. The `latest` tag can change, making deployments less reproducible.

![Image sizes and digest](screenshots/q3-pull.png)

## Question 4: Docker image

**Purpose:** Build and test the app image, then publish it to Docker Hub.

```bash
cd ~/devops-capstone/hello-app
nano Dockerfile
nano .dockerignore
docker build -t hello-app:v1 .
docker run -d --name hello-app -p 5000:5000 hello-app:v1
curl http://localhost:5000
docker logs hello-app
docker history hello-app:v1
```

Create the image, run the app on port 5000 and check the response and image layers. The Dockerfile should use `python:3.12-slim`, install requirements before copying app code, and run as a non-root user with access to `/data`. Exclude unnecessary files in `.dockerignore`.

**Purpose:** Rebuild after changing the greeting and check layer caching.

```bash
docker build -t hello-app:v2 .
docker stop hello-app
docker rm hello-app
docker run -d --name hello-app -p 5000:5000 hello-app:v2
curl http://localhost:5000
docker history hello-app:v2
```

Unchanged layers can be reused from cache.

**Purpose:** Publish the image to Docker Hub (replace username).

```bash
docker login
docker tag hello-app:v2 raakeshhv/hello-app:v2
docker push raakeshhv/hello-app:v2
```

Docker Hub: [Image repository](https://hub.docker.com/repository/docker/raakeshhv/hello-app/general)

![local host](screenshots/q4-image-1.png)

![docker file](screenshots/q4-image-2.png)

![Dlogin](screenshots/q4-image-3.png)

![push](screenshots/q4-image-4.png)

## Question 5: Docker volume 

**Purpose:** Verify that app data survives container removal.

```bash


docker volume create hello-data
docker run -d --name hello-volume -p 5001:5000 -v hello-data:/data hello-app:v2
curl http://localhost:5001
curl http://localhost:5001
curl http://localhost:5001
curl http://localhost:5001
curl http://localhost:5001
docker stop hello-volume
docker rm hello-volume
docker run -d --name hello-volume -p 5001:5000 -v hello-data:/data hello-app:v2
curl http://localhost:5001
docker run -it --name hello-bind -v "$(pwd):/app" -w /app python:3.12-slim bash
ls
echo "Bind mount working" > test.txt
exit
cat test.txt
echo "updated from outside" > test.txt
echo "updated from outside" > test.txt
cat test.txt
```


Inside the shell, use `cat` to view a file, edit it on the host and view it again. Type `exit` to leave. A bind mount uses a host path; a named volume is managed by Docker.

![Volume inspect](screenshots/q5-volume.png)

## Question 6: Docker network 

**Purpose:** Test communication between containers on a custom network.

```bash
docker network create hello-network
docker network inspect hello-network
docker run -d --name web1 hello-app:v2
docker run -d --name web2 hello-app:v2
docker exec web2 python -c "import urllib.request;print(urllib.request.urlopen('http://web1:5000').read().decode())"
docker run -d --name web2 --network hello-network hello-app:v2
docker network inspect hello-network
docker run -d --name web1 --network hello-network hello-app:v2
docker run -d --name web2 --network hello-network hello-app:v2
docker exec web2 python -c "import urllib.request;print(urllib.request.urlopen('http://web1:5000').read().decode())"
```

A user-defined bridge network lets containers resolve each other by name. Inspect the network to see their IP addresses.

On the default bridge, automatic name resolution for `web1` is not normally available. The last command is expected to fail.



![connected](screenshots/q6-connected.png)
![default-bridge](screenshots/q6-default-bridge.png)
![inspect](screenshots/q6-inspect.png)
![run](screenshots/q6-run.png)


## Question 7: Docker Compose 

**Purpose:** Run and manage two connected services together.

```bash
ls -a
nano docker-compose.yml
nano .env
cat .env
cat .env
ls -la
docker compose config
docker stop 84d413456ad9
docker compose up -d --build
curl http://localhost:5000
curl http://localhost:5003
```

The Compose file defines web1 and web2, a shared volume at `/data`, a custom network, a greeting from `.env`, and a health check so web2 waits for web1. The `down` command without `-v` keeps named volumes. Use your actual Compose filename if different.

![Compose config](screenshots/q7-compose-config.png)
![Compose services](screenshots/q7-compose-service.png)

## Question 8: Kubernetes on Minikube 

**Purpose:** Start a local cluster and prepare the project namespace and image.

```bash
minikube version
kubectl version --client
minikube start -p minikube --driver=docker
kubectl.exe cluster-info
kubectl.exe get nodes
kubectl.exe get pods -A
kubectl.exe create namespace capstone
kubectl.exe get namespace
minikube image load hello-app:v2 -p minikube
```

Minikube runs a local cluster. The namespace separates the project resources.

- API server: handles Kubernetes API requests.
- Scheduler: selects nodes for pods.
- etcd: stores cluster state.
- Kubelet: manages pods on a node.

![minikube image load](screenshots/q8-minikube-image-load.png)
![version](screenshots/q8-minikube-version.png)

## Question 9: Kubernetes containers

**Purpose:** Deploy and access the app in Kubernetes.

```bash
cd hello-app
nano deployment.yaml
kubectl.exe apply -f deployment.yaml
kubectl.exe get pods -n capstone
kubectl.exe get deployment -n capstone
nano service.yaml
kubectl.exe apply -f service.yaml
minikube service hello-app-service -n capstone -p minikube
kubectl.exe get svc -n capstone
kubectl get endpoints hello-app-service -n capstone
kubectl.exe scale deployment hello-app --replicas=4 -n capstone
kubectl.exe get pods -n capstone
kubectl.exe delete pod hello-app-76df674dd5-2gjoj -n capstone
kubectl.exe set image deployment/hello-app hello-app=hello-app:v3 -n capstone
kubectl.exe rollout status deployment/hello-app -n capstone
kubectl.exe rollout history deployment/hello-app -n capstone
kubectl.exe rollout undo deployment/hello-app -n capstone
```

The deployment starts two replicas of v2 with `IfNotPresent`, resource requests and limits, and readiness and liveness probes. The NodePort service exposes the app. Probes call `/` and can increase the visit count. Replace the service name if needed.

Replace placeholders with the actual pod, container and image names. Scaling creates four replicas; the deployment replaces a deleted pod. Rollback restores the previous revision.

![container](screenshots/q9-container.png)
![pod scaling](screenshots/q9-pod-delete.png)
![rollout](screenshots/q9-rollback.png)

## Question 10: Kubernetes volume 

**Purpose:** Configure persistent storage and read-only configuration.

```bash
nano pvc.yaml
kubectl.exe apply -f pvc.yaml
docker run --rm hello-app:v2 id appuser
nano deployment.yaml
kubectl.exe apply -f deployment.yaml
kubectl.exe get pods -n capstone
echo "This is Kubernetes ConfigMap data" > config.txt
kubectl.exe create configmap app-config --from-file=config.txt -n capstone
kubectl.exe exec deployment/hello-app -n capstone -- ls -l /config
```

The PVC requests 1 Gi and mounts at `/data`. The ConfigMap mounts read-only at `/config`. The deployment uses `fsGroup: 1000` for access to the volume.

Check the app count before and after deleting the pod. In the observed run it went from 11 to 54; probes can also increase it. A PVC persists independently of a pod, while `emptyDir` is removed with the pod.

![PVC and ConfigMap](screenshots/q10-volume-1.png)

![Before and after](screenshots/q10-volume2.png)
![Before and after](screenshots/q10-volume-3.png)

## Question 11: Ansible playbook

**Purpose:** Automate deployment using an Ansible inventory and playbook.

```bash
cd ~/devops-capstone
ansible --version
ansible-galaxy collection install community.docker
nano inventory
nano deploy.yml
ansible all -i inventory -m ping
ansible-playbook -i inventory deploy.yml --syntax-check
ansible-playbook -i inventory deploy.yml
```

Inventory connectivity and playbook syntax checks succeeded. Deployment was attempted but could not be verified due to local system performance issues.
![Ansible checks](screenshots/q11-ansible.png)

## Question 12: Jenkins simple pipeline 

**Purpose:** Set up Jenkins for automated testing and deployment.

```bash
docker pull jenkins/jenkins:lts
docker images
docker volume create jenkins_home
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts

```


