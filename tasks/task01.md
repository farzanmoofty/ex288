# Question 1: Deploy an Application with S2I (Broken Code Fix)

## Question

- The application is part of a project named: **greet**
- The application is named: **greetapp**
- Once deployed, the application is running and available at `http://greet.apps-crc.testing/`
- You have used the application to create and save a pastebin entry containing the text:
  This is an OpenShift Demo!
- Git repo: https://github.com/farzanmoofty/ex288.git  git@github.com:farzanmoofty/ex288.git
- Branch: develop
- Directory: nodejs-helloworld
  
- Note that application dependencies are available from the registry located at:
 http://nexus-common.apps.na410.prod.nextcle.com/repository/nodejs

 Nodejs image: openshift/nodejs:22-minimal-ubi8 or openshift/nodejs:20-ubi9
  
  You will need to pass that to the build environment via the `npm_config_registry` parameter.




------------------------------
Deploy an application on OpenShift using the source code from `http://git.ocp4.example.com/developer/pastebin.git` that meets the following requirements:

- The application is part of a project named: **crimson**
- The application is named: **pastebin**
- Once deployed, the application is running and available at `http://pastebin-crimson.apps.ocp4.example.com`
- You have used the application to create and save a pastebin entry containing the text:
  
  This is an OpenShift Demo!
  
- Note that application dependencies are available from the registry located at:
  
  http://nexus-infra.apps.ocp4.example.com/repository/npm/
  
  You will need to pass that to the build environment via the `npm_config_registry` parameter.

-----------
 https://console-openshift-console.apps.rm2.thpm.p1.openshiftapps.com/k8s/cluster/projects/farzanmoofty-dev
 288
 Q1
 http://nexus-common.apps.na410.prod.nextcle.com/repository/nodejs
 https://github.com/farzanmoofty/ex288 (OR) https://github.com/tech-tejendra/EX288
 Branch: develop                            source-build
 Code directory: nodejs-helloworld



-
