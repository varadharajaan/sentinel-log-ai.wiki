# Storage and Retention

This page documents the Storage and Retention module which provides data lifecycle management for Sentinel Log AI.

## Overview

The storage module handles:

- **Retention Policies**: Automatic cleanup of old data based on age or size criteria
- **Snapshots**: Periodic backups of index data with compression
- **Import/Export**: Portable bundles for data migration
- **Versioning**: Schema versioning with migration support

## Retention Policies

### Concepts

Retention policies define rules for automatically deleting old or excessive data. The system supports:

| Criteria Type | Description |
|---------------|-------------|
| AgeCriteria | Delete files older than N days |
| SizeCriteria | Delete when directory exceeds N MB |
| CompositeCriteria | Combine criteria with AND/OR logic |

### Configuration

```python
from sentinel_ml.storage import RetentionConfig, RetentionPolicy

config = RetentionConfig(
    max_age_days=30,          # Delete files older than 30 days
    max_size_mb=1024,         # Trigger when directory > 1GB
    file_patterns=["*.jsonl", "*.faiss"],
    dry_run=False             # Set True to preview without deleting
)

policy = RetentionPolicy(config)
result = policy.apply(directory="/path/to/data")

print(f"Deleted: {result.deleted_count} files")
print(f"Freed: {result.freed_bytes / 1024 / 1024:.1f} MB")
```

### Custom Criteria

Create custom retention criteria by implementing the RetentionCriteria protocol:

```python
from sentinel_ml.storage import RetentionCriteria

class LastAccessCriteria(RetentionCriteria):
    def __init__(self, max_days: int):
        self.max_days = max_days
    
    def should_delete(self, file_path: Path) -> bool:
        last_access = file_path.stat().st_atime
        age_days = (time.time() - last_access) / 86400
        return age_days > self.max_days
```

### Observer Pattern

Monitor retention operations with observers:

```python
from sentinel_ml.storage import RetentionObserver, RetentionEvent, RetentionEventType

class RetentionLogger(RetentionObserver):
    def on_event(self, event: RetentionEvent) -> None:
        if event.event_type == RetentionEventType.FILE_DELETED:
            print(f"Deleted: {event.file_path}")
        elif event.event_type == RetentionEventType.ERROR:
            print(f"Error: {event.error}")

policy.add_observer(RetentionLogger())
```

## Snapshot Management

### Creating Snapshots

```python
from sentinel_ml.storage import SnapshotManager, SnapshotConfig

config = SnapshotConfig(
    max_snapshots=10,         # Keep last 10 snapshots
    compression_level=6,      # Gzip compression (1-9)
    auto_cleanup=True         # Auto-delete old snapshots
)

manager = SnapshotManager(
    snapshot_dir="/path/to/snapshots",
    config=config
)

# Create a snapshot
snapshot = manager.create(
    source_dir="/path/to/index",
    name="daily-backup"
)

print(f"Created: {snapshot.id}")
print(f"Size: {snapshot.metadata.size_bytes / 1024 / 1024:.1f} MB")
```

### Listing Snapshots

```python
# List all snapshots
for snapshot in manager.list():
    print(f"{snapshot.name} - {snapshot.metadata.created_at}")
    print(f"  Status: {snapshot.status.value}")
    print(f"  Files: {snapshot.metadata.file_count}")

# Get a specific snapshot
snapshot = manager.get("snapshot-id-here")
```

### Restoring Snapshots

```python
# Restore to a target directory
manager.restore(
    snapshot_id="snapshot-id-here",
    target_dir="/path/to/restore"
)
```

### Snapshot Cleanup

```python
# Manual cleanup of old snapshots
deleted = manager.cleanup(keep_count=5)
print(f"Removed {len(deleted)} old snapshots")

# Snapshots are also auto-cleaned when auto_cleanup=True
```

## Import/Export Bundles

### Exporting Data

```python
from sentinel_ml.storage import BundleExporter, ExportConfig

config = ExportConfig(
    include_vectors=True,
    include_config=True,
    compression_level=6
)

exporter = BundleExporter(config)

# Export multiple directories
bundle = exporter.export(
    output_path="/path/to/bundle.tar.gz",
    directories={
        "vectors": "/path/to/faiss",
        "config": "/path/to/config",
        "data": "/path/to/data"
    },
    metadata={
        "version": "1.0.0",
        "description": "Full export for migration"
    }
)

print(f"Bundle created: {bundle.path}")
print(f"Checksum: {bundle.manifest.checksum}")
```

### Bundle Structure

Exported bundles are compressed tar.gz files with the following structure:

```
bundle.tar.gz
    bundle_metadata.json     # Bundle metadata
    bundle_manifest.json     # File checksums
    vectors/                 # Vector index files
        index.faiss
        metadata.json
    config/                  # Configuration files
        sentinel-ml.yaml
    data/                    # Additional data
        clusters.json
```

