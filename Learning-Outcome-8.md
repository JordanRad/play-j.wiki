# Distributed Data
You are aware of specific data requirements for enterprise systems. You apply best practices for distributed data during your whole development process, both for non-functional and functional requirements. You especially take legal and ethical issues into consideration.

## How to achieve it?
I am planning to fulfill this learning outcome by applying the microservices theory within my project.

## Contribution & Evidence
Applying microservices requires data distribution between the APIs. Here is my diagram of my data distribution between the PlayJ services:

#### Individual Project

<img src="https://github.com/JordanRad/play-j/blob/main/resources/PlayJDBDiagram.png" alt="db-ip" width=1200/>

***

#### Group Project

<img src="https://github.com/JordanRad/play-j/blob/main/resources/Reservation%20Service.png" alt="db-gp" width=1200/>

All sensitive data is encrypted before being inserted in the datasbase. Therefore a possible malicious attack can lead only to the exposure of encrypted sensitive data which reduces the risk of misusing the information by the potential attackers.

#### GDPR
Both applications seem to be GDPR compliant, becase all the sensitive data is securely encrypted and it is not provided to any third-party service.

## Self-reflection

#### Sprint 1&2
For this learning outcome I would give myself **Beginning** and I need to research even more about the stored data within microservices and apply best practices.

#### Sprint 3&4
For this learning outcome I would give myself **Proficient** as I managed to strucutre the data efficiently between the services on both projects.



