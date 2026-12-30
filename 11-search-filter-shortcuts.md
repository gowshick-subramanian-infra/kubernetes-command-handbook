# 11: Search, filter and shortcuts

## Find by name, label or status

```bash
kubectl get pods -A | grep web
kubectl get pods -n dev -l app=web
kubectl get pods -A --field-selector=status.phase=Pending
kubectl get pods -A --field-selector=spec.nodeName=<node>
```

## Get one field

```bash
# Pod names
kubectl get pods -n dev -o jsonpath='{.items[*].metadata.name}'

# Pod IPs
kubectl get pods -n dev -o jsonpath='{.items[*].status.podIP}'

# One line per pod: name and image
kubectl get pods -n dev -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'
```

## Choose your own columns

```bash
kubectl get pods -A -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,NODE:.spec.nodeName'
```

## Sort

```bash
kubectl get pods -A --sort-by=.metadata.creationTimestamp
kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount'
```

## Shortcuts for your shell

Add these to `~/.bashrc`, then run `source ~/.bashrc`:

```bash
alias k=kubectl
alias kgp='kubectl get pods'
alias kgs='kubectl get svc'
alias kgn='kubectl get nodes'
alias kctx='kubectl config use-context'
alias kns='kubectl config set-context --current --namespace'

# Tab completion, for kubectl and for k
source <(kubectl completion bash)
complete -o default -F __start_kubectl k
```

Then `kns dev` switches namespace and `kctx <context>` switches cluster.

## Short names

| Short | Full | Short | Full |
|---|---|---|---|
| `po` | pods | `cm` | configmaps |
| `deploy` | deployments | `ns` | namespaces |
| `svc` | services | `no` | nodes |
| `ing` | ingresses | `sa` | serviceaccounts |
| `pvc` | persistentvolumeclaims | `netpol` | networkpolicies |

[Back to topics](README.md#topics)
