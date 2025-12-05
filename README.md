# devops-day-to-day-checklist
A practical DevOps day-to-day checklist with real troubleshooting steps, mini explanations, and workflows used in actual engineering teams.

## 1.  Fix broken pipelines
   - Check the console output to see exactly where it failed
   - Review recent commits for wrong parameters
   - Update configs or pipeline steps
   - Turn the pipeline green again
--- 
## 2. Investigate slow pipelines
 - Check which stage takes the longest
 -  Look for heavy tests or unnecessary steps
 - Cache dependencies if possible
 - Improve pipeline speed
---
## 3. Deploy code safely
- Read deployment logs for warnings/errors
- Verify environment variables + secrets
- Run smoke tests right after deploy
- Make sure the release didn’t break anything
---
## 4. Debug crashing Kubernetes pods
- Start with kubectl logs to see the error
- Check kubectl describe for events (OOM, pull errors, config issues)
- Restart pod or rollout again
- Stabilize the service ASAP
---
## 5. Fix high CPU/Memory usage
- Check pod metrics
- Identify which container is consuming too much
- Adjust resource limits/requests
- Scale the service if needed
---
## 6. Monitor dashboards to catch issues early
- Look for spikes, latency, or error-rate jumps
- Verify what alert triggered
- Investigate the source before users notice
- Prevent outages silently
---
## 7. Debug failed deployments
- Compare old vs new config
- Look for missing env vars or bad image tags
- Rollback if needed
- Apply a clean redeploy
---
## 8. Automate repetitive tasks
- Spot tasks you repeat daily
- Write scripts or automation jobs
- Test automation safely
- Reduce manual effort for the team
---
## 9. Handle outages quickly
- Check logs + metrics to identify what broke
- Confirm if it’s deploy, config, or resource issue
- Rollback, patch, or restart services
- Restore service before impact grows
---
## 10. Optimize cloud costs
- Remove unused or oversized resources
- Tune autoscaling + right-size machines
- Shift to cheaper storage/compute where safe
- Keep cost low without hurting performance
