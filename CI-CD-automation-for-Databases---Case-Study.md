Welcome to the CI-CD-for-Databases wiki!
## Common DevOps-Database Design Patterns

## A Standard Pipeline
typically a standard pipeline consists of a DEV database, a TEST database, and a PROD database because it is important to have a database in each environment where the application is deployed.

This enables automation to deploy both application and database changes for each environment:
![](https://github.com/senthilkumarsomasun/CI-CD-for-Databases/blob/main/documents/commonpipeline.jpg)

## A Simple Pipeline 

team is working on a new application and creates a new database for each environment. His team adopted a simple pipeline pattern:
Changes arrive in a "release" branch which triggers deployment to the DEV environment and creates an artifact.
Then the latest artifact is deployed to the TEST environment for testing the changes and then is approved.
On the release date, the approved tested artifact is deployed to the PROD environment.

![](https://github.com/senthilkumarsomasun/CI-CD-for-Databases/blob/main/documents/simplepipeline.jpg)


## Branch-based Pipeline

team has mature source code knowledge. They use source code branches as a way to promote changes from one environment to another. They leverage this knowledge in adopting database change automation: 

![](https://github.com/senthilkumarsomasun/CI-CD-for-Databases/blob/main/documents/branchbasedpipeline.jpg)


## Parallel Development Pipeline

 the team works on multiple releases simultaneously, typically releasing on alternate schedules. Her team extended their parallel development for database change automation.

This pattern requires establishing and keeping in sync multiple DEV and QA databases to support multiple release work streams.  

![](https://github.com/senthilkumarsomasun/CI-CD-for-Databases/blob/main/documents/parllelDevlopment.jpg)

### Using Liquibase with [Snowflake](https://www.snowflake.com/)

Snowflake enables data storage, processing, and analytic solutions and runs on the cloud infrastructure. Snowflake is a software-as-a-service (SaaS) that offers:

## What is Liquibase?
Liquibase is an open-source database migration tool that provides organizations with an effortless way to track, version, and deploy database schema changes. It is different than other database migration tools because the software understands the changes you are making based on how you specify those changes.

    Liquibase uses commands and Change Types (changes to database schemas) that allow you to specify what you need Liquibase to do and how you want it to be done.
    Liquibase uses changelogs and tracking tables to determine what is deployed to the database after the commands have been run.
## Liquibase Supports

    Ability to merge changes from multiple developers.
    Code branches.
    Multiple databases.
    Cluster-safe database upgrades.
    Generation of starting changelogs from existing databases.
    Generation of database change documentation.
    Automated updates or generation of SQL.

## Database Schema Changes can be Authored in these Languages

    SQL
    XML
    YAML
    JSON

## How Liquibase Works
There are two main mechanisms, or concepts, that are the foundation of Liquibase. These two concepts are:

    Schema Changes which consist of changelogs, changesets, and Change Types.
    Tracking tables that record database changes.

## Schema Changes

Schema changes are the fundamental unit of change in Liquibase. In SQL, schema changes are written using SQL statements that create, modify, or drop database objects. Examples of typical schema changes are create table, add index, and drop column. In XML, YAML, or JSON, the same schema changes are modeled as Liquibase Change Types.

    One or more schema changes (Change Types) are grouped into a changeset. The best practice is to limit each changeset to only one Change Type.
    One or more changesets are contained in a changelog.
    Changelogs are text files containing schema changes. They should be stored and versioned in your preferred source control tool. 

In addition to containing schema changes, a changelog can include other changelogs. This allows multiple teams to each work on their own changelogs so they can work independently.
Creating, writing, and editing changelogs and their changesets will be covered in more detail later in the course.



   
## Supported versions

    6.X
    5.X
    4.X
    3.5

## Verification level

Guaranteed: All applicable Liquibase Open Source and Liquibase Pro functionality works with this database. Verified by automated and real-world testing from Liquibase. The Liquibase support team provides best-effort usage, bug-fix, and prioritized feature request support to Commercial users.

## Tracking Tables

Tracking tables are used to track, version, and deploy database schema changes. If your database does not contain a tracking table, Liquibase will create one for you.

Liquibase uses two types of tables to track successful schema change deployments:

    DATABASECHANGELOG
    DATABASECHANGELOGLOCK

DATABASECHANGELOG tracks each changeset in the changelog by id, author, and the file where the changeset resides. The composite of “id”, “author”, and “filename” is unique across all rows of the table.

DATABASECHANGELOGLOCK ensures only one instance of Liquibase is running at one time. It locks others out to prevent multiple Liquibase commands from being executed at the same time which could cause database conflicts. This assists in keeping other Devs, DBA's, or teams from overwriting your changes accidentally.



## [Supported Change Types](https://docs.liquibase.com/start/install/tutorials/snowflake.html#)
<!--StartFragment-->

Change Type | Supported
-- | --
addAutoIncrement | Supported
addCheckConstraint | Not Supported (the object  does not exist on the Snowflake database)
addColumn | Supported
addDefaultValue | Supported
addForeignKeyConstraint | Supported
addLookupTable | Supported
addNotNullConstraint | Supported
addPrimaryKey | Supported
addUniqueConstraint | Supported
alterSequence | Supported
createFunction | Not Supported
createIndex | Not Supported (the object  does not exist on the Snowflake database)
createPackage | Not Supported (the object  does not exist on the Snowflake database)
createPackageBody | Not Supported (the object  does not exist on the Snowflake database)
createProcedure | Supported
createSequence | Supported
createSynonym | Not Supported
createTable | Supported
createTrigger | Not Supported (the object  does not exist on the Snowflake database)
createView | Supported
customChange | Supported
delete | Supported
disableCheckConstraint | Not Supported (the object  does not exist on the Snowflake database)
disableTrigger | Not Supported (the object  does not exist on the Snowflake database)
dropAllForeignKeyConstraints | Supported
dropCheckConstraint | Not Supported (the object  does not exist on the Snowflake database)
dropColumn | Supported
dropDefaultValue | Supported
dropForeignKeyConstraint | Supported
dropFunction | Not Supported
dropIndex | Not Supported (the object  does not exist on the Snowflake database)
dropNotNullConstraint | Supported
dropPackage | Not Supported (the object  does not exist on the Snowflake database)
dropPackageBody | Not Supported (the object  does not exist on the Snowflake database)
dropPrimaryKey | Supported
dropProcedure | Supported
dropSequence | Supported
dropSynonym | Not Supported (the object  does not exist on the Snowflake database)
dropTable | Supported
dropTrigger | Not Supported (the object  does not exist on the Snowflake database)
dropUniqueConstraint | Supported
dropView | Supported
empty | Supported
enableCheckConstraint | Not Supported (the object  does not exist on the Snowflake database)
enableTrigger | Not Supported (the object  does not exist on the Snowflake database)
executeCommand | Supported
insert | Supported
loadData | Supported
loadUpdateData | Supported
markUnused | Not Supported (the object  does not exist on the Snowflake database)
mergeColumns | Supported
modifyDataType | Supported
output | Supported
renameColumn | Supported
renameSequence | Supported
renameTable | Supported
renameTrigger | Not Supported (the object  does not exist on the Snowflake database)
renameView | Supported
setColumnRemarks | Supported
setTableRemarks | Supported
sql | Supported
sqlFile | Supported
stop | Supported
tagDatabase | Supported
update | Supported
Pipe | Not Supported
Stream | Not Supported
FileFormat | Not Supported
Tasks | Not Supported


## [XML example](https://docs.liquibase.com/start/install/tutorials/snowflake.html#)

`<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
	xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:ext="http://www.liquibase.org/xml/ns/dbchangelog-ext"
	xmlns:pro="http://www.liquibase.org/xml/ns/pro"
	xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
		http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd
		http://www.liquibase.org/xml/ns/dbchangelog-ext http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-ext.xsd
		http://www.liquibase.org/xml/ns/pro http://www.liquibase.org/xml/ns/pro/liquibase-pro-latest.xsd">
    <changeSet id="1" author="Liquibase">
    <createTable tableName="test_table">
           <column name="test_id" type="int">
                 <constraints primaryKey="true"/>
           </column>
           <column name="test_column" type="varchar"/>
    </createTable>
    </changeSet>
</databaseChangeLog>`

##  [SQL example](https://docs.liquibase.com/start/install/tutorials/snowflake.html#)
`-- liquibase formatted sql

-- changeset liquibase:1
CREATE TABLE test_table (test_id INT, test_column VARCHAR(256), PRIMARY KEY (test_id))`

