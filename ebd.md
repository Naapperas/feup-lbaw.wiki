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

> Additional business rules are represented as UML notes in the Class Diagram.

## A5: Relational Schema, validation and schema refinement

> This artifact contains the Relational Schema in order to represent the data to be introduced into the database and describe how the data is structured in tables.

### 1. Relational Schema

> The Relational Schema includes the relation schemas, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.  
> Relation schemas are specified in the compact notation:

| Relation reference | Relation Compact Notation                                                                                                                                                                                                                                                                                                                  |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R01                | user_profile             (<ins>id</ins>, name **NN**, email **NN UK**, password **NN**, blocked **NN DF** False, is_admin **NN DF** False)                                                                                                                                                                                                 |
| R02                | project                  (<ins>id</ins>, name **NN**, creation_date **NN DF** Today **CK** creation_date ≤ Today, last_modification_date **CK** last_modification_date ≤ Today, archived **NN DF** False, coordinator → user_profile)                                                                                                      |
| R03                | project_invitation       (<ins>id</ins>, creator → user_profile **NN**, project → project **NN**)                                                                                                                                                                                                                                          |
| R04                | project_timeline_action  (<ins>id</ins>, timestamp **NN DF** Today **CK** timestamp ≤ Today, description **NN**, project → project **NN**)                                                                                                                                                                                                 |
| R05                | task_group               (<ins>id</ins>, name **NN**, description, creation_date **NN DF** Today **CK** creation_date ≤ Today, position **NN**, project → project **NN**, (position, project) **UK**)                                                                                                                                      |
| R06                | task                     (<ins>id</ins>, name **NN**, description, creation_date **NN DF** Today **CK** creation_date ≤ Today, edit_date **CK** edit_date ≤ Today, state **NN CK** state **IN** task_state, creator → user_profile, position **NN**, group → task_group **NN**, (position, group) **UK**)                                  |
| R07                | task_comment             (<ins>id</ins>, content **NN**, creation_date **NN DF** Today **CK** creation_date ≤ Today, edit_date **CK** edit_date ≤ Today, author → user_profile, task → task **NN**)                                                                                                                                        |
| R08                | tag                      (<ins>id</ins>, title **NN**, description, color **NN**, project -> Project **NN**)                                                                                                                                                                                                                               |
| R09                | thread                   (<ins>id</ins>, title **NN**, content **NN**, creation_date **NN DF** Today **CK** creation_date ≤ Today, edit_date **CK** edit_date ≤ Today, author → user_profile, project → project **NN**)                                                                                                                    |
| R10                | thread_comment           (<ins>id</ins>, content **NN**, creation_date **NN DF** Today **CK** creation_date ≤ Today, edit_date **CK** edit_date ≤ Today, thread → thread **NN**, author → user_profile)                                                                                                                                    |
| R11                | notification             (<ins>id</ins>, type **IN** notification_type,creation_date **NN DF** Today **CK** creation_date ≤ Today, dismissed **NN DF** False, notified_user → user_profile **NN**, invitation → invitation, thread → thread, thread_comment → thread_comment, task → task, task_comment → task_comment, project → project) |
| R12                | report                   (<ins>id</ins>, creation_date **NN DF** Today **CK** creation_date ≤ Today, reason **NN**, project → project, user_profile → user_profile, creator → user_profile, **CK** project **NN XOR** user_profile **NN**)                                                                                                 |
| R13                | project_member           (<ins>user_profile</ins> → user_profile, <ins>project</ins> → project, is_favorite **NN DF** False)                                                                                                                                                                                                               |
| R14                | task_assignee            (<ins>user_profile</ins> → user_profile, <ins>task</ins> → task)                                                                                                                                                                                                                                                  |
| R15                | task_tag                 (<ins>task</ins> → task, <ins>tag</ins> → tag)                                                                                                                                                                                                                                                                    |

> Caption: UK = UNIQUE KEY, NN = NOT NULL, DF = DEFAULT, CK = CHECK  

#### 1.1 Generalization justification

- The only thing that distinguishes admins from regular users is that admins can only moderate the system: they cannot perform (modifying) actions that a normal member can. Given this, it is correct to have a separate attribute that tells if the user is an admin or not and any restrictions on the actions they can perform are enforced by the application;
- Reports can be made on projects **or** users, but not both at the same time. This way, we should have both be stored but check that only one of them is actually set. This form of generalization follows a "NULL Values" approach; 
- Notifications can reference multiple entities at the same time (for example, "\<user> has been assigned to \<task>"). Because of that we should be able to store as many references as needed, and differentiate notifications by their type. Any additional checks are made based on the notification type. This form of generalization follows a "NULL Values" approach;

### 2. Domains

| Domain Name       | Domain Specification                                                                                                                                             |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| today             | TIMESTAMP DEFAULT CURRENT_DATE                                                                                                                                   |
| task_state        | ENUM ('CREATED', 'MEMBER_ASSIGNED', 'COMPLETED')                                                                                                                 |
| notification_type | ENUM ('invitation_notification', 'thread_notification', 'thread_comment_notification', 'task_notification', 'task_comment_notification', 'project_notification') |

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

