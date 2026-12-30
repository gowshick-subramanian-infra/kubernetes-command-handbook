# 10: Helm

Helm installs apps from packages called **charts**. An installed chart is a **release**.

## Repositories

```bash
helm repo add <repo> <url>
helm repo update
helm repo list
helm search repo <word>
```

## Install and upgrade

```bash
helm show values <repo>/<chart> > values.yaml          # the settings you can change
helm template <release> <repo>/<chart> -f values.yaml  # see the YAML first
helm install <release> <repo>/<chart> -n dev --create-namespace -f values.yaml
helm upgrade <release> <repo>/<chart> -n dev -f values.yaml
```

## Check and roll back

```bash
helm list -n dev
helm status <release> -n dev
helm get values <release> -n dev
helm history <release> -n dev
helm rollback <release> <revision> -n dev
```

## Remove

```bash
helm uninstall <release> -n dev
```

[Back to topics](README.md#topics)
