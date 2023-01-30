## Login to Azure

`az login --tenant xxx`

## Set subscription default

`az account set --subscription "subscription name"`

## Connect to kubernetes cluster

`az aks get-credentials --resource-group aks-rg --name aks-cluster`

## Push image to azure container registry 

`az acr build --registry registryname --image mvcapp-image:v1 .`

## Connect AKS with container registry

`az aks update -n myAKSCluster -g myResourceGroup --attach-acr <acr-name>`

## Check context Kubenetes cluster

`kubectl config get-contexts`

Deploy to web server

`kubectl apply -f sample.yaml` or `app/manifests/`





