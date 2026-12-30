# 05: ConfigMaps and Secrets

## ConfigMaps

```bash
kubectl create configmap app-config -n dev --from-literal=ENV=dev --from-literal=LOG_LEVEL=info
kubectl create configmap app-file -n dev --from-file=app.properties
kubectl get configmaps -n dev
kubectl get configmap app-config -n dev -o yaml
kubectl edit configmap app-config -n dev
```

Pods that use a ConfigMap as environment variables only see a change after a restart:

```bash
kubectl rollout restart deployment/web -n dev
```

## Secrets

```bash
kubectl create secret generic db-secret -n dev --from-literal=username=admin --from-literal=password=<password>
kubectl create secret tls web-tls -n dev --cert=tls.crt --key=tls.key
kubectl get secrets -n dev
kubectl describe secret db-secret -n dev      # names and sizes, not values
```

## Read a Secret value

```bash
kubectl get secret db-secret -n dev -o jsonpath='{.data.password}' | base64 -d
```

**Base64 is not encryption.** Anyone who can read the Secret can read the password. Don't commit Secret YAML to Git, and remember that a password typed in a command stays in your shell history.

[Back to topics](README.md#topics)
