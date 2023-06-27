Notes based on these articles: https://medium.com/aspnetrun/deploying-net-microservices-to-azure-kubernetes-services-aks-and-automating-with-azure-devops-c50bdd51b702

![image](https://github.com/tonyruco/run-devops/assets/6761066/93278127-7146-4121-a908-ded8b884a51d)

### Tools used
- Azure account (Azure Visual Studio Enterprise Subscription or personal)
- Docker Desktop (kubernetes enabled) & docker hub account
- Visual Studio 2022, VS Code
- Git, Github account
- Command line (Cmder or preferred such as gitbash, powershell)

### Verify successfully deployment
- Browse to API swagger URL
- Browse to UI and ensure Products page retrieves data from API

### Steps Overview
1. Create docker images,
1. Compose docker containers and tested them,
1. Deploy these docker container images on local Kubernetes clusters,
1. Push our image to ACR,
1. Shifting deployment to the cloud Azure Kubernetes Services (AKS),
1. Update microservices with zero-downtime deployments

### Create docker images and local Development & Deployment
- Clone or fork https://github.com/aspnetrun/run-devops
- Run in Visual Studio
   - Running locally required host to have .NET 5 installed
   - Running with Docker from VS should work but encountered these issues:
     - Port conflicts among containers (http client reaching api)
     - Issue with Client connecting to API & Mongo DB
   - Running VS with DockerComponse project as the start up works
     - Note: Encountered issue when running the first time. Resolved after re-starting PC.
### Deploy with K8S on Docker Desktop
- Create hub.docker.com repository
- Run on command line console (Cmder, etc)
   - docker login
   - Docker tag image with hub.docker.com repository name
      - Docker images //To see all images
      - Docker ps -a //To see all active images
   - Docker push image to hub.docker.com repository, confirm on hub.docker.com portal
   - Make changes on cloned repo yaml files under k8s to point to hub.docker.com repository image
   - kubectl apply -f .\k8s to create all resources
      - kubectl delete -f .\k8s  //To delete before applying again
      - kubectl get all //To verify resources status
      - see kubectl command to look at logs, event, debug for issues
   
### Deploy to Azure AKS K8S trough ACR
   - Install Azure CLI, then run in console (Cmder, etc)
   - az login
   - az group create --location westus --resource-group aks      //To create azure resource name
   - az acr create -resource-group resourceGroupName -name myacrName -sku Basic  //To create ACR azure resource
       - az acr login --name acrtony   //To set up login to created ACR
   - docker tag imageName:tag myacrName/acrRepoName:tag
   - docker push myacrName/acrRepoName:tag
      - Confirm list: az acr repository list -name myacrName -output table
   - az aks create -resource-group resourceGroupName -name myAKSClusterName -node-count 1 -generate-ssh-keys -attach-acr myacrName //To create AKS instance
   - Prep connection from local to AKS
     - Install kubectl cli, *verify if needed when k8s is installed through Docker Desktop
        - az aks install-cli
     - Get AKS cluster credentials to connect from kubectl
        - az aks get-credentials —resource-group myResourceGroup —name myAKSCluster
     - Switch k8s context:
        - kubectl config get-contexts
        - kubectl config use-context myAKSCluster
     - Confirm connection
        - kubectl get nodes
        - kubectl get all
    
   - Update k8s manifest file (or just use those in aks folder)
      - Modify ACR image path in manifest yaml files
   - Apply manifests and verify
      - kubectl apply -f .\aks
      - kubectl get all
      - Verify API and UI instances

### Helpful additional commands
- docker container prune
- kubectl scale --replicas=2 deployment.apps/shoppingclient-deployment
witch k8s context:
- kubectl config get-contexts
- kubectl config use-context myAKSCluster

### Automate deployments (CI/CD)
- https://medium.com/aspnetrun/automate-deployments-with-ci-cd-pipelines-on-azure-devops-13a83d3dd67a

### Debugging
#### Cluster level
- kubectl cluster-info
- kubectl cluster-info dump
- kubectl get nodes
- kubectl get componentstatus
- kubectl get events

#### Pods and container level
- kubectl get pods
- kubectl describe pod/mongo-deployment-5d456c788f-fxl74 
- kubectl exec -it demopod -- /bin/bash/
- kubectl logs -f mongo-deployment-5d456c788f-fxl74

#### Referenced online articles
- https://www.airplane.dev/blog/debugging-your-kubernetes-cluster-pods-and-containers
- https://kubernetes.io/docs/tasks/debug/debug-application/
- https://www.cncf.io/blog/2022/08/23/tracking-container-restarts-and-termination-events-in-kubernetes/#:%7E:text=Tracking%20why%20Pods%20fail,misconfigurations%20in%20the%20Pod%27s%20YAML.
- https://www.datadoghq.com/blog/debug-kubernetes-pending-pods/
- https://www.elastic.co/guide/en/cloud-on-k8s/1.2/k8s-troubleshooting-methods.html
- https://www.tigera.io/learn/guides/kubernetes-monitoring/kubernetes-logging/
- https://www.armosec.io/blog/debugging-in-kubernetes/
- https://www.techtarget.com/searchitoperations/tip/How-do-you-debug-a-Kubernetes-service-deployment

#### Blogs
- https://isitobservable.io

#### Learning K8S
- https://www.reddit.com/r/kubernetes/top/?t=year
- https://blog.devgenius.io/the-kubernetes-cluster-architecture-simplified-3c4a5fb41449
- https://luispreciado.blog/posts/kubernetes/core-concepts/cluster-architecture
- https://itnext.io/devops-big-picture-on-premises-d07f61d6c34c
