# EBD: Database Specification Component

> Project vision.

## A4: Conceptual Data Model

> Brief presentation of the artefact goals.

### 1. Class diagram

> UML class diagram containing the classes, associations, multiplicity and roles.  
> For each class, the attributes, associations and constraints are included in the class diagram.

### 2. Additional Business Rules
 
> Business rules can be included in the UML diagram as UML notes or in a table in this section.


---


## A5: Relational Schema, validation and schema refinement

> Brief presentation of the artefact goals.

### 1. Relational Schema

> The Relational Schema includes the relation schemas, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.  
> Relation schemas are specified in the compact notation:  

| Relation reference | Relation Compact Notation |                                                                                             
| ------------------ | -------------------------------------------------------------------------------------- |
| R01            	| User(<ins>id_user</ins>, name **NN**, email **NN UK**, password **NN**, blocked **NN**, image_path **NN**, is_admin **NN**) |                                                                  | R02            	| Project(<ins>id_project</ins>, name **NN**, creation_date **NN**, last_modification_date **NN**, archived **NN**, id_taskGroup → TaskGroup **NN**)|
| R03            	| ProjectInvitation (<ins>id_projectInvitation</ins>, expiration_date **NN**, id_user → NormalUser **NN**, id_project -> Project **NN**)|
| R04            	| ProjectTimelineAction (<ins>id_projectTimeline</ins>, timestamp **NN**, description **NN**, id_project → Project **NN**) |
| R05            	| TaskGroup(<ins>id_taskGroup</ins>, name **NN**, description, creation_date **NN**, id_project → Project **NN**)|
| R06            	| Task	(<ins>id_task</ins>, name **NN**, description **NN**, creation_date **NN**, state **NN CK** state **IN** TaskState, id_user → NormalUser **NN**, id_taskTag → TaskTag **NN**, id_taskGroup → TaskGroup **NN**)|
| R07            	| TaskComment (<ins>id_taskComment</ins>, content **NN**, creation_date **NN**, id_user→ NormalUser **NN**, id_task → Task **NN**) |
| R08            	| TaskTag (<ins>id_taskTag</ins>, title **NN**, description, color **NN**, id_task -> Task **NN**)|
| R09            	| Topic 	(<ins>id_topic</ins>, title **NN**, content **NN**, creation_date **NN**, edit_date **NN**, id_user → NormalUser **NN**, id_project → Project **NN**)|
| R10            	| TopicComment (<ins>id_topicComment</ins>, content **NN**, creation_date **NN**, edit_date **NN**, id_topic → Topic **NN**, id_user → NormalUser **NN**)|
| R11            	| Notification (<ins>id_notification</ins>, creation_date **NN**, type **NN CK** type **IN** Types, id_user → NormalUser **NN**) |
| R12            	| Report (<ins>id_report</ins>, creation_date **NN**, reason **NN**, project → Project **NN**, id_user → NormalUser **NN**, id_reportableEntity -> reportableEntity **NN**) |
| R13            	| ProjectMember (<ins>id_user</ins> → NormalUser, <ins>id_project</ins> → Project)|
| R14            	| TaskAssignee  (<ins>id_user</ins> → NormalUser, <ins>id_task</ins> → Task)|
| R15            	| Task_TaskTag (<ins>id_task</ins> → Task, <ins>id_taskTag</ins> → TaskTag)|
| R16               | ReportCreator(<ins>id_report</ins> -> Report, <ins>id_user</ins> -> NormalUser)|
| R17                | ProjectInvitationCreator(<ins>id_projectInvitation</ins> -> ProjectInvitation, <ins>id_user</ins> -> NormalUser)|
| R18                | ProjectCoordinator(<ins>id_project</ins> -> Project, <ins>id_user</ins> -> NormalUser)| 
| R19                | TopicAuthor(<ins>id_topic</ins> -> Topic, <ins> id_user</ins> -> NormalUser)|
| R20                | TopicCommentAuthor(<ins>id_opicComment</ins> -> TopicComment,  <ins>id_user</ins> -> NormalUser)|
| R21                | ProjectProjectInvitation(<ins>id_projectInvitaion</ins> -> ProjectInvitation, <ins>id_project</ins> -> Project)|
| R22                | ProjectFavorite(<ins>project</ins> -> Project, <ins>id_user</ins> -> NormalUser)|
| R23                | ProjectHappenedIn(<ins>id_project</ins> -> Project, <ins>id_projectTimelineAction</ins> -> ProjectTimelineAction)|
| R24                | ProjectTaskGroup(<ins>id_project  -> Project</ins>, <ins>id_taskGroup</ins> -> TaskGroup)|
| R25                | TaskTaskComment(<ins>id_task</ins> -> Task, <ins>id_taskComment</ins> -> TaskComment)|
| R26                | TaskTaskGroup(<ins>id_taskGroup</ins> -> TaskGroup, <ins>id_task</ins> -> Task)|
| R27                | TaskCommentAuthor(<ins>id_taskComment</ins> -> TaskCommnet, <ins>id_user</ins> -> NormalUser)|
| R28                | TaskCreator(<ins>id_task</ins> -> Task, <ins>id_user</ins> -> NormalUser)|        
| R29                | UserNotified(<ins>id_user</ins> -> NormalUser, <ins>id_notification</ins> -> Notification)|
| R30                | TopicTopicComment(<ins>id_topic</ins> -> Topic, <ins>id_topicComment</ins> -> TopicComment)|


### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:  

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| Today	      | DATE DEFAULT CURRENT_DATE      |
| Priority    | ENUM ('High', 'Medium', 'Low') |

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

| **TABLE R01**   | User               |
| --------------  | ---                |
| **Keys**        | { id }, { email }  |
| **Functional Dependencies:** |       |
| FD0101          | id → {email, name} |
| FD0102          | email → {id, name} |
| ...             | ...                |
| **NORMAL FORM** | BCNF               |

> If necessary, description of the changes necessary to convert the schema to BCNF.  
> Justification of the BCNF.  


---


## A6: Indexes, triggers, transactions and database population

> Brief presentation of the artefact goals.

### 1. Database Workload
 
> A study of the predicted system load (database load).
> Estimate of tuples at each relation.

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| R01                | Table1        | units|dozens|hundreds|etc | order per time |
| R02                | Table2        | units|dozens|hundreds|etc | dozens per month |
| R03                | Table3        | units|dozens|hundreds|etc | hundreds per day |
| R04                | Table4        | units|dozens|hundreds|etc | no growth |


### 2. Proposed Indices

#### 2.1. Performance Indices
 
> Indices proposed to improve performance of the identified queries.

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Cardinality**     | Attribute cardinality: low/medium/high |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`                                                  ||


#### 2.2. Full-text Search Indices 

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.  

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`                                                  ||


### 3. Triggers
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  

| **Trigger**      | TRIGGER01                              |
| ---              | ---                                    |
| **Description**  | Trigger description, including reference to the business rules involved |
| `SQL code`                                             ||

### 4. Transactions
 
> Transactions needed to assure the integrity of the data.  

| SQL Reference   | Transaction Name                    |
| --------------- | ----------------------------------- |
| Justification   | Justification for the transaction.  |
| Isolation level | Isolation level of the transaction. |
| `Complete SQL Code`                                   ||


## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
> 
> The database creation script and the population script should be presented as separate elements.
> The creation script includes the code necessary to build (and rebuild) the database.
> The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

> The complete database creation must be included here and also as a script in the repository.

### A.2. Database population

> Only a sample of the database population script may be included here, e.g. the first 10 lines. The full script must be available in the repository.

---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUP21gg, DD/MM/2021
 
* Group member 1 name, email (Editor)
* Group member 2 name, email
* ...