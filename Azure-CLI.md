Notes on azure cli commands and kubernetes cli commands

`az login`
`az login --tenant 11111-11111-11111-11111-11111`

then to switch default subscription for that tenant

`az account set --subscription "subscription name"`

to config aks

`az aks get-credentials --resource-group demo-rg --name my-aks-cluster`

This downloads the credentials so you can use kubctl commands

`kubctl config view`