# ER: Requirements Specification Component

## A1: Atrellado

The Atrellado system is being developed by a small group of students as a product targeted at teams that want to manage projects effectively.

The main goal of the project is to design and develop a system that can be used by teams to boost their efficiency in managing their products without the need to manually keep track of what needs or doesn’t need to be done.

The system can be accessed by anonymous users, which are considered “visitors”, who can see the main page with two buttons, namely “Sign In” and “Sign Up” which serve, respectively, for the user to login into the system or to create an account. In case they happen to have registered an account, they can, in case of loss, recover their password.

Once the user logs into the system, at which point they become an “authenticated user”, they are presented with more information, like the projects they are a member of or the tasks that have been assigned to them. If they feel the system no longer suits their needs, they can delete their account. If an administrator happens to block an user’s account, they can issue an appeal to have their account unblocked. In case the user finds some of the content of the platform offensive or not abiding by the platforms terms of use, they can file a report on that content, which can be a project, task comment or even another user.

Authenticated users can create a new project on Atrellado, thus becoming its “project coordinator”, having access to more privileged information and actions to perform on their projects. They can also mark projects as a “favorite” so they are easier to find. If they want, coordintators can also delete a project.

Project coordinators can invite other authenticated users to participate in a project and become a “project member” in doing so. A project member has access to all the private information about the project and, if the coordinator(s) choose so, can also become a coordinator itself. A project member can create and manage tasks, assign other members to complete a certain task, search tasks and complete a task, as well as write comments regarding the task’s contents.They can also leave a project or view a project’s team members/team members’ profiles.

Besides these types of users, there is also going to be a special kind of user (distinct from the previously mentioned), namely, the “administrators”, whose only job is to moderate the platform so it is presented as a safe space for work, having complete access and modification privileges inside the system. They can search, view, edit and create user accounts, as well as block and unblock them. As a last resource, an administrator can also delete a user account. They can also browse projects and inspect project details to ascertain if the system’s rules are being respected. They have access to an administration area, which presents them reports made by users about projects/comments/other users and can act upon them.

This application allows teams to manage their projects through the use of tasks (created by project members), which can be assigned to project members, organized into groups and tags and managed if needed to. These groups and tags can represent different criteria, such as priority, progress stage, etc. A task can be in one group at a time and have multiple tags. Each task can have comments made by project members.
Every project has a forum to allow project members to post messages and discuss many topics related to the project directly in the application. Post authors can edit or delete their posts.

Most of the content in the system is searchable, such as projects, users or tasks, leveraging the capabilities of full-text-search for a complete search experience throughout the website. Besides that, you can apply filters to your search so it fits your needs better. Optionally you can re-order your results.

Coordinators are responsible for managing project members and their actions, such as task creation/edition/completion or message posting in the project’s forum, in the context of each project. Each project can have a single coordinator and multiple members. A user can belong to multiple projects at the same time.

System events (task assignment, task completion, project invitation acceptance, project coordinator change) will result in a notification being sent to the people interested in that event or in the object/entity that generated such event.

The platform will have an adaptive design, allowing users to have a pleasant browsing experience, regardless of the device. The product will also provide easy navigation and an excellent overall user experience.

---

## A2: Actors and User stories

> This artifact contains the specification of the actors and their user stories, serving as agile documentation of the project requirements.

### 1. Actors

> For the Atrellado system the actors are represented in Figure 1 and described in Table 1.

<figure align="center">
<img src="er-images/Actors.svg">
<figcaption>Figure 1: Atrellado actors</figcaption>
</figure>

> Table identifying actors, including a brief description.

