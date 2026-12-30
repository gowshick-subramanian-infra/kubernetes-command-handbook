# 02: Pods

## List and inspect

```bash
kubectl get pods -n dev
kubectl get pods -n dev -o wide       # adds IP and node
kubectl get pods -n dev --watch       # keep watching for changes
kubectl describe pod <pod> -n dev     # state, exit code, probes, events
kubectl get pod <pod> -n dev -o yaml
```

## Logs

```bash
kubectl logs <pod> -n dev
kubectl logs <pod> -n dev -f                  # follow
kubectl logs <pod> -n dev --previous          # the container that crashed
kubectl logs <pod> -n dev -c <container>      # one container
kubectl logs <pod> -n dev --tail=50 --since=10m
kubectl logs -l app=web -n dev                # all pods with a label
```

## Run commands inside

```bash
kubectl exec -it <pod> -n dev -- /bin/sh      # open a shell, or try /bin/bash
kubectl exec <pod> -n dev -- ls -l /usr/share/nginx/html
```

## Copy files

```bash
kubectl cp dev/<pod>:/etc/nginx/nginx.conf ./nginx.conf    # needs tar in the container
```

## Debug

```bash
# The image has no shell? Attach a container that has one.
kubectl debug -it <pod> -n dev --image=busybox:1.36 --target=<container>

# A temporary pod that deletes itself
kubectl run tmp -n dev --rm -it --restart=Never --image=busybox:1.36 -- sh
```

[Back to topics](README.md#topics)
