# Command to verify if kubernetes running in arp mode

```
kubectl describe configmap kube-proxy -n kube-system | grep -i -A 10 -B 10 mode
```