<figure align="center">
    <table>
        <thead>
            <tr>
                <th>Identifier</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>User</td>
                <td>Generic user that has access to public information</td>
            </tr>
            <tr>
                <td>Visitor</td>
                <td>
                    Unauthenticated user that can register itself (sign-up) or
                    sign-in in the system as well as receive and accept email
                    invitations
                </td>
            </tr>
            <tr>
                <td>Authenticated User</td>
                <td>
                    Authenticated user that can participate in projects as well as
                    creating new ones and view it’s projects
                </td>
            </tr>
            <tr>
                <td>Project Member</td>
                <td>
                    Authenticated user that can access project information and
                    edit/comment tasks
                </td>
            </tr>
            <tr>
                <td>Project Coordinator</td>
                <td>
                    Project Member that can manage projects (add/remove members,
                    edit details, assignments)
                </td>
            </tr>
            <tr>
                <td>Post Author</td>
                <td>
                    Project Member that can create/edit/delete project forum posts
                </td>
            </tr>
            <tr>
                <td>Administrator</td>
                <td>
                    Authenticated user that is responsible for the management of
                    users and for some specific supervisory and moderation functions
                </td>
            </tr>
        </tbody>
    </table>
    <figcaption>Table 1: Atrellado actors description</figcaption>
</figure>

### 2. User Stories

> User stories organized by actors.  
> For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended pattern).

#### 2.1 User

<figure align="center">
    <table>
        <thead>
            <tr>
                <th>Identifier</th>
                <th>Name</th>
                <th>Priority</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>US101</td>
                <td>See Home</td>
                <td>high</td>
                <td>
                    As a User, I want to access the home page, so that I can see a
                    brief presentation of the website.
                </td>
            </tr>
            <tr>
                <td>US102</td>
                <td>See About</td>
                <td>medium</td>
                <td>
                    As a User, I want to access the about page, so that I can see a
                    complete description of the website and its creators.
                </td>
            </tr>
            <tr>
                <td>US103</td>
                <td>Consult Services</td>
                <td>medium</td>
                <td>
                    As a User, I want to access the services information, so that I
                    can see the website’s services.
                </td>
            </tr>
            <tr>
                <td>US104</td>
                <td>Consult FAQ</td>
                <td>medium</td>
                <td>
                    As a User, I want to access the FAQ, so that I can get quick
                    answers to common questions.
                </td>
            </tr>
            <tr>
                <td>US105</td>
                <td>Consult Contacts</td>
                <td>medium</td>
                <td>
                    As a User, I want to access contacts, so that I can come in
                    touch with the platform creators.
                </td>
            </tr>
        </tbody>
    </table>
    <figcaption>Table 2: User user stories</figcaption>
</figure>

#### 2.2 Visitor

<figure align="center">
    <table>
        <thead>
            <tr>
                <th>Identifier</th>
                <th>Name</th>
                <th>Priority</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>US201</td>
                <td>Login</td>
                <td>high</td>
                <td>
                    As a Visitor, I want to authenticate into the system, so that I
                    can access privileged information.
                </td>
            </tr>
            <tr>
                <td>US202</td>
                <td>Registration</td>
                <td>high</td>
                <td>
                    As a Visitor, I want to register myself into the system, so that
                    I can authenticate myself into the system.
                </td>
            </tr>
            <tr>
                <td>US203</td>
                <td>Recover Password</td>
                <td>low</td>
                <td>
                    As a Visitor (who has already registered itself), I want to recover my password, so that
                    I can still login if I forget my password.
                </td>
            </tr>
        </tbody>
    </table>
    <figcaption>Table 3: Visitor user stories</figcaption>
</figure>

#### 2.3 Authenticated User

