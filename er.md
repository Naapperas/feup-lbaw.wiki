# ER: Requirements Specification Component

## A1: Atrellado

The Atrellado system is being developed by a small group of students as a product targeted at teams that want to manage projects effectively.

The main goal of the project is to design and develop a system that can be used by teams to boost their efficiency in managing their products without the need to manually keep track of what needs or doesn’t need to be done.

The system can be accessed by anonymous users, which are considered “visitors”, who can only see the main page with two buttons, namely “Sign In” and “Sign Up” which serve, respectively, for the user to login into the system or to create an account. (The buttons do not necessarily appear in that order.)

Once the user logs into the system (at which point they become an “authenticated user”) they are presented with more information, like the projects they are a member of or the tasks that have been assigned to them. Authenticated users, since they already have an account in the system, can, in case of loss, recover their password. If they feel the system no longer suits their needs, they can delete their account. If an administrator happens to block an user’s account, they can issue an appeal to have their account unblocked.

Authenticated users can create a new project on Atrellado, thus becoming its “project coordinator”, having access to more privileged information and actions to perform on their projects. They can also mark projects as a “favorite” so they are easier to find.

Project coordinators can invite (mainly by email) other authenticated users to participate in a project and become a “project member” in doing so. A project member has access to all the private information about the project and, if the coordinator(s) choose so, can also become a coordinator itself. A project member can create and manage tasks, assign other members to complete a certain task, search tasks and complete a task, as well as write comments regarding the task’s contents.They can also leave a project or view a project’s team members/team members’ profiles.

Besides these types of users, there is also going to be a special kind of user (distinct from the previously mentioned), namely, the “administrators”, whose only job is to moderate the platform so it is presented as a safe space for work, having complete access and modification privileges inside the system. They can search, view, edit and create user accounts, as well as block and unblock them. As a last resource, an administrator can also delete a user account. They can also browse projects and inspect project details to ascertain if the system’s rules are being respected.

This application allows teams to manage their projects through the use of tasks (created by project members), which can be assigned to project members, organized into groups and tags and managed if needed to (change priority, labels, etc…). These groups and tags can represent different criteria, such as priority, progress stage, etc. A task can be in one group at a time and have multiple tags. Each task can have comments made by project members.
Every project has a forum to allow project members to post messages and discuss many topics related to the project directly in the application. Post authors can edit or delete their posts.

Most of the content in the system is searchable, leveraging the capabilities of full-text-search for a complete search experience throughout the website. Besides that, you can apply filters to your search so it fits your needs better. Optionally you can re-order your results.

Coordinators are responsible for managing project members and their actions (such as task creation/edition/completion, message posting in the project’s forum, etc) in the context of each project. Each project can have a single coordinator and multiple members. A user can belong to multiple projects at the same time.

System events (task assignment, task completion, project invitation acceptance, project coordinator change) will result in a notification being sent to the people interested in that event or in the object/entity that generated such event.

The platform will have an adaptive design, allowing users to have a pleasant browsing experience, regardless of the device (desktop, tablet or smartphone). The product will also provide easy navigation and an excellent overall user experience.

---


## A2: Actors and User stories

> This artifact contains the specification of the actors and their user stories, serving as agile documentation of the project requirements.


### 1. Actors

> For the Atrellado system the actors are represented in Figure 1 and described in Table 1.

![LBAW-Actors](uploads/cc131531a0b04a2d714fff2bf0f844e8/LBAW-Actors.png)

Figure 1: Atrellado actors

> Table identifying actors, including a brief description.

| Identifier | Description |
|-------------|-----------------|
| User | Generic user that has access to public information |
| Visitor | Unauthenticated user that can register itself (sign-up) or sign-in in the system as well as receive and accept email invitations |
| Authenticated User | Authenticated user that can participate in projects as well as creating new ones and view it’s projects |
| Project Member | Authenticated user that can access project information and edit/comment tasks |
| Project Coordinator | Project Member that can manage projects (add/remove members, edit details, assignments) |
| Post Author | Project Member that can create/edit/delete project forum posts |
| Administrator | Authenticated user that is responsible for the management of users and for some specific supervisory and moderation functions | 

