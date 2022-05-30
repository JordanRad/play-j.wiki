# Scalable Architectures
Besides functionality, you develop the architecture of enterprise software based on quality attributes. You especially consider attributes most relevant to enterprise contexts with high volume data and events. You design your architecture with future adaptation in mind. Your development environment supports this by being able to independently deploy and monitor the running parts of your application. 

## How to achieve it?
First and foremost I need to define the units of my system. Once I know all system components, I can start thinking of a strategy how to possibly scale my system.

## Contribution
Here is the initial architecture of my application:

***
<img src="https://github.com/JordanRad/play-j/blob/main/resources/ArchitectureDiagramV1.png" alt="V1" width=800/>

***
Here is a diagram without a messaging component:

<img src="https://github.com/JordanRad/play-j/blob/main/resources/ArchitectureDiagramV2.png" alt="V1" width=800/>

***
Here is a diagram of the Kubernetes deployment schema, including a messaging component, using gRPC:

<img src="https://github.com/JordanRad/play-j/blob/main/resources/ArchitectureDiagramV3.png" alt="V1" width=800/>

Explanation:

Kuberntetes provides sevral ingress controller opportunities. Kong seemed to be suitable, this is why I placed a Kong Ingress Controller as a proxy in my K8 cluster. Within the cluster can live N-replicas of each microservice. All of them are http-based services. A communication element has been added, using gRPC where Payment Service acts as a gRPC server and the Account Service acts as a gRPC client. Kubernetes, if used properly, can be more than enough to up/down scale the application, depending on the traffic. 

## Self-reflection
#### Sprint 1&2
I would assess my work on this learning outcome as **Beginning**. I have not reached the step when I can state that my application is highly scalable, however I continue my research on this topic.
#### Sprint 3&4
I would assess my work on this learning outcome as **Proficient**. I managed to create a suitable schema of how to build a scalable distributed system.



