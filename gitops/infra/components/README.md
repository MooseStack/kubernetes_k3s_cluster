# Infrastructure components

Cluster infrastructure components belong in this directory. Components may be
managed with Helm, Kustomize, or plain Kubernetes manifests.

- [cert-manager](cert-manager): certificate management from the upstream
  [cert-manager Helm chart](https://cert-manager.io/docs/installation/helm/).
- [external-secrets-operator](external-secrets-operator): External Secrets Operator from the
  upstream [External Secrets Helm chart](https://external-secrets.io/latest/introduction/overview/),
  with the Bitwarden SDK server enabled. 
    - ArgoCD is set to ignoreDifference, to allow you to manually modify:
    - Set ClusterSecretStore `bitwarden-secretstore` value for `organizationID` and `projectID`
    - Set Secret `bitwarden-auth-token` value for `token`
- [headlamp](headlamp): Kubernetes web UI from the upstream
  [Headlamp Helm chart](https://headlamp.dev/).
- [cloudnative-pg](cloudnative-pg): PostgreSQL operator from the upstream
  [CloudNativePG Helm chart](https://cloudnative-pg.io/).
- [snapshot-controller](snapshot-controller): Kubernetes snapshot controller and
  CRDs, required by VolSync.
- [volsync](volsync): persistent volume replication and backup from the upstream
  [VolSync Helm chart](https://volsync.readthedocs.io/).
