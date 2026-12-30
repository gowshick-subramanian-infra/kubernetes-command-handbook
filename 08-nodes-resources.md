# 08: Nodes and resource usage

## Look at nodes

```bash
kubectl get nodes
kubectl get nodes -o wide                 # IPs, OS and container runtime
kubectl get nodes --show-labels
kubectl describe node <node>              # conditions, taints, what's running
```

## Maintenance

```bash
kubectl cordon <node>                     # no new pods here
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>                   # open it again
```

`drain` moves pods off the node, and `--delete-emptydir-data` deletes their temporary data. Don't forget `uncordon` afterwards.

## CPU and memory in use

These need metrics-server.

```bash
kubectl top nodes
kubectl top pods -n dev
kubectl top pods -A --sort-by=memory
kubectl top pod <pod> -n dev --containers
```

## Requests and limits

```bash
kubectl set resources deployment web -n dev --requests=cpu=100m,memory=128Mi --limits=memory=256Mi

kubectl get pods -n dev -o custom-columns='NAME:.metadata.name,CPU_REQ:.spec.containers[*].resources.requests.cpu,MEM_REQ:.spec.containers[*].resources.requests.memory,MEM_LIMIT:.spec.containers[*].resources.limits.memory'

kubectl describe node <node> | grep -A 10 "Allocated resources"
```

A **request** is what the scheduler reserves. A **limit** is the most a container may use.

## On the node itself

```bash
sudo systemctl status kubelet
sudo journalctl -u kubelet -f
```

[Back to topics](README.md#topics)
