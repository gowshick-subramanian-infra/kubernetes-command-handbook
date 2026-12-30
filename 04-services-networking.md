# 04: Services and networking

## Services

```bash
kubectl expose deployment web --port=80 -n dev
kubectl get services -n dev
kubectl describe service web -n dev
kubectl get endpointslices -n dev -l kubernetes.io/service-name=web
```

No addresses in the last one? The Service's selector doesn't match any pod.

`kubectl get endpoints` still works, but newer versions of Kubernetes warn that it's deprecated.

## Reach a Service from your computer

```bash
kubectl port-forward service/web 8080:80 -n dev      # then open http://localhost:8080
```

## Ingress

```bash
kubectl get ingress -n dev
kubectl describe ingress <ingress> -n dev
```

## Test DNS and connections

```bash
kubectl run tmp -n dev --rm -it --restart=Never --image=busybox:1.36 -- nslookup kubernetes.default.svc.cluster.local
kubectl run tmp -n dev --rm -it --restart=Never --image=busybox:1.36 -- wget -qO- -T 3 http://web
kubectl logs -n kube-system -l k8s-app=kube-dns      # DNS server logs
```

From another namespace, use `http://web.dev` instead of `http://web`.

## Network policies

```bash
kubectl get networkpolicy -n dev
kubectl describe networkpolicy <policy> -n dev
```

A connection that **times out** is often a network policy or firewall. One that is **refused** usually means nothing is listening on that port.

[Back to topics](README.md#topics)
