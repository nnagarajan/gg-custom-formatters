# Tasks

## 1. Ignore DDL events

- [x] 1.1 In `TransactionBoundaryEventJsonFormatterTest`, add tests for "Alter table does not abend", "Other schema-changing DDL does not abend" (ALTER, DROP and RENAME, each on TABLE and MATERIALIZED_VIEW) and "Markers continue after DDL". Call `ddlOperation` without calling `init`, and cover both marker flags on and both off. Verify with `mvn test` that the new tests fail with the `NullPointerException` from `JsonFormatter.ddlOperation`.
- [x] 1.2 In `TransactionBoundaryEventJsonFormatter`, override `ddlOperation(DsOperation.OpType, ObjectType, String, String)` next to `metaDataChanged`, following design.md Decisions 1-3: log the operation type, object type and object name with `logger.debug`, do not call `super`, and do not clear the key cache. Add Javadoc saying why `super` is not called. Verify all tests pass with `mvn test`.
- [x] 1.3 In README "Known Issues", mark the `JsonFormatter.ddlOperation` entry as resolved. Explain the cause and the override in the style of the `metaDataChanged` entry, and keep the original log. State that DDL produces no marker and that `DDL EXCLUDE` is not needed to avoid this error. Verify with `git diff README.md` that the existing log is intact and no other section changed.

## 2. Integration check

- [x] 2.1 Run `mvn clean package` and verify that all tests pass and `target/gg-custom-formatters-1.0-SNAPSHOT.jar` contains the updated class, with no `pom.xml` changes. Run `openspec validate ignore-ddl-operations --strict` and verify it passes.
- [ ] 2.2 Manual, on rep3: deploy the jar, enable debug logging for `com.technext` (see README), and restart. Use the pending record at 19/47263390 if it is still there. Otherwise run a new `ALTER TABLE` on APPUSER.ORDERS, with no Extract or Replicat filter that would exclude it. Verify that the log shows the formatter's debug message with ALTER, TABLE and the object name, and that Replicat stays running past the DDL position. Then commit one insert on APPUSER.ORDERS and verify that its marker reaches Kafka with the expected counts.
