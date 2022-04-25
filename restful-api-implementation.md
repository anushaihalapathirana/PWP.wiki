# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all implemented resources. Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the Minimum requirements section from the Project work assignment. <em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

**Assumptions**

Every employee, organization, the department has unique IDs which are given when creating the object. The role has unique code that can use to identify each role separately.

Users are not allowed to change these unique IDs in the PUT API calls.

Users can apply for one day's leave at a time. Cannot select multiple dates.


|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|RoleCollection       | /api/roles/   |This endpoint will use to retrieve all the roles and add new role to the system |GET, POST  | Yes |
|RoleItem       | /api/roles/{roleCode}/| Use to access one item, update and delete item by providing role code | GET, PUT, DELETE | Yes|
|OrganizationCollection  | /api/organizations/ |Use to retrieve all the organizations and add new organizations to the system |GET, POST  | Yes |
|OrganizationItem | /api/organizations/{organization_id}/| Use to access one organization, update and delete item by providing organization id | GET, PUT, DELETE | Yes|
|DepartmentCollection  | /api/departments/ |Use to retrieve the department list and add new department to the system |GET, POST  | Yes |
|DepartmentItem | /api/departments/{department_id}/| Use to view one department, update and delete department by providing department id | GET, PUT, DELETE | Yes|
|EmployeeByRlationCollection  |, "api/employees/" |Can get employee list based on organization, department, role using this all 5 URLs |GET  | Yes |
|EmployeeByRlationCollection  |  "api/organizations/{organization_id}/departments/{department_id}/roles/{roleCode}/employees/" |Can get employee list based on organization, department, role |GET  | Yes |
|EmployeeByRlationCollection  |   "api/organizations/{organization_id}/departments/{department_id}/employees/"|Can get employee list based on organization and department |GET  | Yes |
|EmployeeByRlationCollection  |  "api/organizations/{organization_id}/employees/"|Can get employee list based on organization |GET  | Yes |
|EmployeeByRlationCollection  |  "api/organizations/{organization_id}/roles/{roleCode}/employees/"|Can get employee list based on organization and role|GET  | Yes |
|EmployeeCollection | api/organizations/{organization_id}/departments/{department_id}/roles/{roleCode}/employees/|Users can add employee to the system by only using this API call. Need to provide organization id, department id and role code to add employee to the system | POST | Yes|
|EmployeeItem | api/employees/{employee_id}/|Use to access one employee, edit and delete data | GET, PUT, DELETE | Yes|
|LeavePlanByEmployeellection  | api/employees/{employee_id}/leaveplans/ |Use to get all the leave plans of given employee and add leave plan to an employee|GET, POST | Yes |
|LeavePlanItem | api/leaveplans/{leaveplan_id}/|Use to edit and delete a leave plan| PUT, DELETE | Yes|

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, and Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in Deadline 4.
</bloquote>

</details>

---

:pencil2: *Write your text here*

**Addressability** - In the API, every resource can reach through a unique identifier. As an example, EmployeeItem resource has an endpoint to get employee data by providing a unique employee_id. request to http://127.0.0.1:5000/api/employees/1/ and http://127.0.0.1:5000/api/employees/2/ give different results.

All the resources are addressable through a unique identifier. 
1. Role - using unique code API provids facilities to delete edit and view role data
     - /api/roles/MAN/ - for manager
     - /api/roles/ENG/ - for engineer
2. Organization - using unique id API provids facilities to delete edit and view organization data 
     - /api/organizations/O01/ 
     - /api/organizations/O02/
3. Department - using unique id API provids facilities to delete edit and view department data 
     - /api/departments/D01/ 
     - /api/departments/D02/
4. Employee - using unique id API provids facilities to delete edit and view employee data 
     - /api/employees/E01/ 
     - /api/employees/E02/
    
    Can view employee list by providing unique organization id, department id or role code

5. Leave Plan - using unique employee id API provids facilities to view employee leave plan data 
     - /api/employees/E01/leaveplans
     - /api/employees/E02/leaveplans

     Cna view leave plan data by providing unique leave plan id

**Uniform interface** - The principle is to use HTTP methods for actions and follow HTTP standards for their implementation. We used HTTP protocol methods GET, POST, PUT and DELETE

Example - EmployeeItem resource /api/employees/<employee_id> endpoint contains GET, PUT and Delete method implementations to get single employee data, edit single employee data and delete an employee respectively.

1. GET used to return the resource representation
 - RoleCollection has a GET method that returns role list in the database
 - RoleItem has a GET method that returns only the role given in the URI
  
Similar to Role GET functionality, all other 4 resources has this functionality implemented

