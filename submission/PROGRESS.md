# SSED ESE Set B — Project Progress Tracker

## Milestone Status

| Phase | Description | Status | Notes |
|---|---|---|---|
| Phase 1 | Repository & Environment Inspection | Completed | Fork `aaaanushka/SSED-ESE-Set-B`, Kind cluster `kind-ssed-lab` Ready |
| Phase 2 | Docker Containerization (Q1) | Completed | Built, tested locally via Compose, pushed to Docker Hub (`anushkajai/food-ordering-*`) |
| Phase 3 | Kubernetes Deployment (Q1) | Completed | Deployed `food-ordering` namespace, ConfigMap, Secret, Bound PVC, MySQL, Backend, Frontend |
| Phase 4 | Application Testing (Q1) | Completed | Verified `/api/menu`, `/api/orders`, `/health`, `/actuator/health` (MySQL `UP`), `/actuator/prometheus` |
| Phase 5 | Prometheus Monitoring & PromQL (Q2) | Completed | Deployed Prometheus + `kube-state-metrics`; target `UP`; all 3 PromQL queries verified |
| Phase 6 | Grafana Dashboard (Q2) | Completed | Provisioned `Food Ordering Application Performance` (4 panels) + exported JSON |
| Phase 7 | Grafana Alerting (Q2) | Completed | `High P95 HTTP Latency (>1s for 2m)` with minimum-traffic guard triggered to `Firing` |
| Phase 8 | Screenshots & Evidence | Completed | All 22 genuine PNGs (`01`–`22`) captured & visually verified in `submission/evidence/` |
| Phase 9 | Complete Documentation (`README.md`) | Completed | Updated with Student Name (`Anushka Jaiswal`), Roll Number (`202401100400044`), and full setup |
| Phase 10 | Final Validation (100-Mark Matrix) | Completed | All YAML dry-run validated, 100/100 marks verified in `submission/VERIFICATION_MATRIX.md` |
| Phase 11 | GitHub Submission & PR | Pushed to Fork — PR Pending User Click | Commit `68ac7d6` pushed to `aaaanushka/SSED-ESE-Set-B:master`; `gh` CLI unavailable so PR requires GitHub web UI |
| Phase 12 | Final Moodle PDF Report | Generated & Verified (PR URL will be added once created) | `submission/SSED_ESE_Set_B_Report.pdf` (27 pages, 1.51 MB) & editable HTML generated |

## Action Required
Open the GitHub Compare URL below while signed in as `aaaanushka`, paste the title & description from `submission/PR_DESCRIPTION.md`, click **Create pull request**, and reply once created so I can verify the PR URL and embed it into `README.md` and the final PDF.
