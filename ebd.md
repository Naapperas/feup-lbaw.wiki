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

| Relation reference | Relation Compact Notation                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R01                | user                     (<ins>id</ins>, name **NN**, email **NN UK**, password **NN**, blocked **NN DF** False, is_admin **NN DF** False)                                                                                                                                                                                                                                                    |
| R02                | project                  (<ins>id</ins>, name **NN**, creation_date **NN DF** Today **CK** creation_date ≤ Today, last_modification_date **CK** last_modification_date ≤ Today, archived **NN DF** False, coordinator → user **NN**)                                                                                                                                                          |
| R03                | project_invitation       (<ins>id</ins>, creator → user **NN**, project → project **NN**)                                                                                                                                                                                                                                                                                                     |
| R04                | project_timeline_action  (<ins>id</ins>, timestamp **NN DF** Today **CK** timestamp ≤ Today, description **NN**, project → project **NN**)                                                                                                                                                                                                                                                    |
| R05                | task_group               (<ins>id</ins>, name **NN**, description, creation_date **NN DF** Today **CK** creation_date ≤ Today, position **NN**, project → project **NN**, (position, project) **UK**)                                                                                                                                                                                         |
| R06                | task                     (<ins>id</ins>, name **NN**, description, creation_date **NN DF** Today **CK** creation_date ≤ Today, edit_date **CK** edit_date ≤ Today, state **NN CK** state **IN** task_state, creator → user **NN**, position **NN**, group → task_group **NN**, (position, group) **UK**)                                                                                      |
| R07                | task_comment             (<ins>id</ins>, content **NN**, creation_date **NN DF** Today **CK** creation_date ≤ Today, edit_date **CK** edit_date ≤ Today, author → user **NN**, task → task **NN**)                                                                                                                                                                                            |
| R08                | tag                      (<ins>id</ins>, title **NN**, description, color **NN**, project -> Project **NN**)                                                                                                                                                                                                                                                                                  |
| R09                | thread                   (<ins>id</ins>, title **NN**, content **NN**, creation_date **NN DF** Today **CK** creation_date ≤ Today, edit_date **CK** edit_date ≤ Today, author → user **NN**, project → project **NN**)                                                                                                                                                                        |
| R10                | thread_comment           (<ins>id</ins>, content **NN**, creation_date **NN DF** Today **CK** creation_date ≤ Today, edit_date **CK** edit_date ≤ Today, thread → thread **NN**, author → user **NN**)                                                                                                                                                                                        |
| R11                | notification             (<ins>id</ins>, creation_date **NN DF** Today **CK** creation_date ≤ Today, dismissed **NN DF** False, notified_user → user **NN**, invitation → project_invitation, thread → thread, thread_comment → thread_comment, task → task, task_comment → task_comment, project → project, **CK** invitation + thread + thread_comment + task + task_comment + project = 1) |
| R12                | report                   (<ins>id</ins>, creation_date **NN DF** Today **CK** creation_date ≤ Today, reason **NN**, project → project, user → user, creator → user **NN**, **CK** project **NN XOR** user **NN**)                                                                                                                                                                             |
| R13                | project_member           (<ins>user</ins> → user, <ins>project</ins> → project, is_favorite **NN DF** False)                                                                                                                                                                                                                                                                                  |
| R14                | task_assignee            (<ins>user</ins> → user, <ins>task</ins> → task)                                                                                                                                                                                                                                                                                                                     |
| R15                | task_tag                 (<ins>task</ins> → task, <ins>tag</ins> → tag)                                                                                                                                                                                                                                                                                                                       |

> Caption: UK = UNIQUE KEY, NN = NOT NULL, DF = DEFAULT, CK = CHECK  

### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:  

| Domain Name | Domain Specification                             |
| ----------- | ------------------------------------------------ |
| today       | TIMESTAMP DEFAULT CURRENT_DATE                   |
| task_state  | ENUM ('CREATED', 'MEMBER_ASSIGNED', 'COMPLETED') |

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

<table>
    <tr>
        <th><strong>TABLE R01</strong></th>
        <th>user</th>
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
        <td>{id} → {creation_date, reason, project, user, creator}</td>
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
        <td>{user, project}</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies:</strong></td>
    </tr>
    <tr>
        <td>FD1301</td>
        <td>{user, project} → {is_favorite}</td>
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
        <td>{user, task}</td>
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
| R09                    | thread                  | 1k                     | 10 / month           |
| R10                    | thread_comment          | 10k                    | 1 / day              |
| R11                    | notification            | 100k                   | 100 / day            |
| R12                    | report                  | 100                    | 1 / month            |
| R13                    | project_member          | 10k                    | 10 / day             |
| R14                    | task_assignee           | 100k                   | 10 / day             |
| R15                    | task_tag                | 100k                   | 10 / day             |

### 2. Proposed Indices

#### 2.1. Performance Indices

> Indices proposed to improve performance of the identified queries.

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
        <td><strong>Attribute</strong></td>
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
            SELECT * FROM task WHERE id = NEW.task;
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
            SELECT * FROM task WHERE id = OLD.task;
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
        <td><strong>Attribute</strong></td>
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

> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  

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

DROP TYPE IF EXISTS TODAY, TASK_STATE, COLOR CASCADE;

------------------------------------------------------------
-- Types
------------------------------------------------------------

CREATE DOMAIN TODAY AS TIMESTAMP DEFAULT CURRENT_TIMESTAMP CHECK (VALUE <= CURRENT_TIMESTAMP);

CREATE TYPE TASK_STATE AS ENUM ('created', 'member_assigned', 'completed');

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
    FOREIGN KEY (coordinator) REFERENCES user_profile
);

CREATE TABLE task_group (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    creation_date TODAY NOT NULL,
    position INTEGER NOT NULL,
    project INTEGER NOT NULL,
    FOREIGN KEY (project) REFERENCES project,
    UNIQUE (position, project) DEFERRABLE INITIALLY DEFERRED
);

CREATE TABLE project_invitation (
    id SERIAL PRIMARY KEY,
    expiration_date TIMESTAMP NOT NULL,
    creator INTEGER NOT NULL,
    project INTEGER NOT NULL,
    FOREIGN KEY (creator) REFERENCES user_profile,
    FOREIGN KEY (project) REFERENCES project
);

CREATE TABLE project_timeline_action (
    id SERIAL PRIMARY KEY,
    timestamp TODAY NOT NULL,
    description TEXT NOT NULL,
    project INTEGER NOT NULL,
    FOREIGN KEY (project) REFERENCES project
);

CREATE TABLE task (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    creation_date TODAY NOT NULL,
    edit_date TIMESTAMP CHECK (edit_date <= CURRENT_TIMESTAMP),
    state TASK_STATE NOT NULL DEFAULT 'created',
    creator INTEGER NOT NULL,
    position INTEGER NOT NULL,
    task_group INTEGER NOT NULL,
    FOREIGN KEY (creator) REFERENCES user_profile,
    FOREIGN KEY (task_group) REFERENCES task_group,
    UNIQUE (position, task_group) DEFERRABLE INITIALLY DEFERRED
);

CREATE TABLE task_comment (
    id SERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    creation_date TODAY NOT NULL,
    edit_date TIMESTAMP CHECK (edit_date <= CURRENT_TIMESTAMP),
    author INTEGER NOT NULL,
    task INTEGER NOT NULL,
    FOREIGN KEY (author) REFERENCES user_profile,
    FOREIGN KEY (task) REFERENCES task
);

CREATE TABLE tag (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    description TEXT,
    color COLOR NOT NULL,
    project INTEGER NOT NULL,
    FOREIGN KEY (project) REFERENCES project
);

CREATE TABLE thread (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    creation_date TODAY NOT NULL,
    edit_date TIMESTAMP CHECK (edit_date <= CURRENT_TIMESTAMP),
    author INTEGER NOT NULL,
    project INTEGER NOT NULL,
    FOREIGN KEY (author) REFERENCES user_profile,
    FOREIGN KEY (project) REFERENCES project
);

CREATE TABLE thread_comment (
    id SERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    creation_date TODAY NOT NULL,
    edit_date TIMESTAMP CHECK (edit_date <= CURRENT_TIMESTAMP),
    thread INTEGER NOT NULL,
    author INTEGER NOT NULL,
    FOREIGN KEY (thread) REFERENCES thread,
    FOREIGN KEY (author) REFERENCES user_profile
);

CREATE TABLE notification (
    id SERIAL PRIMARY KEY,
    creation_date TODAY NOT NULL,
    dismissed BOOLEAN NOT NULL DEFAULT FALSE,
    notified_user INTEGER NOT NULL,
    invitation INTEGER,
    thread INTEGER,
    thread_comment INTEGER,
    task INTEGER,
    task_comment INTEGER,
    project INTEGER,
    FOREIGN KEY (notified_user) REFERENCES user_profile,
    FOREIGN KEY (invitation) REFERENCES project_invitation,
    FOREIGN KEY (thread) REFERENCES thread,
    FOREIGN KEY (thread_comment) REFERENCES thread_comment,
    FOREIGN KEY (task) REFERENCES task,
    FOREIGN KEY (task_comment) REFERENCES task_comment,
    FOREIGN KEY (project) REFERENCES project,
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
    creator INTEGER NOT NULL,
    FOREIGN KEY (project) REFERENCES project,
    FOREIGN KEY (user_profile) REFERENCES user_profile,
    FOREIGN KEY (creator) REFERENCES user_profile
);

CREATE TABLE project_member (
    user_profile INTEGER,
    project INTEGER,
    is_favorite BOOLEAN NOT NULL DEFAULT false,
    PRIMARY KEY (user_profile, project),
    FOREIGN KEY (user_profile) REFERENCES user_profile,
    FOREIGN KEY (project) REFERENCES project
);

CREATE TABLE task_assignee (
    user_profile INTEGER,
    task INTEGER,
    PRIMARY KEY (user_profile, task),
    FOREIGN KEY (user_profile) REFERENCES user_profile,
    FOREIGN KEY (task) REFERENCES task
);

