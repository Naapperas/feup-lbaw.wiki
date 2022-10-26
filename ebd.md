# EBD: Database Specification Component

> Project vision.

## A4: Conceptual Data Model

> This artifact provides the data modelling of the platform through a UML class diagram. It includes entities and their relationships with each other, as well as any additional restrictions needed.

### 1. Class diagram

> UML class diagram containing the classes, associations, multiplicity and roles.  
> For each class, the attributes, associations and constraints are included in the class diagram.

<figure align="center">
    <img src="ebd-images/ClassDiagram.svg">
    <figcaption>Figure 1: UML Class Diagram</figcaption>
</figure>

### 2. Additional Business Rules

> Business rules can be included in the UML diagram as UML notes or in a table in this section.

---

## A5: Relational Schema, validation and schema refinement

> This artifact contains the Relational Schema in order to represent the data to be introduced into the database and describe how the data is structured in tables.

### 1. Relational Schema

> The Relational Schema includes the relation schemas, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.  
> Relation schemas are specified in the compact notation:

| Relation reference | Relation Compact Notation                                                                                                                                                                                                                                                      |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R01                | user                    (<ins>id</ins>, name **NN**, email **NN UK**, password **NN**, blocked **NN DF** False, image_path **NN**, is_admin **NN DF** False)                                                                                                                   |
| R02                | project                 (<ins>id</ins>, name **NN**, creation_date **NN DF** Today **CK** creation_date ≤ Today, last_modification_date **CK** last_modification_date ≤ Today, archived **NN DF** False, first_group → task_group, coordinator → user **NN**)                  |
| R03                | project_invitation      (<ins>id</ins>, expiration_date **NN**, creator → user **NN**, project → project **NN**)                                                                                                                                                               |
| R04                | project_timeline_action (<ins>id</ins>, timestamp **NN DF** Today **CK** timestamp ≤ Today, description **NN**, project → project **NN**)                                                                                                                                      |
| R05                | task_group              (<ins>id</ins>, name **NN**, description, creation_date **NN DF** Today **CK** creation_date ≤ Today, next_group → task_group, first_task → task, project → project **NN**)                                                                            |
| R06                | task                    (<ins>id</ins>, name **NN**, description, creation_date **NN DF** Today **CK** creation_date ≤ Today, edit_date **CK** edit_date ≤ Today, state **NN CK** state **IN** task_state, creator → user **NN**, next_task → task, group → task_group **NN**) |
| R07                | task_comment            (<ins>id</ins>, content **NN**, creation_date **NN DF** Today **CK** creation_date ≤ Today, edit_date **CK** edit_date ≤ Today, author → user **NN**, task → task **NN**)                                                                              |
| R08                | tag                     (<ins>id</ins>, title **NN**, description, color **NN**)                                                                                                                                                                                               |
| R09                | topic                   (<ins>id</ins>, title **NN**, content **NN**, creation_date **NN DF** Today **CK** creation_date ≤ Today, edit_date, author → user **NN**, project → project **NN**)                                                                                   |
| R10                | topic_comment           (<ins>id</ins>, content **NN**, creation_date **NN DF** Today **CK** creation_date ≤ Today, edit_date **CK** edit_date ≤ Today, topic → topic **NN**, author → user **NN**)                                                                            |
| R11                | notification            (<ins>id</ins>, creation_date **NN DF** Today **CK** creation_date ≤ Today, user → user **NN**, invitation → invitation, topic → topic, topic_comment → topic_comment, task → task, task_comment → task_comment, project → project)                    |
| R12                | report                  (<ins>id</ins>, creation_date **NN DF** Today **CK** creation_date ≤ Today, reason **NN**, project → project, user → user, creator → user **NN**)                                                                                                      |
| R13                | project_member          (<ins>user</ins> → user, <ins>project</ins> → project, is_favorite **NN**)                                                                                                                                                                             |
| R14                | task_assignee           (<ins>user</ins> → user, <ins>task</ins> → task)                                                                                                                                                                                                       |
| R15                | task_tag                (<ins>task</ins> → task, <ins>tag</ins> → tag)                                                                                                                                                                                                         |

> Caption: UK = UNIQUE KEY, NN = NOT NULL, DF = DEFAULT, CK = CHECK  

### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:  

| Domain Name | Domain Specification                             |
| ----------- | ------------------------------------------------ |
| Today       | TIMESTAMP DEFAULT CURRENT_DATE                   |
| task_state  | ENUM ('CREATED', 'MEMBER_ASSIGNED', 'COMPLETED') |

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

| **TABLE R01**                | user                                                          |
| ---------------------------- | ------------------------------------------------------------- |
| **Keys**                     | {id}, {email}                                                 |
| **Functional Dependencies:** |                                                               |
| FD0101                       | {id} → {email, name, password, blocked, image_path, is_admin} |
| FD0102                       | {email} → {id, name, password, blocked, image_path, is_admin} |
| **NORMAL FORM**              | BCNF                                                          |

| **TABLE R02**                | project                                                                     |
| ---------------------------- | --------------------------------------------------------------------------- |
| **Keys**                     | {id}                                                                        |
| **Functional Dependencies:** |                                                                             |
| FD0201                       | {id} → {name, creation_date, last_modification_date, archived, first_group} |
| **NORMAL FORM**              | BCNF                                                                        |

| **TABLE R03**                | project_invitation                         |
| ---------------------------- | ------------------------------------------ |
| **Keys**                     | {id}                                       |
| **Functional Dependencies:** |                                            |
| FD0301                       | {id} → {expiration_date, creator, project} |
| **NORMAL FORM**              | BCNF                                       |

| **TABLE R04**                | project_timeline_action                  |
| ---------------------------- | ---------------------------------------- |
| **Keys**                     | {id}                                     |
| **Functional Dependencies:** |                                          |
| FD0401                       | {id} → {timestamp, description, project} |
| **NORMAL FORM**              | BCNF                                     |

| **TABLE R05**                | task_group                                                                 |
| ---------------------------- | -------------------------------------------------------------------------- |
| **Keys**                     | {id}                                                                       |
| **Functional Dependencies:** |                                                                            |
| FD0501                       | {id} → {name, description, creation_date, next_group, first_task, project} |
| **NORMAL FORM**              | BCNF                                                                       |

| **TABLE R06**                | task                                                                        |
| ---------------------------- | --------------------------------------------------------------------------- |
| **Keys**                     | {id}                                                                        |
| **Functional Dependencies:** |                                                                             |
| FD0601                       | {id} → {name, description, creation_date, state, creator, next_task, group} |
| **NORMAL FORM**              | BCNF                                                                        |

| **TABLE R07**                | task_comment                                             |
| ---------------------------- | -------------------------------------------------------- |
| **Keys**                     | {id}                                                     |
| **Functional Dependencies:** |                                                          |
| FD0701                       | {id} → {content, creation_date, edit_date, author, task} |
| **NORMAL FORM**              | BCNF                                                     |

| **TABLE R08**                | tag                                |
| ---------------------------- | ---------------------------------- |
| **Keys**                     | {id}                               |
| **Functional Dependencies:** |                                    |
| FD0801                       | {id} → {title, description, color} |
| **NORMAL FORM**              | BCNF                               |

| **TABLE R09**                | topic                                                              |
| ---------------------------- | ------------------------------------------------------------------ |
| **Keys**                     | {id}                                                               |
| **Functional Dependencies:** |                                                                    |
| FD0901                       | {id} → {title, content, creation_date, edit_date, author, project} |
| **NORMAL FORM**              | BCNF                                                               |

| **TABLE R10**                | topic_comment                                                    |
| ---------------------------- | ---------------------------------------------------------------- |
| **Keys**                     | {id}                                                             |
| **Functional Dependencies:** |                                                                  |
| FD1001                       | {id} → {content, creation_date, edit_date, topic, author, topic} |
| **NORMAL FORM**              | BCNF                                                             |

| **TABLE R11**                | notification                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------- |
| **Keys**                     | {id}                                                                                        |
| **Functional Dependencies:** |                                                                                             |
| FD1101                       | {id} → {creation_date, user, invitation, topic, topic_comment, task, task_comment, project} |
| **NORMAL FORM**              | BCNF                                                                                        |

| **TABLE R12**                | report                                                 |
| ---------------------------- | ------------------------------------------------------ |
| **Keys**                     | {id}                                                   |
| **Functional Dependencies:** |                                                        |
| FD1201                       | {id} → {creation_date, reason, project, user, creator} |
| **NORMAL FORM**              | BCNF                                                   |

