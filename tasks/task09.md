# Question 9: Open the Internal Image Registry


Expose the OpenShift internal image registry Create a sample image from the registry Pull it with podman

Note: Your OpenShift user has been granted all the necessary roles to complete these tasks.
Environment Setup
Step 1: Create the registry-practice Project

oc login -u developer -p developer https://api.ocp4.example.com:6443

oc new-project registry-practice