Table 1: Atrellado actors description


### 2. User Stories

> User stories organized by actors.  
> For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended pattern).

#### 2.1 User

| Identifier | Name | Priority | Description |
|-------------|----------|-----------|-----------------|
| US101 | See Home | high | As a User, I want to access the home page, so that I can see a brief presentation of the website. |
| US102 | See About | medium | As a User, I want to access the about page, so that I can see a complete description of the website and its creators. |
| US103 | Consult Services | medium | As a User, I want to access the services information, so that I can see the website's services. |
| US104 | Consult FAQ | medium | As a User, I want to access the FAQ, so that I can get quick answers to common questions. |
| US105 | Consult Contacts | medium | As a User, I want to access contacts, so that I can come in touch with the platform creators. |

Table 2: User user stories

#### 2.2 Visitor

| Identifier | Name | Priority | Description |
|-------------|----------|-----------|-----------------|
| US201 | Login | high | As a Visitor, I want to authenticate into the system, so that I can access privileged information. |
| US202 | Registration | high | As a Visitor, I want to register myself into the system, so that I can authenticate myself into the system. |

Table 3: Visitor user stories

#### 2.3 Authenticated User

| Identifier | Name | Priority | Description |
|-------------|----------|-----------|-----------------|
| US301 | Logout | high |  As an Authenticated User, I want to logout from the app, so that I can let another user access the app in my system without compromising my private data. |
| US302 | Create Project | high | As an Authenticated User, I want to create a project, so that I can manage it using the app. |
| US303 | View projects | high | As an Authenticated User, I want to view my projects, so that I can check what projects I’m working on and access them easily. |
| US304 | View Profile | high | As an Authenticated User, I want to view my user profile, so that I can be aware of the information the system has related to my account (both public and private information). |
| US305 | Edit Profile | high | As an Authenticated User, I want to edit my user profile, so that I can update the information the system has related to my account (both public and private information). |
| US306 | General Search | medium |  As an Authenticated User, I want to be able to search all the information made available by the system, such as users and projects. |
| US307 | Mark Projects as Favorites | medium | As an Authenticated User, I want to mark some of my projects as favorites, so that I can filter my projects and access them easily. |
| US308 | Delete Account | medium | As an Authenticated User, I want to delete my account, so that I can delete all my information from the system. |
| US309 | Profile Picture | medium | As an Authenticated User, I want to upload a profile picture, so that I can add a visual identification to my user profile. |
| US310 | Recover Password | low | As an Authenticated User, I want to recover my password, so that I can still login if I forget my password. |
| US311 | Manage Project Invitation | low | As an Authenticated User, I want to manage project invitations, so that I can choose to participate in a project. |
| US312 | Accept Email Invitation | low | As an Authenticated User, I want to receive and accept email invitations for a project, so that I can access them directly without browsing the app. |
| US313 | View Personal Notifications | low | As an Authenticated User, I want to receive and view notifications, so that I can be aware of the latest updates to my projects. |
| US314 | Appeal for Unblock | low | As an Authenticated User, I want to appeal to have my account unblocked, so that I can recover my account in case it was incorrectly blocked. |

Table 4: Authenticated User user stories








#### 2.4 Project Member

