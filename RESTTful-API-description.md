# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: *Write your description here*

The HR Core API is part of the larger HR Management system that offers all functionalities required to Human Resource management tasks. The focus of the HR Core API is to provide all the Employee related data through the API. The Employee's personal data as well as organization-related data is Read and Written through the API interface. These details are consumed by every other service in the HR management system as well as the Clients. The access to the employee's data is confidential and only accessible from providing credentials because all of this data is sensitive. The larger HR management system may have several key components. Following is a list of components and their functionality in brief:

* HR core - Handle employee data including personal information, organization, roles, departments, leave plans, and timesheet
* Payroll - Calculate employee salaries
* Training - Keep track of internal/external training participated by employees
* Onboarding- Keep track of new employee onboarding tasks
* Recruitment - Keep track of potential new employees
* Performance- Employee performance evaluation system
* Scheduling - Managing all the shifts and working hours of employees

Figure 01 depicts how these systems will communicate with each other. During this project, we will focus on HRCore and Payroll services which are marked in red.

![Figure 1](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/fig1.jpg)

We have designed the above system considering the microservices architecture. Each of these services will be a separate microservice. They will communicate with each other using the REST API protocol. The complete system is exposed to the outside via an API Gateway and there are also separate management APIs to perform service discovery and other utility functions inherent to a microservice system. The API Gateway will delegate each request to the relevant API and also return responses to clients.

In this implementation, we will be mainly focusing on the HRCore API. We planned to expose the APIs in HRCore for data creation/retrieval/update/delete employee data, roles, leave plans, timesheet(shift) management, department and organization details. The Web Client will be also implemented as the API client and the Auxiliary service will be the Payroll service which generates all the salary information by calling the HRCore API to get all the employee details.


---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*


The HR Core API has multiple main concepts internally to provide its services. All relationships are centered around the Employee. An employee has a profile that contains his basic information. An Employee belongs to a single  Organization. There can be multiple Organizations that correspond to different branches of the business or different locations. There are multiple Employees assigned to a single Organization.

An employee also has a role. Roles are job types that each have different privileges and benefits. There can be more than one Employee assigned to a single role. Employees also have a Leave Plan. The leave plan is unique to each employee and it has details about what are the planned leaves for the future months. Employees also have a Timesheet that tracks their working times each day. Timesheet data is used by multiple other services including the Payroll microservice to calculate the monthly salary information.

Figure 2 describes the relationship among entities in the HRCore microservice and Payroll microservice. (Microservices we are focusing on)

![Figure 2](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/fig2.jpg)
---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients or services that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: *Write your text here*

1. Web Client

The web client is the main method to interact with the system. The main functionalities of the system are listed below.

* Using the web client, employees can view their profiles and edit their information. To implement this feature, the web client internally calls the HRCore microservice, where we can create/retrieve/edit/delete employee details such as personal details, roles, and the department in the organization using different endpoints.
* Employees can apply leaves through the system and view/add/update/delete their attendance. Web client calls HRCore microservice to view/add/update/delete the leave_plan data in the database.
* Web client allows viewing the employee list by selecting an organization. Web client calls the HRCore microservice to retrieve data (including their names, departments, and roles) of employees who are associated with the selected organization.
2. SDK Client

* The HR management system has exposed some functionalities to 3rd party applications via an SDK. This helps other developers to connect to the system and retrieve the required data. The SDK can be used by other software integrations of the same organization to get Employee details. SDK also allows to crete new data that is related to employee performance and attendance. SDK can be implemented through multiple languages like Java, Python, JavaScript. Internally, the SDK will communicate with the system via the exposed API endpoints. 

3. Payroll Service client

* The system has the functionality to view payroll details. For that web client calls the payroll microservice (to get data) and then the payroll service will call the HR core API to get relevant employee data and timesheet data to calculate the payroll.

4. Performance service client

* The system provides functionality to conduct employee performance evaluations. These evaluations are available through the web client. Internally it will call the performance microservice to get the relevant data.
Performance microservice will call HRCore API to get employee data and timesheet data to evaluate the employee performance.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: *Write your text here*

Below are 2 different API's that are resembles the functionalities of our API

**1. Cezanne HR**

Cezanne HR is a cloud HR system that covers the complete employee lifecycle from the recruitment process to performance management. They have an [open API](https://api.cezannehr.com/?version=latest&fbclid=IwAR3K65DpJqed525ev5RdADfNR25AvSXZVEFURfTu8O5aA1y6286OKA6K8wQ#intro) that allows the integration of data with other applications. API provides a secure window to access data and reduces cost, time, and third-party integration risks. 

The Cezanne HR API is a REST API that provides CRUD operations for different functionalities.

For that, this system provides several APIs as listed below.

* Employee records API - this includes personal information API, contact details API, skills API, and employment details API. These act as separate APIs and enable all the information of the employee to be retrieved and modified.
* Absence API - This API enables information retrieval and modifications for the employee absence.
* Compensation and benefits API - This API use CRUD operations related to employee compensation, bank details, and benefits.
* Timesheet API - This API enables access and modify employee time records. Helps to track employee shifts.
* Payroll API - enables data to calculate employee salary including tax, deductions, and basic payment.
* Training API -  API provides information related to employee development activities data to be retrieved and modified.
* Onboarding API - enables information related to employee onboarding phase

All of these APIs provide different functionality to create, read, update and delete to interact with the database. These functionalities are mapped to HTTP methods GET, POST, PUT, PATCH, and DELETE. So, this API is can classify as CRUD REST API.

Cezanne HR API has different Clients from different industries, including education, manufacturing, technology, and healthcare. All these clients use Cezanne HR API to manage their HR system. One of the main clients in the education industry is the International schools partnership (ISP) organization. The organization uses Cezanne HR to manage its 7000 employees in 50 schools. 

PRMA is a company in the health care industry that use Cezanne HR API to manage their HR system. 

**2. Personio API**

[Personio](https://developer.personio.de/) is another HR API that allows integration with external clients.

This API provides different APIs to retrieve and modify employee personal data, attendance, and absence data. Also provides APIs related to employee hiring, management, and payroll functionalities.

The API is a CRUD REST API where all the functionality use GET, POST, PUT, PATCH, and DELETE methods.

Prima.it, Buddy healthcare system, SkinVision, and Mentimeter are some of the companies that are used Personio API for their HR system.



---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Task 1|Sameera Wickramasekara|| 
|Task 2|Sameera Wickramasekara|| 
|Task 3|Anusha Ihalapathirana|| 
|Task 4|Anusha Ihalapathirana|| 
|||| 