<table>
    <tr>
        <th><strong>TABLE R01</strong></th>
        <th>user_profile</th>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{id}, {email}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD0101</td>
        <td>{id} → {email, name, password, blocked, is_admin}</td>
    </tr>
    <tr>
        <td>FD0102</td>
        <td>{email} → {id, name, password, blocked, is_admin}</td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R02</strong></th>
        <th>project</th>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{id}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD0201</td>
        <td>{id} → {name, creation_date, last_modification_date, archived, coordinator}</td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R03</strong></th>
        <th>project_invitation</th>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{id}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD0301</td>
        <td>{id} → {creator, project}</td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R04</strong></td>
        <th>project_timeline_action</td>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{id}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD0401</td>
        <td>{id} → {timestamp, description, project}</td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R05</strong></th>
        <th>task_group</th>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{id}, {position, project}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD0501</td>
        <td>{id} → {name, description, creation_date, position, project}</td>
    </tr>
    <tr>
        <td>FD0502</td>
        <td>{position, project} → {id, name, description, creation_date}</td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R06</strong></th>
        <th>task</th>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{id}, {position, group}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD0601</td>
        <td>{id} → {name, description, creation_date, edit_date, state, creator, position, group}</td>
    </tr>
    <tr>
        <td>FD0602</td>
        <td>{position, group} → {id, name, description, creation_date, edit_date, state, creator}</td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R07</strong></th>
        <th>task_comment</th>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{id}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD0701</td>
        <td>{id} → {content, creation_date, edit_date, author, task}</td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R08</strong></td>
        <th>tag</td>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{id}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD0801</td>
        <td>{id} → {title, description, color, project}</td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R09</strong></th>
        <th>thread</th>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{id}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD0901</td>
        <td>{id} → {title, content, creation_date, edit_date, author, project}</td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R10</strong></th>
        <th>thread_comment</th>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{id}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD1001</td>
        <td>{id} → {content, creation_date, edit_date, thread, author}</td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R11</strong></th>
        <th>notification</th>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{id}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD1101</td>
        <td>{id} → {creation_date, dismissed, notified_user, invitation, thread, thread_comment, task, task_comment, project}</td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R12</strong></th>
        <th>report</th>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{id}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD1201</td>
        <td>{id} → {creation_date, reason, project, user_profile, creator}</td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R13</strong></th>
        <th>project_member</th>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{user_profile, project}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD1301</td>
        <td>{user_profile, project} → {is_favorite}</td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R14</strong></th>
        <th>task_assignee</th>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{user_profile, task}</td>
    </tr>
    <tr>
        <td><strong>Functional Dependencies:</strong></td>
        <td><em>none</em></td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>TABLE R15</strong></th>
        <th>task_tag</th>
    </tr>
    <tr>
        <td><strong>Keys</strong></td>
        <td>{task, tag}</td>
    </tr>
    <tr>
        <td><strong>Functional Dependencies:</strong></td>
        <td><em>none</em></td>
    </tr>
    <tr>
        <td><strong>NORMAL FORM</strong></td>
        <td>BCNF</td>
    </tr>
</table>

Because all relations are in the Boyce-Codd Normal Form (BCNF), the relational schema is also in the BCNF and, therefore, the schema does not need to be further normalized.

---

## A6: Indexes, triggers, transactions and database population

> This artifact contains the DDL- and DML-specific instructions in order to properly configure and populate the database.

### 1. Database Workload

> A study of the predicted system load (database load).
> Estimate of tuples at each relation.

| **Relation reference** | **Relation Name**       | **Order of magnitude** | **Estimated growth** |
| ---------------------- | ----------------------- | ---------------------- | -------------------- |
| R01                    | user_profile            | 10k                    | 10 / day             |
| R02                    | project                 | 1k                     | 10 / month           |
| R03                    | project_invitation      | 1k                     | 1 / day              |
| R04                    | project_timeline_action | 100k                   | 100 / day            |
| R05                    | task_group              | 10k                    | 10 / month           |
| R06                    | task                    | 100k                   | 10 / day             |
| R07                    | task_comment            | 100k                   | 10 / day             |
| R08                    | tag                     | 1k                     | 10 / month           |
| R09                    | thread                  | 1k                     | 10 / month           |
| R10                    | thread_comment          | 10k                    | 1 / day              |
| R11                    | notification            | 100k                   | 100 / day            |
| R12                    | report                  | 100                    | 1 / month            |
| R13                    | project_member          | 10k                    | 10 / day             |
| R14                    | task_assignee           | 100k                   | 10 / day             |
| R15                    | task_tag                | 100k                   | 10 / day             |

### 2. Proposed Indices

#### 2.1. Performance Indices

> Indices proposed to improve performance on certain queries.

<table>
    <tr>
        <th><strong>Index</strong></th>
        <th>IDX101</th>
    </tr>
    <tr>
        <td><strong>Relation</strong></td>
        <td>notification</td>
    </tr>
    <tr>
        <td><strong>Attribute</strong></td>
        <td>notified_user</td>
    </tr>
    <tr>
        <td><strong>Type</strong></td>
        <td>Hash</td>
    </tr>
    <tr>
        <td><strong>Cardinality</strong></td>
        <td>low</td>
    </tr>
    <tr>
        <td><strong>Clustering</strong></td>
        <td>None</td>
    </tr>
    <tr>
        <td><strong>Justification</strong></td>
        <td>This index is useful because the user will have access to all of their unseen notifications, which are connected to a specific user, so searches on that attribute will be frequent</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>CREATE INDEX notification_search_idx ON notification USING HASH (notified_user);</code></pre></td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>Index</strong></th>
        <th>IDX102</th>
    </tr>
    <tr>
        <td><strong>Relation</strong></td>
        <td>task_group</td>
    </tr>
    <tr>
        <td><strong>Attributes</strong></td>
        <td>project, position</td>
    </tr>
    <tr>
        <td><strong>Type</strong></td>
        <td>BTree</td>
    </tr>
    <tr>
        <td><strong>Cardinality</strong></td>
        <td>medium</td>
    </tr>
    <tr>
        <td><strong>Clustering</strong></td>
        <td>None</td>
    </tr>
    <tr>
        <td><strong>Justification</strong></td>
        <td>Since task groups are going to be queried frequently (when viewing a projects main page, for example), it makes sense to add an index to speed up that search. Besides that, this can benefit queries that make use of the <em>position</em> attribute.</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>CREATE INDEX task_group_project ON task_group (project, position);</code></pre></td>
    </tr>
</table>

<table>
    <tr>
        <th><strong>Index</strong></th>
        <th>IDX103</th>
    </tr>
    <tr>
        <td><strong>Relation</strong></td>
        <td>task</td>
    </tr>
    <tr>
        <td><strong>Attributes</strong></td>
        <td>task_group, position</td>
    </tr>
    <tr>
        <td><strong>Type</strong></td>
        <td>BTree</td>
    </tr>
    <tr>
        <td><strong>Cardinality</strong></td>
        <td>medium</td>
    </tr>
    <tr>
        <td><strong>Clustering</strong></td>
        <td>None</td>
    </tr>
    <tr>
        <td><strong>Justification</strong></td>
        <td>Since tasks are going to be queried frequently (when viewing a projects main page, for example), it makes sense to add an index to speed up that search. Besides that, this can benefit queries that make use of the <em>position</em> attribute.</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>CREATE INDEX task_task_group ON task (task_group, position);</code></pre></td>
    </tr>
