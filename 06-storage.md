# 06: Storage

- **PersistentVolume (PV):** the actual disk.
- **PersistentVolumeClaim (PVC):** an app's request for a disk.
- **StorageClass:** how new disks get made.

## List

```bash
kubectl get pv
kubectl get pvc -n dev
kubectl get storageclass
```

## Inspect

```bash
kubectl describe pvc <pvc> -n dev        # the events say why it's Pending
kubectl describe pv <pv>
```

## Create a claim

```bash
kubectl apply -n dev -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 5Gi
EOF
```

No class is named, so the default StorageClass is used.

## Check how full a disk is

```bash
kubectl exec <pod> -n dev -- df -h
```

`kubectl get pvc` shows the size of the claim, not how much is used.

## PVC stuck in Pending?

| Reason in the events | What to do |
|---|---|
| `storageclass ... not found` | Use a name from `kubectl get storageclass` |
| `waiting for first consumer` | Normal. It binds when a pod uses it |
| `no persistent volumes available` | Create a matching PV or use a StorageClass |

Deleting a PVC can delete its data. Check the reclaim policy in `kubectl get pv` first.

[Back to topics](README.md#topics)
