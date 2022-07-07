
**The solution described below assumes that Prometheus / Grafana instances have been already configured on the server.**
***

To monitor machines(minions) using Prometheus and then displaying the results using Grafana the following process has been proposed.

## Use-Case

As a sysadmin, when I deploy a new system, I want
 * to decide if this system will be monitored
 * which aspects to be monitored (basic health, specific stacks, applications)
 * to have this system appear automatically in my monitoring dashboard (Grafana)

## Proposed solution
To monitor different aspects of systems , there are different exporters which are available from Prometheus in addition to some custom ones. Here, we are only considering [Node Exporter](https://github.com/prometheus/node_exporter) as an example which exports machine metrics(memory, CPU etc.).


If we break down the steps then followings steps need to be performed



### On Minion
  1. Install [Node Exporter](https://github.com/prometheus/node_exporter)
  2. Start the Service

### On Prometheus

Prometehus provides a number of different service discovery methods including for kubernetes and OpenStack. But as different customers have different setups so we decide to use the file-based discovery method [file_sd_config](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#<file_sd_config>). It is a more generic way to configure targets. A target is a machine or service that needs to be monitored.

 It reads a set of files(JSON or YAML format) containing a list of zero or more  <static_config> via disk watches and periodically re-read, changes are detected in these files and applied immediately.

### On Grafana

~~Grafana provides a pretty good API to manage it. Salt also provides a [module](https://docs.saltstack.com/en/latest/ref/states/all/salt.states.grafana.html) for grafana 4 to create/delete dashboards but unfortunately, it depends upon salt elasticsearch module's methods(exists, delete etc.) which don't exist anymore in current version of salt module for elasticsearch, so currently available state module for grafana is pretty much useless but it can provide a good baseline to write a new or update the existing module which works for grafana 5.~~  

~~Unless a working salt module to manage Grafana is available, we have to use the API which is exposed by Grafana.~~

**See lesson learned below.**

### Overview
A simple overview of the process can be seen in the below image.
![Overview](images/monitoring-overview.png)


As depicted by image, 1st step that needs to be done is to install the node exporter on the client and then start the service. We are doing this through salt state.
<pre>
Node exporter package:
  pkg.installed:
    - name: golang-github-prometheus-node_exporter
    - fire_event: True
start node exporter:
  service.running:
    - name: prometheus-node_exporter
    - enable: True
</pre>

One thing that needs to be addressed here is that `golang-github-prometheus-node_exporter` package is in [monitoring](http://download.opensuse.org/repositories/server:/monitoring/openSUSE_Tumbleweed/) repo on opensuse so we need to add that repo to client 1st.

Once the package is installed and service will be running on the client, there are two further tasks that need to be done.
 1.  Add an entry to the prometheus in the file that is listed against `file_sd_configs`. This file is json file in the following format

<pre>
[
  {
    "targets": [ "mionion1:9100", "minion2:9100", "mionion3:9100"],
    "labels": {
      "env": "prod",
      "job": "node"
    }
  }
]

</pre> 

 2. ~~Create a dashboard in grafana through its API.~~
## Lesson learned  
After discussion when storage team, they recommended 2 things.
 * Create a Grafana dashboard once but use templating with variable, doing so will spare us from communicating with grafana through API and changes will reflect automatically for adding/removing systems based on Prometheus targets.json(in our case) file.
 * Use a separate dedicated machines for monitoring because monitoring takes a lot of resources.