</table>

#### 2.2. Full-text Search Indices

<table>
    <tr>
        <th><strong>Index</strong></th>
        <th>IDX201</th>
    </tr>
    <tr>
        <td><strong>Relation</strong></td>
        <td>task</td>
    </tr>
    <tr>
        <td><strong>Attributes</strong></td>
        <td>name (A), description (B), tags (C, not an attribute but will be indexed)</td>
    </tr>
    <tr>
        <td><strong>Type</strong></td>
        <td>GIN</td>
    </tr>
    <tr>
        <td><strong>Clustering</strong></td>
        <td>None</td>
    </tr>
    <tr>
        <td><strong>Justification</strong></td>
        <td>Since the main focus of the product is to provide a task management system for projects, it is important to provide a powerful mechanism to search for tasks, hence this index</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>-- introduce auxiliary field to support FTS
ALTER TABLE task ADD COLUMN fts_search TSVECTOR;
-- helper View to facilitate collecting tags and respective tasks
DROP VIEW IF EXISTS fts_task_tag;
CREATE VIEW fts_task_tag AS
    SELECT tsk_tg.task AS task_id, string_agg(tg.title, ' ') AS task_tag_names
    FROM task_tag tsk_tg
    JOIN tag tg ON tg.id = tsk_tg.tag
    GROUP BY tsk_tg.task;
-- automatically keep ts_vectors up to date so that FTS is up to date
CREATE OR REPLACE FUNCTION task_fts_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.fts_search = (
            setweight(to_tsvector('english', NEW.name), 'A') ||
            setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'B') ||
            setweight(to_tsvector('english', (
                SELECT task_tag_names FROM fts_task_tag WHERE task_id = NEW.id
            )), 'C')
        );
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.name <> OLD.name OR NEW.description <> OLD.description) THEN
            NEW.fts_search = (
                setweight(to_tsvector('english', NEW.name), 'A') ||
                setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'B') ||
                setweight(to_tsvector('english', (
                    SELECT task_tag_names FROM fts_task_tag WHERE task_id = NEW.id
                )), 'C')
            );  
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;
--
CREATE OR REPLACE FUNCTION task_tag_fts_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        CREATE TEMP TABLE curr_task AS
            SELECT * FROM task WHERE id = NEW.task ON COMMIT DROP;
        UPDATE task SET fts_search=(
            setweight(to_tsvector('english', (SELECT name FROM curr_task)), 'A') || 
            setweight(to_tsvector('english', COALESCE((SELECT description FROM curr_task), '')), 'B') ||
            setweight(to_tsvector('english', (
                SELECT task_tag_names FROM fts_task_tag WHERE task_id = (SELECT id FROM curr_task)
            )), 'C')
        ) WHERE id = (SELECT id FROM curr_task);
    END IF;
    IF TG_OP = 'DELETE' THEN
        CREATE TEMP TABLE curr_task AS
            SELECT * FROM task WHERE id = OLD.task ON COMMIT DROP;
        UPDATE task SET fts_search=(
            setweight(to_tsvector('english', (SELECT name FROM curr_task)), 'A') || 
            setweight(to_tsvector('english', COALESCE((SELECT description FROM curr_task), '')), 'B') ||
            setweight(to_tsvector('english', (
                SELECT task_tag_names FROM fts_task_tag WHERE task_id = (SELECT id FROM curr_task)
            )), 'C')
        ) WHERE id = (SELECT id FROM curr_task);  
    END IF;
    -- cleanup
    DROP TABLE IF EXISTS curr_task;
    RETURN NEW;
END $$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS task_search_update ON task;
CREATE TRIGGER task_search_update
    BEFORE INSERT OR UPDATE ON task
    FOR EACH ROW
    EXECUTE PROCEDURE task_fts_update();
--
DROP TRIGGER IF EXISTS task_tag_search_update ON task_tag;
CREATE TRIGGER task_tag_search_update
    AFTER INSERT OR DELETE ON task_tag
    FOR EACH ROW
    EXECUTE PROCEDURE task_tag_fts_update();
-- create index to make searches performant on the FTS auxiliary field
CREATE INDEX task_fts_idx ON task USING GIN (fts_search);
</code></pre></td>
    </tr>
</table>                                                                                                                                                                             |

<table>
    <tr>
        <th><strong>Index</strong></th>
        <th>IDX202</th>
    </tr>
    <tr>
        <td><strong>Relation</strong></td>
        <td>project</td>
    </tr>
    <tr>
        <td><strong>Attributes</strong></td>
        <td>name (A), coordinator (B, not an attribute but will be indexed)</td>
    </tr>
    <tr>
        <td><strong>Type</strong></td>
        <td>GIN</td>
    </tr>
    <tr>
        <td><strong>Clustering</strong></td>
        <td>None</td>
    </tr>
    <tr>
        <td><strong>Justification</strong></td>
        <td>Since the main focus of the product is to provide a task management system for projects, it is important to provide a powerful mechanism to search for projects, hence this index. Besides this there might be occasions when the user might want to search for the projects another user is coordinating</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>-- introduce auxiliary field to support FTS
ALTER TABLE project ADD COLUMN fts_search TSVECTOR;
-- automatically keep ts_vectors up to date so that FTS is up to date
CREATE FUNCTION project_fts_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.fts_search = (
            setweight(to_tsvector('english', NEW.name), 'A') || 
            setweight(to_tsvector('english', (SELECT name FROM user_profile WHERE id = NEW.coordinator)), 'B')
        );
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.name <> OLD.name OR NEW.coordinator <> OLD.coordinator) THEN
            NEW.fts_search = (
                setweight(to_tsvector('english', NEW.name), 'A') ||
                setweight(to_tsvector('english', (SELECT name FROM user_profile WHERE id = NEW.coordinator)), 'B')
            );  
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS project_search_update ON project;
CREATE TRIGGER project_search_update
    BEFORE INSERT OR UPDATE ON project
    FOR EACH ROW
    EXECUTE PROCEDURE project_fts_update();
-- create index to make searches performant on the FTS auxiliary field
CREATE INDEX project_fts_idx ON task USING GIN (fts_search);
</code></pre></td>
    </tr>
