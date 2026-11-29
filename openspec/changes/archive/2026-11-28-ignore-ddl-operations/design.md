# Design

## Context

See proposal.md for motivation. These findings come from the GoldenGate 21.4.0.0.0.002 bytecode:

- `JsonFormatter.ddlOperation` calls `jsonSchemaGenerator.metadataChange(objectName)` when `NgUtil.ddlOperationRequiresSchemaChange` is true: `ALTER`, `DROP` or `RENAME` on a `TABLE` or `MATERIALIZED_VIEW`. Other DDL returns without doing anything.
- The `JsonFormatter` constructor sets `jsonSchemaGenerator` to null. `JsonOpFormatter` and `JsonRowFormatter` assign it, but this formatter extends `JsonFormatter` directly, so it stays null.
- Only `JsonFormatter.ddlOperation` and `JsonFormatter.metaDataChanged` read the field in that class. `metaDataChanged` is already overridden.
- `NgFormattedOutputHandler.ddlOperation` turns any exception from the formatter into `Status.ABEND`. `KafkaHandler.ddlOperation` returns that status.

## Goals / Non-Goals

**Goals:**
- Remove the remaining call from this formatter into the null schema generator.

**Non-Goals:**
- Generating JSON schemas.
- Changing key resolution or cache invalidation.

## Decisions

### 1. Override `ddlOperation` and do not call `super`

The inherited method only maintains generated JSON schemas, which this formatter does not produce. The override logs and returns, for every operation and object type. As with `metaDataChanged`, it does not call the parent method.

Alternatives:
- **Create a schema generator in `init`**: adds state the formatter never uses, and fails if `init` was not called.
- **Catch the exception from `super`**: hides unrelated failures and still makes a call known to fail.
- **Use only `DDL EXCLUDE`**: every deployment would depend on its configuration, and the formatter would still be broken.

### 2. Leave the key cache to `metaDataChanged`

`ddlOperation` does not clear the key cache. `createDDLOperation` does not fire `metaDataChanged`. Instead, `UserExitDataSource.newTableMetaData` fires it when the stored definition is missing or differs from the new one. The comparison covers the pseudo-key flag and the columns, including each column's index, name and `isKeyCol`. A primary-key-only change is therefore detected when GoldenGate supplies the new definition, and the existing override clears the cache.

The log line "Invalidating table metadata from cache" is not evidence of this event. It comes from `TargetMetaDataStore`, a separate cache.

Alternative: also clear the cache in `ddlOperation`. This is harmless but redundant, and the requested behavior is a no-op.

### 3. Log identifiers, not the DDL text

The debug message contains the operation type, object type and object name. It omits the DDL text because some statements can contain secrets, such as `IDENTIFIED BY`. GoldenGate's own debug log already includes the text when that logging is enabled.

## Risks / Trade-offs

- [Consumers cannot see DDL in the marker stream] → Same as today. Publishing DDL would be a separate change.
- [`TRUNCATE TABLE` captured as DDL does not reach the truncate check in `formatOp`] → Existing gap. The inherited method already ignores every type except `ALTER`, `DROP` and `RENAME`, so this change does not widen it. Truncates delivered as operations in a transaction still abend.
- [GoldenGate does not supply a new definition after DDL] → The cached key columns stay in use. The native code that decides when to send definitions was not inspected. The integration check runs DML after the DDL.
- [Nullability is not confirmed to be part of the metadata comparison] → It only affects the one-time nullable-column warning. NULL key values still abend when `markerKeys=true`.

## Migration Plan

1. Build the jar, deploy it to rep3 and restart Replicat.
2. If the record at 19/47263390 is still pending, check that Replicat moves past it. If it was filtered or skipped, use a new DDL statement for the check, with no filter that would exclude it from rep3.
3. To roll back, restore the previous jar. Before restarting, make sure DDL that triggers the error is excluded in Replicat, or the abend can return.
