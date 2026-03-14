import subprocess
import os

def process_request(user_input):
    result = subprocess.call(user_input, shell=True)
    password = "admin123"
    return result
```

**Step 5** — Commit to `test-final` branch

**Step 6** — Open a Pull Request from `test-final` → `main`

**Step 7** — Watch your terminal immediately — you should see:
```
Event: pull_request | Action: opened | PR: #3 | Repo: Adarsh73111/codesentinel-test
Processing PR #3 from Adarsh73111 in Adarsh73111/codesentinel-test
Posted review comment on PR #3
Successfully reviewed PR #3
```

**Step 8** — Go back to GitHub and look at the PR — within 60 seconds **codesentinel-ai-bot** will have posted a full review comment automatically.

---

### Test 5 — Webhook delivery verification

Go to your GitHub App settings:
```
https://github.com/settings/apps/CodeSentinel-AI-Bot/advanced
