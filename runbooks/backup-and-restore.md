# Backup and Restore

> **Status:** SQLite-only mode - simple file-based backup strategy.

## Overview

This runbook covers database backup and restore procedures for the Qertum SaaS application.

**Current Mode:** SQLite-only development/production deployment.
- Database stored at `data/qertum.db` (relative to repository root)
- Backup is a simple file copy operation
- No WAL archiving or point-in-time recovery in SQLite mode

## Daily Backup Procedure

### Prerequisites

- Write access to backup destination directory
- Sufficient disk space for database copy

### Procedure

1. **Stop the application** (if running in production)

   ```bash
   # Find and stop the process
   ps aux | grep Qertum.Web
   kill <pid>
   ```

2. **Create backup**
   
   For SQLite databases, a simple file copy is sufficient:

   ```bash
   BACKUP_DIR="backups/$(date +%Y%m%d)"
   mkdir -p "$BACKUP_DIR"
   
   cp data/qertum.db "$BACKUP_DIR/qertum.db"
   cp data/qertum.db-wal "$BACKUP_DIR/" 2>/dev/null || true
   cp data/qertum.db-shm "$BACKUP_DIR/" 2>/dev/null || true
   
   echo "Backup created: $BACKUP_DIR"
   ```

3. **Verify backup integrity**

   ```bash
   sqlite3 "$BACKUP_DIR/qertum.db" "PRAGMA integrity_check;"
   ```

4. **Restart the application** (if stopped)

   ```bash
   dotnet run --project src/Qertum.Web
   ```

## Backup Schedule

- **Daily:** Full backup at end of business day
- **Weekly:** Monthly archive backup
- **Retention:**
  - Daily backups: 7 days
  - Weekly backups: 4 weeks
  - Monthly backups: 12 months

---

*Last updated: 2026-10-19*
*For questions, contact the development team*