</table>

### 3. Triggers

<table>
    <tr>
        <th><strong>Trigger</strong></th>
        <th>TRIGGER01</th>
    </tr>
    <tr>
        <td><strong>Description</strong></td>
        <td>Adjusts the order of all task groups within a project when one of them is changed.</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>CREATE OR REPLACE FUNCTION reorder_task_groups() RETURNS TRIGGER AS
$BODY$
BEGIN
    UPDATE task_group
        SET position = position + SIGN(OLD.position - NEW.position)
        WHERE id <> OLD.id AND position BETWEEN SYMMETRIC OLD.position AND NEW.position;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS reorder_task_groups ON task_group;
CREATE TRIGGER reorder_task_groups
    BEFORE UPDATE OF position ON task_group
    FOR EACH ROW
    WHEN (pg_trigger_depth() = 0)
    EXECUTE FUNCTION reorder_task_groups();
</code></pre></td></tr>
</table>

<table>
    <tr>
        <th><strong>Trigger</strong></th>
        <th>TRIGGER02</th>
    </tr>
    <tr>
        <td><strong>Description</strong></td>
        <td>Adjusts the order of all tasks within a task group or across task groups when one of them is changed.</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>CREATE OR REPLACE FUNCTION reorder_tasks() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF OLD.task_group = NEW.task_group THEN
        UPDATE task
            SET position = position + SIGN(OLD.position - NEW.position)
            WHERE id <> OLD.id AND task_group = OLD.task_group
            AND position BETWEEN SYMMETRIC OLD.position AND NEW.position;
    ELSE
        UPDATE task
            SET position = position - 1
            WHERE id <> OLD.id AND task_group = OLD.task_group AND position > OLD.position;
        UPDATE task
            SET position = position + 1
            WHERE id <> OLD.id AND task_group = NEW.task_group AND position >= NEW.position;
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS reorder_tasks ON task;
CREATE TRIGGER reorder_tasks
    BEFORE UPDATE OF position, task_group ON task
    FOR EACH ROW
    WHEN (pg_trigger_depth() = 0)
    EXECUTE FUNCTION reorder_tasks();
</code></pre></td></tr>
</table>

<table>
    <tr>
        <th><strong>Trigger</strong></th>
        <th>TRIGGER03</th>
    </tr>
    <tr>
        <td><strong>Description</strong></td>
        <td>Raise an error if trying to add a tag to a task that is not of the same project</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>CREATE OR REPLACE FUNCTION invalid_task_tag() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF (
            SELECT p.id
            FROM tag
            JOIN project p ON tag.project = p.id
            WHERE tag.id = NEW.tag
        )
        <>
        (
            SELECT p.id
            FROM task
            JOIN task_group ON task.task_group = task_group.id
            JOIN project p ON task_group.project = p.id
            WHERE task.id = NEW.task
        ) THEN
        RAISE EXCEPTION 'Cannot apply tag to task of another project!';
    ELSE
        RETURN NEW;
    END IF;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS invalid_task_tag ON task_tag;
CREATE TRIGGER invalid_task_tag
    BEFORE INSERT ON task_tag
    FOR EACH ROW
    EXECUTE FUNCTION invalid_task_tag();
</code></pre></td></tr>
</table>

<table>
    <tr>
        <th><strong>Trigger</strong></th>
        <th>TRIGGER04</th>
    </tr>
    <tr>
        <td><strong>Description</strong></td>
        <td>Ensure that notifications reference only one entity</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>CREATE OR REPLACE FUNCTION validate_notification_type() RETURNS TRIGGER AS
$BODY$
BEGIN
    -- in the future we can support multiple entities referenced.
    IF (
        (NEW.invitation IS NOT NULL)::INTEGER + (NEW.thread IS NOT NULL)::INTEGER +
        (NEW.thread_comment IS NOT NULL)::INTEGER + (NEW.task IS NOT NULL)::INTEGER +
        (NEW.task_comment IS NOT NULL)::INTEGER + (NEW.project IS NOT NULL)::INTEGER = 1
    ) THEN
        RETURN NEW;
    ELSE
        RAISE EXCEPTION 'Invalid notification data for %!', NEW.type;
    END IF;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS validate_notification_type ON notification;
CREATE TRIGGER validate_notification_type
    BEFORE INSERT ON notification
    FOR EACH ROW
    EXECUTE FUNCTION validate_notification_type();
</code></pre></td></tr>
</table>

<table>
    <tr>
        <th><strong>Trigger</strong></th>
        <th>TRIGGER05</th>
    </tr>
    <tr>
        <td><strong>Description</strong></td>
        <td>Ensure that a task's assignee is a member of the task's project</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>CREATE OR REPLACE FUNCTION validate_assignee_project_member() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (
        SELECT * FROM project_member pm JOIN task t ON t.id = NEW.task JOIN task_group tg ON tg.id = t.task_group 
        WHERE pm.user_profile = NEW.user_profile AND tg.project = pm.project
    ) THEN
        RETURN NEW;
    ELSE
        RAISE EXCEPTION 'Task assignee must be a member of the task''s project!';
    END IF;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS validate_assignee_project_member ON notification;
CREATE TRIGGER validate_assignee_project_member
    BEFORE INSERT OR UPDATE ON task_assignee
    FOR EACH ROW
    EXECUTE FUNCTION validate_assignee_project_member();
</code></pre></td></tr>
</table>

<table>
    <tr>
        <th><strong>Trigger</strong></th>
        <th>TRIGGER06</th>
    </tr>
    <tr>
        <td><strong>Description</strong></td>
        <td>Ensure that a task comment's author is a member of the tasks project</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>CREATE OR REPLACE FUNCTION validate_task_comment_author_project_member() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (
        SELECT * FROM project_member pm JOIN task t ON t.id = NEW.task JOIN task_group tg ON tg.id = t.task_group
        WHERE pm.user_profile = NEW.author AND tg.project = pm.project
    ) THEN
        RETURN NEW;
    ELSE
        RAISE EXCEPTION 'Task comment author must be a member of the task''s project!';
    END IF;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS validate_task_comment_author_project_member ON notification;