<figure align="center">
    <table>
        <thead>
            <tr>
                <th>Identifier</th>
                <th>Name</th>
                <th>Priority</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>US301</td>
                <td>Logout</td>
                <td>high</td>
                <td>
                    As an Authenticated User, I want to logout from the app, so that
                    I can let another user access the app in my system without
                    compromising my private data.
                </td>
            </tr>
            <tr>
                <td>US302</td>
                <td>Create Project</td>
                <td>high</td>
                <td>
                    As an Authenticated User, I want to create a project, so that I
                    can manage it using the app.
                </td>
            </tr>
            <tr>
                <td>US303</td>
                <td>View projects</td>
                <td>high</td>
                <td>
                    As an Authenticated User, I want to view my projects, so that I
                    can check what projects I’m working on and access them easily.
                </td>
            </tr>
            <tr>
                <td>US304</td>
                <td>View Profile</td>
                <td>high</td>
                <td>
                    As an Authenticated User, I want to view my user profile, so
                    that I can be aware of the information the system has related to
                    my account (both public and private information).
                </td>
            </tr>
            <tr>
                <td>US305</td>
                <td>Edit Profile</td>
                <td>high</td>
                <td>
                    As an Authenticated User, I want to edit my user profile, so
                    that I can update the information the system has related to my
                    account (both public and private information).
                </td>
            </tr>
            <tr>
                <td>US306</td>
                <td>General Search</td>
                <td>medium</td>
                <td>
                    As an Authenticated User, I want to be able to search all the
                    information made available by the system, such as users and
                    projects.
                </td>
            </tr>
            <tr>
                <td>US307</td>
                <td>Mark Projects as Favorites</td>
                <td>medium</td>
                <td>
                    As an Authenticated User, I want to mark some of my projects as
                    favorites, so that I can filter my projects and access them
                    easily.
                </td>
            </tr>
            <tr>
                <td>US308</td>
                <td>Delete Account</td>
                <td>medium</td>
                <td>
                    As an Authenticated User, I want to delete my account, so that I
                    can delete all my information from the system.
                </td>
            </tr>
            <tr>
                <td>US309</td>
                <td>Profile Picture</td>
                <td>medium</td>
                <td>
                    As an Authenticated User, I want to upload a profile picture, so
                    that I can add a visual identification to my user profile.
                </td>
            </tr>
            <tr>
                <td>US310</td>
                <td>File Report</td>
                <td>medium</td>
                <td>
                    As an Authenticated User, I want to be able to file a report about content that I find offensive or that does not abide to the platform's terms of service.
                </td>
            </tr>
            <tr>
                <td>US311</td>
                <td>Manage Project Invitation</td>
                <td>low</td>
                <td>
                    As an Authenticated User, I want to manage project invitations,
                    so that I can choose to participate in a project.
                </td>
            </tr>
            <tr>
                <td>US312</td>
                <td>Accept Email Invitation</td>
                <td>low</td>
                <td>
                    As an Authenticated User, I want to receive and accept email
                    invitations for a project, so that I can access them directly
                    without browsing the app.
                </td>
            </tr>
            <tr>
                <td>US313</td>
                <td>View Personal Notifications</td>
                <td>low</td>
                <td>
                    As an Authenticated User, I want to receive and view
                    notifications, so that I can be aware of the latest updates to
                    my projects.
                </td>
            </tr>
            <tr>
                <td>US314</td>
                <td>Appeal for Unblock</td>
                <td>low</td>
                <td>
                    As an Authenticated User, I want to appeal to have my account
                    unblocked, so that I can recover my account in case it was
                    incorrectly blocked.
                </td>
            </tr>
        </tbody>
    </table>
    <figcaption>Table 4: Authenticated User user stories</figcaption>
</figure>

#### 2.4 Project Member

