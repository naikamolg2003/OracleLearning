# OracleLearning

Hands-on Oracle Database 23ai exercises for database auditing, Fine-Grained
Auditing (FGA), Flashback, SQL/session tracing, and Active Session History
(ASH). The repository uses SQL scripts and two practice users to demonstrate
how an Oracle DBA can monitor database activity, preserve evidence, investigate
SQL behavior, and restore visibility after data changes.

## What This Repository Demonstrates

### 1. Fine-Grained Auditing

Fine-Grained Auditing extends traditional auditing from coarse database actions
to activity at the table, row, column, and SQL-statement level. Oracle executes
an FGA policy when a matching SQL statement is issued; the policy can record
actions that read or modify sensitive data.

The repository demonstrates:

- Auditing `SELECT`, `INSERT`, `UPDATE`, and `DELETE` operations.
- Creating one FGA policy per table in a schema.
- Disabling and dropping policies independently of one another.
- Auditing as the policy owner rather than granting broad table access.
- Reviewing policy metadata and audit trail records.

### 2. Unified Auditing and Audit Maintenance

Oracle's unified audit trail combines audit records and makes them accessible
through `UNIFIED_AUDIT_TRAIL`. The scripts show how to:

- Enumerate audit policies with `DBA_AUDIT_POLICIES`.
- Read unified audit records.
- Filter audit activity by database username and event time.
- Clean audit records with `DBMS_AUDIT_MGMT.CLEAN_AUDIT_TRAIL`.
- Protect an audit window by setting its last archive timestamp.

The archive timestamp is important for audit retention: it identifies records
that are considered safely archived and prevents cleanup from deleting records
more recent than the configured boundary.

### 3. Flashback and Point-in-Time Data Recovery

The Flashback exercise demonstrates Oracle's ability to view row versions from
the undo history. It requires:

- A database in `ARCHIVELOG` mode.
- Flashback Database enabled.
- A correctly sized Fast Recovery Area.
- A populated undo history covering the time being queried.

The repository uses `VERSIONS BETWEEN TIMESTAMP ... AND SYSTIMESTAMP` to inspect
historical versions of `NSEStocks`. This illustrates a key operational concept:
Flashback does not require restoring the database or replacing the complete
database image just to investigate a recent row change.

`FLASHBACK ON` enables Flashback Database; it does not make audit or redo data
available for every table indefinitely. Undo retention, current undo usage,
and database recovery settings determine what historical row data can be queried.

### 4. SQL and Session Tracing

The tracing scripts show how to identify a target Oracle session and enable a
trace for it. The learning exercise covers:

- Identifying database sessions with `V$SESSION`.
- Finding the server process's trace file location.
- Using `V$DIAG_INFO` to locate diagnostic and trace directories.
- Enabling trace waits and bind data with `DBMS_MONITOR`.
- Disabling the trace after investigation.
- Correlating activity in `V$ACTIVE_SESSION_HISTORY`.

Wait tracing helps explain why a statement is slow. Bind tracing can show actual
values used by SQL bind variables, so it must be enabled and reviewed with
appropriate production security controls.

### 5. User and Privilege Separation

Two practice roles are represented:

- `TESTUSER1`: owns practice objects and performs schema-level data operations.
  It also receives auditing, catalog, diagnostic, dynamic tracing, and FGA
  capabilities.
- `TESTUSER2`: acts as a basic application user and is used as a target session
  in tracing examples.

The scripts demonstrate that data access, audit access, and tracing access are
separate responsibilities. A useful DBA exercise is to grant only the privileges
needed for the intended diagnostic task rather than granting unrestricted DBA
access.

### 6. Test Data and Relationships

`sample_objects_for_testing.sql` creates a small business schema, including:

- Employees and departments.
- Products, inventory, suppliers, and product-supplier associations.
- Customers, orders, and order items.
- A sample `AUDIT_LOG` table.
- An `NSEStocks` table containing Indian stock names and prices.

Primary keys, unique constraints, foreign keys, identity columns, defaults, and
the not-null constraint are also demonstrated. These tables provide a consistent
dataset for auditing and Flashback experiments.

## Repository Files

