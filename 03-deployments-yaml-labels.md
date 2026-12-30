# 03: Deployments, YAML and labels

## Create and scale

```bash
kubectl create deployment web --image=nginx:1.27 -n dev
kubectl get deployments -n dev
kubectl describe deployment web -n dev
kubectl scale deployment web --replicas=5 -n dev
```

## Update and roll back

```bash
kubectl set image deployment/web nginx=nginx:1.28 -n dev
kubectl rollout status deployment/web -n dev
kubectl rollout history deployment/web -n dev
kubectl rollout undo deployment/web -n dev       # back to the previous version
kubectl rollout restart deployment/web -n dev    # new pods, same version
```

In `nginx=nginx:1.28`, the first `nginx` is the **container** name.

If the app is deployed through GitOps, roll back in Git. Otherwise the tool may put the broken version back.

## Work with YAML

```bash
kubectl create deployment web --image=nginx:1.27 --dry-run=client -o yaml > deployment.yaml
kubectl diff -f deployment.yaml -n dev           # what would change?
kubectl apply -f deployment.yaml -n dev
kubectl get deployment web -n dev -o yaml
kubectl explain deployment.spec.strategy         # field help in the terminal
```

## Labels and selectors

```bash
kubectl get pods -n dev --show-labels
kubectl get pods -n dev -l app=web
kubectl get pods -n dev -l app=web,env=prod      # both must match
kubectl label deployment web env=prod -n dev     # labels the Deployment, not its pods
```

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                         UPDATE AN APP, OR ROLL IT BACK
================================================================================

[ 1. UPDATE ]
=============
Purpose: Change the version without surprises.

  A NEW VERSION IS READY
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Check Where You Are                                                       │
│    - kubectl config current-context                                          │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. See What Would Change                                                     │
│    - kubectl diff -f deployment.yaml -n dev                                  │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Apply It                                                                  │
│    - kubectl apply -f deployment.yaml -n dev                                 │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Watch It                                                                  │
│    - kubectl rollout status deployment/web -n dev                            │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. DECIDE ]
=============
Purpose: Keep it, or go back.

  THE ROLLOUT ENDED, OR IT'S STUCK
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Does It Work?                                                             │
│      Yes: finished                                                           │
│      No : kubectl rollout undo deployment/web -n dev                         │
│    - With GitOps, go back in Git instead.                                    │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Check Again                                                               │
│    - kubectl rollout status deployment/web -n dev                            │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

[Back to topics](README.md#topics)