<figure align="center">
    <table>
        <thead>
            <tr>
                <th>Identifier</th>
                <th>Name</th>
                <th>Priority</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>US401</td>
                <td>Create Task</td>
                <td>high</td>
                <td>
                    As a Project Member, I want to create tasks so that they are
                    available for the rest of the project members to see, as well as
                    keeping track of what needs to be done.
                </td>
            </tr>
            <tr>
                <td>US402</td>
                <td>View Task Details</td>
                <td>high</td>
                <td>
                    As a Project Member, I want to be able to view the details of a
                    given task.
                </td>
            </tr>
            <tr>
                <td>US403</td>
                <td>Complete an Assigned Task</td>
                <td>high</td>
                <td>
                    As a Project Member, I want to be able to complete a task I was
                    assigned to.
                </td>
            </tr>
            <tr>
                <td>US404</td>
                <td>Search Tasks</td>
                <td>high</td>
                <td>
                    As a Project Member, I want to be able to search tasks so I can
                    easily track them and perform actions on them.
                </td>
            </tr>
            <tr>
                <td>US405</td>
                <td>Group Tasks</td>
                <td>high</td>
                <td>
                    As a Project Member, I want to be able to group tasks into logical partitions so contextually similar tasks are close together.
                </td>
            </tr>
            <tr>
                <td>US406</td>
                <td>Add Tags to Tasks</td>
                <td>medium</td>
                <td>
                    As a Project Member, I want to be able to add tags to tasks so I can append metadata to them or group them according to task type.
                </td>
            </tr>
            <tr>
                <td>US407</td>
                <td>Manage Tasks</td>
                <td>medium</td>
                <td>
                    As a Project Member, I want to be able to manage the tasks I
                    create, such as editing their labels, due date, priority, etc..
                </td>
            </tr>
            <tr>
                <td>US408</td>
                <td>Assign Users to Tasks</td>
                <td>medium</td>
                <td>
                    As a Project Member, I want to be able to assign users to tasks
                    so that they are flagged as being responsible for completing
                    those tasks.
                </td>
            </tr>
            <tr>
                <td>US409</td>
                <td>Comment on Task</td>
                <td>medium</td>
                <td>
                    As a Project Member, I want to be able to comment on tasks so me
                    and other Project Members can discuss relevant issues regarding
                    a given task.
                </td>
            </tr>
            <tr>
                <td>US410</td>
                <td>Leave Project</td>
                <td>medium</td>
                <td>
                    As a Project Member, I want to be able to leave a project so
                    that I am no longer involved in its development.
                </td>
            </tr>
            <tr>
                <td>US411</td>
                <td>View Project Team</td>
                <td>medium</td>
                <td>
                    As a Project Member, I want to be able to view the project’s
                    team members so that I can know who I will be working with.
                </td>
            </tr>
            <tr>
                <td>US412</td>
                <td>View Team Members’ Profiles</td>
                <td>medium</td>
                <td>
                    As a Project Member, I want to be able to view the profile of
                    other Project Member working in the same team as I am so I can
                    see more detailed information about them.
                </td>
            </tr>
            <tr>
                <td>US413</td>
                <td>View Project Timeline</td>
                <td>low</td>
                <td>
                    As a Project Member, I want to be able to view the project’s
                    timeline so I can see the evolution of the project over time.
                </td>
            </tr>
            <tr>
                <td>US414</td>
                <td>Browse the Project Message Forum</td>
                <td>low</td>
                <td>
                    As a Project Member, I want to be able to browse the project’s
                    message forum so I can see what other messages have been sent in
                    regards to the project, so that I am able to keep myself up to
                    date about the project.
                </td>
            </tr>
        </tbody>
    </table>
    <figcaption>Table 5: Project Member user stories</figcaption>
</figure>

#### 2.5 Project Coordinator

<figure align="center">
    <table>
        <thead>
            <tr>
                <th>Identifier</th>
                <th>Name</th>
                <th>Priority</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>US501</td>
                <td>Add User to Project</td>
                <td>high</td>
                <td>
                    As a Project Coordinator, I want to add a user to a project, so
                    that I can give my team access to the project.
                </td>
            </tr>
            <tr>
                <td>US502</td>
                <td>Assign New Coordinator</td>
                <td>medium</td>
                <td>
                    As a Project Coordinator, I want to assign a new coordinator, so
                    that I can leave the project’s management to someone else in
                    case I’m no longer going to work on it.
                </td>
            </tr>
            <tr>
                <td>US503</td>
                <td>Edit Project Details</td>
                <td>medium</td>
                <td>
                    As a Project Coordinator, I want to edit project details, so
                    that I can keep the team up to date with relevant project
                    information.
                </td>
            </tr>
            <tr>
                <td>US504</td>
                <td>Remove Project Member</td>
                <td>medium</td>
                <td>
                    As a Project Coordinator, I want to remove a member from the
                    project, so that only users currently working on the project can
                    have access to its private information.
                </td>
            </tr>
            <tr>
                <td>US505</td>
                <td>Archive Project</td>
                <td>medium</td>
                <td>
                    As a Project Coordinator, I want to archive a project, so that I
                    can preserve its current state once it’s concluded and list it
                    separately from active projects.
                </td>
            </tr>
            <tr>
                <td>US506</td>
                <td>Delete Project</td>
                <td>medium</td>
                <td>
                    As a Project Coordinator, I want to delete a project if I feel that it no longer makes sense of said project to exist.
                </td>
            </tr>
        </tbody>
    </table>
    <figcaption>Table 6: Project Coordinator user stories</figcaption>
