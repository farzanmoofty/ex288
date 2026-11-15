# VI Settings
*autocmd FileType yaml setlocal et ts=2 ai sw=2 nu sts=0
*set cursorline
*set cursorcolumn
*set number
*syntax on
# Creating Openshift Services 
## oc create service 
*Create a service using a specified subcommand. 

Aliases:
service, svc

Available Commands:
  clusterip      Create a ClusterIP service
  externalname   Create an ExternalName service
  loadbalancer   Create a LoadBalancer service
  nodeport       Create a NodePort service

Usage:
  oc create service [flags] [options]

Example:
  oc create service clusterip apache --tcp=80:80 --dry-run=client -o yaml > apache-service.yaml
