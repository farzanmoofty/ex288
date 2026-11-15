# Task 11* Customize S2I Builder Image Scripts


In concert with the source code from http://git.ocp4.example.com/developer/oxy.git, customize the behavior of the existing httpd-24 builder image scripts to deploy an application that meets the following requirements:

    Build the S2I image in the s2i-builds namespace
    Deploy the application in the tocin namespace, consuming the image from s2i-builds
    The application is named: oxy
    During the build of the image, as part of the assemble script, /tmp/src/*.html files are copied into ./
    Once deployed, the application is running and available at http://oxy-tocin.apps.ocp4.example.com, displaying the following text:

    This is the application oxy. If you see this its working.  

Browsing to http://oxy-tocin.apps.ocp4.example.com/info.html displays an information page with the date when the application was built (YYYY-mm-dd format), as well as the text:

Your info.html is working if you see this. 


GIT - https://github.com/tech-tejendra/EX288
GIT Branch - source-build
GIT proj dir - s2i-scripts
Copy all \*html file from /tmp/src to ./
Create a info.html file with following content
"Page built on MMM dd, YYYY"
Project name - greet
App name - greeting
Base image - httpd:2.4
