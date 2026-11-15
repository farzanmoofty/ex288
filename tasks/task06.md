# Question 6: Implement Health Monitoring with Liveness Probe

An application named blogger has been deployed for you in a project named blogger-app.

The application is backed by a single running container. Implement a liveness probe for this container that meets the following requirements:

    The probe monitors liveness by performing a TCP socket check on port 8080
    The probe has an initial delay of 10 seconds and a timeout of 30 seconds
    Your changes can survive a rebuild