| **TABLE R13**                | project_member                  |
| ---------------------------- | ------------------------------- |
| **Keys**                     | {user, project}                 |
| **Functional Dependencies:** |                                 |
| FD1301                       | {user, project} → {is_favorite} |
| **NORMAL FORM**              | BCNF                            |

| **TABLE R14**                | task_assignee |
| ---------------------------- | ------------- |
| **Keys**                     | {user, task}  |
| **Functional Dependencies:** | *none*        |
| **NORMAL FORM**              | BCNF          |

| **TABLE R15**                | TaskTag     |
| ---------------------------- | ----------- |
| **Keys**                     | {task, tag} |
| **Functional Dependencies:** | *none*      |
| **NORMAL FORM**              | BCNF        |

Because all relations are in the Boyce-Codd Normal Form (BCNF), the relational schema is also in the BCNF and, therefore, the schema does not need to be further normalized.

| **TABLE R03**                | ProjectInvitation                 |
| ---------------------------- | --------------------------------- |
| **Keys**                     | {id}                              |
| **Functional Dependencies:** |                                   |
| FD0301                       | {id} → {expiration_date, creator} |
| **NORMAL FORM**              | BCNF                              |

| **TABLE R04**                | ProjectTimelineAction                    |
| ---------------------------- | ---------------------------------------- |
| **Keys**                     | {id}                                     |
| **Functional Dependencies:** |                                          |
| FD0401                       | {id} → {timestamp, description, project} |
| **NORMAL FORM**              | BCNF                                     |

| **TABLE R05**                | TaskGroup                                                                  |
| ---------------------------- | -------------------------------------------------------------------------- |
| **Keys**                     | {id}                                                                       |
| **Functional Dependencies:** |                                                                            |
| FD0501                       | {id} → {name, description, creation_date, next_group, first_task, project} |
| **NORMAL FORM**              | BCNF                                                                       |

| **TABLE R06**                | Task                                                                        |
| ---------------------------- | --------------------------------------------------------------------------- |
| **Keys**                     | {id}                                                                        |
| **Functional Dependencies:** |                                                                             |
| FD0601                       | {id} → {name, description, creation_date, state, creator, next_task, group} |
| **NORMAL FORM**              | BCNF                                                                        |

| **TABLE R07**                | TaskComment                                              |
| ---------------------------- | -------------------------------------------------------- |
| **Keys**                     | {id}                                                     |
| **Functional Dependencies:** |                                                          |
| FD0701                       | {id} → {content, creation_date, edit_date, author, task} |
| **NORMAL FORM**              | BCNF                                                     |

| **TABLE R08**                | Tag                                |
| ---------------------------- | ---------------------------------- |
| **Keys**                     | {id}                               |
| **Functional Dependencies:** |                                    |
| FD0801                       | {id} → {title, description, color} |
| **NORMAL FORM**              | BCNF                               |

| **TABLE R09**                | Topic                                                              |
| ---------------------------- | ------------------------------------------------------------------ |
| **Keys**                     | {id}                                                               |
| **Functional Dependencies:** |                                                                    |
| FD0901                       | {id} → {title, content, creation_date, edit_date, author, project} |
| **NORMAL FORM**              | BCNF                                                               |

| **TABLE R10**                | TopicComment                                                     |
| ---------------------------- | ---------------------------------------------------------------- |
| **Keys**                     | {id}                                                             |
| **Functional Dependencies:** |                                                                  |
| FD1001                       | {id} → {content, creation_date, edit_date, topic, author, topic} |
| **NORMAL FORM**              | BCNF                                                             |

| **TABLE R11**                | Notification                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------- |
| **Keys**                     | {id}                                                                                        |
| **Functional Dependencies:** |                                                                                             |
| FD1101                       | {id} → {creation_date, user, invitation, topic, topic_comment, task, task_comment, project} |
| **NORMAL FORM**              | BCNF                                                                                        |

| **TABLE R12**                | Report                                        |
| ---------------------------- | --------------------------------------------- |
| **Keys**                     | {id}                                          |
| **Functional Dependencies:** |                                               |
| FD1201                       | {id} → {creation_date, reason, project, user} |
| **NORMAL FORM**              | BCNF                                          |

