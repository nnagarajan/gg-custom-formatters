# Proposal

## Why

Replicat rep3 abended on 2026-11-26 when `ALTER TABLE "APPUSER"."ORDERS" ENABLE ROW MOVEMENT` reached the formatter. The formatter inherits GoldenGate's `JsonFormatter.ddlOperation`, which throws a `NullPointerException` for `ALTER`, `DROP` and `RENAME` on a table or materialized view. Restarting replays the same record and abends again, and no markers are published while rep3 is down.

## What Changes

- DDL events delivered to the formatter no longer abend Replicat. The formatter logs each one at debug level and otherwise ignores it.
- DDL still produces no marker. Marker contents and all formatter properties are unchanged.
- Truncates delivered as operations in a transaction still abend.
- Unit tests cover DDL handling, and the README's known issue is marked resolved.

Out of scope: publishing DDL to Kafka, and changing Extract or Replicat `DDL` parameters. The fix does not depend on a `DDL EXCLUDE` filter.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `transaction-boundary-markers`: add a requirement that DDL events are ignored without abending Replicat or writing a marker.

## Impact

- **Code**: `TransactionBoundaryEventJsonFormatter` and its test class. No new dependencies and no `pom.xml` changes.
- **Docs**: the `JsonFormatter.ddlOperation` entry in README "Known Issues".
- **Operations**: deploy the new jar and restart rep3. If the DDL record at trail position 19/47263390 has not already been filtered or skipped, Replicat should process it normally after the restart.
- **Consumers**: no change.
