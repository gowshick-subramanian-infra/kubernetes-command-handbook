# 09: RBAC

RBAC decides who can do what. A **Role** lists the permissions, and a **RoleBinding** gives them to someone.

## List

```bash
kubectl get roles,rolebindings -n dev
kubectl get clusterroles,clusterrolebindings
kubectl get serviceaccounts -n dev
```

## Give read access to pods

```bash
kubectl create role pod-reader -n dev --verb=get,list,watch --resource=pods

# To a user
kubectl create rolebinding read-pods -n dev --role=pod-reader --user=<user>

# To an app, through its service account
kubectl create serviceaccount app -n dev
kubectl create rolebinding app-read-pods -n dev --role=pod-reader --serviceaccount=dev:app
```

## Check access

```bash
kubectl auth whoami
kubectl auth can-i create deployments -n dev
kubectl auth can-i --list -n dev
kubectl auth can-i list pods -n dev --as=system:serviceaccount:dev:app
kubectl auth can-i delete pods -n dev --as=system:serviceaccount:dev:app
```

The last two answer `yes` and `no`. Test what should be blocked as well as what should work.

Don't fix a `Forbidden` error by giving `cluster-admin`. Add only the missing permission.

[Back to topics](README.md#topics)