| **TABLE R13**                | ProjectMember                   |
| ---------------------------- | ------------------------------- |
| **Keys**                     | {user, project}                 |
| **Functional Dependencies:** |                                 |
| FD1301                       | {user, project} → {is_favorite} |
| **NORMAL FORM**              | BCNF                            |

| **TABLE R14**                | TaskAssignee |
| ---------------------------- | ------------ |
| **Keys**                     | {user, task} |
| **Functional Dependencies:** | *none*       |
| **NORMAL FORM**              | BCNF         |

| **TABLE R15**                | TaskTag     |
| ---------------------------- | ----------- |
| **Keys**                     | {task, tag} |
| **Functional Dependencies:** | *none*      |
| **NORMAL FORM**              | BCNF        |

Because all relations are in the Boyce-Codd Normal Form (BCNF), the relational schema is also in the BCNF and, therefore, the schema does not need to be further normalized.

---

## A6: Indexes, triggers, transactions and database population

> Brief presentation of the artefact goals.

### 1. Database Workload
 
> A study of the predicted system load (database load).
> Estimate of tuples at each relation.

| **Relation reference** | **Relation Name**       | **Order of magnitude** | **Estimated growth** |
| ---------------------- | ----------------------- | ---------------------- | -------------------- |
| R01                    | user                    | 10k                    | 10 / day             |
| R02                    | project                 | 1k                     | 10 / month           |
| R03                    | project_invitation      | 1k                     | 1 / day              |
| R04                    | project_timeline_action | 100k                   | 100 / day            |
| R05                    | task_group              | 10k                    | 10 / month           |
| R06                    | task                    | 100k                   | 10 / day             |
| R07                    | task_comment            | 100k                   | 10 / day             |
| R08                    | tag                     | 1k                     | 10 / month           |
| R09                    | topic                   | 1k                     | 10 / month           |
| R10                    | topic_comment           | 10k                    | 1 / day              |
| R11                    | notification            | 100k                   | 100 / day            |
| R12                    | report                  | 100                    | 1 / month            |
| R13                    | project_member          | 10k                    | 10 / day             |
| R14                    | task_assignee           | 100k                   | 10 / day             |
| R15                    | task_tag                | 100k                   | 10 / day             |

### 2. Proposed Indices

#### 2.1. Performance Indices
 
> Indices proposed to improve performance of the identified queries.

| **Index**         | IDX01                                  |
| ----------------- | -------------------------------------- |
| **Relation**      | Relation where the index is applied    |
| **Attribute**     | Attribute where the index is applied   |
| **Type**          | B-tree, Hash, GiST or GIN              |
| **Cardinality**   | Attribute cardinality: low/medium/high |
| **Clustering**    | Clustering of the index                |
| **Justification** | Justification for the proposed index   |
| `SQL code`        |                                        |


#### 2.2. Full-text Search Indices 

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.  

| **Index**         | IDX01                                |
| ----------------- | ------------------------------------ |
| **Relation**      | Relation where the index is applied  |
| **Attribute**     | Attribute where the index is applied |
| **Type**          | B-tree, Hash, GiST or GIN            |
| **Clustering**    | Clustering of the index              |
| **Justification** | Justification for the proposed index |
| `SQL code`        |                                      |


### 3. Triggers
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  

| **Trigger**     | TRIGGER01                                                               |
| --------------- | ----------------------------------------------------------------------- |
| **Description** | Trigger description, including reference to the business rules involved |
| `SQL code`      |                                                                         |

### 4. Transactions
 
> Transactions needed to assure the integrity of the data.  

| SQL Reference       | Transaction Name                    |
| ------------------- | ----------------------------------- |
| Justification       | Justification for the transaction.  |
| Isolation level     | Isolation level of the transaction. |
| `Complete SQL Code` |                                     |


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
 
* Beatriz Maia da Silva Cruz, up201905517@edu.fe.up.pt
* João António Semedo Pereira, up202007145@edu.fe.up.pt
* Nuno Afonso Anjos Pereira, up202007865@edu.fe.up.pt (Editor)
* Pedro Miguel Magalhães Nunes, up202004714@edu.fe.up.pt
