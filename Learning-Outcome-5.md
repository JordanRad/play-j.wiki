# Development and Operations (DevOps)
You set up environments and tools which support your chosen software development process. You provide governance for all stakeholders’ goals. You aim for as much automation as possible, to enable short release times and high software quality.

## How to achieve it?
This learning outcome requires both theoretical and practical knowledge. Respectively, I need to do a research and apply it. This means that the development process should include the useage of tooling like, GitHub Actions (CI/CD), Docker and Kubernetes.

## Contribution
DevOps includes many tools the developers can use to make the development process better, smoother and more efficient. What I managed to add to my project is the following DevOps tools and techniques:
- Extensive usage of Docker in the development process, I have a Docker compose along with images for each microservice 
- CI pipelines which trigger common tests of the backend as well as the tests for a particular microservice. I set up a pipeline per service 
- CD pipelines which build, tag and push Docker images to a registry (DockerHub in my case)
- SonarCloud helps me carching bugs and errors at an early stage which is very beneficial for the project development.
- Kubernetes was a nice deployment tooling. Relatively easy to use and very powerful, especially for highly scalable microservice architectures.

Apart from the technical aspect of this topic, I managed to set up a suitable software development life cycle during the semester. At any point I knew what I did successfully and mostly covered it at least with some automated and manual tests to verify it and what I should do next. I separated the project into core features (epics in Jira) and tried to implement from the hardest features for me all the way to the easier ones.

Useful links:
- [Local Environment - Individual Project](https://github.com/JordanRad/play-j/blob/main/compose/docker-compose.yml)


## Evidence 
#### Sprint 1&2
I have setup CI for my monorepo of this project and my CI pipelines include only building step by now. Also, I have a Dockerfile to generate an image for my existing backend service and Docker compose for the database.

#### Sprint 3&4
I have significantly imrpoved my development lifecycle using the above mentioned techniques. Moreover I managed to deliver more functionalities and stay relavtively "bug-free" throughout the sprints.

<img src="https://github.com/JordanRad/play-j/blob/main/resources/SonarCloud.png" alt="sonar" width=800/>

*most of the code smells alrams came from the auto-generated code!

#### Final Sprint 
I have added the most powerful tool to my development process, namely Kubernetes:

<img src="https://github.com/JordanRad/play-j/blob/main/resources/Kubernetes.png" alt="k8" width=800/>

## Self-reflection
#### Sprint 1&2
I would assess my current progress on this learning outcome as **Beginning**. I have initial idea of how to use DevOps tools and concepts, although there is a lot more to be added.

#### Sprint 3&4
I would give myself here **Proficient**, mainly because I became better at writing quality software by taking advantage of some well-known DevSecOps practices.

#### Final Sprint
I would give myself an **Advanced**, since I demonstrated that I can utilize a lot of DevOps tools which contributed to a easier, more straightforward and secure development.



