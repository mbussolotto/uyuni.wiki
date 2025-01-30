# Health Check

## Introducing Health Check Tool

Health Check is a tool based on the [Link to Health Check RFC](https://github.com/uyuni-project/uyuni-rfc/blob/master/accepted/00101-health-check-tool.md). Currently, the tool is in the phase of **disconnected solution**. This means that the tool takes a [Documentation about what is support config](https://documentation.suse.com/smart/systems-management/html/supportconfig/index.html) as an input.

Based on the support config, use Health Check to:

- Search and visualize errors in log files.
- Visualize state of the analyzed system.
- Parse the configuration of the system and detect possibly incorrect configuration values.

Because Health Check is disconnected from a live Uyuni or SUSE Linux Manager node, all data is based on the support config. When you make a modification to your configuration and want to verify the correctness to the modification, you must:

- Take a new support config
- Reprovision the Health Check tool

## Architecture

Health Check tool consists of the following parts:

- *Loki* - a time-series database for Promtail.
- *Promtail* - a log parser that parses logs from a support config, and saves it in Loki. 
- *Supportconfig-exporter* - a config parser that contains HTTP server for parsed configs.
- *Grafana* - a visualization layer.
- Manager - code that starts and stops the tool.

<img src="https://github.com/user-attachments/assets/3bfa1c7c-77ac-4589-b616-c70dcb56a6c5" width="80%" />

<details>
  <summary>Source Code for Diagram</summary>
<pre>
graph LR
    subgraph "Containers"
        promtail["Promptail"] --> loki["Loki"]
        grafana["Grafana"] --> loki
        grafana --> supportconfig-exporter["supportconfig-exporter"]
    end
    subgraph "filesystem"
      supportconfig["supportconfig directory"] --> promtail
      supportconfig --> supportconfig-exporter
    end
    user["User"] --> grafana
</pre>
</details>

Currently, the tool uses the following ports:

| Tool      |   External Port  |  Internal Port |
|---------|:---------------:|:---------------:|
|Grafana               |`3000`|`3000`|
|Loki                  |`3100`|`3100`|
|Promtail              |`9081`|`9081`|
|supportconfig_exporter|`9000`|`9000`|


> [!CAUTION]
> All ports bind to all network interfaces, and expose potentially sensitive data.