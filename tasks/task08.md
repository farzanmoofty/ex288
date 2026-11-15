# Question 8: Deploy an Application Using Helm


Deploy an application using Helm that meets the following requirements:

    The application uses the image: registry.ocp4.example.com/ex288-api:latest
    The application is part of a project named: exam-resource
    The application is named: exam-api
    The application is available at http://exam-api-exam-resource.apps.ocp4.example.com
    The application is deployed on 2 replicas
    The application configures livenessProbe and readinessProbe for /q/health
    The label tag is set to latest
    The chart version is 0.3.22
    The project chart is located at /home/devops/exam-api
    The Helm chart uses range to iterate through environment variables from values.yaml
    The Helm chart uses if statement to conditionally set resources based on environment (prod/dev/qa)

* Note: The application image runs on port 8080/TCP & a route yaml is provided at /home/devops/exam-api



