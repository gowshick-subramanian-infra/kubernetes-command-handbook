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

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                        TAKE A NODE OUT FOR MAINTENANCE
================================================================================

[ 1. EMPTY THE NODE ]
=====================
Purpose: Move the pods away safely.

  A NODE NEEDS WORK
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Look First                                                                │
│    - kubectl describe node <node>                                            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Close It                                                                  │
│    - kubectl cordon <node>                                                   │
│    - No new pods are placed here. Running pods stay.                         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Move the Pods                                                             │
│    - kubectl drain <node> --ignore-daemonsets --delete-emptydir-data         │
│    - This deletes the temporary (emptyDir) data of those pods.               │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. BRING IT BACK ]
====================
Purpose: Open the node again.

  THE WORK IS DONE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Check the Node                                                            │
│    - kubectl get nodes                                                       │
│    - It should be Ready.                                                     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Open It                                                                   │
│    - kubectl uncordon <node>                                                 │
│    - Forget this, and the node stays empty.                                  │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

[Back to topics](README.md#topics)
