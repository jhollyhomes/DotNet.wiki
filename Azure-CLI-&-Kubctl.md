Notes on azure cli commands and kubernetes cli commands

_You can go to [https://shell.azure.com](https://shell.azure.com) in order to run these commands, it helps with authentication to AKS_

`az login`
`az login --tenant 11111-11111-11111-11111-11111`

then to switch default subscription for that tenant

`az account set --subscription "subscription name"`

to connect to Aks

`az aks get-credentials --resource-group demo-rg --name my-aks-cluster`

This downloads the credentials so you can use kubectl commands

`kubectl config view`

Get a list of nodes
`kubectl get nodes`  or `kubectl get nodes -o wide`

Get list of namespaces
`kubectl get namespaces`

Get Pods which are your workloads
`kubectl get pods --all-namespaces`

Get everything that has been created
`kubectl get all --all-namespaces`



