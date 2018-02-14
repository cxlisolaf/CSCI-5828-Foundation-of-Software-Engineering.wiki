## Introduction
Serverless is often referred to as Faas (Function as a service), and it does not really mean no servers.
This is the next step how we build, deploy and manage our applications in the cloud.
HW server-> hw viturlizatin->container?
And this new model of serverless provides true scability and easy to develop.

Clould providers have already developed infrastructe to run event-driven, stateless functions/ micro-services.
amazon lambda, 
google cloud functions./
microsoft Azure functions.
And there is also opensource: openlamda

The components are communated via HTTP rather than API call, so are language independet.
How Elastic...?
remote storage to store the system states

the component includes compute runtimes aka function as service via containers (ex. dockers, lrx?), which did not stoare any data.

## Advantages
It is pricing on demanding, so it is cost -efficient.

Easy to develop, as user only need to care about coding their function, no need to worry about the configuration and how to write parelle runing code.

applications

challenging
latency, runtime start-up time

debug problem

References:

1. Occupy the Cloud: Distributed Computing for the 99%.
2. Serverless computation with OpenLambda