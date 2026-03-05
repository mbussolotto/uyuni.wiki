# Debug running containers

`kubectl exec` is obviously one way to see what happens in a running container, but if the image lacks tools for debugging, use [ephemeral containers](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/#ephemeral-container)

# Network debugging

There are container images out there packed with network tools. `jonlabelle/network-tools` is one of them.

Running a temporary container with that image:

```
kubectl run -ti -n uyuni --image jonlabelle/network-tools -- bash
```

It can also be used to debug another container with an ephemeral container like:

```
kubectl debug -it -n uyuni uyuni-proxy-tftp-66dbdbb6d-nc9zf --image jonlabelle/network-tools -- tcpdump -i any -vvv -n udp
```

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

* Get the `rke2-selinux-VERSION.slemicro.noarch.rpm` RPM package from the release in https://github.com/rancher/rke2-selinux/releases.
* run `transactional-update pkg install rke2-selinux-XXX.rpm` and reboot
* Configure rke2-server before installing it by adding `selinux: true` to `/etc/rancher/rke2/config.yaml`

The rest is common with installation without selinux:

* Install RKE2: `curl -sfL https://get.rke2.io | INSTALL_RKE2_VERSION=v1.35.0+rke2r1 sh -`
* Enable and start it: `systemctl enable --now rke2-server`

## Apply local path provisioner policy

If using the `local-path-provisioner` some more tuning is needed [See this upstream issue](https://github.com/rancher/local-path-provisioner/issues/362).
Create a custom policy file: `/root/localpathpolicy.te`

```sepolicy
module localpathpolicy 1.0;

require {
    type usr_t;
    type init_t;
    type container_t;
    type container_var_lib_t;
    
    class dir { search write add_name create remove_name rmdir setattr getattr };
    class file { create open write append read unlink setattr getattr };
}

#============= container_t ==============
allow container_t container_var_lib_t:file { create open write append read setattr getattr unlink };
allow container_t container_var_lib_t:dir { add_name create remove_name rmdir setattr write search };
allow container_t init_t:dir search;
allow container_t usr_t:dir { add_name create remove_name rmdir setattr getattr write };
allow container_t usr_t:file { create unlink write setattr getattr };
allow container_t init_t:file { read open };
```

And apply it (replace `/opt/local-path-provisioner` with the path used by the provisioner if different from the default after a tarball installation):

```bash
checkmodule -M -m -o /root/localpathpolicy.mod /root/localpathpolicy.te
semodule_package -o /root/localpathpolicy.pp -m /root/localpathpolicy.mod
semodule -i /root/localpathpolicy.pp
semanage fcontext -a -t container_file_t "/opt/local-path-provisioner(/.*)?"
restorecon -R -v /opt/local-path-provisioner
```

## Add SELinux policy for the server

The server container runs systemd and thus requires a cgroup mount.
This needs to be allowed with an SELinux policy.
**Note that this policy is not needed on a proxy.**

Create a custom policy file: `/root/systemdcontainerpolicy.te`

```sepolicy
module systemdcontainerpolicy 1.0;

require {
    type container_t;
    type cgroup_t;
    type tmpfs_t;
    type proc_t;
    
    class dir { search write add_name create remove_name rmdir setattr getattr mounton search };
    class file { create open write append read unlink setattr getattr watch };
    class filesystem { mount getattr relabelfrom relabelto };
}

#============= container_t ==============
allow container_t cgroup_t:dir { add_name create remove_name rmdir setattr write search getattr };
allow container_t cgroup_t:file { create open write append read setattr getattr unlink watch };
allow container_t cgroup_t:filesystem { mount getattr relabelfrom relabelto };

# Allow systemd's credential helper (sd-mkdcreds) to use /dev/shm as a mount point for service credentials.
allow container_t tmpfs_t:dir mounton;

# Standard lookups and attributes for the mount point
allow container_t tmpfs_t:dir { getattr search };

# Allow systemd to mount/remount the proc filesystem for namespacing
allow container_t proc_t:filesystem { mount remount unmount };

# Required to use directories as mount points
allow container_t proc_t:dir mounton;
```

And apply it:

```bash
checkmodule -M -m -o /root/systemdcontainerpolicy.mod /root/systemdcontainerpolicy.te
semodule_package -o /root/systemdcontainerpolicy.pp -m /root/systemdcontainerpolicy.mod
semodule -i /root/systemdcontainerpolicy.pp
```

## Apply SELinux policy to RKE2
If `journalctl -xeu rke2-server` shows this warning
```
SELinux is enabled for rke2 but process is not running in context 'container_runtime_t', rke2-selinux policy may need to be applied
```
run
```
restorecon /opt/rke2/bin/rke2
systemctl restart rke2-server
```
Installing RKE2 then `rke2-selinux` should prevents it, but it needs to be tested.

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

# Reinstalling gotchas

Wait until all the server or proxy persistent volumes are gone after uninstalling the helm release.
If running helm install again too fast would lead to some PVC never being created.

# The traefik config is not picked up

RKE2 uses addons to check for changes in the `/var/lib/rancher/rke2/server/manifests` files.
If a change is not picked up, check the corresponding addon resource for errors: `kubectl describe -n kube-system addon uyuni-traefik` for example.
Refer to https://docs.rke2.io/add-ons/helm for the full details on how it works.
Note that removing a file doesn't clean up the addon, first empty the file, wait for the change to be updated and then remove it.

# Installing Traefik with Gateway API on RKE2

RKE2 doesn't ship the experimental CRDs of Gateway API: they need to be manually installed.

```sh
curl -LO https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/refs/heads/release-1.4/config/crd/experimental/gateway.networking.k8s.io_tlsroutes.yaml
curl -LO https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/refs/heads/release-1.4/config/crd/experimental/gateway.networking.k8s.io_tcproutes.yaml
kubectl apply -f gateway.networking.k8s.io_tlsroutes.yaml
kubectl apply -f gateway.networking.k8s.io_tcproutes.yaml
```

Then edit the `/var/lib/rancher/rke2/server/manifests/uyuni-traefik.yaml` file on the rke2 node and add:

```yaml
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-traefik
  namespace: kube-system
spec:
  valuesContent: |-

    # This is the section to add
    providers:
      kubernetesGateway:
        enabled: true
        experimentalChannel: true
```