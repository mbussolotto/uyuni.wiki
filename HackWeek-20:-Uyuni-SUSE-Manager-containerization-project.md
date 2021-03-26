## Logistics
* **This is the right place to record progress and plans**
* [Rocket.Chat](https://chat.suse.de) for discussions
* [Official HackWeek page](https://hackweek.suse.com/projects/uyuni-slash-suse-manager-containerization-project) for announcements
* A concluding [Lightning Talk Slot](https://mysuse.sharepoint.com/:x:/r/sites/HackWeek20/_layouts/15/guestaccess.aspx?e=2NO4oy&share=EeZaVYFePKhCgQENgbGkzZYBH2--w080UjO4K5WUd0ne8Q) was booked for a presentation of results

## Objectives
1. have a lot of fun!
2. learn about container building ([buildah](https://buildah.io/))
3. learn about container orchestration ([podman](https://podman.io/) with [Docker Compose support](https://www.redhat.com/sysadmin/podman-docker-compose), [k3s](https://k3s.io/))
3. learn about containerized application deployment ([helm](https://helm.sh/))
4. learn about roadblocks in delivering Uyuni as containers


## Conventions
 * all development happens on [the Uyuni `containers` branch/PR](https://github.com/uyuni-project/uyuni/pull/3451)
 * all new files are to be added in the `containers/` directory, for now
 * we use Dockerfiles (built with `docker build` or `buildah`), locally for now
 * we explicitly do not care about traditional clients at least for now

## Current plans
1. create a "fat" container with everything needed for a Proxy
  - :green_circle: start from https://github.com/SUSE/spacewalk/wiki/Proxy-container
  - :green_circle: find out which directories need to be mounted externally
  - :green_circle: find out how it is best to specify configuration parameters (environment variables? answer files?)
  - :green_circle: pass the machine-id as parameter
  - :green_circle: add a startup (Salt) script. Figure out registration to the Server, activation of Proxy functionality (`configure-proxy.sh`), certs
  - :green_circle: add a Server-side Python script to prepare configuration to onboard a Proxy
  - :green_circle: ensure the Proxy works (manual test)
  - :green_circle: ensure the Proxy container can be killed and restarted. With the same mount points and parameters, it should come back to full functionality ("proto-HA")

2. try to slim down the Proxy container
  - :white_circle: remove traditional stack processes/packages, if possible
  - :green_circle: split out a first component (eg. salt-broker) into another container. In parallel:
    - :green_circle: try orchestration with Podman
    - :green_circle: try orchestration with k3s/Helm
  - :white_circle: try to skip packaging for one of the packages (eg. salt-broker) - sources straight from git to image

3. create a "fat" container with everything needed for a Server
  - :yellow_circle: start from https://gitlab.suse.de/mbologna/sumadocker/-/tree/saltcontainer
    - uyuni server is starting. INstruction on how to deploy in podman are in: https://github.com/uyuni-project/uyuni/tree/containers/containers/srv/uyuni-container
    - An initial attempt to deploy to a k3s cluster are in the file `uyuni.yaml`
  - :white_circle: find out which directories need to be mounted externally. Starting point: [HA paper](https://confluence.suse.com/download/attachments/553582603/SUSE_Manager_HA_Whitepaper.pdf?api=v2)
  - :yellow_circle: add a startup (Python?) script
  - :white_circle: try until it breaks

4. try to slim down the Server container
  - :white_circle: carve PostgreSQL out. Try Postgres-in-containers or outside of them
  - :white_circle: disable Cobbler. What needs to be done in order to make Cobbler "optional"?
  - :white_circle: disable or remove the traditional stack

5. other research
 - :white_circle: we will need a solution about commandline tools. Would it be possible to [create a UI around them like Rancher does](https://users.suse.com/~smoioli/HackWeek-20/commandline_tool_idea.gif)?

## What did we learn?
 - Dockerfile [syntax](https://docs.docker.com/engine/reference/builder), [best practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
 - K8s [init containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
 - How to [preseed a minion with an accepted key](https://docs.saltproject.io/en/latest/topics/tutorials/preseed_key.html)
 - For permanent storage use `volumes`. They are managed in docker/podman and get automatically the content of the directory in the image where it is mounted to. You need to update the owner of the mountpoint. Permission are taken from the original dir, but the ownership not.
 - UID/GID are not static! To prevent having different in different containers or changing them after a rebuild we need to force the numbering. 

### Important Proxy directories and files

 - configuration files changed by `configure-proxy.sh`:
```
/etc/apache2/conf.d/cobbler-proxy.conf
/etc/apache2/vhosts.d/ssl.conf

/etc/jabberd/c2s.xml
/etc/jabberd/router-users.xml
/etc/jabberd/router.xml
/etc/jabberd/s2s.xml
/etc/jabberd/sm.xml

/etc/squid/squid.conf

/etc/ssh/sshd_config

/etc/sysconfig/rhn/up2date
/etc/rhn/rhn.conf
```

 - configuration files related to the `mgrsshtunnel` user:
```
/etc/group
/etc/passwd
/etc/shadow
/var/spacewalk/mgrsshtunnel/
```

 - Key material
```
/etc/salt/pki/minion/minion.pem
/etc/salt/pki/minion/minion.pub

/etc/ssh/ssh_host_*_key.*

/etc/apache2/ssl.crt/server.crt
/etc/apache2/ssl.csr/server.csr
/etc/apache2/ssl.key/server.key
/etc/pki/spacewalk/jabberd/server.pem
/etc/jabberd/server.pem

/usr/share/rhn/RHN-ORG-TRUSTED-SSL-CERT

/var/lib/ca-certificates/*

/var/spacewalk/gpgdir
```

 - Identifiers
```
/etc/salt/minion_id
/etc/machine-id
/etc/sysconfig/rhn/systemid
/var/lib/dbus/machine-id
```
 - "permanent" directories
```
/srv/www/htdocs/pub/
/var/cache/squid/
/var/spool/rhn-proxy
/var/log/
```


## Ongoing Questions
 - what does [configure-proxy.sh](https://github.com/uyuni-project/uyuni/blob/containers/proxy/installer/configure-proxy.sh) do?
   - it requests, [via Salt events received by the `fetch-certificate` script](https://github.com/uyuni-project/uyuni/blob/containers/proxy/installer/fetch-certificate.py), the `/etc/sysconfig/rhn/systemid` file. `systemid` is generated on the [Server side by Java code](https://github.com/uyuni-project/uyuni/blob/containers/java/code/src/com/suse/manager/webui/services/impl/SaltService.java#L1240-L1245) and essentially contains the system ID (duh) and other basic system infos, with a signature ([example](https://gist.github.com/moio/2838535a5e825b204a49951acdaf4312)). Should be only useful for traditional clients 
   - [performs "proxy activation" via XMLRPC calls (rhn-proxy-activate script)](https://github.com/uyuni-project/uyuni/blob/containers/proxy/installer/rhn-proxy-activate.py)
   - installs [the spacewalk-proxy-management package](https://github.com/uyuni-project/uyuni/blob/containers/proxy/installer/configure-proxy.sh#L418)
   - [configures jabberd](https://github.com/uyuni-project/uyuni/blob/containers/proxy/installer/configure-proxy.sh#L426-L432)
   - [changes Squid config files](https://github.com/uyuni-project/uyuni/blob/containers/proxy/installer/configure-proxy.sh#L434-L457)
   - [changes Cobbler config files](https://github.com/uyuni-project/uyuni/blob/containers/proxy/installer/configure-proxy.sh#L466)
   - [optionally generates SSL certs](https://github.com/uyuni-project/uyuni/blob/containers/proxy/installer/configure-proxy.sh#L468-L603)
   - [configures SSL certs for Apache and Jabberd](https://github.com/uyuni-project/uyuni/blob/containers/proxy/installer/configure-proxy.sh#L605-L617)
   - [configures (and optionally generates) an SSH key for salt-ssh proxying. Configures sshd](https://github.com/uyuni-project/uyuni/blob/containers/proxy/installer/configure-proxy.sh#L620-L633) via the [mgr-proxy-ssh-push-init script](https://github.com/uyuni-project/uyuni/blob/master/proxy/proxy/mgr-proxy-ssh-push-init)
   - uninteresting parts: optionally setting up a configuration channel for Proxy configuration, opening firewall ports, activating SLP, enabling services ([code](https://github.com/uyuni-project/uyuni/blob/containers/proxy/installer/configure-proxy.sh#L636-L734))

## Open Questions
 - does it make sense to send traceback emails? Specifically from the Proxy?

## Summary

A short summary can be found [here](https://github.com/uyuni-project/uyuni/wiki/HackWeek-20:-Uyuni-SUSE-Manager-containerization-project---Summary)