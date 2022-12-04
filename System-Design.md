## 1. Introduction 
This document described high level design of proposed solution for EventApp. It is a event app where APIs are used to perform CRUD operations. 

## 2. Technology Components
It is proposed to use below technologies for implementing the solution
* Django with Django Rest Framework
* PostgreSQL as database
* Poetry as a Package Management service
* Pytest as a testing framework
* React as a frontend framework

## 3. High Level System Design
Below diagram describes high level architecture
<p align="center">
<img src="https://user-images.githubusercontent.com/34100527/205452891-8e47175f-fcab-4bc7-a57f-92aac2b2a5c2.png" width="400" height="700" />
</p>

### 3.1 Non-Functional Requirements: 
* Deployment can be limited to one region or can be global according to requirements. 
* Users of EventApp can access exposed API’s directly.
* Services can be in EC2/ECS/EKS are stateless with connection to SQL database.
* Docker container are based on Django with Nginx as a web-server.
* API exposed from EC2/ECS/EKS are Rest based.

### 3.2 Cloud Components
The infrastructure in cloud requires several components and a proper internal network configuration to achieve maximum level of security during the whole dev to prod cycle. The followings describes the main components.

#### 3.2.1 API Management
This component serves all requests from client applications, which then forwards them to respective backend services. The API acts as a façade to the backend services, allowing API providers to abstract API implementations and evolve backend architecture without impacting API consumers.  

Load Balancer
It can be on L4 of the Open Systems Interconnection (OSI) model that supports both inbound and outbound scenarios. It distributes inbound flows that arrive at the load balancer's front end to the backend pool instances.  

Docker containers in pods (auto-scale functionality can be implemented). 

**Monitoring**
Logs can be saved on Cloudwatch/Grafana. 

### 3.3 Database (PostgreSQL)
The PostgreSQL database is selected for this solution as a storage of all necessary persistent information.

## 4.Application Modules
This section describes the modules which would be developed to implement the end to end solution. At this point, it is designed considering these components as stateless.

### 4.1 External API integrations
Provided REST based APIs for integration.
As shown in below screenshot, these are the API's provided

<p align="center">
<img src="https://user-images.githubusercontent.com/34100527/205510352-fd92797f-86ff-4e2e-a6a8-9f05278ceb4d.jpg" width="1000" height="1000" />
</p>
