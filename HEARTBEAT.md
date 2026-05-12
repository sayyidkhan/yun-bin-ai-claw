# HEARTBEAT.md Template

```markdown
# Heartbeat Tasks
# These trigger automatic wake events to check on things periodically

# Check webapp for pending messages from Sayyid
- name: webapp-poll
  schedule: every 30 seconds
  action: Check https://cmtsejxs.gensparkclaw.com/api/internal/pending for new messages
  note: When messages found, respond via POST /api/internal/reply
```
