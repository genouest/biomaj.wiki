# Micro services

## About

This feature is under development and not yet available in current release.
This page explains expected architecture.

Biomaj was a monolithic application. Goal is to split the application in multiple specialized components.
Once split, Biomaj will still be usable/callable in monolithic mode for single server/local user usage.
However, if deployed in micro service mode, all components can be scaled independently to face the load/updates.

For example, it is possible to launch 3 instances of the download component to handle, at maximum 3 parrallel downloads, whatever the number of banks being updated at the same time. All updates will share the same download components, and waiting downloads will simply be queued and dispatched to the components. At any time, components can be scaled up or down with automatic registration.

Biomaj client can also request update/status etc.. from a remote server with his credentials. 


## Architecture

[https://drive.google.com/open?id=0B-1RyLsumsUwWHZnMVhhRFdscUk](https://drive.google.com/open?id=0B-1RyLsumsUwWHZnMVhhRFdscUk)