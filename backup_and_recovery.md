# Database Backup and Disaster Recovery Guide

## 1. Purpose
This runbook describes a baseline process for protecting and restoring the PostgreSQL
`capstone_db` database. Define business-approved Recovery Point Objective (RPO) and
Recovery Time Objective (RTO) before adopting it.

## 2. Backup strategy
- **Logical backup:** use `pg_dump` for portable database exports.
- **Cluster/global objects:** use `pg_dumpall --globals-only` to preserve roles and
  other global definitions where appropriate.
- **Physical backup / point-in-time recovery:** for larger production systems, use
  PostgreSQL-supported physical base backups plus continuous WAL archiving.
- Store backups outside the database host, encrypt them at rest and in transit, and
  restrict access to authorized operators.
- Apply a documented retention schedule based on business and legal requirements.
- Keep at least one protected copy isolated from routine administrator access.

## 3. Example logical backup
Run from a trusted administration environment. The password should be supplied through
a secure PostgreSQL credential mechanism, not placed directly in a command or script.

```bash
pg_dump --format=custom --no-owner --file=capstone_db_$(date +%F).dump capstone_db
```

Global objects, if required and authorized:
```bash
pg_dumpall --globals-only > globals.sql
```

## 4. Example restore to a separate test database
```bash
createdb capstone_restore_test
pg_restore --exit-on-error --no-owner --dbname=capstone_restore_test capstone_db_YYYY-MM-DD.dump
```
Replace the example filename with the actual backup file. Validate the restored database
before considering a recovery complete.

## 5. Recovery validation checklist
1. Confirm the backup file is present, readable, and matches its recorded checksum.
2. Restore into an isolated environment first.
3. Check schema objects, indexes, procedures, triggers, and materialized views.
4. Run application-level smoke tests and compare key business totals.
5. Record recovery start/end times and any data gap.
6. Obtain the required service-owner approval before directing application traffic.

## 6. Point-in-time recovery (PITR)
For PITR, configure and test a supported PostgreSQL physical-backup and WAL-archiving
process. Preserve the base backup and all required WAL segments. Follow the official
documentation for the exact PostgreSQL version and platform. Do not assume a logical
`pg_dump` alone provides PITR.

## 7. Operational controls
- Perform backups on a schedule aligned with the approved RPO.
- Monitor backup job success, storage capacity, and WAL archive health.
- Perform periodic restore drills aligned with the approved RTO.
- Document owners, escalation contacts, access approvals, and maintenance windows.
- Review retention, encryption, and access controls regularly.
- Never store database passwords or encryption keys in this repository.

## 8. Incident record
For each recovery exercise or incident, record: date/time, operator, incident summary,
backup identifier, restore target, validation results, measured RPO/RTO, approvals,
and follow-up actions.
