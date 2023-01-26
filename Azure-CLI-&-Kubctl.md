Notes on azure cli commands and kubernetes cli commands

_You can go to shell.azure.com in order to run these commands, it helps with authentication to AKS _

`az login`
`az login --tenant 11111-11111-11111-11111-11111`

then to switch default subscription for that tenant

`az account set --subscription "subscription name"`

to connect to Aks

`az aks get-credentials --resource-group demo-rg --name my-aks-cluster`

This downloads the credentials so you can use kubctl commands

`kubctl config view`