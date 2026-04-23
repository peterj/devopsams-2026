---
name: post-incident
description: >
  Run a post-incident checklist after resolving a Kubernetes issue.
  Verifies the fix is working, checks for similar risks in the namespace,
  and produces a structured incident summary.
---

# Post-Incident Checklist

Use this skill after an incident has been resolved to verify the fix and document what happened.

## Steps

### 1. Verify the Fix
- Confirm the affected pod(s) are now in `Running` state with 0 restarts (recent)
- Check that the pod has been running for at least 30 seconds without restarting
- Run `kubectl get events --sort-by=.lastTimestamp` to confirm no new error events

### 2. Check for Similar Risks
- List all deployments in the same namespace
- For each deployment, check if resource limits look suspiciously low relative to requests
- Flag any containers without resource limits set at all
- Report findings as a risk summary

### 3. Produce Incident Summary
Generate a structured summary with these sections:

```
## Incident Summary
- **Service affected**: <name>
- **Namespace**: <namespace>
- **Symptom**: <what was observed, e.g., CrashLoopBackOff>
- **Root cause**: <what was wrong, e.g., memory limit 64Mi too low for workload>
- **Resolution**: <what was changed, e.g., increased memory limit to 512Mi>
- **Time to resolve**: <if known>
- **Similar risks found**: <yes/no, details>
```

### 4. Recommendations
Based on findings, suggest:
- Whether to set up alerts for resource pressure in this namespace
- Whether other services need resource limit reviews
- Any follow-up tasks (e.g., updating Helm values, adding to runbook)