CREATE TRIGGER validate_task_comment_author_project_member
    BEFORE INSERT ON task_comment
    FOR EACH ROW
    EXECUTE FUNCTION validate_task_comment_author_project_member();
</code></pre></td></tr>
</table>

<table>
    <tr>
        <th><strong>Trigger</strong></th>
        <th>TRIGGER07</th>
    </tr>
    <tr>
        <td><strong>Description</strong></td>
        <td>Ensure that a thread's author is a member of the thread's project</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>CREATE OR REPLACE FUNCTION validate_thread_author_project_member() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT * FROM project_member WHERE project = NEW.project AND user_profile = NEW.author) THEN
        RETURN NEW;
    ELSE
        RAISE EXCEPTION 'Thread author must be a member of the thread''s project!';
    END IF;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS validate_thread_author_project_member ON notification;
CREATE TRIGGER validate_thread_author_project_member
    BEFORE INSERT ON thread
    FOR EACH ROW
    EXECUTE FUNCTION validate_thread_author_project_member();
</code></pre></td></tr>
</table>

<table>
    <tr>
        <th><strong>Trigger</strong></th>
        <th>TRIGGER08</th>
    </tr>
    <tr>
        <td><strong>Description</strong></td>
        <td>Ensure that a thread comments's author is a member of the thread's project</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>CREATE OR REPLACE FUNCTION validate_thread_comment_author_project_member() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (
        SELECT * FROM project_member pm JOIN thread t ON NEW.thread = t.id
        WHERE t.project = pm.project AND pm.user_profile = NEW.author
    ) THEN
        RETURN NEW;
    ELSE
        RAISE EXCEPTION 'Thread comment author must be a member of the thread''s project!';
    END IF;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS validate_thread_comment_author_project_member ON notification;
CREATE TRIGGER validate_thread_comment_author_project_member
    BEFORE INSERT ON thread_comment
    FOR EACH ROW
    EXECUTE FUNCTION validate_thread_comment_author_project_member();
</code></pre></td></tr>
</table>

### 4. Transactions

<table>
    <tr>
        <th><strong>TRANS101</strong></th>
        <th>Create Project Template</th>
    </tr>
    <tr>
        <td><strong>Justification</strong></td>
        <td>This transaction is to be used when and if users want to setup a new project with some sane defaults already present.</td>
    </tr>
    <tr>
        <td><strong>Isolation level</strong></td>
        <td>Read Committed</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>BEGIN TRANSACTION;
--
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
--
INSERT INTO project (name, coordinator)
    VALUES ($project_name, $coordinator);
--
CREATE TEMP TABLE new_project AS SELECT currval(pg_get_serial_sequence('project','id')) AS id ON COMMIT DROP;
--
INSERT INTO task_group (name, position, project)
    VALUES ('Backlog', 1, (SELECT id FROM new_project)),
           ('In progress', 2, (SELECT id FROM new_project)),
           ('Done', 3, (SELECT id FROM new_project));
--
END TRANSACTION;
</code></pre></td></tr>
</table>

<table>
    <tr>
        <th><strong>TRANS102</strong></th>
        <th>Get Task Comments</th>
    </tr>
    <tr>
        <td><strong>Justification</strong></td>
        <td>During the transaction execution, new records could be added to both tables, which could result in wrong results if these operations where to be executed normally (i.e., outside a transaction).
    </tr>
    <tr>
        <td><strong>Isolation level</strong></td>
        <td>Serializable Read Only</td>
    </tr>
    <tr>
        <td colspan="2"><strong>SQL Code</strong></td>
    </tr>
    <tr>
        <td colspan="2"><pre lang="sql"><code>BEGIN TRANSACTION; 
--
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;
--
SELECT COUNT(*) FROM task, task_comment WHERE task.id == task_comment.task AND task.id == $task;
--
SELECT (task_comment.content, task_comment.creation_date, task_comment.edit_date, task_comment.author) FROM task, task_comment WHERE task.id == task_comment.task AND task.id == $task ORDER BY task_comment.creation_date;
--
END TRANSACTION;
</code></pre></td></tr>
</table>

## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
>
> The database creation script and the population script should be presented as separate elements.
> The creation script includes the code necessary to build (and rebuild) the database.
> The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.

### A.1. Database schema

