# Task 6 – Production Database Migration & Backup Strategy Capstone

## Overview
A PostgreSQL reference project demonstrating version-controlled database migrations,
stored procedures, automated audit logging, a materialized analytical view, and a
backup/disaster-recovery runbook.

> **Environment:** PostgreSQL 14+  
> **Database:** `capstone_db`  
> This is a learning/reference implementation. Review roles, permissions, retention,
> encryption, backup destinations, and recovery objectives before production use.

## Project structure
- `migrations/001_up.sql` – creates the application and audit schema.
- `migrations/001_down.sql` – reverses migration 001.
- `procedures/order_procedures.sql` – stored procedures for order creation/status update.
- `triggers/audit_triggers.sql` – generic row-level audit trigger and trigger setup.
- `views/analytics_views.sql` – materialized view and refresh function.
- `docs/backup_and_recovery.md` – backup, restore, and disaster-recovery guide.

## Setup
1. Create a database: `createdb capstone_db`
2. Apply the migration: `psql -d capstone_db -f migrations/001_up.sql`
3. Add procedures: `psql -d capstone_db -f procedures/order_procedures.sql`
4. Add audit triggers: `psql -d capstone_db -f triggers/audit_triggers.sql`
5. Add analytics objects: `psql -d capstone_db -f views/analytics_views.sql`

Apply files in the order above. Run commands from the project root.

## Example checks
```sql
CALL app.create_order(1, 125.50);
CALL app.update_order_status(1, 'PAID');

SELECT * FROM audit.audit_log ORDER BY changed_at DESC;
SELECT * FROM analytics.daily_order_summary ORDER BY order_date DESC;
```
The sample `customer_id` must exist in `app.customers`. Insert test customers first.

## Migration policy
- Never edit a migration that has already been applied in a shared environment.
- Create a new numbered migration for every schema change.
- Test UP and DOWN scripts in a disposable database before deployment.
- Take and verify a backup before production migrations.
- Use a deployment account with only the permissions required for the migration.

## Notes
The project intentionally does not include credentials, production endpoints, or cloud
storage details. Supply those through a secure secret manager or deployment environment,
not by committing secrets to Git.
