# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand connectedness and/or hypermedia</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is mandatory that all your resources are connected. <strong>You cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 15 points)</strong>
</summary>

<bloquote>
You can get a maximum of 15 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## Resource relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Include a state diagram of your application, in which each resource is a state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image

<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Forum_state_diagram.png"></img>

</bloquote>

</details>

---

:pencil2: *Draw here your state machine diagram*

Note - We decided to keep different colors for different models to reduce the complexity.

![Figure 1](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/dl4.jpg)



Our system has five separate branches in the URI tree and has transitions between branches.

_some of the Employee state transitions are explained below_

Employee resource has transitions to reach other branches(Department, organizatoin, role and leave) and is same with the other branches.

Also, it has a transition named "collection" to reach EmployeeCollection resource.

Employee resource has "by-org" transition to EmployeeByOrganization state and EmployeeByOrganization has item transition to reach Employee state.

The below table shows the transitions with descriptions

|**From resource**| **transition**|**To resource**|**desctiption for custom**|
|:------:|:----------------:|:----------------:|:----------------:|
|RoleCollection|add-role|RoleCollection|transition to the same state|
|RoleCollection|item|Role|transotion to role item|
|RoleCollection|employee-all|employeeCollection|transotion to get employee list|
|Role|edit|Role|transotion to the same state|
|Role|delete|Role|transotion to the same state|
|Role|collection|RoleCollection|transition to role collection|
|OrganizationCollection|add-org|OrganizationCollection|transotion to the same state|
|OrganizationCollection|item|Organization|transotion to the organization item|
|Organization|edit|Organization|transotion to the same state|
|Organization|delete|Organization|transotion to the same state|
|Organization|collection|OrganizationCollection|transotion to organization collection|
|OrganizationCollection|employee-all|employeeCollection|transotion to the employee collectoin|
|DepartmentCollection|add-dept|DepartmentCollection|transotion to the same state|
|DepartmentCollection|item|Department|transotion to department state|
|DepartmentCollection|employee-all|employeeCollection|transotion to employee collection|
|Department|edit|Department|transotion to the same state|
|Department|delete|Department|transotion to the same state|
|Department|collection|DepartmentCollection|transotion to department collection|
|LeaveplanCollection|add-leave|LeaveplanCollection|transotion to the same state|
|LeaveplanCollection|item|Leaveplan|transotion to leave plan|
|Leaveplan|edit|Leaveplan|transotion to the same state|
|Leaveplan|delete|Leaveplan|transotion to the same state|
|Leaveplan|collection|LeaveplanCollection|transotion to leave collection|
|Leaveplan|employee|Employee|transotion to employee|
|Employee|edit|Employee|transotion to the same state|
|Employee|delete|Employee|transotion to the same state|
|Employee|add-leave|Employee|transotion to the same state|
|Employee|department|Department|transotion to department|
|Employee|leaves|LeaveplanCollection|transotion to leave collection|
|Employee|role|Role|transotion to the role|
|Employee|organization|Organization|transotion to organization|
|Employee|collection|EmployeeCollection|transotion to employee collection|
|Employee|by-org-role|EmployeeByOrganization&Role|transotion to employees by organization and role|
|Employee|by-org|EmployeeByOrganization|transotion to the employees by organization|
|Employee|by-org-dept|EmployeeByOrganization&Department|transotion to employees by organization and department|
|Employee|by-org-dept-role|EmployeeByOrganization&Department&Role|transotion to employees by organization, dept and role|
|EmployeeCollection|item|Employee|transotion to the employee|
|EmployeeByOrganization&Role|item|Employee|transotion to the employee|
|EmployeeByOrganization&Role|up|EmployeeCollection|transotion to the employee collection|
|EmployeeByOrganization&Role|organization|Organization|transotion to the org|
|EmployeeByOrganization&Role|role|Role|transotion to the role|
|EmployeeByOrganization|up|EmployeeCollection|transotion to the employee collection|
|EmployeeByOrganization|item|Employee|transotion to the employee|
|EmployeeByOrganization|organization|Organization|transotion to the org|
|EmployeeByOrganization&Department|up|EmployeeCollection|transotion to the employee collection|
|EmployeeByOrganization&Department|item|Employee|transotion to the employee|
|EmployeeByOrganization&Department|organization|Organization|transotion to the Organization|
|EmployeeByOrganization&Department|department|Department|transotion to the department that employees are belongs to|
|EmployeeByOrganization&Department&Role|add-employee|EmployeeByOrganization&Department&Role|transotion to the same state|
|EmployeeByOrganization&Department&Role|role|Role|transotion to the role|
|EmployeeByOrganization&Department&Role|item|Employee|transotion to the employee|
|EmployeeByOrganization&Department&Role|up|EmployeeCollection|transotion to the employee collection|
|EmployeeByOrganization&Department&Role|organization|Organization|transotion to the organization|
|EmployeeByOrganization&Department&Role|department|Department|transotion to the department|
---