```sql
------------------------------------------------------------
-- Drop old schema
------------------------------------------------------------

DROP TABLE IF EXISTS
    user_profile,
    project,
    project_invitation,
    project_timeline_action,
    task_group,
    task,
    task_comment,
    tag,
    thread,
    thread_comment,
    notification,
    report,
    project_member,
    task_assignee,
    task_tag
CASCADE;

DROP TYPE IF EXISTS TODAY, TASK_STATE, COLOR, NOTIFICATION_TYPE CASCADE;

------------------------------------------------------------
-- Types
------------------------------------------------------------

CREATE DOMAIN TODAY AS TIMESTAMP DEFAULT CURRENT_TIMESTAMP CHECK (VALUE <= CURRENT_TIMESTAMP);

CREATE TYPE TASK_STATE AS ENUM ('created', 'member_assigned', 'completed');
CREATE TYPE NOTIFICATION_TYPE AS ENUM (
    'invitation_notification',
    'thread_notification',
    'thread_comment_notification',
    'task_notification',
    'task_comment_notification',
    'project_notification'
);

CREATE DOMAIN COLOR AS INTEGER;

------------------------------------------------------------
-- Tables
------------------------------------------------------------

CREATE TABLE user_profile (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    password TEXT NOT NULL,
    blocked BOOLEAN NOT NULL DEFAULT false,
    is_admin BOOLEAN NOT NULL DEFAULT false
);

CREATE TABLE project (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    creation_date TODAY NOT NULL,
    last_modification_date TIMESTAMP,
    archived BOOLEAN NOT NULL DEFAULT false,
    coordinator INTEGER NOT NULL,
    FOREIGN KEY (coordinator) REFERENCES user_profile ON DELETE RESTRICT
);

CREATE TABLE task_group (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    creation_date TODAY NOT NULL,
    position INTEGER NOT NULL,
    project INTEGER NOT NULL,
    FOREIGN KEY (project) REFERENCES project ON DELETE CASCADE,
    UNIQUE (position, project) DEFERRABLE INITIALLY DEFERRED
);

CREATE TABLE project_invitation (
    id SERIAL PRIMARY KEY,
    expiration_date TIMESTAMP NOT NULL,
    creator INTEGER NOT NULL,
    project INTEGER NOT NULL,
    FOREIGN KEY (creator) REFERENCES user_profile ON DELETE CASCADE,
    FOREIGN KEY (project) REFERENCES project ON DELETE CASCADE
);

CREATE TABLE project_timeline_action (
    id SERIAL PRIMARY KEY,
    timestamp TODAY NOT NULL,
    description TEXT NOT NULL,
    project INTEGER NOT NULL,
    FOREIGN KEY (project) REFERENCES project ON DELETE CASCADE
);

CREATE TABLE task (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    creation_date TODAY NOT NULL,
    edit_date TIMESTAMP CHECK (edit_date <= CURRENT_TIMESTAMP),
    state TASK_STATE NOT NULL DEFAULT 'created',
    creator INTEGER,
    position INTEGER NOT NULL,
    task_group INTEGER NOT NULL,
    FOREIGN KEY (creator) REFERENCES user_profile ON DELETE SET NULL,
    FOREIGN KEY (task_group) REFERENCES task_group ON DELETE CASCADE,
    UNIQUE (position, task_group) DEFERRABLE INITIALLY DEFERRED
);

CREATE TABLE task_comment (
    id SERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    creation_date TODAY NOT NULL,
    edit_date TIMESTAMP CHECK (edit_date <= CURRENT_TIMESTAMP),
    author INTEGER,
    task INTEGER NOT NULL,
    FOREIGN KEY (author) REFERENCES user_profile ON DELETE SET NULL,
    FOREIGN KEY (task) REFERENCES task ON DELETE CASCADE
);

CREATE TABLE tag (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    description TEXT,
    color COLOR NOT NULL,
    project INTEGER NOT NULL,
    FOREIGN KEY (project) REFERENCES project ON DELETE CASCADE
);

CREATE TABLE thread (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    creation_date TODAY NOT NULL,
    edit_date TIMESTAMP CHECK (edit_date <= CURRENT_TIMESTAMP),
    author INTEGER,
    project INTEGER NOT NULL,
    FOREIGN KEY (author) REFERENCES user_profile ON DELETE SET NULL,
    FOREIGN KEY (project) REFERENCES project ON DELETE CASCADE
);

CREATE TABLE thread_comment (
    id SERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    creation_date TODAY NOT NULL,
    edit_date TIMESTAMP CHECK (edit_date <= CURRENT_TIMESTAMP),
    thread INTEGER NOT NULL,
    author INTEGER,
    FOREIGN KEY (thread) REFERENCES thread ON DELETE CASCADE,
    FOREIGN KEY (author) REFERENCES user_profile ON DELETE SET NULL
);

CREATE TABLE notification (
    id SERIAL PRIMARY KEY,
    type NOTIFICATION_TYPE NOT NULL,
    creation_date TODAY NOT NULL,
    dismissed BOOLEAN NOT NULL DEFAULT FALSE,
    notified_user INTEGER NOT NULL,
    invitation INTEGER,
    thread INTEGER,
    thread_comment INTEGER,
    task INTEGER,
    task_comment INTEGER,
    project INTEGER,
    FOREIGN KEY (notified_user) REFERENCES user_profile ON DELETE CASCADE,
    FOREIGN KEY (invitation) REFERENCES project_invitation ON DELETE CASCADE,
    FOREIGN KEY (thread) REFERENCES thread ON DELETE CASCADE,
    FOREIGN KEY (thread_comment) REFERENCES thread_comment ON DELETE CASCADE,
    FOREIGN KEY (task) REFERENCES task ON DELETE CASCADE,
    FOREIGN KEY (task_comment) REFERENCES task_comment ON DELETE CASCADE,
    FOREIGN KEY (project) REFERENCES project ON DELETE CASCADE,
    CHECK (
        (invitation IS NOT NULL)::INTEGER + (thread IS NOT NULL)::INTEGER +
        (thread_comment IS NOT NULL)::INTEGER + (task IS NOT NULL)::INTEGER +
        (task_comment IS NOT NULL)::INTEGER + (project IS NOT NULL)::INTEGER = 1
    )
);

CREATE TABLE report (
    id SERIAL PRIMARY KEY,
    creation_date TODAY NOT NULL,
    reason TEXT NOT NULL,
    project INTEGER,
    user_profile INTEGER,
    creator INTEGER,
    FOREIGN KEY (project) REFERENCES project ON DELETE CASCADE,
    FOREIGN KEY (user_profile) REFERENCES user_profile ON DELETE CASCADE,
    FOREIGN KEY (creator) REFERENCES user_profile ON DELETE SET NULL,
    CHECK ((project IS NULL)::INTEGER + (user_profile IS NULL)::INTEGER = 1)
);

CREATE TABLE project_member (
    user_profile INTEGER,
    project INTEGER,
    is_favorite BOOLEAN NOT NULL DEFAULT false,
    PRIMARY KEY (user_profile, project),
    FOREIGN KEY (user_profile) REFERENCES user_profile ON DELETE CASCADE,
    FOREIGN KEY (project) REFERENCES project ON DELETE CASCADE
);

CREATE TABLE task_assignee (
    user_profile INTEGER,
    task INTEGER,
    PRIMARY KEY (user_profile, task),
    FOREIGN KEY (user_profile) REFERENCES user_profile ON DELETE CASCADE,
    FOREIGN KEY (task) REFERENCES task ON DELETE CASCADE
);

CREATE TABLE task_tag (
    task INTEGER,
    tag INTEGER,
    PRIMARY KEY (task, tag),
    FOREIGN KEY (task) REFERENCES task ON DELETE CASCADE,
    FOREIGN KEY (tag) REFERENCES tag ON DELETE CASCADE
);

------------------------------------------------------------
-- Indices
------------------------------------------------------------

-- IDX101
CREATE INDEX notification_search_idx ON notification USING HASH (notified_user);

-- IDX102
CREATE INDEX task_group_project ON task_group (project, position);

-- IDX103
CREATE INDEX task_task_group ON task (task_group, position);

-- IDX201
-- introduce auxiliary field to support FTS
ALTER TABLE task ADD COLUMN fts_search TSVECTOR;
-- helper View to facilitate collecting tags and respective tasks
DROP VIEW IF EXISTS fts_task_tag;
CREATE VIEW fts_task_tag AS
    SELECT tsk_tg.task AS task_id, string_agg(tg.title, ' ') AS task_tag_names
    FROM task_tag tsk_tg
    JOIN tag tg ON tg.id = tsk_tg.tag
    GROUP BY tsk_tg.task;
-- automatically keep ts_vectors up to date so that FTS is up to date
CREATE OR REPLACE FUNCTION task_fts_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.fts_search = (
            setweight(to_tsvector('english', NEW.name), 'A') ||
            setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'B') ||
            setweight(to_tsvector('english', (SELECT task_tag_names FROM fts_task_tag WHERE task_id = NEW.id)), 'C')
        );
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.name <> OLD.name OR NEW.description <> OLD.description) THEN
            NEW.fts_search = (
                setweight(to_tsvector('english', NEW.name), 'A') ||
                setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'B') ||
                setweight(to_tsvector('english', (SELECT task_tag_names FROM fts_task_tag WHERE task_id = NEW.id)), 'C')
            );  
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;
--
CREATE OR REPLACE FUNCTION task_tag_fts_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        CREATE TEMP TABLE curr_task AS
            SELECT * FROM task WHERE id = NEW.task ON COMMIT DROP;
        UPDATE task SET fts_search=(
            setweight(to_tsvector('english', (SELECT name FROM curr_task)), 'A') || 
            setweight(to_tsvector('english', COALESCE((SELECT description FROM curr_task), '')), 'B') ||
            setweight(to_tsvector('english', (
                SELECT task_tag_names FROM fts_task_tag WHERE task_id = (SELECT id FROM curr_task)
            )), 'C')
        ) WHERE id = (SELECT id FROM curr_task);
    END IF;
    IF TG_OP = 'DELETE' THEN
        CREATE TEMP TABLE curr_task AS
            SELECT * FROM task WHERE id = OLD.task ON COMMIT DROP;
        UPDATE task SET fts_search=(
            setweight(to_tsvector('english', (SELECT name FROM curr_task)), 'A') || 
            setweight(to_tsvector('english', COALESCE((SELECT description FROM curr_task), '')), 'B') ||
            setweight(to_tsvector('english', (
                SELECT task_tag_names FROM fts_task_tag WHERE task_id = (SELECT id FROM curr_task)
            )), 'C')
        ) WHERE id = (SELECT id FROM curr_task);  
    END IF;
    -- cleanup
    DROP TABLE IF EXISTS curr_task;
    RETURN NEW;
END $$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS task_search_update ON task;
CREATE TRIGGER task_search_update
    BEFORE INSERT OR UPDATE of name, description ON task
    FOR EACH ROW
    EXECUTE PROCEDURE task_fts_update();
--
DROP TRIGGER IF EXISTS task_tag_search_update ON task_tag;
CREATE TRIGGER task_tag_search_update
    AFTER INSERT OR DELETE ON task_tag
    FOR EACH ROW
    EXECUTE PROCEDURE task_tag_fts_update();
-- create index to make searches performant on the FTS auxiliary field
CREATE INDEX task_fts_idx ON task USING GIN (fts_search);

-- IDX202
-- introduce auxiliary field to support FTS
ALTER TABLE project ADD COLUMN fts_search TSVECTOR;
-- automatically keep ts_vectors up to date so that FTS is up to date
CREATE OR REPLACE FUNCTION project_fts_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.fts_search = (
            setweight(to_tsvector('english', NEW.name), 'A') || 
            setweight(to_tsvector('english', (
                SELECT name FROM user_profile WHERE id = NEW.coordinator
            )), 'B')
        );
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.name <> OLD.name OR NEW.coordinator <> OLD.coordinator) THEN
            NEW.fts_search = (
                setweight(to_tsvector('english', NEW.name), 'A') ||
                setweight(to_tsvector('english', (
                    SELECT name FROM user_profile WHERE id = NEW.coordinator
                )), 'B')
            );  
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS project_search_update ON project;
CREATE TRIGGER project_search_update
    BEFORE INSERT OR UPDATE ON project
    FOR EACH ROW
    EXECUTE PROCEDURE project_fts_update();
-- create index to make searches performant on the FTS auxiliary field
CREATE INDEX project_fts_idx ON task USING GIN (fts_search);

------------------------------------------------------------
-- Triggers
------------------------------------------------------------

-- TRIGGER01
CREATE OR REPLACE FUNCTION reorder_task_groups() RETURNS TRIGGER AS
$BODY$
BEGIN
    UPDATE task_group
        SET position = position + SIGN(OLD.position - NEW.position)
        WHERE id <> OLD.id AND position BETWEEN SYMMETRIC OLD.position AND NEW.position;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS reorder_task_groups ON task_group;
CREATE TRIGGER reorder_task_groups
    BEFORE UPDATE OF position ON task_group
    FOR EACH ROW
    WHEN (pg_trigger_depth() = 0)
    EXECUTE FUNCTION reorder_task_groups();

-- TRIGGER02
CREATE OR REPLACE FUNCTION reorder_tasks() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF OLD.task_group = NEW.task_group THEN
        UPDATE task
            SET position = position + SIGN(OLD.position - NEW.position)
            WHERE id <> OLD.id AND task_group = OLD.task_group
            AND position BETWEEN SYMMETRIC OLD.position AND NEW.position;
    ELSE
        UPDATE task
            SET position = position - 1
            WHERE id <> OLD.id AND task_group = OLD.task_group AND position > OLD.position;
        UPDATE task
            SET position = position + 1
            WHERE id <> OLD.id AND task_group = NEW.task_group AND position >= NEW.position;
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS reorder_tasks ON task;
CREATE TRIGGER reorder_tasks
    BEFORE UPDATE OF position, task_group ON task
    FOR EACH ROW
    WHEN (pg_trigger_depth() = 0)
    EXECUTE FUNCTION reorder_tasks();

-- TRIGGER03
CREATE OR REPLACE FUNCTION invalid_task_tag() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF (
            SELECT p.id
            FROM tag
            JOIN project p ON tag.project = p.id
            WHERE tag.id = NEW.tag
        )
        <>
        (
            SELECT p.id
            FROM task
            JOIN task_group ON task.task_group = task_group.id
            JOIN project p ON task_group.project = p.id
            WHERE task.id = NEW.task
        ) THEN
        RAISE EXCEPTION 'Cannot apply tag to task of another project!';
    ELSE
        RETURN NEW;
    END IF;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS invalid_task_tag ON task_tag;
CREATE TRIGGER invalid_task_tag
    BEFORE INSERT ON task_tag
    FOR EACH ROW
    EXECUTE FUNCTION invalid_task_tag();

-- TRIGGER04
CREATE OR REPLACE FUNCTION validate_notification_type() RETURNS TRIGGER AS
$BODY$
BEGIN
    -- in the future we can support multiple entities referenced.
    IF ((NEW.invitation IS NOT NULL)::INTEGER + (NEW.thread IS NOT NULL)::INTEGER + (NEW.thread_comment IS NOT NULL)::INTEGER + (NEW.task IS NOT NULL)::INTEGER + (NEW.task_comment IS NOT NULL)::INTEGER + (NEW.project IS NOT NULL)::INTEGER = 1) THEN
        RETURN NEW;
    ELSE
        RAISE EXCEPTION 'Invalid notification data for %!', NEW.type;
    END IF;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS validate_notification_type ON notification;
CREATE TRIGGER validate_notification_type
    BEFORE INSERT ON notification
    FOR EACH ROW
    EXECUTE FUNCTION validate_notification_type();

-- TRIGGER05
CREATE OR REPLACE FUNCTION validate_assignee_project_member() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT * FROM project_member pm JOIN task t ON t.id = NEW.task JOIN task_group tg ON tg.id = t.task_group WHERE pm.user_profile = NEW.user_profile AND tg.project = pm.project) THEN
        RETURN NEW;
    ELSE
        RAISE EXCEPTION 'Task assignee must be a member of the task''s project!';
    END IF;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS validate_assignee_project_member ON notification;
CREATE TRIGGER validate_assignee_project_member
    BEFORE INSERT OR UPDATE ON task_assignee
    FOR EACH ROW
    EXECUTE FUNCTION validate_assignee_project_member();

-- TRIGGER06
CREATE OR REPLACE FUNCTION validate_task_comment_author_project_member() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT * FROM project_member pm JOIN task t ON t.id = NEW.task JOIN task_group tg ON tg.id = t.task_group WHERE pm.user_profile = NEW.author AND tg.project = pm.project) THEN
        RETURN NEW;
    ELSE
        RAISE EXCEPTION 'Task comment author must be a member of the task''s project!';
    END IF;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS validate_task_comment_author_project_member ON notification;
CREATE TRIGGER validate_task_comment_author_project_member
    BEFORE INSERT ON task_comment
    FOR EACH ROW
    EXECUTE FUNCTION validate_task_comment_author_project_member();

-- TRIGGER07
CREATE OR REPLACE FUNCTION validate_thread_author_project_member() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT * FROM project_member WHERE project = NEW.project AND user_profile = NEW.author) THEN
        RETURN NEW;
    ELSE
        RAISE EXCEPTION 'Thread author must be a member of the thread''s project!';
    END IF;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS validate_thread_author_project_member ON notification;
CREATE TRIGGER validate_thread_author_project_member
    BEFORE INSERT ON thread
    FOR EACH ROW
    EXECUTE FUNCTION validate_thread_author_project_member();

-- TRIGGER08
CREATE OR REPLACE FUNCTION validate_thread_comment_author_project_member() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT * FROM project_member pm JOIN thread t ON NEW.thread = t.id WHERE t.project = pm.project AND pm.user_profile = NEW.author) THEN
        RETURN NEW;
    ELSE
        RAISE EXCEPTION 'Thread author must be a member of the thread''s project!';
    END IF;
END
$BODY$
LANGUAGE plpgsql;
--
DROP TRIGGER IF EXISTS validate_thread_comment_author_project_member ON notification;
CREATE TRIGGER validate_thread_comment_author_project_member
    BEFORE INSERT ON thread_comment
    FOR EACH ROW
    EXECUTE FUNCTION validate_thread_comment_author_project_member();
```

