# Enable selinux with RKE2

Installing RKE2 with selinux enabled on SL Micro 6.2 requires some tricks:

* Add the rke2 folders to transactional-update mounts:

```sh
mkdir /etc/tukit.conf.d/
cat >/etc/tukit.conf.d/rancher.conf <<EOF
BINDDIRS[rancher]="/var/lib/rancher"
BINDDIRS[kubelet]="/var/lib/kubelet"
EOF
mkdir -p /var/lib/{rancher,kubelet}
```

* Get the `rke2-selinux` RPM package from the release in https://github.com/rancher/rke2-selinux/releases.
* run `transactional-update pkg install rke2-selinux-XXX.rpm` and reboot
* Configure rke2-server before installing it by adding `selinux: true` to `/etc/rancher/rke2/config.yaml`

The rest is common with installation without selinux:

* Install RKE2: `curl -sfL https://get.rke2.io | INSTALL_RKE2_VERSION=v1.35.0+rke2r1 sh -`
* Enable and start it: `systemctl enable --now rke2-server`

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