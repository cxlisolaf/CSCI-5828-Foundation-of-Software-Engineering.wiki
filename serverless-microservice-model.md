## Introduction
Serverless is often referred to as Faas (Function as a service), and it does not really mean no servers but no requiring the server "always on". Which means the application is running in stateless containers (e.g. dockers) that are event-triggered (e.g. RPC calls), ephemeral, and is fully managed by cloud providers[3]. 

Cloud providers have already developed infrastructure to run event-driven, stateless functions/ micro-services,
such as Amazon AWS lambdas, Google cloud functions, Microsoft Azure functions. This is the next step how we build, deploy and manage our applications in the cloud. In the early age architecture, applications are built upon physical hardware servers. Latter "HW virtualization" technology greatly reduce the operation cost on the number of "always on servers" servers even they are often underutilized. Followed those container-based technologies enable operating system-level virtualization. Container user isolation method (cgoups, namepsace) to allow independent runtime over a single OS and avoids slow provisioning and overheads of virtual machines. Both VM and container architectures are still server oriented. While with serverless architecture, the application is defined as a set of functions with access to remote database that stores the systems states (the function is stateless), and there is no need to set up servers by the developers. 

![](http://2.bp.blogspot.com/-lAhRea_vM1I/WQ6C9ZdcnHI/AAAAAAAAGPw/P48dS0BaFVEVr-WLaVQyrF7GTOf2ItK2QCK4B/s1600/serverlessFig1.png)

Figure 1[2] shows the different kinds of services, the serverless (lambdas as Amazon's AWS lambdas) shares runtime between application. That is also to say application relies on the runtimes and its low layers managed by the cloud provider and no need to worry about these except the functions. So this new model of serverless provides true scability and easiliess to develop and set-up new applications.

To excute serverless functions following components are necessary: 1) deveoper defined event-driven functions, thes functions are sateless, these functions can be triggered by http requests, in some kind of API gateway. 2) cloud provider managed runtime enviroment, this could be low overhead "computer-containers", they are ephemeral with FaaS provider provisioning and deleted by runtime demanding (such as number of user requests). 3)remote database stores the inputs/outputs of the stateless functions.

## Advantages
The primary advantage is that it is able to scale to quickly and automatically based on demand. The develop no need to take care of how to scale the computing resource acording to the load, instead it is managed by the cloud provicer.

It is pricing on demanding, so it is cost-efficient. Normally the cost cacluation is simplely based on the invocations rather than timing based VM renting. Since it has better scaling ablity, the cost is scalable.

Easy to develop, as user only need to care about coding their function, no need to worry about the configuration and how to write parelle runing code and set up/configuring servers.

## challengings
Latency is a big concern, as applications are defined with a set of stateless functions, to run them runtime enviroment need time to start up, and the functions need to access to remote storage for input and output.

Debuging would be challenging, as develop have no access to the runtime enviroment which is managed by the cloud provides and are not opensourced. For the same reason, the security issure is rised.

##cloncution
The serverless/lambda model provides true elastic and scalability, and such model also presents some challengings that are interesting to look into.

References:

1. Occupy the Cloud: Distributed Computing for the 99%.
2. Serverless computation with OpenLambda
3. https://martinfowler.com/articles/serverless.html
4. https://en.wikipedia.org/wiki/Serverless_computing