| File | Purpose |
| --- | --- |
| `sample_objects_for_testing.sql` | Creates practice tables, constraints, sample stock rows, and test schema objects. |
| `user_for_dba_audit_policies.sql` | Drops/recreates `TESTUSER1` and grants privileges for auditing and diagnostic work. |
| `oracle_tracing_user01.sql` | Gives `TESTUSER1` session, diagnostic, catalog, monitoring, ASH, and tracing privileges. |
| `oracle_tracing_user02.sql` | Drops/recreates `TESTUSER2` as a basic application user. |
| `add_policy.sql` | Creates FGA policies for every table owned by `TESTUSER1`. |
| `disable_policy.sql` | Example for disabling a named FGA policy. |
| `drop_policy_example.sql` | Example for permanently dropping a named FGA policy from the `HR` schema. |
| `drop_policy_syntax.sql` | Parameter template for dropping an FGA policy. |
| `DBMS_AUDIT_MGMT.sql` | Cleans unified audit records, sets the archive timestamp, and queries audit metadata/activity. |
| `oracle_tracing.sql` | Queries privileges, diagnostics, sessions, trace files, active SQL history, waits, and bind data. |
| `flashback_on.sql` | Enables Archivelog/Flashback and demonstrates `VERSIONS BETWEEN TIMESTAMP`. |

## Suggested Practice Workflow

Run the scripts as a sufficiently privileged user, such as `SYSDBA`, unless the
commented examples indicate that the script should be run from another account.
The repository is intentionally practical and is not an automated installer.

### 1. Prepare the users

Choose the script that matches your exercise:

```sql
@oracle_tracing_user01.sql
@oracle_tracing_user02.sql
@user_for_dba_audit_policies.sql
```

`DROP USER ... CASCADE` and `CREATE USER` statements are destructive to
same-named schemas. Run them only in an isolated learning database and verify
that the users do not contain required work before recreating them.

### 2. Create the practice objects

Run:

```sql
@sample_objects_for_testing.sql
```

Run it from `TESTUSER1` unless you intentionally change the script's schema
assumption. The script creates tables and stock data under the executing user.

### 3. Add fine-grained audit policies

After logging in with a user that has FGA privileges, run:

```sql
@add_policy.sql
```

The script:

1. Finds every table owned by `TESTUSER1` with `ALL_TABLES`.
2. Builds a policy name as `Audit_<table_name>`.
3. Calls `DBMS_FGA.ADD_POLICY` for each table.
4. Audits `SELECT`, `INSERT`, `UPDATE`, and `DELETE`.

For a single table, the equivalent explicit policy is:

```sql
BEGIN
  DBMS_FGA.ADD_POLICY(
    object_schema   => 'TESTUSER1',
    object_name     => 'NSESTOCKS',
    policy_name     => 'Audit_NSEStocks',
    audit_condition => NULL,
    audit_column    => NULL,
    statement_types => 'SELECT, INSERT, UPDATE, DELETE'
  );
END;
/
```

Policy names are case-sensitive as stored by Oracle and table names must match
the database object's resolved name. Use `DBA_TABLES` or `ALL_TABLES` to confirm
actual owner and object names.

### 4. Exercise and inspect auditing

While connected as `TESTUSER1` or an application user, execute SQL against a
policy-protected table:

```sql
SELECT * FROM NSEStocks;
UPDATE NSEStocks
SET StockValue = StockValue + 1
WHERE StockName = 'Infosys';
```

Then inspect policy and audit information:

```sql
SELECT * FROM DBA_AUDIT_POLICIES;
SELECT *
FROM UNIFIED_AUDIT_TRAIL
WHERE DBUSERNAME = 'TESTUSER1'
ORDER BY EVENT_TIMESTAMP DESC;
```

The audit trail is subject to Oracle edition, unified auditing configuration,
retention settings, and privileges. An empty result is not proof that auditing
is broken until the policy, session, and audit configuration have been verified.

### 5. Disable or drop an FGA policy

Disable a policy when it should remain defined but stop generating records:

```sql
BEGIN
  DBMS_FGA.DISABLE_POLICY(
    object_schema => 'TESTUSER1',
    object_name   => 'NSESTOCKS',
    policy_name   => 'Audit_NSEStocks'
  );
END;
/
```

Drop a policy when it should be removed completely:

```sql
BEGIN
  DBMS_FGA.DROP_POLICY(
    object_schema => 'TESTUSER1',
    object_name   => 'NSESTOCKS',
    policy_name   => 'Audit_NSEStocks'
  );
END;
/
```

The standalone `disable_policy.sql` and `drop_policy_example.sql` files contain
`HR.NSEStocks` and `Audit_StockValue` examples. Those values only work if an
`HR.NSEStocks` object and that exact policy already exist. Replace them with the
actual schema and policy name for the current database.

### 6. Perform a Flashback exercise

The `flashback_on.sql` workflow includes an infrastructure setup step and a
data-history query. A typical sequence is:

```sql
STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;
ALTER DATABASE FLASHBACK ON;
SELECT FLASHBACK_ON FROM V$DATABASE;
```

Before running the setup, verify that:

- The database uses the expected Fast Recovery Area configuration.
- The recovery destination has enough free storage.
- Archivelog retention and disk capacity have been considered.
- The database is in a test environment and can be safely restarted.

Capture `SYSTIMESTAMP` before and after a test update, then query the versions:

```sql
SELECT SYSTIMESTAMP FROM DUAL;

SELECT *
FROM NSEStocks
VERSIONS BETWEEN TIMESTAMP
  TO_TIMESTAMP_TZ(
    '<timestamp-value>',
    'DD-MON-RR HH.MI.SS.FF9 AM TZR'
  )
  AND SYSTIMESTAMP;
```

Do not use the repository's fixed 2025 timestamp as a universal value. Generate
a fresh timestamp in the database and update the test value.

### 7. Investigate a session

Run the diagnostic queries from `oracle_tracing.sql`:

```sql
SELECT name, value
FROM V$DIAG_INFO
WHERE name IN ('Diag Trace', 'Default Trace File', 'Diag Incident', 'Diag Alert');

SELECT S.SID, S.SERIAL#, S.USERNAME, S.MACHINE, S.PROGRAM,
       S.MODULE, S.ACTION
FROM V$SESSION S
WHERE S.USERNAME = 'TESTUSER2';
```

Enable tracing only after identifying the session ID and serial number:

```sql
BEGIN
  DBMS_MONITOR.SESSION_TRACE_ENABLE(
    session_id => 16,
    serial_num => 44398,
    waits      => TRUE,
    binds      => TRUE
  );
END;
/
```

The `SID` and `SERIAL#` in this repository are examples. They become invalid as
sessions disconnect or the database instance restarts. Always retrieve current
values immediately before enabling tracing.

Disable the trace with matching values:

```sql
BEGIN
  DBMS_MONITOR.SESSION_TRACE_DISABLE(
    session_id => 16,
    serial_num => 44398
  );
END;
/
```

Review ASH samples with:

```sql
SELECT SAMPLE_TIME, SQL_ID, SQL_OPNAME,
       SESSION_STATE, EVENT
FROM V$ACTIVE_SESSION_HISTORY
WHERE SESSION_ID = 16
ORDER BY SAMPLE_TIME;
```

`WAIT`, `BINDS`, and ASH views provide evidence for separate questions:

- Wait tracing answers "what resource or event was the database waiting on?"
- Bind tracing answers "which SQL input values were used?"
- ASH answers "what was the session doing during recent one-second samples?"

## Unified Audit Retention

The audit maintenance script demonstrates the two-step cleanup pattern:

```sql
BEGIN
  DBMS_AUDIT_MGMT.SET_LAST_ARCHIVE_TIMESTAMP(
    audit_trail_type => DBMS_AUDIT_MGMT.AUDIT_TRAIL_UNIFIED,
    last_archive_time => SYSTIMESTAMP
  );
END;
/

BEGIN
  DBMS_AUDIT_MGMT.CLEAN_AUDIT_TRAIL(
    audit_trail_type => DBMS_AUDIT_MGMT.AUDIT_TRAIL_UNIFIED,
    use_last_arch_timestamp => TRUE
  );
END;
/
```

The operational sequence should normally be:

1. Export or otherwise archive audit data.
2. Set the last archive timestamp to the boundary of the archived data.
3. Clean records up to that boundary.
4. Verify the result by querying the unified audit trail.

The script currently sets the archive timestamp to `SYSTIMESTAMP` immediately
before cleanup. That means it marks everything present at that moment as the
retention boundary. In a real environment, use the timestamp of a verified,
complete audit export instead.

## Learning Outcomes

After completing these exercises, a learner should understand:

- How to separate account creation, object ownership, and DBA diagnostic roles.
- How to create bulk FGA policies with PL/SQL.
- How `SELECT`, `INSERT`, `UPDATE`, and `DELETE` auditing differs from
  privilege auditing.
- How to inspect unified audit policy metadata and audit records.
- How to protect audit records with archive timestamps and controlled cleanup.
- How to enable, configure, and disable a database Flashback environment.
- How to query historical row versions within the available undo window.
- How to identify an active session and locate its server trace file.
- How to enable session-level waits and bind tracing.
- How to correlate trace, session, wait, and ASH information during investigation.
- Why example values, schema names, policy names, and timestamps must be
  adapted to the target database.

## Important Notes

- This repository is for a local or dedicated learning environment.
- User passwords in scripts are intentionally simple and are not suitable for
  production.
- The scripts contain example SID, serial number, schema, policy name, and
  timestamp values. Verify and replace them before use.
- Do not enable Flashback, Archivelog mode, broad audit privileges, or tracing
  on a production database without change control and a capacity/retention plan.
- Bind tracing can expose sensitive bind values. Protect trace files and audit
  exports according to the organization's security policy.
- Some scripts assume an Oracle 23ai or compatible environment and require
  privileges such as `SYSDBA`, `AUDIT_ADMIN`, `SELECT_CATALOG_ROLE`, or
  `DBMS_MONITOR` access.