CREATE TABLE task_tag (
    task INTEGER,
    tag INTEGER,
    PRIMARY KEY (task, tag),
    FOREIGN KEY (task) REFERENCES task,
    FOREIGN KEY (tag) REFERENCES tag
);

------------------------------------------------------------
-- Indices
------------------------------------------------------------

-- IDX101
CREATE INDEX notification_search_idx ON notification USING HASH (notified_user);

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
            SELECT * FROM task WHERE id = NEW.task;
        UPDATE task SET fts_search=(
            setweight(to_tsvector('english', (SELECT name FROM curr_task)), 'A') || 
            setweight(to_tsvector('english', COALESCE((SELECT description FROM curr_task), '')), 'B') ||
            setweight(to_tsvector('english', (SELECT task_tag_names FROM fts_task_tag WHERE task_id = (SELECT id FROM curr_task))), 'C')
        ) WHERE id = (SELECT id FROM curr_task);
    END IF;
    IF TG_OP = 'DELETE' THEN
        CREATE TEMP TABLE curr_task AS
            SELECT * FROM task WHERE id = OLD.task;
        UPDATE task SET fts_search=(
            setweight(to_tsvector('english', (SELECT name FROM curr_task)), 'A') || 
            setweight(to_tsvector('english', COALESCE((SELECT description FROM curr_task), '')), 'B') ||
            setweight(to_tsvector('english', (SELECT task_tag_names FROM fts_task_tag WHERE task_id = (SELECT id FROM curr_task))), 'C')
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

-- IDX202
-- introduce auxiliary field to support FTS
ALTER TABLE project ADD COLUMN fts_search TSVECTOR;
-- automatically keep ts_vectors up to date so that FTS is up to date
CREATE OR REPLACE FUNCTION project_fts_update() RETURNS TRIGGER AS $$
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
```

### A.2. Database population

> Only a sample of the database population script may be included here, e.g. the first 10 lines. The full script must be available in the repository.
```sql 
INSERT INTO 
        user_profile(id, name, email, password, blocekd, is_admin)

VALUES
(1, 'Gleda Goodram', 'ggoodram0@booking.com', 'vvAKpaezQOO', true, true),
(2, 'Gareth Edinburough', 'gedinburough1@gnu.org', 'd0U1Xs', true, true),
(3, 'Brita Behrend', 'bbehrend2@google.co.jp', 'AT2Kwhvo4WNb', true, false),
(4, 'Dev Camin', 'dcamin3@gmpg.org', 'vfW1BNW12T', true, false),
(5, 'Syd McCerery', 'smccerery4@nymag.com', 'reEn1CiKgadp', true, true),
(6, 'Edee Spillane', 'espillane5@google.de', 'Xg6elqWh2usd', true, true),
(7, 'Emmi Pestor', 'epestor6@google.co.uk', 'sn6pA7E', false, false),
(8, 'Hillard Britton', 'hbritton7@woothemes.com', '9o1pW1hlQk13', true, true),
(9, 'Katuscha Scarrisbrick', 'kscarrisbrick8@ox.ac.uk', 'yo2iNxDv', false, false),
(10, 'Romain Kernell', 'rkernell9@tripadvisor.com', 'IfEHbvYoa', true, true);

INSERT INTO 
        project(id, name, creation_date, last_modification_date, archived, coordinator)

VALUES
(1, 'Wyman Inc', '26-08-2021', '26-01-2022', true, 11), 
(2, 'Borer LLC', '09-09-2021', '14-11-2021', true, 7), 
(3, 'Abshire and Sons', '04-02-2022', '19-05-2022', true, 4), 
(4, 'Ullrich-Konopelski', '03-08-2021', '28-10-2022', true, 10), 
(5, 'Armstrong Inc', '08-06-2022', '29-10-2022', false, 1), 
(6, 'Oberbrunner, Lockman and Schultz', '24-09-2021', '20-10-2022', false, 11);

INSERT INTO 
        task_group(id, name, description, creation_date, position, project)

VALUES
(1, 'To be done', 'Task that needs to be done', '04-02-2022', 1, 3), 
(2, 'Doing', 'Task in progress', '04-02-2022', 2, 3), 
(3, 'Done', 'Task already completed', '04-02-2022', 3, 3), 
(4, 'In revision', 'Task than needs to be review', '04-02-2022', 4, 3), 
(5, 'To be done', 'Task that needs to be done', '09-06-2021', 1, 9), 
(6, 'Doing', 'Task in progress', '09-06-2021', 2, 9), 
(7, 'Done', 'Task already completed', '09-06-2021', 3, 9), 
(8, 'Done', 'Task already completed', '28-03-2022', 3, 7), 
(9, 'Done', 'Task already completed', '08-06-2022', 8, 5), 
(10, 'Doing', 'Task in progress', '28-03-2022', 2, 7);

```

## Revision history

N/A

---

GROUP21gg, DD/MM/2021

* Beatriz Maia da Silva Cruz, up201905517@edu.fe.up.pt
* João António Semedo Pereira, up202007145@edu.fe.up.pt
* Nuno Afonso Anjos Pereira, up202007865@edu.fe.up.pt (Editor)
* Pedro Miguel Magalhães Nunes, up202004714@edu.fe.up.pt
