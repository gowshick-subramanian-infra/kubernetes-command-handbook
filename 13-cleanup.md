# 13: Cleanup

Deleting can't be undone. Check where you are, and what will match, first:

```bash
kubectl config current-context
kubectl get all -n dev -l app=web                       # see what a label matches
kubectl delete deployment web -n dev --dry-run=client   # shows it, deletes nothing
```

## Delete one thing

```bash
kubectl delete pod <pod> -n dev               # a Deployment will create a new one
kubectl delete service web -n dev
kubectl delete deployment web -n dev          # this removes its pods for good
```

## Delete a group

```bash
kubectl delete pods -n dev -l app=web         # by label
kubectl delete -f deployment.yaml -n dev      # everything in a file
```

## Delete a whole namespace

```bash
kubectl delete namespace dev
```

This removes **everything** in `dev`: apps, Secrets, ConfigMaps and storage claims.

## A pod stuck in Terminating

```bash
kubectl describe pod <pod> -n dev             # find out why first
kubectl delete pod <pod> -n dev --grace-period=0 --force
```

Force delete only when you're sure the container has stopped. For databases and other StatefulSets, two copies running at once can damage data.

[Back to topics](README.md#topics)
