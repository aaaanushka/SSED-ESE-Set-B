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
| Phase 9 | Complete Documentation (`README.md`) | Completed | All 22 required sections written in `README.md` |
| Phase 10 | Final Validation (100-Mark Matrix) | Completed | All YAML dry-run validated, 100/100 marks verified in `submission/VERIFICATION_MATRIX.md` |
| Phase 11 | GitHub Submission & PR | Waiting for Student Details | Need Student Name & University Roll Number |
| Phase 12 | Final Moodle PDF Report | Waiting for Student Details | Need Student Name & University Roll Number |

## Action Required
Provide your **Student Name** and **University Roll Number** to generate `submission/SSED_ESE_Set_B_Report.pdf` and finalize the GitHub commit, push, and Pull Request description.
