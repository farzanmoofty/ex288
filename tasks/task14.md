## Task 14
# Multi-Container Application Deployment Using Openshift Helm

It is a two-tier application. The repository for frontend tier is `quay.io/redhattraining/famous-quotes:latest`.
And the repository for backend tier is `registry.redhat.io/rhel8/mysql-80`.
The backend application requires the credentials as a secret

`
MYSQL_DATABASE=ex288 
MYSQL_USER=ex288 
MYSQL_PASSWORD=ex288
`

The frontend application needs the following environment variables
`
QUOTES_HOSTNAME=mysql QUOTES_USER=ex288 QUOTES_DATABASE=ex288 QUOTES_PASSWORD=ex288

`

Create an Helm chart to deploy this application.
