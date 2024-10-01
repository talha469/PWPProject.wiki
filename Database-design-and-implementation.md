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
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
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

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|VoteType|int|1 to 5|1 being less liked and 5 being more liked video vote|0|NA| 
|AvailableResolutions|string|240,360,480 etc|Available resolution of HLS videos|null|NA| 
|IsApproved|boolean|true or false|If video is approved by admin, it is marked as approved|null|NA| 
|IsSellingVideo|boolean|true or false|If video is for sale or not|false|NA| 

:pencil2: This database model represents a table of users and videos details uploaded by users will be stored in the videos table represented in the schema below. Each user can vote or bookmark one or more videos.

![OpenAI Logo](https://gitlab.com/talhaarshad469/pwp-project-video-streaming/-/raw/main/Diagrams/ERD.png?ref_type=heads)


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
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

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

:pencil2: 
1) We have used code first approach using Entity Framework 6, C# for the generation of ORM Models. Code is pushed in the following [repository](https://gitlab.com/talhaarshad469/pwp-project-video-streaming/-/tree/main/PWPProject?ref_type=heads). Details to replicate the process in the [Readme](https://gitlab.com/talhaarshad469/pwp-project-video-streaming/-/blob/main/README.md?ref_type=heads) file
2) [SQL](https://gitlab.com/talhaarshad469/pwp-project-video-streaming/-/blob/main/DBScripts/DatabaseBackup?ref_type=heads) populated Database File is generated by C# code first approach and details are in the [Readme](https://gitlab.com/talhaarshad469/pwp-project-video-streaming/-/blob/main/README.md?ref_type=heads)file 
3) [Scripts](https://gitlab.com/talhaarshad469/pwp-project-video-streaming/-/blob/main/DBScripts/Populate%20DB.sql?ref_type=heads) to populate the database and script to [test](https://gitlab.com/talhaarshad469/pwp-project-video-streaming/-/blob/main/DBScripts/Test%20DB.sql?ref_type=heads) delete cascade 
4) [Readme](https://gitlab.com/talhaarshad469/pwp-project-video-streaming/-/blob/main/README.md?ref_type=heads)
5) Important steps to replicate Code first approach can be found in the readme file



---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|ER Diagram|Muhammad Talha Arshad|11 hours| 
|Documentation|Muhammad Ahmed|10 hours| 
|ERD refinment|Muhammad Ahmed|1 hour| 