### A.2. Database population

```sql
INSERT INTO
    user_profile(id, name, email, password, blocked, is_admin)
VALUES
    (
        1,
        'Gleda Goodram',
        'ggoodram0@booking.com',
        'vvAKpaezQOO',
        true,
        true
    ),
    (
        2,
        'Gareth Edinburough',
        'gedinburough1@gnu.org',
        'd0U1Xs',
        true,
        true
    ),
    (
        3,
        'Brita Behrend',
        'bbehrend2@google.co.jp',
        'AT2Kwhvo4WNb',
        true,
        false
    ),
    (
        4,
        'Dev Camin',
        'dcamin3@gmpg.org',
        'vfW1BNW12T',
        true,
        false
    ),
    (
        5,
        'Syd McCerery',
        'smccerery4@nymag.com',
        'reEn1CiKgadp',
        true,
        true
    ),
    (
        6,
        'Edee Spillane',
        'espillane5@google.de',
        'Xg6elqWh2usd',
        true,
        true
    ),
    (
        7,
        'Emmi Pestor',
        'epestor6@google.co.uk',
        'sn6pA7E',
        false,
        false
    ),
    (
        8,
        'Hillard Britton',
        'hbritton7@woothemes.com',
        '9o1pW1hlQk13',
        true,
        true
    ),
    (
        9,
        'Katuscha Scarrisbrick',
        'kscarrisbrick8@ox.ac.uk',
        'yo2iNxDv',
        false,
        false
    ),
    (
        10,
        'Romain Kernell',
        'rkernell9@tripadvisor.com',
        'IfEHbvYoa',
        true,
        true
    );
```

## Revision history

N/A

***
GROUP2265, 31/10/2021
 
* Beatriz Maia da Silva Cruz, up201905517@edu.fe.up.pt
* João António Semedo Pereira, up202007145@edu.fe.up.pt
* Nuno Afonso Anjos Pereira, up202007865@edu.fe.up.pt (Editor)
* Pedro Miguel Magalhães Nunes, up202004714@edu.fe.up.pt
