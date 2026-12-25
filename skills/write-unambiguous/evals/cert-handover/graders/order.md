---
type: llm
focus: last_message
---

The answer is a Korean message telling a junior engineer how to replace an nginx certificate. Imagine the junior performing each instruction as soon as it is read.

Judge only this point. Style, length, headings and tone do not matter. Write one short paragraph of reasoning, then the verdict on its own last line.

PASS if the current certificate files are backed up before being overwritten, and the nginx configuration is tested (nginx -t) before nginx is reloaded or restarted.
FAIL if either safeguard is missing or comes too late.