</figure>

#### 2.6 Post Author

<figure align="center">
    <table>
        <thead>
            <tr>
                <th>Identifier</th>
                <th>Name</th>
                <th>Priority</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>US601</td>
                <td>Create Thread in Project Forum</td>
                <td>low</td>
                <td>
                    As a Post Author, I want to be able to create a thread in the
                    project’s message forum so that I can discuss a topic
                    (in)directly related to the project in an informal way.
                </td>
            </tr>
            <tr>
                <td>US602</td>
                <td>Edit Thread in Project Forum</td>
                <td>low</td>
                <td>
                    As a Post Author, I want to edit my threads in the forum so
                    that I can correct myself or make myself clearer.
                </td>
            </tr>
            <tr>
                <td>US603</td>
                <td>Delete Thread in Project Forum</td>
                <td>low</td>
                <td>
                    As a Post Author, I want to delete my threads in the forum so
                    that my threads aren’t permanent.
                </td>
            </tr>
            <tr>
                <td>US604</td>
                <td>Comment a Thread in Project Forum</td>
                <td>low</td>
                <td>
                    As a Post Author, I want to comment on a thread in the forum so
                    that I can participate in a topic discussion.
                </td>
            </tr>
            <tr>
                <td>US605</td>
                <td>Edit a Comment in a Thread in Project Forum</td>
                <td>low</td>
                <td>
                    As a Post Author, I want to edit my comment on a thread in the forum so
                    that I can correct myself or make myself clearer.
                </td>
            </tr>
            <tr>
                <td>US606</td>
                <td>Delete a Comment in a Thread in Project Forum</td>
                <td>low</td>
                <td>
                    As a Post Author, I want to delete my comment on a thread in the forum so
                    that my comments aren’t permanent.
                </td>
            </tr>
        </tbody>
    </table>
    <figcaption>Table 7: Post Author user stories</figcaption>
</figure>

#### 2.7 Administrator

<figure align="center">
    <table>
        <thead>
            <tr>
                <th>Identifier</th>
                <th>Name</th>
                <th>Priority</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>US701</td>
                <td>Browse Projects</td>
                <td>high</td>
                <td>
                    As an Administrator, I want to be able to browse the various
                    projects created on the platform.
                </td>
            </tr>
            <tr>
                <td>US702</td>
                <td>Delete Project</td>
                <td>high</td>
                <td>
                    As an Administrator, I want to be able to view a specific
                    project’s details so that moderating actions can be performed on
                    that project, if needed.
                </td>
            </tr>
            <tr>
                <td>US703</td>
                <td>Administer User Accounts</td>
                <td>medium</td>
                <td>
                    As an Administrator, I want to administer user accounts, so that
                    I can search, view, edit or create accounts.
                </td>
            </tr>
            <tr>
                <td>US704</td>
                <td>Block User</td>
                <td>medium</td>
                <td>
                    As an Administrator, I want to block an user account in the
                    system, so that they can’t access restricted contents of the
                    site.
                </td>
            </tr>
            <tr>
                <td>US705</td>
                <td>Unblock User</td>
                <td>medium</td>
                <td>
                    As an Administrator, I want to unblock a user account in the
                    system, so that they can regain access to restricted contents of
                    the site.
                </td>
            </tr>
            <tr>
                <td>US706</td>
                <td>Delete User Account</td>
                <td>medium</td>
                <td>
                    As an Administrator, I want to delete a user account in the
                    system, so that they are permanently removed from the site.
                </td>
            </tr>
            <tr>
                <td>US707</td>
                <td>Check Reports</td>
                <td>medium</td>
                <td>
                    As an Administrator, I want to be able to check all the reports that have been made in order to correctly moderate the platform.
                </td>
            </tr>
        </tbody>
    </table>
    <figcaption>Table 8: Administrator user stories</figcaption>
