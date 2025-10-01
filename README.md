# Oracle Database Heat Map Analysis Toolkit

This repository provides a collection of SQL scripts and PL/SQL packages to **analyze Oracle Database Heat Map data** for tracking object access patterns, supporting **Information Lifecycle Management (ILM)** decisions, and validating legacy application access behavior.

## Overview

Oracle Database Heat Map records **row and segment access statistics** automatically.  
This toolkit enables DBAs and developers to:

- Enable and confirm Heat Map at the database level.
- Analyze **object-level access patterns** (tables, indexes, partitions).
- Classify objects into **temperature tiers** (`HOT`, `WARM`, `COOL`, `COLD`).
- Identify **access patterns** (`FULL_SCAN_ONLY`, `INDEX_ACCESS_ONLY`, `MIXED_ACCESS`, `NO_ACCESS`).
- Generate **ILM recommendations** such as compression or archiving candidates.
- Track **access by hour**, schema, and object type.
- Build reports for **frequently accessed objects**.
- Package functionality into reusable **PL/SQL procedures**.

## Features

- **Heat Map Initialization**
  - Enable `HEAT_MAP` at system level.
  - Start a fresh tracking window with `dbms_ilm_admin.set_heat_map_start`.

- **Access Pattern Analysis**
  - Identify object access temperature (`HOT → COLD`).
  - Differentiate between full scans and index lookups.
  - Track days since last read/write.

- **ILM Policy Insights**
  - Highlight cold/archival candidates.
  - Suggest compression candidates based on last access and object size.

- **Reporting Package**
  - `heat_map_reports.generate_access_report(schema, days)`
  - `heat_map_reports.identify_unused_objects(schema, threshold_days)`
  - `heat_map_reports.suggest_ilm_actions(schema)`

- **Schema-Level Dashboards**
  - Objects accessed last week/month.
  - Never accessed objects.
  - Aggregated schema-wide patterns.

## Installation

1. **Enable Heat Map**:
   ```sql
   ALTER SYSTEM SET HEAT_MAP = ON SCOPE = BOTH;
   ```

2. **Grant Required Privileges** (run as DBA):
   ```sql
   GRANT SELECT ON dba_segments TO <user>;
   GRANT SELECT ON dba_heat_map_segment TO <user>;
   ```

3. **Load the Toolkit**:
   - Execute the SQL script in your preferred client (SQL*Plus, SQLcl, SQL Developer).
   - This will create the `heat_map_reports` PL/SQL package.

## Usage Examples

### Generate Access Report
```sql
EXEC heat_map_reports.generate_access_report('MATT');
EXEC heat_map_reports.generate_access_report('SOE', 60);
```

### Identify Unused Objects
```sql
EXEC heat_map_reports.identify_unused_objects('MATT');       -- last 90 days
EXEC heat_map_reports.identify_unused_objects('MATT', 180); -- last 180 days
```

### ILM Recommendations
```sql
EXEC heat_map_reports.suggest_ilm_actions('MATT');
EXEC heat_map_reports.suggest_ilm_actions('SOE');
```

### Querying Heat Map Views
Example: frequently accessed objects in the last 7 days
```sql
SELECT 
    o.owner,
    h.object_name,
    o.object_type,
    COUNT(*) access_count,
    MAX(h.track_time) last_access
FROM v$heat_map_segment h
JOIN dba_objects o ON h.object_name = o.object_name
WHERE h.track_time > SYSDATE - 7
  AND o.owner NOT IN ('SYS', 'SYSTEM', 'XDB')
GROUP BY o.owner, h.object_name, o.object_type
ORDER BY access_count DESC
FETCH FIRST 20 ROWS ONLY;
```

## Requirements

- Oracle Database **12c or later** (Heat Map introduced in 12c as part of ILM/ADO).
- DBA privileges for setup.
- Access to Heat Map views:
  - `DBA_HEAT_MAP_SEGMENT`
  - `V$HEAT_MAP_SEGMENT`
  - `DBA_SEGMENTS`

## Notes

- By default, system schemas (`SYS`, `SYSTEM`, `XDB`, etc.) are excluded.
- Modify schema filters (`AND owner = 'MATT'`, `AND owner = 'SOE'`) to suit your environment.
- Large object (LOB) access tracking may require additional configuration.

## Author

**Matt DeMarco**  
Senior Principal Product Manager, Oracle  
matthew.demarco@oracle.com
