# 01: Cluster, context and namespaces

A **context** is a saved combination of cluster, user and namespace.

## Cluster

```bash
kubectl cluster-info                  # API server and DNS addresses
kubectl version                       # client and server versions
kubectl api-resources                 # every resource type and its short name
```

## Context

```bash
kubectl config current-context        # which cluster am I on?
kubectl config get-contexts           # all saved contexts, * marks the current one
kubectl config use-context <context>  # switch
```

## Namespaces

```bash
kubectl get namespaces
kubectl create namespace dev
kubectl get pods -n dev               # work in one namespace
kubectl get pods -A                   # look in all of them

# Make dev the default, so you can leave out -n dev
kubectl config set-context --current --namespace=dev
```

Deleting a namespace deletes everything in it. See [Cleanup](13-cleanup.md).

[Back to topics](README.md#topics)