### Importing Data

```python
from sentinel_ml.storage import BundleImporter, ImportConfig

config = ImportConfig(
    verify_checksums=True,    # Verify file integrity
    overwrite_existing=False  # Fail if files exist
)

importer = BundleImporter(config)

result = importer.import_bundle(
    bundle_path="/path/to/bundle.tar.gz",
    target_dir="/path/to/import"
)

print(f"Imported: {result.file_count} files")
print(f"Status: {result.status}")

if result.warnings:
    for warning in result.warnings:
        print(f"Warning: {warning}")
```

### Version Compatibility

The importer checks bundle version compatibility:

```python
# Check if bundle is compatible before importing
manifest = BundleImporter.read_manifest(bundle_path)

if not importer.is_compatible(manifest.version):
    print(f"Bundle version {manifest.version} not compatible")
```

## Data Versioning

### Schema Versions

The versioning system uses semantic versioning:

- **MAJOR**: Breaking changes requiring migration
- **MINOR**: Backward-compatible additions
- **PATCH**: Backward-compatible fixes

```python
from sentinel_ml.storage import VersionManager, SchemaVersion

manager = VersionManager(data_dir="/path/to/data")

# Get current version
current = manager.get_version()
print(f"Current: {current}")  # e.g., 1.2.0

# Check if upgrade needed
target = SchemaVersion(2, 0, 0)
if manager.needs_migration(target):
    print("Migration required")
```

### Creating Migrations

```python
from sentinel_ml.storage import Migration, MigrationRegistry

class MigrateV1ToV2(Migration):
    source_version = SchemaVersion(1, 0, 0)
    target_version = SchemaVersion(2, 0, 0)
    
    def up(self, data_dir: Path) -> None:
        # Upgrade logic
        old_file = data_dir / "config.json"
        new_file = data_dir / "config.yaml"
        # Convert format...
    
    def down(self, data_dir: Path) -> None:
        # Rollback logic
        pass

# Register migration
registry = MigrationRegistry()
registry.register(MigrateV1ToV2())
```

### Running Migrations

```python
# Find and apply migrations
path = manager.find_migration_path(current, target)

for migration in path:
    print(f"Applying: {migration.source_version} -> {migration.target_version}")
    manager.apply_migration(migration)

# Or use auto-migrate
manager.migrate_to(target)
```

### Rollback Support

```python
# Rollback to previous version
previous = SchemaVersion(1, 0, 0)
manager.migrate_to(previous)  # Applies down() migrations
```

## Design Patterns

The storage module uses several design patterns:

| Pattern | Class | Purpose |
|---------|-------|---------|
| Strategy | RetentionCriteria | Interchangeable deletion rules |
| Composite | CompositeCriteria | Combine criteria with AND/OR |
| Observer | RetentionObserver | Event notifications |
| Template Method | RetentionPolicy.apply | Standard retention workflow |
| Repository | SnapshotManager | Snapshot storage abstraction |
| Builder | BundleExporter | Configurable bundle creation |
| Registry | MigrationRegistry | Migration registration/lookup |
| Chain of Responsibility | Migration path | Sequential migration execution |

## Best Practices

### Retention

1. Use dry_run mode first to preview deletions
2. Configure appropriate file patterns to avoid deleting important files
3. Add observers for logging and monitoring
4. Set reasonable age/size thresholds based on your storage capacity

### Snapshots

1. Schedule regular snapshots (daily recommended)
2. Keep enough snapshots for disaster recovery (7-10 recommended)
3. Test restoration periodically to verify backup integrity
4. Monitor snapshot sizes to detect unusual growth

### Import/Export

1. Always enable checksum verification for imports
2. Include version metadata in exports
3. Test imported data before deleting source
4. Keep exported bundles in secure, redundant storage

### Versioning

1. Increment MAJOR version for breaking schema changes
2. Always implement both up() and down() migrations
3. Test migrations with sample data before production
4. Back up data before running migrations

## Troubleshooting

### Common Issues

**Retention not deleting files**
- Check file patterns match your files
- Verify age/size thresholds are appropriate
- Use dry_run=True to debug criteria

**Snapshot creation fails**
- Ensure sufficient disk space
- Check source directory exists and is readable
- Verify target directory is writable

**Import checksum mismatch**
- Bundle may be corrupted during transfer
- Re-download or re-transfer the bundle
- Use verify_checksums=False only as last resort

**Migration path not found**
- Ensure all intermediate migrations are registered
- Check version numbers are correct
- Verify registry contains required migrations

## API Reference

See the Python module documentation for complete API details:

- sentinel_ml.storage.retention
- sentinel_ml.storage.snapshot
- sentinel_ml.storage.bundle
- sentinel_ml.storage.versioning

