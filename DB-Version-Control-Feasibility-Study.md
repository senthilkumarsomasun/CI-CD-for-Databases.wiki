Database version control in the market/open source. The majority of use cases of insurance and banking customers prefer tools that are Flyway Liquibase or SchemaChange (Database Snowflake/Oracle/SQLServer). The following products are evaluated based on DB Objects & Approach Wise categories.

**1)    Account Level Object – User, Grant, Role, Warehouse, Resource Monitor, Integrations, Database

**2)    Schema Level Object – Table, Task, View, Stage, External Tables, Stream, Stored Procedure, UDF, Sequence, File Format, Pipe.

**3)    Approach – Imperative (CREATE/ALTER) Vs Declarative (CREATE)

<html><body>
<!--StartFragment-->

  | Approach | Tool Language | Script Language | Notes
-- | -- | -- | -- | --
Flyway | Imperative | Java | SQL | Mature Tool, Light / flexible   , Freemium model, Dry runs, undo and other features cost
Schema Change | Imperative | Python | SQL | Very simple, lightweight,   flexible, Similar to Flyway. Open source
Liquibase | Imperative | Java | SQL/XML/YAML/JSON | Older Tool, Originally   XML based. Rigid change types. Freemium model, Rollback features cost
Sqitch | Imperative | Perl | SQL | Support validating and   reverting. Written in Perl, Needs container for CI/CD. Dependencies in config   file.
SQLAlchemy Migrate /   Alembic | Imperative | Python | Python | Based on SQL Alchemy. Writing   migration scripts in Python is not desirable.
Terraform | Declarative | Go | Custom | Open Source Code,   Limited data object support
dbt | Declarative | Python | SQL + Jinja | Data transformation tool   , Can use Custom Materialization to mange certain object (E.g Table/view)

<!--EndFragment-->
</body>
</html>