| Identifier | Name | Priority | Description |
|-------------|----------|-----------|-----------------|
| US401 | Create Task | high | As a Project Member, I want to create tasks so that they are available for the rest of the project members to see, as well as keeping track of what needs to be done. |
| US402 | View Task Details | high | As a Project Member, I want to be able to view the details of a given task. |
| US403 | Complete an Assigned Task | high | As a Project Member, I want to be able to complete a task I was assigned to. |
| US404 | Search Tasks | high | As a Project Member, I want to be able search tasks so I can easily track them and perform actions on them. |
| US405 | Manage Tasks | medium | As a Project Member, I want to be able to manage the tasks I create, such as editing their labels, due date, priority, etc.. |
| US406 | Assign Users to Tasks | medium | As a Project Member, I want to be able to assign users to tasks so that they are flagged as being responsible for completing those tasks. |
| US407 | Comment on Task | medium | As a Project Member, I want to be able to comment on tasks so me and other Project Members can discuss relevant issues regarding a given task. |
| US408 | Leave Project | medium | As a Project Member, I want to be able to leave a project so that I am no longer involved in its development. |
| US409 | View Project Team | medium | As a Project Member, I want to be able to view the project’s team members so that I can know who I will be working with. |
| US410 | View Team Members’ Profiles | medium | As a Project Member, I want to be able to view the profile of other Project Member working in the same team as I am so I can see more detailed information about them. |
| US411 | View Project Timeline | low | As a Project Member, I want to be able to view the project’s timeline so I can see the evolution of the project over time. |
| US412 | Browse the Project Message Forum | low | As a Project Member, I want to be able to browse the project’s message forum so I can see what other messages have been sent in regards to the project, so that I am able to keep myself up to date about the project. |

Table 5: Project Member user stories

#### 2.5 Project Coordinator

| Identifier | Name | Priority | Description |
|-------------|----------|-----------|-----------------|
| US501 | Add User to Project | high | As a Project Coordinator, I want to add a user to a project, so that I can give my team access to the project. |
| US502 | Assign New Coordinator | medium | As a Project Coordinator, I want to assign a new coordinator, so that I can leave the project’s management to someone else in case I’m no longer going to work on it. |
| US503 | Edit Project Details | medium | As a Project Coordinator, I want to edit project details, so that I can keep the team up to date with relevant project information. |
| US504 | Assign Task to Member | medium | As a Project Coordinator, I want to assign a task to a member, so that I can choose who is responsible for each task. |
| US505 | Remove Project Member | medium | As a Project Coordinator, I want to remove a member from the project, so that only users currently working on the project can have access to its private information. |
| US506 | Archive Project | medium | As a Project Coordinator, I want to archive a project, so that I can preserve its current state once it’s concluded and list it separately from active projects. |

Table 6: Project Coordinator user stories


#### 2.6 Post Author

| Identifier | Name | Priority | Description |
|-------------|----------|-----------|-----------------|
| US601 | Post Message to Project Forum | low | As a Post Author, I want to be able to post messages to the project’s message forum so that I can discuss matters (in)directly related to the project in an informal way. | 
| US602 | Edit Message in Project Forum | low | As a Post Author, I want to edit my messages in the forum so that I can correct myself and make my messages clearer. | 
| US603 | Delete Message in Project Forum | low | As a Post Author, I want to delete my messages in the forum so that my messages aren’t permanent. | 

Table 7: Post Author user stories



#### 2.7 Administrator

| Identifier | Name | Priority | Description |
|-------------|----------|-----------|-----------------|
| US701 | Browse Projects| high | As an Administrator, I want to be able to browse the various projects created on the platform. |
| US702 | Delete Project | high | As an Administrator, I want to be able to view a specific project’s details so that moderating actions can be performed on that project, if needed. |
| US703 | Administer User Accounts | high | As an Administrator, I want to administer user accounts, so that I can search, view, edit or create accounts. |
| US704 | Block User | medium | As an Administrator, I want to block an user account in the system, so that they can’t access restricted contents of the site. |
| US705 | Unblock User | medium | As an Administrator, I want to unblock a user account in the system, so that they can regain access to restricted contents of the site. |
| US706 | Delete User Account | medium | As an Administrator, I want to delete a user account in the system, so that they are permanently removed from the site. |

Table 8: Administrator user stories

### 3. Supplementary Requirements

> Section including business rules, technical requirements, and restrictions.  
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.


#### 3.1. Business rules

