# PA: Product and Presentation

Atrellado is a product targeted at teams that want to manage collaborative projects effectively.

## A9: Product

The Product artifact (A9) is the result of the implementation of the information system designed in the earlier stages, using PHP and the Laravel Framework for producing dynamic web pages, and PostgreSQL as a database management system.

Atrellado is a product targeted at teams that want to manage collaborative projects effectively. It allows users to create projects, to which they can invite other users to work together. The key component of a project are its tasks, which are arranged in groups and can be assigned to multiple members of a project. A project can also have a set of customizable tags which can be used to categorize a task. In order to offer the necessary tools to centralize project management Atrellado provides functionalities to allow communication on the app. Firstly, every task can be commented by project members directly. Secondly, every project has a dedicated forum, which is structured to have multiple threads made by project members, each one functioning has a unique conversation.

### 1. Installation

https://git.fe.up.pt/lbaw/lbaw2223/lbaw2265/-/tree/PA

`docker run --rm -it -p 80:80 --name=lbaw2265-prod  --network=lbaw_default git.fe.up.pt:5050/lbaw/lbaw2223/lbaw2265`

### 2. Usage

> URL to the product: https://lbaw2265.lbaw.fe.up.pt  

#### 2.1. Administration Credentials


| Username | Email | Password |
| -------- | ----- | -------- |
| Opal Kautzer | admin0@example.com | password123 |

#### 2.2. User Credentials

| Role          | Username  | Email | Password |
| ------------- | --------- | ----- | -------- |
| project coordinator | Nuno Peartree | coordinator@example.com | password123 |
| project member | John Anthony | user@example.com | password123 |

### 3. Application Help  

Multiple strategies were implemented to help guide users through our application.  

**Notifications**  

- Dedicated page for user notifications.  
- Triggered by multiple events relevant to the common user.  
- Users are notified when they're invited to join a project. This notification has a unique link for a specific user to join a specific project. This link is also sent by email to the user.  
- Users are notified when a project, of which they are a member, is deleted or archived. These notifications have a link to the user's project list and the archived project, respectively.  
- Users are notified when they're removed from a project, no longer being a member of it. This notification has a link to the user's project list.  
- Users are notified when they're assigned to a task. This notification has a link to the respective task.  
- Users are notified when a new comment is added to a task they're assigned to or when that task is set as complete. These notification have a link to the respective task.  
- Users are notified when a new thread is created in a project of which they're a member. This notification has a link to the respective thread in the project forum.  
- Users are notified when a comment is added in a thread they created. This notification has a link to the respective thread in the project forum.  

**Error pages/messages**  

- Since different users, under different situations, might have different permissions on the application they're presented with a clear message whenever they try to perform an action they have no permissions for.  

**Contextual Help**  

- Some visual indicators have been used to provide a way of alerting the user to certain things.
- Forms have clear and explicit error messages regarding invalid input.  
- A badge is displayed over the profile picture icon in the navigation bar, to let the user know of new notifications.   

**Tooltips**  

- Tooltips have been used to provide valuable information which is not present on the UI.  
- In the task page, users which are assigned to the respective task are display using their profile picture which has a tooltip with their name.

### 4. Input Validation

- Regarding validation of input on the client-side, we've taken advantage of html built-in form validation.  
- As for the server-side, Laravel Validators were used.  
- Some forms, such as the register from, are examples of the use of both.

### 5. Check Accessibility and Usability

[Accessibilty](pa-pdf/Checklist_de_Acessibilidade_-_SAPO_UX.pdf)
[Usability](pa-pdf/Checklist_de_Usabilidade_-_SAPO_UX.pdf)

### 6. HTML & CSS Validation

> Provide the results of the validation of the HTML and CSS code using the following tools. Include the results as PDF files in the group's repository. Add individual links to those files here.
>   
> HTML: https://validator.w3.org/nu/  
> CSS: https://jigsaw.w3.org/css-validator/  

### 7. Revisions to the Project   

