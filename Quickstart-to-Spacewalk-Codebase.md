This document is intended to be read from people starting hacking into the Codebase. It contains the list of directories inside the Github repository with a brief description of each one.

## Quick links

- [[Quickstart to Java Codebase|Quickstart-to-Spacewalk-Java-Codebase]]

# Codebase directory structure

- [backend](https://github.com/uyuni-project/uyuni/tree/Manager/backend) - Repository syncing, SUMA2SUMA syncing, XML-RPC API used for M2M.
- [branding](https://github.com/uyuni-project/uyuni/tree/Manager/branding) - Original spacewalk branding, css, iconsets, strings for java overwriting existing translations on JavaUI.
- [client](https://github.com/uyuni-project/uyuni/tree/Manager/client) - Tools and dependencies to setup and manage traditional clients (non-Salt).
- [contrib](https://github.com/uyuni-project/uyuni/tree/Manager/contrib) - Not important; we don't use it.
- [documentation](https://github.com/uyuni-project/uyuni/tree/Manager/documentation) - Not important; we don't use it.
- [java](https://github.com/uyuni-project/uyuni/tree/Manager/java) - The Java code base, read [[Quickstart to Java Codebase|Quickstart-to-Spacewalk-Java-Codebase]].
- [projects](https://github.com/uyuni-project/uyuni/tree/Manager/projects) - Packages for compatibility with Oracle.
- [proxy](https://github.com/uyuni-project/uyuni/tree/Manager/proxy) - Packages for suse-manage-proxy: installer, code, etc.
- [rel-eng](https://github.com/uyuni-project/uyuni/tree/Manager/rel-eng) - Release Engineering stuff.
- [reporting](https://github.com/uyuni-project/uyuni/tree/Manager/reporting) - Utilities to run SQL queries and produce report CSV files.
- [satellite](https://github.com/uyuni-project/uyuni/tree/Manager/satellite) - Not important; Legacy stuff.
- [schema](https://github.com/uyuni-project/uyuni/tree/Manager/schema) - Database schemas, both to initial setup and migrations.
- [scripts](https://github.com/uyuni-project/uyuni/tree/Manager/scripts) - Not important; we don't use it.
- [search_server](https://github.com/uyuni-project/uyuni/tree/Manager/search_server) - Lucene-based search engine (deamon) to search for content.
- [selinux](https://github.com/uyuni-project/uyuni/tree/Manager/selinux) - Not used, we do not enforce SELinux for SUMA.
- [spacecmd](https://github.com/uyuni-project/uyuni/tree/Manager/spacecmd) - CLI tool to interact with SUMA trough the Java user XML-RPC API.
- [spacewalk](https://github.com/uyuni-project/uyuni/tree/Manager/spacewalk) - Initial setup for spacewalk/SUMA, configuration, tools, assitant, script to create bootscript for traditional clients.
- [spec-tree](https://github.com/uyuni-project/uyuni/tree/Manager/spec-tree) - We use just some of the packages as external dependencies, most are already moved to IBS.
- [suseRegisterInfo](https://github.com/uyuni-project/uyuni/tree/Manager/suseRegisterInfo) - Provides additional information about which SUSE products are installed.
- [susemanager-branding-oss](https://github.com/uyuni-project/uyuni/tree/Manager/susemanager-branding-oss) - Not important; contains legacy license EULA.
- [susemanager-branding-non-oss](https://github.com/uyuni-project/uyuni/tree/Manager/susemanager-branding-non-oss) - Not important; contains legacy license EULA.
- [susemanager-proxy](https://github.com/uyuni-project/uyuni/tree/Manager/susemanager-proxy) - Mostly empty; contains old licensing information; candidate for cleanup.
- [susemanager-sync-data](https://github.com/uyuni-project/uyuni/tree/Manager/susemanager-sync-data) - Part of channel management - required to access SCC.
- [susemanager-utils](https://github.com/uyuni-project/uyuni/tree/Manager/susemanager-utils) - Salt static content, Nagios plugin,  and other testing and support utilities.
- [susemanager](https://github.com/uyuni-project/uyuni/tree/Manager/susemanager) - Our main package; Contains SUSE setup stuff, YAST module, etc. Also has code for migrating servers.
- [tftpsync](https://github.com/uyuni-project/uyuni/tree/Manager/tftpsync) - Tools for having a TFTP boot directly on a SUMA proxy.
- [usix](https://github.com/uyuni-project/uyuni/tree/Manager/usix) - Wrapper library to write compatible code between python 2 and 3.
- [utils](https://github.com/uyuni-project/uyuni/tree/Manager/utils) -  Utility scripts; playground for the spacewalk community - we only provide L2 support.
- [web](https://github.com/uyuni-project/uyuni/tree/Manager/web) - Contains all Javascript stuff, including React.js.
