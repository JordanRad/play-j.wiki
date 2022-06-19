# Security by Design
You investigate how to minimize security risks for your application, and you incorporate best practices in your whole software development process. 

## How to achieve it?
This learning outcome can be achieved by getting familiar with the security risks the system can potentially face. OWASP top 10 is a nice guideline of the most common security risks. The outcome is considered fulfilled once the security is part of the project. For this learning outcome I plan to go through the OWASP top 10 and try to implement security against the most common attacks

## Contribution
**(Individual project)** Currently as a security I have the following:
- SQL Injection prevention with paramterized quieries to the database.
- Sensitive data such as passwords and payment details are encrypted before being stored in the database.
- JWT token-based API security which generates a JWT for each user with lifespan of 12 hours. Once they are over the token is invalid and the user need to refresh it.



## Evidence 
#### Broken Access Control - prevention:

<img src="https://github.com/JordanRad/play-j/blob/main/resources/BrokenAccessControl.png" alt="bac" width=1200/>

*Each user can access only his/hers resources, based on the account_id which is part of the security token

***

#### SQL Injection - prevention:

<img src="https://github.com/JordanRad/play-j/blob/main/resources/SQL-Injection.png" alt="sql-i" width=1200/>

*Paramterezied SQL queries are injection-safe in Golang, written this way

***

#### OWASP Top 10 
<img src="https://github.com/JordanRad/play-j/blob/main/resources/owasp.png" alt="sql-i" width=1200/>

| Security Issue |  Prevention |
|---|---|
| Broken Access Control  | Each user has access only to his/hers own resoruces which prevents each user to modify other users' resources.  |
| Cryptographic failiures | I have used a very well-known algorithm for encryption of sensitive data, called bcrypt|
| Injection  |  Parmaterized SQL queries |
| Insecure Design  |  I try not to expose any sensitive or security-related data. If I spot that I leaked a secret, I change this secret with a different one |
| Security Misconfguration  |  I do not send any security-related data except for the jwt which has a lifespan of 12 and then becomes invalid |
| Vulnerable and outdated components  | Dependatbot from GitHub notifies me, if a given depedency is insecure or deprecated  |
| Identification and Auth failiures | The client side application does not save any sensitive infromation, only a revokable JWT (which expires every 12 hours)  |
| Software and Data Integrity failiures  | All sensitive data, regarding the application in terms of exposing data in the CI/CD pipeline is hidden behind GtiHub Secrets which automatically shows each secret as **** which is unreadble for potential attackers.  |
| Security Logging and Monitoring  | I log only the type of the operation and its starting and ending time. Any sensitive data is not displayed in the log  |
| Server-side Request Forgery  |  Kong Ingress acts a reverse-proxy and the URLs of the microservices are hidden for the hackers |


For more details, please refer to the code in the repository

## Self-refelction
#### Sprint 1&2
I would say I deserve **Orienting**/**Beginning** for this learning outcome, because I still miss a lot of security in my system, however I am familiar with many security risks and I will add more security logic to the code in next sprints.

#### Sprint 3&4
I would say I am approaching **Proficient** for this learning outcome.

#### Final Sprint
I would say I am approaching **Proficient/Advanced** for this learning outcome, since I have e security mechanism against the most common attacks on the Internet, however no application is 100% bulletproof.