2. PUT used to change the resource state
 - RoleItem resource has a PUT method that edits the role mentioned in the URI parameter
 
Similar to Role GET functionality, all other 4 resources has this functionality implemented

3. POST used to create resources
- RoleCollection resource has a POST method that add the new role
 
Similar to Role POST functionality, all other 4 resources has this functionality implemented

4. DELETE removes a resource from the server
- RoleItem resource has DELETE method that deletes the role mentioned in the URI parameter
 
Similar to Role DELETE functionality, all other 4 resources has this functionality implemented

**Statelessness** - This principle states that client session data should not be stored on the server-side. To track the user logins we are using API keys. The key is generated and stored in the database where these keys act as authentication tokens. Users can access the server anytime using the API key.

we are not storing authentication details in client. We provide authentication tokens with each request in the headers. this make each request stand alone and not affected by previous requests that happen with the same client in the past.


Example - Only admin, with admin key, can retrieve all employee list, add an employee, delete an employee, and edit employee. send admin token in each API call header

Other employees, with their authentication token can view his data. user with employee privileges cannot view all employee list , create or delete an employee. send employee token in each API call header


---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: *Write your text here*

URL Converters are a convenient way offered by the framework to convert string parameters in URL to python objects. In This project, we have used multiple converters to avoid the repetition of retrieving the objects from the database in the method body.

|  Parameter     | Description | Example | Converter| Converts to |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|{department_id} | Id of a department | D001 | DepartmentConverter | Department Object by finding the DB record by id and deserializing. Returns 404 Error if no Department is found |
| {organization_id} | Id of an organization | O001 | OrganizationConverter | Organization Object by finding the DB record by id and deserializing. Returns 404 Error if no Organization is found |
| {role_code} | Code of an role | MAN | RoleConverter| Role Object by finding the DB record by code and deserializing. Returns 404 Error if no Role is found |
| {employee_id} | Id of an Employee | E001| EmployeeConverter | Employee Object by finding the DB record by employeeId and deserializing. Returns 404 Error if no Employee is found |
| {leaveplan_id} | Id of a LeavePlan | 1 | LeavePlanConverter | LeavePlan Object by finding the DB record by Id and deserializing. Returns 404 Error if no Leave plan is found |

**Why use converters ?**

In the system, there are resource URLs with multiple parameters like `/organizations/{organization}/departments/{department}/roles/{role}/employees/` It is much more convenient to let these parameters be resolved before coming to the method body. In this system, they are appropriate because all of these resources have uniquely identifying attributes as the parameters.



---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *Write your text here*

In this project we have multiple JSON schema validations implemented.

**Employee JSON schema**
* Employee json schema validation is performed on POST and PUT operations
* "first_name","last_name","address","gender","appointment_date","active_emp","mobile_no","basic_salary","account_number" are required attributes
* optional attributes are allowed null values
* date_of_birth and appoinment_date are validated to be iso format datetime strings
* prefix_title and marital_status are validated to be one of values defined as enums

<details><summary>Employee Schema</summary><p>

```
{
   "type":"object",
   "required":[
      "first_name",
      "last_name",
      "address",
      "gender",
      "appointment_date",
      "active_emp",
      "mobile_no",
      "basic_salary",
      "account_number"
   ],
   "properties":{
      "employee_id":{
         "description":"Employee unique id",
         "type":"string"
      },
      "first_name":{
         "description":"Employee First name",
         "type":"string"
      },
      "middle_name":{
         "description":"Employee middle name",
         "type":[
            "string",
            "null"
         ]
      },
      "last_name":{
         "description":"Employee last name",
         "type":"string"
      },
      "address":{
         "description":"Employee address",
         "type":"string"
      },
      "gender":{
         "description":"Employee gender",
         "type":"string"
      },
      "date_of_birth":{
         "description":"Employee date of birth",
         "type":[
            "string",
            "null"
         ],
         "format":"date-time"
      },
      "appointment_date":{
         "description":"Employee date of appoinment",
         "type":"string",
         "format":"date-time"
      },
      "prefix_title":{
         "description":"Employee name title",
         "type":[
            "string",
            "null"
         ],
         "enum":[
            "MR",
            "MISS",
            "MRS",
            "DR"
         ]
      },
      "marritial_status":{
         "description":"Employee merritial status",
         "enum":[
            "MARRIED",
            "DIVORCED",
            "SINGLE",
            "WIDOWED",
            "UNAVAILABLE"
         ],
         "type":[
            "string",
            "null"
         ]
      },
      "mobile_no":{
         "description":"Employee mobile number",
         "type":"string"
      },
      "basic_salary":{
         "description":"Employee basic salary",
         "type":"number"
      },
      "account_number":{
         "description":"Employee bank account number",
         "type":"string"
      }
   }
}

```
</p></details>

