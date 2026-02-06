# Debug what happens with Traefik

Add the following to the `/var/lib/rancher/rke2/server/manifests/uyuni-traefik.yaml` file:

```yaml
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-traefik
  namespace: kube-system
spec:
  valuesContent: |-

    # Add these to get more verbose logs
    logs:
      general:
        level: DEBUG
      access:
        enabled: true

    # Add these to enable the dashboard
    additionalArguments:
      - "--api.dashboard=true"
      - "--api.insecure=true"
    ingressRoute:
      dashboard:
        enabled: true
```

Wait for traefik to be reloaded before continuing.

The dashboard is not exposed to the outside of the cluster. 
To get access to it, run this command: `kubectl port-forward -n kube-system $(kubectl get pod -n kube-system -l app.kubernetes.io/name=rke2-traefik -o name) 8080:8080` and point your browser to http://localhost:8080/dashboard.

Traefik access and debug logs are available with ` kubectl logs -n kube-system $(kubectl get pod -n kube-system -l app.kubernetes.io/name=rke2-traefik -o name)`