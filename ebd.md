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

> Caption: UK = UNIQUE KEY, NN = NOT NULL, DF = DEFAULT, CK = CHECK  

### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:  

| Domain Name | Domain Specification                         	|
| ----------- | ------------------------------------------------ |
| Today   	| DATE DEFAULT CURRENT_DATE                    	|
| TaskState      | ENUM ('CREATED', 'MEMBER_ASSIGNED', 'COMPLETED') |
| Types            | ENUM(‘GroupNotification’, ‘ProjectNotification’, ‘TopicNotification’, ‘TopicCommentNotification’, ‘InvitationNotification’)|


### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

| **TABLE R01**            	| User   |                                                   	
| ---------------------------- | --------------------------------------------------------- |
| **Keys**                 	| {id_user}, {email}         |                                    	
| **Functional Dependencies:** |                                                      	|
| FD0101                   	| {id_user} → {email, name, password, blocked, image_path, is_admin} |
| FD0102                   	| email → {id_user, name, password, blocked, image_path, is_admin}|
| **NORMAL FORM**          	| BCNF                                                 	|

| **TABLE R02**            	| Project                                          	|
| ---------------------------- | -------------------------------------------------------- |
| **Keys**                 	| {id_project}                                        	|
| **Functional Dependencies:** |                                    	|
| FD0201                   	| {id_project} → {name, creation_date, last_modification_date, archived} |
| **NORMAL FORM**          	| BCNF                                        	|

| **TABLE R03**            	| ProjectInvitation             	|
| ---------------------------- | --------------------------------- |
| **Keys**                 	| {id_projectInvitation}                          	|
| **Functional Dependencies:** |                               	|
| FD0301                   	| {id_projectInvitation} → {expiration_date} |
| **NORMAL FORM**          	| BCNF                          	|

| **TABLE R04**            	| ProjectTimelineAction                	|
| ---------------------------- | ---------------------------------------- |
| **Keys**                 	| {id_ProjectTimeline}                                 	|
| **Functional Dependencies:** |                                      	|
| FD0401                   	| {id_ProjectTimeline} → {timestamp, description} |
| **NORMAL FORM**          	| BCNF                                 	|

| **TABLE R05**            	| TaskGroup                        	|
| ---------------------------- | -------------------------------------------- |
| **Keys**                 	| {id_taskGroup}                          	|
| **Functional Dependencies:** |                                             	|
| FD0501                   	| {id_taskGroup} → {name, description, creation_date} |
| **NORMAL FORM**          	| BCNF                                	|

| **TABLE R06**            	| Task                                   	|
| ---------------------------- | -------------------------------------------------------- |
| **Keys**                 	| {id_task}                                     	|
| **Functional Dependencies:** |                                             	|
| FD0601                   	| {id_task} → {name, description, creation_date, state} |
| **NORMAL FORM**          	| BCNF                                               	|

| **TABLE R07**            	| TaskComment                                          	|
| ---------------------------- | -------------------------------------------------------- |
| **Keys**                 	| {id_taskComment}                                                 	|
| **Functional Dependencies:** |                                                      	|
| FD0701                   	| {id_taskComment} → {content, creation_date} |
| **NORMAL FORM**          	| BCNF                                                 	|

| **TABLE R08**            	| TaskTag                            	|
| ---------------------------- | ---------------------------------- |
| **Keys**                 	| {id_taskTag}                           	|
| **Functional Dependencies:** |                                	|
| FD0801                   	| {id_taskTag} → {title, description, color} |
| **NORMAL FORM**          	| BCNF                           	|

| **TABLE R09**            	| Topic                                    	|
| ---------------------------- | ---------------------------------------- |
| **Keys**                 	| {id_topic}                                    	|
| **Functional Dependencies:** |            |                                                    	
| FD0901                   	| {id_topic} → {title, content, creation_date, edit_date} |
| **NORMAL FORM**          	| BCNF |                                                           	

| **TABLE R10**            	| TopicComment         |                                        	
| ---------------------------- | ----------------------------------------- |
| **Keys**                 	| {id_topicComment}                                   	|
| **Functional Dependencies:** |                                    	|
| FD1001                   	| {id_topicComment} → {content, creation_date, edit_date} |
| **NORMAL FORM**          	| BCNF                                                         	|

