# Question 10: Build and Deploy with OpenShift Pipelines (Tekton) and Triggers


Using the source code from `https://github.com/farzanmoofty/ex288.git`, create a CI/CD pipeline with OpenShift Pipelines (Tekton) that meets the following requirements:

* The pipeline is part of a project named: cicd
* The pipeline is named: build-and-deploy
* The pipeline uses a workspace named shared-data that is backed by a PVC so that all tasks share the same cloned source code
* The pipeline runs the following tasks, in order:
    fetch-repository — clones the Git repository into the shared workspace (uses git-clone)
    build-image — builds a container image from the cloned source with buildah and pushes it to the internal registry as image-registry.openshift-image-registry.svc:5000/cicd/pipeline-app:latest
* deploy — deploys/rolls out the application using openshift-client
* A PipelineRun can be started manually (with tkn or a YAML manifest) and completes successfully
* A push to the Git repository automatically starts a new PipelineRun using a TriggerTemplate, TriggerBinding, and EventListener (webhook-driven)
* Once the pipeline succeeds, the application is running and available at http://pipeline-app-cicd.apps.ocp4.example.com and returns Hello, Pipelines!

Note: The Red Hat OpenShift Pipelines Operator is already installed on the cluster. The pipeline service account must be able to push to the internal registry and create application resources.

Note — GitLab webhooks to the cluster are already permitted. The classroom GitLab has been configured to allow outbound webhook requests to the local network, so the EventListener route is accepted as a webhook URL. See Step 6 of the setup below.

Note — Git credentials are already configured. The pipeline-app repository is private and the lab GitLab is served over HTTPS with a self-signed certificate. A secret named git-basic-auth already exists in the cicd project holding the .gitconfig and .git-credentials files for https://git.ocp4.example.com. You must bind it to the git-clone task's basic-auth workspace — the clone fails without it. See Step 5 of the setup below for what the secret contains.


