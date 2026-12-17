# Ajrly AI application setup inventory

This inventory records the Ajrly Talos cluster only. The separate `lab-home-gitops`
repository is for the Dev Homelab cluster and is not part of this deployment.

| Application | Planned version | Public URL | Internal endpoint | Dependencies | Persistent data |
| --- | --- | --- | --- | --- | --- |
| Hermes Agent | `v0.21.3` | none | `hermes.ai.svc.cluster.local:8642` | OpenAI/Anthropic secrets; Paperclip adapter | `proxmox-data` RWO home/config and session files |
| Paperclip | `v2026.916.1` | `paperclip.ajrly.com` | `paperclip.ai.svc.cluster.local:3100` | isolated PostgreSQL database/role; Hermes gateway | workspace PVC (`proxmox-data`) and database in CNPG |
| Dify | `v1.17.1` | `dify.ajrly.com` | web/API services in `ai`; internal plugin/sandbox services | isolated PostgreSQL database with pgvector; shared Redis broker; external provider keys | uploads/plugin state and Redis persistence as required by Dify |
| Autensa (Mission Control) | `v2.5.1` | `autensa.ajrly.com` | `autensa.ai.svc.cluster.local:4000` | existing OpenClaw gateway | SQLite/workspace PVC (`proxmox-data`) |

Versions are candidates from current upstream releases and must be rechecked against
image digests and rendered manifests before merge. Public URLs use the existing
Ajrly wildcard TLS certificate and Cloudflare tunnel publisher. UIs still require
application login; Cloudflare Access should add an email allow-list gate where
it does not block machine API calls.

## Known cluster contracts

- Shared `redis-1.redis.svc.cluster.local:6379` uses DB 0 for Dify and DB 1 for Celery. Harbor owns DBs 2, 5, 6 and 7.
- The Ajrly `ai` namespace enforces restricted Pod Security. Application pods
  must disable service-account token mounting, use non-root with RuntimeDefault
  seccomp, explicit modest resource bounds, and node label `workload=platform`
  only where the measured placement allows it. Stateful scheduling should prefer
  `workload=stateful`; both labels are present on actual cluster nodes.
- `proxmox-data` is the default RWO storage class with WaitForFirstConsumer and
  Retain. Persistent claims are tied to the single Proxmox host/storage pool.
- PostgreSQL is the existing CNPG cluster in namespace `postgres`, with TLS-required
  services and per-database roles. App pods need the established
  `homelab.nasraldin.com/database-client=true` label and matching NetworkPolicy.