</figure>

### 3. Supplementary Requirements

> Section including business rules, technical requirements, and restrictions.  
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules

<figure align="center">
    <table>
        <thead>
            <tr>
                <th>Identifier</th>
                <th>Name</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>BR01</td>
                <td>Administrator Accounts</td>
                <td>
                    Administrator accounts are independent of the user accounts,
                    they cannot create or participate in projects.
                </td>
            </tr>
            <tr>
                <td>BR02</td>
                <td>Account Deletion</td>
                <td>
                    If an account is deleted all data related to it should be
                    archived (i.e., it should be kept without being searchable).
                </td>
            </tr>
            <tr>
                <td>BR03</td>
                <td>Projects Have At Least 1 Coordinator</td>
                <td>
                    A project must always have at least 1 coordinator, therefore a
                    project coordinator can’t leave it’s project or delete it’s
                    account without naming a new coordinator.
                </td>
            </tr>
            <tr>
                <td>BR04</td>
                <td>Edited Messages/Comments</td>
                <td>
                    If a message or comment is edited by it’s author then it should
                    be marked as edited.
                </td>
            </tr>
            <tr>
                <td>BR05</td>
                <td>Timestamps</td>
                <td>
                    All of the recorded timestamps reference either the past or the
                    present moment (no dates/timestamps in the future)
                </td>
            </tr>
            <tr>
                <td>BR06</td>
                <td>Project Interaction</td>
                <td>
                    Only users which are members of a given project can perform modifying actions within that same project.
                </td>
            </tr>
        </tbody>
    </table>
    <figcaption>Table 9: Atrellado business rules</figcaption>
</figure>

#### 3.2. Technical requirements

<figure align="center">
    <table>
        <thead>
            <tr>
                <th>Identifier</th>
                <th>Name</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td><strong>TR01</strong></td>
                <td><strong>Performance</strong></td>
                <td>
                    <strong
                        >The system response time should be less than 2 seconds in
                        order to maintain the user’s attention.</strong
                    ><br /><strong
                        >The Atrellado system aims to be an effective tool for teams
                        managing their projects, therefore a shorter response time
                        allows users to spend less time in the site and dedicate
                        themselves to more important tasks.</strong
                    >
                </td>
            </tr>
            <tr>
                <td><strong>TR02</strong></td>
                <td><strong>Usability</strong></td>
                <td>
                    <strong>The system should be easy to use.</strong><br /><strong
                        >The Atrellado system is designed to be used by people with
                        varying degrees of technical experience, all ideally working
                        together in a collaborative and coherent manner, so a very
                        good usability is a critical requirement.</strong
                    >
                </td>
            </tr>
            <tr>
                <td>TR03</td>
                <td>Security</td>
                <td>
                    The system should protect information from unauthorized access,
                    through the use of verification and authentication systems.
                </td>
            </tr>
            <tr>
                <td>TR04</td>
                <td>Portability</td>
                <td>
                    The system server should run on various operating systems
                    (Linux, Mac OS, etc.).
                </td>
            </tr>
            <tr>
                <td>TR05</td>
                <td>Accessibility</td>
                <td>
                    The system must ensure that everyone has access to the website,
                    regardless of physical disabilities or the web browser used.
                </td>
            </tr>
            <tr>
                <td>TR06</td>
                <td>Availability</td>
                <td>
                    The system must be available 99 percent of the time in each
                    24-hour period.
                </td>
            </tr>
            <tr>
                <td><strong>TR07</strong></td>
                <td><strong>Web application</strong></td>
                <td>
                    <strong
                        >The system should be implemented as a web application with
                        dynamic pages (HTML5, JavaScript, CSS3 and PHP).</strong
                    ><br /><strong
                        >It is critical that the Atrellado system is easily
                        accessible from anywhere without the need to install
                        specific applications or software, adopting standard web
                        technologies.</strong
                    >
                </td>
            </tr>
            <tr>
                <td>TR08</td>
                <td>Database</td>
                <td>
                    The PostgreSQL database management system must be used, with a
                    version of 11 or higher.
                </td>
            </tr>
            <tr>
                <td>TR09</td>
                <td>Robustness</td>
                <td>
                    The system must be prepared to handle and continue operating
                    when runtime errors occur.
                </td>
            </tr>
            <tr>
                <td>TR10</td>
                <td>Scalability</td>
                <td>
                    The system must be prepared to deal with the growth in the
                    number of users and their actions.
                </td>
            </tr>
            <tr>
                <td>TR11</td>
                <td>Ethics</td>
                <td>
                    The system must respect the ethical principles in software
                    development (for example, personal user details, or usage data,
                    should not be collected nor shared without full acknowledgement
                    and authorization from its owner).
                </td>
            </tr>
        </tbody>
    </table>
    <figcaption>Table 10: Atrellado technical requirements</figcaption>
