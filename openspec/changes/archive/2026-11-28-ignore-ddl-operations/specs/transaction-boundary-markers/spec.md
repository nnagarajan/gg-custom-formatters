# Spec Delta

## ADDED Requirements

### Requirement: DDL events are ignored
When GoldenGate delivers a DDL event, whatever its operation type, object type or the marker field flags, the formatter SHALL NOT fail because of the event and SHALL NOT write a marker for it. It SHALL log the operation type, object type and object name at debug level. Truncates delivered as operations in a transaction are covered by "Abend on truncate".

#### Scenario: Alter table does not abend
- **WHEN** an ALTER on table ORCLPDB.APPUSER.ORDERS with the text `ALTER TABLE "APPUSER"."ORDERS" ENABLE ROW MOVEMENT` is delivered as a DDL event
- **THEN** the formatter does not fail and no marker is written for the event

#### Scenario: Other schema-changing DDL does not abend
- **WHEN** an ALTER, DROP or RENAME on a table or materialized view is delivered as a DDL event
- **THEN** the formatter does not fail

#### Scenario: Markers continue after DDL
- **WHEN** a DDL event on APPUSER.ORDERS is followed by a delivery with one insert on APPUSER.ORDERS
- **THEN** the delivery produces its normal marker, with `event_count` 1 and ORDERS = 1

#### Scenario: DDL event is logged
- **WHEN** debug logging is enabled for the formatter and an ALTER on table ORCLPDB.APPUSER.ORDERS is delivered as a DDL event
- **THEN** a debug log entry contains ALTER, TABLE and ORCLPDB.APPUSER.ORDERS