| Identifier | Name | Description |
|-------------|----------|----------------|
| BR01 | Administrator Accounts | Administrator accounts are independent of the user accounts, they cannot create or participate in projects. |
| BR02 | Account Deletion | If an account is deleted all data related to it should be archived (i.e., it should be kept without being searchable). |
| BR03 | Projects Have At Least 1 Coordinator | A project must always have at least 1 coordinator, therefore a project coordinator can’t leave it’s project or delete it’s account without naming a new coordinator. |
| BR04 | Edited Messages/Comments | If a message or comment is edited by it’s author then it should be marked as edited. |
| BR05 | Timestamps | All of the recorded timestamps reference either the past or the present moment (no dates/timestamps in the future) |

Table 9: Atrellado business rules


#### 3.2. Technical requirements

| Identifier | Name | Description |
|-------------|----------|-----------------|
| **TR01** | **Performance** | **The system response time should be less than 2 seconds in order to maintain the user’s attention.**<br>**The Atrellado system aims to be an effective tool for teams managing their projects, therefore a shorter response time allows users to spend less time in the site and dedicate themselves to more important tasks.** |
| **TR02** | **Usability** | **The system should be easy to use.**<br>**The Atrellado system is designed to be used by people with varying degrees of technical experience, all ideally working together in a collaborative and coherent manner, so a very good usability is a critical requirement.** |
| TR03 |  Security | The system should protect information from unauthorized access, through the use of verification and authentication systems. |
| TR04 | Portability | The system server should run on various operating systems (Linux, Mac OS, etc.). |
| TR05 | Accessibility | The system must ensure that everyone has access to the website, regardless of physical disabilities or the web browser used. |
| TR06 | Availability | The system must be available 99 percent of the time in each 24-hour period. |
| **TR07** | **Web application** | **The system should be implemented as a web application with dynamic pages (HTML5, JavaScript, CSS3 and PHP).**<br>**It is critical that the Atrellado system is easily accessible from anywhere without the need to install specific applications or software, adopting standard web technologies.** |
| TR08 | Database| The PostgreSQL database management system must be used, with a version of 11 or higher. |
| TR09 | Robustness | The system must be prepared to handle and continue operating when runtime errors occur. |
| TR10 | Scalability | The system must be prepared to deal with the growth in the number of users and their actions. |
| TR11 | Ethics | The system must respect the ethical principles in software development (for example, personal user details, or usage data, should not be collected nor shared without full acknowledgement and authorization from its owner). |

Table 10: Atrellado technical requirements


#### 3.3. Restrictions

| Identifier | Name | Description |
|-------------|----------|-----------------|
| R01 | Deadline | This web application should be finalized by the end of this semester. |

Table 11: Atrellado project restrictions

---


## A3: Information Architecture

> The aim of this artifact is to document the structure of the web application to be developed.  


### 1. Sitemap
![LBAW-Sitemap](uploads/bd7a656cddd2832242ed9af77b3c5ad5/LBAW-Sitemap.png)
Figure 2: Atrellado Sitemap


### 2. Wireframes

#### UI01: Homepage

![LBAW-Homepage](uploads/699d2d496be64735ade7d7e02ba062ea/LBAW-Homepage.png)

Figure 3: Homepage (Visitor on top, Authenticated User below)

#### UI11: Project Board

![LBAW-Project_Board](uploads/bbc266b733f885062ef0040c6e1f6801/LBAW-Project_Board.png)

Figure 4: Project Board

#### UI12: Project Forum

![LBAW-ProjectForum](uploads/f71a1bbca9c9c73cf2112d78796299a2/LBAW-ProjectForum.png)

Figure 5: Project message forum

---


## Revision history

Changes made to the first submission:
N/A

***
GROUP2265, 05/10/2022

* Beatriz Maia da Silva Cruz, up201905517@edu.fe.up.pt
* João António Semedo Pereira, up202007145@edu.fe.up.pt
* Nuno Afonso Anjos Pereira, up202007865@edu.fe.up.pt
* Pedro Miguel Magalhães Nunes, up202004714@edu.fe.up.pt (Editor)
