<p align="center">
  <img src="assets/intro.svg" alt="Terminal listing the topics in this repo, from cluster and context to cleanup" width="860">
</p>

# Kubernetes commands, topic by topic

Everyday `kubectl` commands, grouped by the job you're doing. Each page is short, and every command can be copied as it is.

## Topics

| # | Topic | What's inside |
|---|---|---|
| 01 | [Cluster, context and namespaces](01-cluster-context-namespaces.md) | Where am I, and how do I switch? |
| 02 | [Pods](02-pods.md) | List, describe, logs, shell, copy files, debug |
| 03 | [Deployments, YAML and labels](03-deployments-yaml-labels.md) | Create, scale, update, roll back, apply, select |
| 04 | [Services and networking](04-services-networking.md) | Services, Ingress, DNS, network policies |
| 05 | [ConfigMaps and Secrets](05-configmaps-secrets.md) | Create, view, decode, edit |
| 06 | [Storage](06-storage.md) | PV, PVC, StorageClass |
| 07 | [Jobs and CronJobs](07-jobs-cronjobs.md) | Run once, run on a schedule |
| 08 | [Nodes and resource usage](08-nodes-resources.md) | Drain, cordon, CPU and memory |
| 09 | [RBAC](09-rbac.md) | Roles, bindings, checking access |
| 10 | [Helm](10-helm.md) | Install, upgrade, roll back charts |
| 11 | [Search, filter and shortcuts](11-search-filter-shortcuts.md) | grep, jsonpath, custom columns, aliases |
| 12 | [Troubleshooting](12-troubleshooting.md) | Common errors, first checks, fixes |
| 13 | [Cleanup](13-cleanup.md) | Delete safely |

## How to read the commands

- The examples use an app called `web` in a namespace called `dev`.
- Replace anything in `<angle brackets>` with your own value.
- `-n dev` picks the namespace. Leave it out to use your current one.

## Check before you change anything

```bash
kubectl config current-context
```

Many mistakes are the right command on the wrong cluster.

## Related

- [cka-exam-preparation-notes](https://github.com/gowshick-subramanian-infra/cka-exam-preparation-notes): CKA notes, a home lab guide and troubleshooting scenarios
- [Official kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
