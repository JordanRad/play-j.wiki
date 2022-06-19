# Distributed Data
You are aware of specific data requirements for enterprise systems. You apply best practices for distributed data during your whole development process, both for non-functional and functional requirements. You especially take legal and ethical issues into consideration.

## How to achieve it?
I am planning to fulfill this learning outcome by applying the microservices theory within the semester projects.

## Contribution & Evidence
Applying microservices requires data distribution between the APIs. Here is my diagram of my data distribution between the PlayJ services:

#### Individual Project

<img src="https://github.com/JordanRad/play-j/blob/main/resources/PlayJDBDiagram.png" alt="db-ip" width=1000/>

##### Technical approach
The project uses the database per service pattern. Each service reads and writes to only one database and they do not have any dependecy between each other in terms of the stored data.

***

#### Group Project

<img src="https://github.com/JordanRad/play-j/blob/main/resources/Reservation%20Service.png" alt="db-gp" width=1000/>


##### Technical approach
The project uses primarily the database per service pattern. Most of the services read and write to exactly one database. The only exception is the File upload API which shares a database with the Restaurant API, although is typically considered a bad practice in most cases. However, File upload API **only writes** to this database while the Restaurant API uses this particular data **only for visualisation**, so it does not vialolate the distributed data principles. All of the entries, inserted by the File upload API, **can be only read** by the Restaurant API. This way, possible issues like 2 microservices writing to the same database is avoided.


#### GDPR & Ethical issues
Both Individual project and Group project's applications seem to be GDPR compliant due the following reasons:
- All sensitive data is securely encrypted
- No data is exposed or provided to third-party services
- No subscriptions to email services and notifications are not included in the user-flow
- The users' accounts are not connected to any additional software and can be deleted safely anytime on request from a user's side
- The secure mechanism to protect the APIs does not include any usage of cookies
- No personal nor senstivie questions are part of the applications, so the user is not put at risk exposing personal or sensitive data uncousciously

All sensitive data is encrypted before being inserted in the datasbase. Therefore a possible malicious attack can lead only to the exposure of encrypted sensitive data which reduces the risk of misusing the information by the potential attackers.

#### TICT reports
- [TICT Report - Individual project](https://github.com/JordanRad/play-j/blob/main/resources/TICT%20PlayJ.pdf)
- [TICT Report - Group project](https://github.com/JordanRad/play-j/blob/main/resources/TICT%20DynamicDash.pdf)

## Self-reflection

#### Sprint 1&2
For this learning outcome I would give myself **Beginning** and I need to research even more about the stored data within microservices and apply best practices.

#### Sprint 3&4
For this learning outcome I would give myself **Proficient** as I managed to strucutre the data efficiently between the services on both projects.

#### Final Sprint
For this learning outcome I would give myself **Proficient/Advanced** as I managed to verify that my application is GDPR compliant and it is in compliance with any ethical cases.



