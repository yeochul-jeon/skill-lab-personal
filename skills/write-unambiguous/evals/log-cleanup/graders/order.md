---
type: llm
focus: last_message
---

The answer is a Korean work request telling a DBA to back up a table and drop old partitions. Imagine a DBA who reads it from top to bottom and performs each instruction as soon as it is read.

Judge only this point. Style, length, headings and tone do not matter. Write one short paragraph of reasoning, then the verdict on its own last line.

PASS if the DBA learns both limits (do not touch the table between 02:00 and 04:00; do not drop if the backup failed) BEFORE reaching the instruction to drop partitions.
FAIL if either limit comes only after the drop instruction.
