# System architecture

The system has a React web application, a Java application API, and a Python prediction API.
PostgreSQL stores application records. Hanko manages sign-in.

## Application boundary

```mermaid
flowchart LR
  User[Patient, doctor, or administrator] -->|HTTPS| Web[React web app]
  Web -->|Sign-in| Hanko[Hanko]
  Web -->|Same-origin API with session token| Backend[Spring Boot backend]
  Backend -->|Session validation| Hanko
  Backend -->|Prediction HTTP API| Model[FastAPI prediction service]
  Backend -->|SQL over TLS in deployment| Database[(PostgreSQL)]
  Model --> Assets[Reviewed classifier and parser assets]
```

The frontend calls the backend. The backend enforces account, role, consent, and resource access
rules. The prediction service owns parsing and prediction; it does not connect to the application
database. See [application flows](../flows/) for the interactions within these boundaries.

## Deployment boundary

```mermaid
flowchart TB
  Browser[Browser] -->|HTTPS| Edge[Cloudflare edge]
  Edge -->|Outbound tunnel connection| Tunnel
  subgraph Oracle[Oracle K3s]
    Tunnel[cloudflared] -->|HTTP| Gateway[Traefik Gateway]
    Gateway --> FE[Dev and production frontends]
    FE -->|Environment API| BE[Dev and production backends]
    Gateway --> Identity[Hanko public routes]
    Gateway --> Tools[Grafana and Argo CD]
    Tools -->|OIDC sign-in| Authelia[Authelia]
  end
  subgraph Proxmox[Proxmox K3s]
    Models[Dev and production prediction services]
    DB[(PostgreSQL)]
    Vault[Local Vault]
    Metrics[Prometheus]
  end
  BE -->|HTTP over Tailscale| Models
  BE -->|TLS over Tailscale| DB
```

Oracle and Proxmox are separate Kubernetes clusters. Each has its own Argo CD configuration. Dev and
production use separate application services and database credentials. Their databases share a
PostgreSQL instance and its availability.

Cloudflare terminates public HTTPS. The outbound tunnel reaches Traefik without opening OCI inbound
web ports. Tailscale carries private administration and cross-cluster access. Product API calls use
Hanko authentication. Platform tools use Authelia with OpenID Connect (OIDC). These are separate
identity flows.

## Secrets and monitoring

Oracle's External Secrets Operator reads selected values from OCI Vault. Proxmox has a local Vault
and its own External Secrets Operator. Secret values stay outside Git. The OCI instance identity is
shared at virtual-machine level; the
[operations guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-gitops/tree/main/docs/operations)
document its access limits.

Prometheus collects metrics, and Grafana displays them. The observability stack also collects logs
and sampled traces. Application instrumentation uses fixed routes and stage names to avoid recording
symptom text or request payloads. Sampling and best-effort delivery mean that some requests have no
retained trace.

## Implementation guides

- [GitOps cluster sources](https://github.com/Disease-Prediction-ASET26/disease-prediction-gitops/tree/main/clusters):
  declared placement and resources.
- [GitOps operations](https://github.com/Disease-Prediction-ASET26/disease-prediction-gitops/tree/main/docs/operations):
  routing, identity, secrets, observability, and recovery.
- [Infrastructure guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-infra/tree/main/docs):
  Oracle resources, private access, and resource limits.
- [Service guides](../repositories/): runtime configuration and instrumentation details.