## API design

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>If you are using an hypermedia type you must provide the profile utilized, including. 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li></ul>

</bloquote>

</details>

---


:pencil2: <strong>Put the link to your API documentation here</strong>

**API Documentation - Swagger link** [http://127.0.0.1:5000/apidocs/](http://127.0.0.1:5000/apidocs/)

Run the project as mentioned in the [Readme file](https://github.com/anushaihalapathirana/PWP) and go to the above link


Documentation of a profile with link relations and semantic descriptors are listed below

* Role item profile - [http://127.0.0.1:5000/profiles/role_item/](http://127.0.0.1:5000/profiles/role_item/)
* Role collection profile - [http://127.0.0.1:5000/profiles/role_collection/](http://127.0.0.1:5000/profiles/role_collection/)
* Organization item profile - [http://127.0.0.1:5000/profiles/organization_item/](http://127.0.0.1:5000/profiles/organization_item/)
* Organization collection profile - [http://127.0.0.1:5000/profiles/organization_collection/](http://127.0.0.1:5000/profiles/organization_collection/)
* Department item profile - [http://127.0.0.1:5000/profiles/department_item/](http://127.0.0.1:5000/profiles/department_item/)
* Department collection profile - [http://127.0.0.1:5000/profiles/department_collection/](http://127.0.0.1:5000/profiles/department_collection/)
* Employee item profile - [http://127.0.0.1:5000/profiles/employee_item/](http://127.0.0.1:5000/profiles/employee_item/)
* Employee by relation collection profile -[ http://127.0.0.1:5000/profiles/employee_by_relation_collection/]( http://127.0.0.1:5000/profiles/employee_by_relation_collection/)
* LeavePlan item profile - [http://127.0.0.1:5000/profiles/leaveplan_item/](http://127.0.0.1:5000/profiles/leaveplan_item/)
* LeavePlan collection profile - [http://127.0.0.1:5000/profiles/leaveplan_collection/](http://127.0.0.1:5000/profiles/leaveplan_collection/)

Error profile and link relation url

* Error profile - [http://127.0.0.1:5000/profiles/error/](http://127.0.0.1:5000/profiles/error/)
* Link relations - [http://127.0.0.1:5000/hr_system/link-relations/](http://127.0.0.1:5000/hr_system/link-relations/)

---

## Hypermedia Implementation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if your API uses hypermedia</strong>
</summary>

<bloquote>
Declare your chosen mediatype, and provide your reasoning for choosing that mediatype. For each custom link relation defined in your API's namespace, explain why it was needed (i.e. why there wasn't a suitable relation in the IANA standard). Explain how Connectedness is achieved in your API.
</bloquote>
</details>

---

:pencil2: <strong>Write your description here</strong>

We used the Mason hypermedia type for this project.

Reasons for selecting Mason
* we decide to use that because we are familiar with Mason(from exercise 3) and also it help us to build standardized hypermedia-enabled services.
* Mason also provides a way to standardize error handling in our API and it will provide helpful information when developing the client.
* It is based on JSON which is what we are familiar with and it helps us to understand the concepts. 


Connectedness in API means starting from one resource it is possible to reach every resource (by following hypermedia links).
It is easy to figure out by state diagram, as we described in the "Resource relations" section. In that, it is possible to reach every resource, starting from any resource.
When we implement the hypermedia we followed that diagram we designed.


The below table contains the custom link relations defined in our API namespace (hrsys) and the reasons for adding it.

|**Custom link relation**|**Reason**|
|:----------------:|:----------------:|
|hrsys:role|To get role item|
|hrsys:delete-role| To delete role. no IANA standard method for delete|
|hrsys:add-role|To add new role|
|hrsys:delete-organization|To delete and organization. no IANA standard method for delete|
|hrsys:organization|To get organization item|
|hrsys:add-organization| To add organization to the collection|
|hrsys:add-employee|Add an employee to the collection|
|hrsys:employee|To get employee item|
|hrsys:delete-employee|To delete an employee. No IANA standard method for delete|
|hrsys:by-org|To get employees by organization|
|hrsys:by-org-dept|To get employees by organization and department|
|hrsys:by-org-role|To get employees by organization and role|
|hrsys:by-org-dept-role|To get employees by org, dept and role|
|hrsys:employee-all|To get all the employees in all organizations|
|hrsys:add-dept|To add a new department|
|hrsys:delete-dept|To delete department. no IANA standard method for delete|
|hrsys:department|To get department item|
|hrsys:add-leave|To add a new leave for employee|
|hrsys:leaves|To get employee planned leaves|
|hrsys:delete-leave|To delete a leave of an employee|


---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||Sameera Panditha Wickramasekara|| 
||Anusha Ihalapathirana|| 
|||| 
|||| 
