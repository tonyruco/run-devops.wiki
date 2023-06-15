Notes based on https://medium.com/aspnetrun/deploying-net-microservices-to-azure-kubernetes-services-aks-and-automating-with-azure-devops-c50bdd51b702 and corresponding articles.

![image](https://github.com/tonyruco/run-devops/assets/6761066/93278127-7146-4121-a908-ded8b884a51d)

# Steps:
1. Create docker images,
1. Compose docker containers and tested them,
1. Deploy these docker container images on local Kubernetes clusters,
1. Push our image to ACR,
1. Shifting deployment to the cloud Azure Kubernetes Services (AKS),
1. Update microservices with zero-downtime deployments

***

## Create docker images
1. Clone or fork https://github.com/aspnetrun/run-devops

### Local Development
- Running in VS with Docker doesnt fully work
 - Issue with Client connecting to API & Mongo DB
