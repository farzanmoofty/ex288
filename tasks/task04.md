# Question 4: Inject Configuration Data with ConfigMap


Using the openshift/hello-openshift image, deploy an application that meets the following requirements:

    The application is part of a project named: acid
    The application is named: phosphoric
    The application looks for a key named: RESPONSE
    The configuration is stored in a ConfigMap named: sedicen
    Once deployed, the application is running and available at http://phosphoric-acid.apps.ocp4.example.com and displays the following text:

  If you can see this your configmap works 

    If the ConfigMap is changed and the application is redeployed, then the changes in the ConfigMap are reflected in the new instance of the application


