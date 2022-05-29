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

Each component can be replicated within the architecture which will introduce a load balancer to the system.

## Self-reflection
#### Sprint 0&1
I would assess my work on this learning outcome as **Beginning**. I have not reached the step when I can state that my application is highly scalable, however I continue my research on this topic.
#### Sprint 2&3
I would assess my work on this learning outcome as **Proficient**. I managed to create a suitable schema of how to build a scalable distributed system.



