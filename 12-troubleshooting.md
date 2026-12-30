# 12: Troubleshooting

## First checks, in order

```bash
kubectl get pods -n dev -o wide                       # 1. what state is it in?
kubectl describe pod <pod> -n dev                     # 2. what do the events say?
kubectl logs <pod> -n dev                             # 3. what does the app say?
kubectl logs <pod> -n dev --previous                  # 4. what did it say before it crashed?
kubectl get events -n dev --sort-by=.lastTimestamp    # 5. what else happened?
kubectl exec -it <pod> -n dev -- /bin/sh              # 6. look inside
```

## Common errors

| Error | Usual cause | Look at |
|---|---|---|
| `CrashLoopBackOff` | The app starts and exits | `logs --previous`, exit code in `describe` |
| `ImagePullBackOff`, `ErrImagePull` | Wrong image or tag, or no registry login | Events in `describe` |
| `Pending` | Not enough CPU or memory, a taint, or an unbound PVC | Events in `describe` |
| `FailedScheduling` | No node fits the pod | Requests, taints, affinity |
| `CreateContainerConfigError` | Missing ConfigMap or Secret | Events in `describe` |
| `OOMKilled` | Went over the memory limit | Last State in `describe`, `kubectl top pod` |
| `Running` but not Ready | Readiness probe is failing | Events in `describe` |
| `Forbidden` | Missing permission | `kubectl auth can-i`, see [RBAC](09-rbac.md) |
| `NotFound` | Wrong name or namespace | `kubectl get <type> -A` |
| Node `NotReady` | Kubelet stopped, disk full, or network down | `kubectl describe node <node>` |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Finished normally |
| 1 | The app reported an error |
| 126, 127 | The command can't run, or wasn't found |
| 137 | Killed. Often out of memory, or it didn't stop in time |
| 143 | Asked to stop, and it did |

## A pod won't start

```bash
kubectl describe pod <pod> -n dev | grep -A 15 Events
kubectl get pod <pod> -n dev -o jsonpath='{.status.containerStatuses[*].state}'
```

## A pod keeps restarting

```bash
kubectl logs <pod> -n dev --previous
kubectl get pod <pod> -n dev -o jsonpath='{.status.containerStatuses[*].lastState.terminated}'
```

## The Service doesn't answer

```bash
kubectl get pods -n dev -l app=web                                     # Ready?
kubectl get endpointslices -n dev -l kubernetes.io/service-name=web    # any addresses?
kubectl get service web -n dev -o jsonpath='{.spec.selector}'          # same labels as the pods?
kubectl get networkpolicy -n dev                                       # anything blocking it?
```

## A node has a problem

```bash
kubectl get nodes
kubectl describe node <node> | grep -A 10 Conditions
kubectl get pods -A -o wide --field-selector=spec.nodeName=<node>
```

Then on the node: `sudo journalctl -u kubelet --no-pager | tail -50`

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                             FROM PROBLEM TO CAUSE
================================================================================

[ 1. A POD HAS A PROBLEM ]
==========================
Purpose: Let the status choose the command.

  kubectl get pods -n dev -o wide
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Read the Status                                                           │
│      Pending, ImagePullBackOff   : read the events in describe               │
│      CreateContainerConfigError  : ConfigMap or Secret is missing            │
│      CrashLoopBackOff            : logs --previous, and the exit code        │
│      OOMKilled                   : memory limit is too low, or a leak        │
│      Running, not Ready          : the readiness probe is failing            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Read the Events                                                           │
│    - kubectl describe pod <pod> -n dev                                       │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Read the Logs                                                             │
│    - kubectl logs <pod> -n dev --previous                                    │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Fix and Check                                                             │
│    - Change the Deployment, not the pod. Then look at the pods again.        │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. THE SERVICE DOESN'T ANSWER ]
=================================
Purpose: Follow the traffic.

  THE PODS ARE RUNNING
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Are the Pods Ready?                                                       │
│    - kubectl get pods -n dev -l app=web                                      │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Any Addresses Behind the Service?                                         │
│    - kubectl get endpointslices -n dev -l kubernetes.io/service-name=web     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Same Labels?                                                              │
│    - Compare the Service selector with the pod labels.                       │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Anything Blocking It?                                                     │
│    - kubectl get networkpolicy -n dev                                        │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

[Back to topics](README.md#topics)