| **TABLE R11**            	| Notification                                        	|
| ---------------------------- | ------------------------------------------ |
| **Keys**                 	| {id_notification}                     	|
| **Functional Dependencies:** |                                                	|
| FD1101                   	| {id_notification} → {creation_date, type} |
| **NORMAL FORM**          	| BCNF                          	|

| **TABLE R12**            	| Report                                    	|
| ---------------------------- | --------------------------------------------- |
| **Keys**                 	| {id_report}                                      	|
| **Functional Dependencies:** |                                           	|
| FD1201                   	| {id_report} → {creation_date, reason} |
| **NORMAL FORM**          	| BCNF                                      	|

| **TABLE R13**            	| ProjectMember                               	|
| ---------------------------- | ----------------------------------------------- |
| **Keys**                 	| {id_user, id_project}                             	|
| **Functional Dependencies:** |  <em>none</em>    	    |
| **NORMAL FORM**          	| BCNF                                        	|

| **TABLE R14**            	| TaskAssignee |
| ---------------------------- | ------------ |
| **Keys**                 	| {id_user, id_task} |
| **Functional Dependencies:** | <em>none</em>   	|
| **NORMAL FORM**          	| BCNF     	|

| **TABLE R15**            	| Task_TaskTag 	|
| ---------------------------- | ----------- |
| **Keys**                 	| {id_task, id_tasktag} |
| **Functional Dependencies:** | <em>none</em>  	|
| **NORMAL FORM**          	| BCNF    	|

| **TABLE R16** | ReportCreator | 
| -------------| ----------------	|
| **Keys** | {id_report, id_user} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCNF |

| **TABLE R17** | ProjectInvitationCreator | 
| -------------| ----------------	|
| **Keys** | {id_projectInvitation, id_user} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCNF |

| **TABLE R18** | ProjectCoordinator | 
| -------------| ----------------	|
| **Keys** | {id_user, id_project} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCNF |

| **TABLE R19** | TopicAuthor | 
| -------------| ----------------	|
| **Keys** | {id_topic, id_user} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCNF |

| **TABLE R20** | TopicCommentAuthor | 
| -------------| ----------------	|
| **Keys** | {id_user, id_topidComment} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCNF |

| **TABLE R21** | ProjectInvitationProject | 
| -------------| ----------------	|
| **Keys** | {id_project, id_projectInvitation} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCNF |

| **TABLE R22** | ProjectFavorite | 
| -------------| ----------------	|
| **Keys** | {id_user, id_project} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCNF |

| **TABLE R23** | ProjectHappenedIn | 
| -------------| ----------------	|
| **Keys** | {id_project, id_projectTimelineAction} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCN |

| **TABLE R24** | ProjectTaskGroup | 
| -------------| ----------------	|
| **Keys** | {id_project, id_taskGroup} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCN |

| **TABLE R25** | TaskTaskComment | 
| -------------| ----------------	|
| **Keys** | {id_task, id_taskComment} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCN |

| **TABLE R26** | TaskTaskGroup | 
| -------------| ----------------	|
| **Keys** | {id_task, id_taskGroup} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCN |

| **TABLE R27** | TaskCommentAuthor | 
| -------------| ----------------	|
| **Keys** | {id_user, id_taskComment} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCN |

| **TABLE R28** | TaskCreator | 
| -------------| ----------------	|
| **Keys** | {id_task, id_user} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCN |

| **TABLE R29** | UserNotified | 
| -------------| ----------------	|
| **Keys** | {id_user, id_notification} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCN |

| **TABLE R30** | TopicTopicComment | 
| -------------| ----------------	|
| **Keys** | {id_topic, id_topicComment} |
| **Functional Dependencies:** | <em>none</em> |
| ** NORMAL FLOW** | BCN |


> Because all relations are in the Boyce-Codd Normal Form (BCNF), the relational schema is also in the BCNF and, therefore, the schema does not need to be further normalized.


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