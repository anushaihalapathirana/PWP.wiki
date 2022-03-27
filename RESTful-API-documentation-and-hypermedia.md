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

Employee resource has transitions to reach other branches(Department, organizatoin, role and leave) and is similar to the other branches.
Also, it has a transition named "collection" to reach EmployeeCollection resource 
Employee resource has "by-org" transition to EmployeeByOrganization state and EmployeeByOrganization has item transition to reach Employee state.

The below table shows the transitions with descriptions for custom relations

|**From resource** | **transition**|**To resource**|**custom**|**desctiption for custom**|
|:------: |:----------:|:----------------:|:----------------:|:----------------:|
|RoleCollection|add-role|RoleCollection|yes|transition to the same state|
|RoleCollection|item|Role|no||
|RoleCollection|employee-all|employeeCollection|yes|link relation to get employee list|
|Role|edit|Role|no||
|Role|delete|Role|no||
|Role|collection|RoleCollection|no||
|OrganizationCollection|add-org|OrganizationCollection|yes|link relation to add a new organization to collection|
|OrganizationCollection|item|Organization|no||
|Organization|edit|Organization|no||
|Organization|delete|Organization|no||
|Organization|collection|OrganizationCollection|no||
|OrganizationCollection|employee-all|employeeCollection|yes|link relation to get employee list|
|DepartmentCollection|add-dept|DepartmentCollection|yes|link relation to add a new department to collection|
|DepartmentCollection|item|Department|no||
|DepartmentCollection|employee-all|employeeCollection|yes|link relation to get employee list|
|Department|edit|Department|no||
|Department|delete|Department|no||
|Department|collection|DepartmentCollection|no||
|LeaveplanCollection|add-leave|LeaveplanCollection|yes|link relation to add a new leave to collection|
|LeaveplanCollection|item|Leaveplan|no||
|Leaveplan|edit|Leaveplan|no||
|Leaveplan|delete|Leaveplan|no||
|Leaveplan|collection|LeaveplanCollection|no||
|Leaveplan|employee|Employee|yes|link relation to get employee data|
|Employee|edit|Employee|no||
|Employee|delete|Employee|no||
|Employee|add-leave|Employee|yes|link relation to add a new leave to employee|
|Employee|department|Department|yes|link relation to get department of the employee|
|Employee|leaves|LeaveplanCollection|yes|link relation to get leaves of the employee|
|Employee|role|Role|yes|link relation to get role of the employee|
|Employee|organization|Organization|yes|link relation to get organization of the employee|
|Employee|collection|EmployeeCollection|no||
|Employee|by-org-role|EmployeeByOrganization&Role|yes|link relation to get the list of employees of same organization and role|
|Employee|by-org|EmployeeByOrganization|yes|link relation to get the list of employees of same organization|
|Employee|by-org-dept|EmployeeByOrganization&Department|yes|link relation to get the list of employees of same organization and department|
|Employee|by-org-dept-role|EmployeeByOrganization&Department&Role|yes|link relation to get the list of employees of same organization, dept and role|
|EmployeeCollection|item|Employee|no||
|EmployeeByOrganization&Role|item|Employee|no||
|EmployeeByOrganization&Role|up|EmployeeCollection|no||
|EmployeeByOrganization&Role|organization|Organization|yes|link relation to get the organization that employees are belongs to|
|EmployeeByOrganization&Role|role|Role|yes|link relation to get the role that employees are belongs to|
|EmployeeByOrganization|up|EmployeeCollection|no||
|EmployeeByOrganization|item|Employee|no||
|EmployeeByOrganization|organization|Organization|yes|link relation to get the organization that employees are belongs to|
|EmployeeByOrganization&Department|up|EmployeeCollection|no||
|EmployeeByOrganization&Department|item|Employee|no||
|EmployeeByOrganization&Department|organization|Organization|yes|link relation to get the organization that employees are belongs to|
|EmployeeByOrganization&Department|department|Department|yes|link relation to get the department that employees are belongs to|
|EmployeeByOrganization&Department&Role|add-employee|EmployeeByOrganization&Department&Role|yes|link relation to add new employee|
|EmployeeByOrganization&Department&Role|role|Role|yes|link relation to get the role that employees are belongs to|
|EmployeeByOrganization&Department&Role|item|Employee|no||
|EmployeeByOrganization&Department&Role|up|EmployeeCollection|no||
|EmployeeByOrganization&Department&Role|organization|Organization|yes|link relation to get the organization that employees are belongs to|
|EmployeeByOrganization&Department&Role|department|Department|yes|link relation to get the department that employees are belongs to|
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

[http://127.0.0.1:5000/apidocs/](http://127.0.0.1:5000/apidocs/)

Run the project as mentioned in the [Readme file](https://github.com/anushaihalapathirana/PWP) and go to the above link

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
|hrsys:delete-role| need to delete role. no IANA standard method for delete|
|hrsys:add-role|Thhis needs to add new role|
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
|hrsys:delete-dept|need to delete department. no IANA standard method for delete|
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