Revisions made to the [requirements specification](er.md#revision-history):  

- Added user stories for creating task groups and applying tags to tasks (A2)
- Removed "Assign task to user" user story from Project Coordinators (A2)
- Changed Editor role
- Moved password recovery description to Visitors (A1)
- Added ability to file reports and report viewing (A1)
- Changed "Password Recovery" user story to "Visitor" (A2)
- Added "Project Interaction" business rule (A2)
- Added ability to file reports and report viewing (A2)
- Added ability to delete a project as a Project Coordinator (A1, A2)
- Changed 'Add tags to Tasks' and 'Administer User Accounts' user stories' priorities (A2)  
- Changed user stories US601, US602 and US603, replacing "messages" with "threads" (A2)  
- Added user stories US604, US605 and US606 for Post Author (A2)
- Moved user story "File Report" to Authenticated User, changed US identifiers accordingly (A2)

Revisions made to the [database specification](ebd.md#revision-history):  

- Changed the table for which the `project_fts_idx` index was created
- Added 'description' column to projects  

No revisions were made to the [architecture specification and prototype](eap.md#revision-history).

### 8. Implementation Details

#### 8.1. Libraries Used


**[Carbon](https://carbon.nesbot.com/)**:  

- Used for date/time manipulation. Various elements of this application have an associated creation, edition or deletion timestamp. This library makes it easy to present these timestamps in The UI in many different formats, including as a time difference to the current date/time.  

**[SortableJs](https://github.com/SortableJS/Sortable)**:  

- Used to have drag-and-drop lists. In our application, task groups can be reordered inside a project board and, similarly, tasks can be be reordered inside a task group. Furthermore we allow tasks to be interchanged between task groups. This library allows the user to easily take advantage of these functionalities through the application's UI.  

**[Laravel Markdown](https://github.com/spatie/laravel-markdown)**:  

- Used to allow markdown in any long text input, such as threads, comments or descriptions.  
**[Bootstrap](https://github.com/twbs/bootstrap)**:  

- Ease the creation of a responsive web design and customization of a UI. Used in most of the application's frontend development.  

#### 8.2 User Stories


<figure align="center">
    <table>
        <thead>
            <tr>
                <th>US Identifier</th>
                <th>Name</th>
                <th>Module</th>
                <th>Priority</th>
                <th>Team Members</th>
                <th>State</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>US101</td>
                <td>See Home</td>
                <td>M01</td>
                <td>high</td>
                <td>João Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US102</td>
                <td>See About</td>
                <td>M02</td>
                <td>medium</td>
                <td>Beatriz Cruz</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US103</td>
                <td>Consult Services</td>
                <td>M02</td>
                <td>medium</td>
                <td>Beatriz Cruz</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US104</td>
                <td>Consult FAQ</td>
                <td>M02</td>
                <td>medium</td>
                <td>Beatriz Cruz</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US105</td>
                <td>Consult Contacts</td>
                <td>M02</td>
                <td>medium</td>
                <td>Beatriz Cruz</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US201</td>
                <td>Login</td>
                <td>M01</td>
                <td>high</td>
                <td>João Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US202</td>
                <td>Registration</td>
                <td>M01</td>
                <td>high</td>
                <td>João Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US301</td>
                <td>Logout</td>
                <td>M01</td>
                <td>high</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US302</td>
                <td>Create Project</td>
                <td>M03</td>
                <td>high</td>
                <td>Nuno Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US303</td>
                <td>View Projects</td>
                <td>M03</td>
                <td>high</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US304</td>
                <td>View Profile</td>
                <td>M01</td>
                <td>high</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US305</td>
                <td>Edit Profile</td>
                <td>M01</td>
                <td>high</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US306</td>
                <td>General Search</td>
                <td>M05</td>
                <td>medium</td>
                <td>Nuno Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US307</td>
                <td>Mark Projects as Favorites</td>
                <td>M03</td>
                <td>medium</td>
                <td>Nuno Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US308</td>
                <td>Delete Account</td>
                <td>M01</td>
                <td>medium</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US309</td>
                <td>Profile Picture</td>
                <td>M01</td>
                <td>medium</td>
                <td>Nuno Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US310</td>
                <td>File Report</td>
                <td>M02</td>
                <td>medium</td>
                <td>Beatriz Cruz</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US311</td>
                <td>Manage Project Invitation</td>
                <td>M03</td>
                <td>low</td>
                <td>Pedro Nunes</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US312</td>
                <td>Accept Email Invitation</td>
                <td>M03</td>
                <td>low</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US313</td>
                <td>View Personal Notifications</td>
                <td>M01</td>
                <td>low</td>
                <td>Pedro Nunes</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US401</td>
                <td>Create Task</td>
                <td>M03</td>
                <td>high</td>
                <td>Pedro Nunes</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US402</td>
                <td>View Task Details</td>
                <td>M03</td>
                <td>high</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US403</td>
                <td>Complete an Assigned Task</td>
                <td>M03</td>
                <td>high</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US404</td>
                <td>Search Tasks</td>
                <td>M05</td>
                <td>high</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US405</td>
                <td>Group Tasks</td>
                <td>M03</td>
                <td>high</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US406</td>
                <td>Add Tags to Tasks</td>
                <td>M03</td>
                <td>medium</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US407</td>
                <td>Manage Tasks</td>
                <td>M03</td>
                <td>medium</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US408</td>
                <td>Assign Users to Tasks</td>
                <td>M03</td>
                <td>medium</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US409</td>
                <td>Comment on Task</td>
                <td>M03</td>
                <td>medium</td>
                <td>Pedro Nunes</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US410</td>
                <td>Leave Project</td>
                <td>M03</td>
                <td>medium</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US411</td>
                <td>View Project Team</td>
                <td>M03</td>
                <td>medium</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US412</td>
                <td>View Team Members' Profiles</td>
                <td>M03</td>
                <td>medium</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US414</td>
                <td>Browse the Project Message Forum</td>
                <td>M04</td>
                <td>low</td>
                <td>Nuno Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US501</td>
                <td>Add User to Project</td>
                <td>M03</td>
                <td>high</td>
                <td>Pedro Nunes</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US502</td>
                <td>Assign New Coordinator</td>
                <td>M03</td>
                <td>medium</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US503</td>
                <td>Edit Project Details</td>
                <td>M03</td>
                <td>medium</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US504</td>
                <td>Remove Project Member</td>
                <td>M03</td>
                <td>medium</td>
                <td>Pedro Nunes</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US505</td>
                <td>Archive Project</td>
                <td>M03</td>
                <td>medium</td>
                <td>Nuno Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US506</td>
                <td>Delete Project</td>
                <td>M03</td>
                <td>medium</td>
                <td>Nuno Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US601</td>
                <td>Create Thread in Project Forum</td>
                <td>M04</td>
                <td>low</td>
                <td>Nuno Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US602</td>
                <td>Edit Thread in Project Forum</td>
                <td>M04</td>
                <td>low</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US603</td>
                <td>Delete Thread in Project Forum</td>
                <td>M04</td>
                <td>low</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US604</td>
                <td>Comment a Thread in Project Forum</td>
                <td>M04</td>
                <td>low</td>
                <td>Nuno Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US605</td>
                <td>Edit a Comment Thread in Project Forum</td>
                <td>M04</td>
                <td>low</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US606</td>
                <td>Delete a Comment Thread in Project Forum</td>
                <td>M04</td>
                <td>low</td>
                <td></td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US701</td>
                <td>Browse Projects</td>
                <td>M02</td>
                <td>high</td>
                <td>Nuno Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US702</td>
                <td>Delete Project</td>
                <td>M02</td>
                <td>high</td>
                <td>Nuno Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US703</td>
                <td>Administer User Accounts</td>
                <td>M02</td>
                <td>medium</td>
                <td>Pedro Nunes</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US704</td>
                <td>Block User</td>
                <td>M02</td>
                <td>medium</td>
                <td>Pedro Nunes</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US705</td>
                <td>Unblock User</td>
                <td>M02</td>
                <td>medium</td>
                <td>Pedro Nunes</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US706</td>
                <td>Delete User Accounts</td>
                <td>M02</td>
                <td>medium</td>
                <td>Nuno Pereira</td>
                <td>100%</td>
            </tr>
            <tr>
                <td>US707</td>
                <td>Check Reports</td>
                <td>M02</td>
                <td>medium</td>
                <td>Pedro Nunes</td>
                <td>100%</td>
            </tr>
        </tbody>
    </table>
    <figcaption>User Stories Implementation</figcaption>
</figure>


## A10: Presentation
 
> This artefact corresponds to the presentation of the product.

### 1. Product presentation

Atrellado is a product targeted at teams that want to manage collaborative projects effectively. It allows users to create projects, to which they can invite other users to work together. The key component of a project are its tasks, which are arranged in groups and can be assigned to multiple members of a project. A project can also have a set of customizable tags which can be used to categorize a task. In order to offer the necessary tools to centralize project management Atrellado provides functionalities to allow communication on the app. Firstly, every task can be commented by project members directly. Secondly, every project has a dedicated forum, which is structured to have multiple threads made by project members, each one functioning has a unique conversation.  

URL to the product: https://lbaw2265.lbaw.fe.up.pt  


### 2. Video presentation

> Screenshot of the video plus the link to the lbaw21gg.mp4 file  

> - Upload the lbaw21gg.mp4 file to the video uploads' [Google folder](https://drive.google.com/drive/folders/1-fPoSR3lXyPI38UgpWf6iQBe2Lk_ckoT?usp=sharing "Videos folder"). You need to use a Google U.Porto account to upload the video.   
> - The video must not exceed 2 minutes.
> - Include a link to the video on the Google Drive folder.


---


## Revision history

Changes made to the first submission:
N/A

***
GROUP2265, 03/01/2021

* Beatriz Maia da Silva Cruz, up201905517@edu.fe.up.pt  
* João António Semedo Pereira, up202007145@edu.fe.up.pt  
* Nuno Afonso Anjos Pereira, up202007865@edu.fe.up.pt   
* Pedro Miguel Magalhães Nunes, up202004714@edu.fe.up.pt (Editor)  