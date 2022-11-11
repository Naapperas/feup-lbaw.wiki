# EAP: Architecture Specification and Prototype

> Project vision.

## A7: Web Resources Specification

> This artifact describes the architecture of the system being developed, including a layout of the main system modules, their properties and the format of the JSON responses. The documented specifications adhere to the OpenAPI standard using YAML. 

This artifact presents the documentation for Atrellado, including the CRUD (create, read, update, delete) operations available for each resource.

### 1. Overview

> This section presents an overview of the system modules, where they are briefly described. Further details regarding each module is present in the OpenAPI specification.

|                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **M01: Authentication and User Profile**  | Web Resources associated with authenticating into the system and managing each user's profile. Includes the following system features: login/logout, registration, password recovery, viewing and editing personal information.                                                                                                                                                                                                 |
| **M02: User Administration/Static Pages** | Web resources associated with user administration and platform moderation. Includes the following system features: view reports, block/unblock users, delete projects, delete user accounts, view and change user information, and view system access details for each user. Web resources including static content that are associated with this module: FAQ, About Us, Contacts, Services.                                    |
| **M03: Projects**                         | Web Resources associated with projects. Includes the following system features: view project board and info, create and edit projects, archive projects, mark projects as favorites, delete projects, create and edit task groups, create and edit tasks, assign users to tasks, create and edit tags, add tags to tasks, create and edit comments on tasks, create invitations to join a project.                                                           |
| **M04: Project Forum**                    | Web Resources associated with project forums. Includes the following system features: list, create and edit threads, list, create and edit thread comments.                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                    |
| **M05: Search**                           | Web Resources associated with the search system. Includes the following system features: search projects, search tasks inside a project.                                                                                                                                                                                                                                                                                        |

### 2. Permissions

> This section defines the permissions used by each module, regulating the users' access to data and functionalities.  

|           |               |                                      |
| --------- | ------------- | ------------------------------------ |
| **PUB**   | Public        | Users without privileges             |
| **USR**   | User          | Authenticated users                  |
| **OWN**   | Owner         | Users that are owners of information |
| **MBR**   | Member        | Members of projects                  |
| **COORD** | Coordinator   | Coordinators of projects             |
| **ADM**   | Administrator | System administrators                |


### 3. OpenAPI Specification

OpenAPI specification in YAML format to describe the web application's web resources.

Link to the `a7_openapi.yaml` file in the group's repository.


```yaml
openapi: 3.0.0

...
```

---


## A8: Vertical prototype

> Brief presentation of the artefact goals.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.  

| User Story reference | Name                   | Priority                   | Description                   |
| -------------------- | ---------------------- | -------------------------- | ----------------------------- |
| US01                 | Name of the user story | Priority of the user story | Description of the user story |

...

#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.  

> Module M01: Module Name  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R01: Web resource name | URL to access the web resource |

...

> Module M02: Module Name  

...

### 2. Prototype

> URL of the prototype plus user credentials necessary to test all features.  
> Link to the prototype source code in the group's git repository.  


---


## Revision history

Changes made to the first submission:
N/A

***
GROUP2165, DD/MM/2021

* Beatriz Maia da Silva Cruz, up201905517@edu.fe.up.pt
* João António Semedo Pereira, up202007145@edu.fe.up.pt
* Nuno Afonso Anjos Pereira, up202007865@edu.fe.up.pt (Editor)
* Pedro Miguel Magalhães Nunes, up202004714@edu.fe.up.pt