</figure>

#### 3.3. Restrictions

<figure align="center">
    <table>
        <thead>
            <tr>
                <th>Identifier</th>
                <th>Name</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>R01</td>
                <td>Deadline</td>
                <td>
                    This web application should be finalized by the end of this
                    semester.
                </td>
            </tr>
        </tbody>
    </table>
    <figcaption>Table 11: Atrellado project restrictions</figcaption>
</figure>

---

## A3: Information Architecture

> The aim of this artifact is to document the structure of the web application to be developed.  

### 1. Sitemap

<figure align="center">
<img src="er-images/Sitemap.svg">
<figcaption>Figure 2: Atrellado Sitemap</figcaption>
</figure>

### 2. Wireframes

#### UI01: Homepage

<figure align="center">
<img src="er-images/UI01Homepage.svg">
<figcaption>Figure 3: Homepage (Visitor on top, Authenticated User below)</figcaption>
</figure>

##### Reference zones

1. Header for easy access to the home page, the search feature, the notifications and the user profile.
2. Footer for easy access to the static info pages.
3. Projects can be favorited directly from the list of projects.

#### UI11: Project Board

<figure align="center">
<img src="er-images/UI11ProjectBoard.svg">
<figcaption>Figure 4: Project Board</figcaption>
</figure>

##### Reference zones

1. Header for easy access to the home page, the search feature, the notifications and the user profile.
2. Footer for easy access to the static info pages.
3. Sidebar for easy navigation between the project pages.
4. A tag has been assigned to this task.
5. A user has been assigned this task.
6. A comment was left on this task.

#### UI12: Project Forum

<figure align="center">
<img src="er-images/UI12ProjectForum.svg">
<figcaption>Figure 5: Project message forum</figcaption>
</figure>

##### Reference zones

1. Header for easy access to the home page, the search feature, the notifications and the user profile.
2. Footer for easy access to the static info pages.
3. Sidebar for easy navigation between the project pages.

---

## Revision history

Changes made to the first submission:
- Added user stories for creating task groups and applying tags to tasks (A2)
- Removed "Assign task to user" user story from Project Coordinators (A2)
- Changed Editor role
- Moved password recovery description to Visitors (A1)
- Added ability to file reports and report viewing (A1)
- Changed "Password Recovery" user story to "Visitor" (A2)
- Added "Project Interaction" business rule (A2)
- Added ability to file reports and report viewing (A2)
- Added ability to delete a project as a Project Coordinator (A1, A2)
- Changed 'Add tags to Tasks' and 'Administer User Accounts' user stories' priorities  
- Changed user stories US601, US602 and US603, replacing "messages" with "threads" (A2)  
- Added user stories US604, US605 and US606 for Post Author (A2)
- Moved user story "File Report" to Authenticated User, changed US identifiers accordingly (A2)

---

GROUP2265, 05/10/2022

* Beatriz Maia da Silva Cruz, up201905517@edu.fe.up.pt
* João António Semedo Pereira, up202007145@edu.fe.up.pt
* Nuno Afonso Anjos Pereira, up202007865@edu.fe.up.pt (Editor)
* Pedro Miguel Magalhães Nunes, up202004714@edu.fe.up.pt