**Organization JSON schema**
* Organiation json schema validation is performed on POST and PUT operations
* "organization_id","name","location" are required attributes
* Every attribute is string type

<details><summary>Organization Schema</summary><p>

```
{
   "type":"object",
   "required":[
      "organization_id",
      "name",
      "location"
   ],
   "properties":{
      "organization_id":{
         "description":"organization id",
         "type":"string"
      },
      "name":{
         "description":"organization name",
         "type":"string"
      },
      "location":{
         "description":"organization location",
         "type":"string"
      }
   }
}

```
</p></details>


**Department JSON schema**
* Department json schema validation is performed on POST and PUT operations
* "department_id","name" are required attributes
* description is optional hence allowed null values

<details><summary>Department Schema</summary><p>

```
{
   "type":"object",
   "required":[
      "department_id",
      "name"
   ],
   "properties":{
      "department_id":{
         "description":"department id",
         "type":"string"
      },
      "name":{
         "description":"department name",
         "type":"string"
      },
      "description":{
         "description":"department description",
         "type":[
            "string",
            "null"
         ]
      }
   }
}

```
</p></details>

**Role JSON schema**
* Department json schema validation is performed on POST and PUT operations
* "name","code" are required attributes
* description is optional hence allowed null values

<details><summary>Role Schema</summary><p>

```
{
   "type":"object",
   "required":[
      "name",
      "code"
   ],
   "properties":{
      "name":{
         "description":"Role's unique name",
         "type":"string"
      },
      "code":{
         "description":"unique code of role",
         "type":"string"
      },
      "description":{
         "description":"description of role",
         "type":[
            "string",
            "null"
         ]
      }
   }
}
```
</p></details>

**LeavePlan JSON schema**
* Department json schema validation is performed on POST and PUT operations
* "leave_type","leave_date" are required attributes
* leave_type is one of enum type
* leave_date is validated to be of iso datetime string

<details><summary>LeavePlan Schema</summary><p>

```
{
   "type":"object",
   "required":[
      "leave_type",
      "leave_date"
   ],
   "properties":{
      "leave_type":{
         "description":"Type of leave",
         "type":"string",
         "enum":[
            "MEDICAL",
            "CASUAL",
            "PATERNITY",
            "MATERNITY",
            "SABBATICAL",
            "UNPAID"
         ]
      },
      "leave_date":{
         "description":"leave date",
         "type":"string",
         "format":"date-time"
      },
      "reason":{
         "description":"reason for leave",
         "type":[
            "string",
            "null"
         ]
      }
   }
}
```
</p></details>


---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *Write your text here*

In this project all the GET endpoints for Employee resource are cached. 
It is cache because Employee is the most frequently accessed resource and also where all the other resources are relationally mapped

The cache is indefinite and is manually cleared whenever a POST,PUT or DELETE on the Employee resource is triggered

following endpoints are cached
|  Endpoint     | 
|:-------------------: |
|/organizations/<Organization:organization>/departments/<Department:department>/roles/<Role:role>/employees/|
| /organizations/<Organization:organization>/departments/<Department:department>/employees/ |
| /organizations/<Organization:organization>/employees/ |
|/organizations/<Organization:organization>/roles/<Role:role>/employees/ |
| /employees/ |


Other resources GET endpoints have no cache implemented because they provide no additional performance gain with the low number of API calls that will happen from a client




---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*

There are two types of users currently in the system. Admins and Employees

Admins have the privilege to perform GET,PUT,POST,DELETE operations on all the resources

Employees only have the ability to GET,PUT operations to their own resources Ex: update their information

Currently Role, Department, Organization and Employee resource endpoints are protected by the authentication scheme for Admin. It is important that admin have all the privilages including DELETE and EDIT all the resource. 

However, Employee should have limited privilages. Employee can only view his employee data and edit it. Employee resource GET one employee item and PUT endpoints are protected by both Admin and Employee authentication.

It is important that employee have access and edit privilages for his/her leaveplans. This feature is not implemented yet.

Key distribution will be done at the time of registration. Each client will receive an API key at the time of registration. This key will be either an
Admin key or an Employee Key. The client will only be able to access the protected resources if the `HRSystem-Api-Key` Header is present in the API call


---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Implementation|Sameera Wickramasekara|| 
|Implementation|Anusha Ihalapathriana|| 
|||| 
|||| 


