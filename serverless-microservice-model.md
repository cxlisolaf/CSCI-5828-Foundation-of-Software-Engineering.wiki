## Introduction
Serverless is often referred to as Faas (Function as a service), and it does not really mean no servers but no requiring the server "always on". Which means the application is running in stateless containers (e.g. dockers) that are event-triggered (e.g. RPC calls), ephemeral, and is fully managed by cloud providers[3].

This is the next step how we build, deploy and manage our applications in the cloud. In the early age architecture, applications are built upon physical hardware servers. Latter "HW virtualization" technology greatly reduce the operation cost on the number of "always on servers" servers even they are often underutilized. Followed those container-based technologies enable operating system-level virtualization. Container user isolation method (cgoups, namepsace) to allow independent runtime over a single OS and avoids slow provisioning and overheads of virtual machines. Both VM and container architectures are still server oriented. While with serverless architecture, the application is defined as a set of functions with access to remote database that stores the systems states (the function is stateless), and there is no need to set up servers by the developers. 

![](http://2.bp.blogspot.com/-lAhRea_vM1I/WQ6C9ZdcnHI/AAAAAAAAGPw/P48dS0BaFVEVr-WLaVQyrF7GTOf2ItK2QCK4B/s1600/serverlessFig1.png)

Figure 1 shows the different kinds of services


And this new model of serverless provides true scability and easy to develop.

Clould providers have already developed infrastructe to run event-driven, stateless functions/ micro-services.
amazon lambda, 
google cloud functions./
microsoft Azure functions.
And there is also opensource: openlamda

The components are communated via HTTP rather than API call, so are language independet.
How Elastic...?
remote storage to store the system states

the component includes compute runtimes aka function as service via containers (ex. dockers, lrx?), which did not stoare any data. lambda are used alongside a remote storage or cloud database.

## Advantages
The primary advantage is that it is able to scale to quickly and automatically based on demand.

It is pricing on demanding, so it is cost -efficient. Cost per request for any service./

Easy to develop, as user only need to care about coding their function, no need to worry about the configuration and how to write parelle runing code.

applications

challenging
latency, runtime start-up time

debug problem

References:

1. Occupy the Cloud: Distributed Computing for the 99%.
2. Serverless computation with OpenLambda
3. https://martinfowler.com/articles/serverless.html