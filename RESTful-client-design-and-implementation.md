# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 35 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section for your client. In addition you can score 10 additional points for implementing an auxiliary service.
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

This human resource management system targets to improve the productivity of the human resource departments in companies.
The main goal of this system is to provide an efficient way to filter, edit, delete and add employees, organizations, departments and roles. 
A company can have multiple organizations, departments, roles, and thousands of employees under those organizations. It is hard to manage all the resources manually and it is crucial to handle data efficiently and accurately. This system manages all the details related to these resources.

This system is capable to add any number of organizations, departments, and roles. It allows adding employees' details to the system based on their organization, department, and role.
each employee can add their leave plans (one leave at a time). This allows the system to track employee leaves.

This HR system helps to save time by automatically calculating employee payroll data. It uses employee leave plan history and salary details for the calculations.

This system will provide streamlined processes that increase the productivity and work management of the company.

We are using RESTful API to manage employee data, organization data, department data, role data, leave data, and payroll-related data. 
All the resources have REST endpoints for GET, POST(add), DELETE, and PUT(edit) functionalities.

Application provides facility for employees to access their data, apply leaves and modify selected fields.

Client features only support for Admin's now.



The below table specifies the API resource/s that cover in the client


|Usecase|  Resource name | Resource url | Supported Methods  |
|:-------------------: |:-------------------: |:------------:|:--------------------:|
|Create role |RoleCollection | /api/roles/   |POST|
|Modify/delete role |RoleItem | /api/roles/{roleCode}/   |PUT, DELETE|
|Retrieve all role |RoleCollection| /api/roles/   | GET |
|View specific role |RoleItem | /api/roles/{roleCode}/   |GET|
|Create Organization |OrganizationCollection | /api/organizations/   |POST|
|Modify/delete Organization |OrganizationItem | /api/organizations/{organization_id}/   |PUT, DELETE|
|Retrieve all Organization |OrganizationCollection| /api/organizations/   | GET |
|View specific Organization |OrganizationItem | /api/organizations/{organization_id}/   |GET|
|Create Department |DepartmentCollection | /api/departments/   |POST|
|Modify/delete Department |DepartmentItem | /api/departments/{department_id}/   |PUT, DELETE|
|Retrieve all Department |DepartmentCollection| /api/departments/   | GET |
|View specific Department |DepartmentItem | /api/departments/{department_id}/   |GET|
|Create Employee |EmployeeCollection | api/organizations/{organization_id}/departments/{department_id}/roles/{roleCode}/employees/  |POST|
|Modify Employee|EmployeeItem | api/employees/{employee_id}/  |PUT|
|Retrieve all Employee|EmployeeByRlationCollection | api/organizations/{organization_id}/departments/{department_id}/roles/{roleCode}/employees/ |GET|
|View specific employee data |EmployeeItem| api/employees/{employee_id}/   | GET |
|Delete employee |EmployeeItem| api/employees/{employee_id}/   | DELETE |
|Apply a leave |LeavePlanByEmployeellection | api/employees/{employee_id}/leaveplans/  |POST|
|Retrieve all leaves |LeavePlanByEmployeellection|  api/employees/{employee_id}/leaveplans/  | GET |
|View specific leave |LeavePlanItem | api/employees/{employee_id}/leaveplans/{leaveplan_id} |GET|




---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>




---


:pencil2: *Write here your text*

![Figure 1](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/usecase.jpg)

## Note

To achieve a user-friendly and functional client UI, the client performs URL building for searching the employee
by Organization, Department and Role. The URLs are retrieved as templated controls by the client, and the values that are applicable 
for those templated values are inserted by the client.

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

Note- Role and department screens are similar to organization screens. Use the same UI design

![Figure 2](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/home1.png)

![Figure 4](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/emp1.png)

![Figure 5](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/edit_emp1.png)

![Figure 6](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/add_data1.png)

![Figure 7](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/org1.png)

![Figure 8](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/edit_org1.png)

![Figure 9](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/add_org1.png)

![Figure 11](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/payroll.png)
---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

![Figure 10](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/screenworkflow1.jpg)

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests.</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

---


# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

:pencil2: *Write your description here*

This service use to calculate all the employee's salary based on their basic salary details and leaves. 
It will generate csv file and admin can download it from client.

Payroll calculations are based on employee basic salary and number of leaves he took in the month. 
Assumption here is only one leave is allowed for a month (with payment). All the other leaves will be no pay leaves.

When user clicks the payroll tab in side menu REST API call will send to HRCore microservice.
 From HRCore microservice, another REST API call will send to Payroll microservice with required employee data. 
 Payroll microservice do all the payroll related calculations for all the employees in the database and it will generate the excell file data.
 These data will send back to HRCore microservice and available for the download functionality.
 

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*


![Figure 12](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/auxilary.jpg)

|**Request** | **Method**|**Response**|**Response Data**|
|:------: |:----------:|:----------------:|:----------------:|
|generate payroll data|GET| payroll csv | csv content|
|payroll request|POST| payroll data| generated payroll data|



---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Employee + leave client + payroll|Sameera Wickramasekara|| 
|Role, department, organization, payroll|Anusha Ihalapathirana|| 
|||| 
|||| 
|||| 