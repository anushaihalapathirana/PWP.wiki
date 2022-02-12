# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 9 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://dbdesigner.net">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*


HR system contains several microservices and each microservice contains an individual database.
For this module, we are focusing on the HR Core and Payroll microservices, where we have 2 different databases. One for HR core data and one for Payroll data.

1. HR Core database 

This database consists of 5 entities.

* Employee model – this model is used to store the employee's personal data. Each employee has an organization, a department, and a role. So this model has departmentID, roleID and organizationID as foreign keys

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|employee_id|int(256)|numbers|employee id|unique, not nullable|primary key|
|first_name|varchar(256)|string|first name of the employee|not nullable||
|last_name|varchar(256)|string|last name of the employee|not nullable||
|middle_name|varchar(256)|string|middle name of the employee|nullable||
|address|varchar(256)|string|address of the employee|not nullable||
|gender|varchar(32)|string|gender of the employee|not nullable||
|date_of_birth|datetime|date|birthday of the employee|not nullable||
|appointment_date|datetime|date|employee appointment date|not nullable||
|active_emp|int(1)|number|employee is currently active or resigned|not nullable, default = 1||
|suffix_title|varchar(32)|Mr, Mrs, Miss, Dr|title of the employee|not nullable||
|marritial_status|varchar(32)|married, single, divorced, widowed, not available|employee marritial status|not nullable||
|mobile_no|varchar(32)|string|employee mobile number|not nullable||
|basic_salary|int(256)|number|basic salary of the employee|not nullable||
|account_no|varchar(256)|string|employee's bank account number|not nullable||
|organization_id|int(256)|numbers|id of the organization that employee belongs to|not nullable|foreign key|
|department_id|int(256)|numbers|id of the department that employee belongs to|not nullable|foreign key|
|role_id|int(256)|numbers|role id that employee related to|not nullable|foreign key|


* Organization model – all the data related to the organization are in this model, including organization id, organization name, and the location


|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|organization_id|int(256)|numbers|id of the organization|unique, not nullable|primary key|
|name|varchar(256)|string|name of the organization|not nullable, unique||
|location|varchar(256)|string|location of the organization|not nullable||


* Department model – this model is used to store department data. department id, Department name, and the optional field, description

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|department_id|int(256)|numbers|id of the department|unique, not nullable|primary key|
|name|varchar(256)|string|name of the department|not nullable, unique||
|description|varchar(256)|string|description for department|nullable||

* Role model – Roles are the job titles, and this model is used to store the details related to the roles. Role id, role name, role code, and the description as an optional field.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|role_id|int(256)|numbers|id of the role|unique, not nullable|primary key|
|role_name|varchar(256)|string|name of the role|not nullable, unique||
|code|varchar(256)|string|code of the role|not nullable, unique||
|description|varchar(256)|string|description for role|nullable||

* Leave_plan model – all the employee planned leaves are stored in this database model. Employees can have multiple leave plans and one leave plan can relate to only one employee. This model has data fields including leave_plan id, leave type, the reason for the leave (optional), date, and the employee id as a foreign key

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|leave_plan_id|int(256)|numbers|id of the leave plan|unique, not nullable|primary key|
|type|varchar(256)|medical, Casual, Paternity, Maternity, Sabbatical, unpaid|types of leaves|not nullable||
|reason|varchar(256)|string|reason for the leave|nullable||
|leave_date|datetime|date|date employee apply for the leave|not nullable||
|employee_id|int(256)|numbers|employee id that leave plan is related to|not nullable|foreign key|

2. Payroll database model

Payroll microservice has a database with only one entity

* Payroll model – this model contains the payroll data of employees. All payroll entries should be bound to an employee but there can be employees without payroll entry(for example employee who joined recently). Contains payroll id, date of the payroll process, amount, and the employee id.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|payroll_id|int(256)|numbers|id of the payroll|unique, not nullable|primary key|
|date|datetime|date|payroll calculated date|not nullable||
|amount|int(256)|number|final calculated salary of the employee|not nullable||
|employee_id|int(256)|numbers|employee id that payroll is related to|not nullable||

:pencil2: *Do not forget to include a diagram presenting the relations*

In the below diagrams primary keys are indicated in green, foreign keys are in orange, fields with unique values are in black and fields with default values are indicated in blue color

#### 1. HRCore database schema

![HRCore database schema](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/HRcoreschema.JPG)


ER diagram that represent relationships among the entities

![ER Diagram[(https://github.com/anushaihalapathirana/PWP/blob/master/uploads/erdiag.jpeg)


#### 2. Payroll database schema

![Payroll database schema](https://github.com/anushaihalapathirana/PWP/blob/master/uploads/payrollschema.JPG)
---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> of a database or the <var>.db file</var> (if you are using SQlite). You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>
<li>If you are using python, the requirements.txt file.</li> 

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Documentation and Implementation|Sameera Panditha Wickramasekara|| 
|Documentation and Implementation|Anusha Ihalapathirana|| 
|||| 
|||| 
|||| 