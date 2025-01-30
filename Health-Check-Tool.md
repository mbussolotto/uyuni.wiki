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

