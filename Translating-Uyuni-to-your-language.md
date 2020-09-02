# Introduction

Uyuni is developed in English first and for a long time it has been available only in English. Since Uyuni is a fork of Spacewalk, it inherited partial translations but as they were not maintained, they were disabled.

In mid-2020, SUSE started to reintroduce localization capabilities into Uyuni, per request of SUSE Manager customers.

# Scope

A full translation of Uyuni comprises several "blocks":

* WebUI
* Command-line tools
* Documentation
* YaST module

Each of those blocks, in turn, comprises several pieces.

# Plan for translation

It is important to note translating Uyuni is not an "all or nothing" effort: you may translate progressively.

First of all, you should identify who your target user is:

* Does he use mostly the command-line tools? 
* The WebUI?
* Or maybe he would feel comfortable with using the WebUI and command-line tools in English, and he only wants the documentation to be translation?

Now that you know where to start, one piece of advice: prefer to translate full "blocks", i. e. do not translate a few pages of the WebUI, then some half the installation guide, then 30% of the core command-line tools "block". That kind of translation cannot be made available by default (and maybe not even shipped) because it's everything is incomplete. On the other hand, if you only translate the Installation Guide, that's a perfectly shippable translation.

# How to translate

The source code of Uyuni is all hosted in git repositories, check this page for details:
https://www.uyuni-project.org/pages/source-code.html

To make things easy for translators, we are using the openSUSE WebLate instance to translate Uyuni:
https://l10n.opensuse.org/translate/uyuni/

Strings are pulled from git to WebLate, and pushed the other way around, every few hours in an automated process.

To avoid breaking WebLate because of merge conflicts, translating directly in the git repositories (i. e. a pull request to a GitHub repository which modifies target-language translation files) is NOT allowed.

# Translation components

What I called "blocks" earlier is called "components" in WebLate terminology. Let's dig deeper into them.

## WebUI

As a consequence of the evolution of the Uyuni WebUI and the different technologies used, the strings in the WebUI are split into several WebLate components:

* [java](https://l10n.opensuse.org/projects/uyuni/java/)
* [java database](https://l10n.opensuse.org/projects/uyuni/java-database/)
* [java jsp](https://l10n.opensuse.org/projects/uyuni/java-jsp/)
* [java nav](https://l10n.opensuse.org/projects/uyuni/java-nav/)
* [java template](https://l10n.opensuse.org/projects/uyuni/java-template/)
* [web master](https://l10n.opensuse.org/projects/uyuni/web/)

## Command-line tools

* [backend](https://l10n.opensuse.org/projects/uyuni/backend/): backend tools required by any Uyuni Server: spacewalk-repo-sync, mgr-inter-sync, Oracle ULN authenticator, diskchecker, taskomatic, etc.
* [mgr-daemon](https://l10n.opensuse.org/projects/uyuni/mgr-daemon/): Uyuni Server-side of the traditional client tools
* [spacewalk-client-tools](https://l10n.opensuse.org/projects/uyuni/spacewalk-client-tools/): client-side of the of the traditional client tools
* [yum-rhn-plugin](https://l10n.opensuse.org/projects/uyuni/yum-rhn-plugin/): another piece of the traditional client tools, specific to yum-based distributions (RHEL, CentOS, Oracle Linux 6 and 7)
* [spacewalk-abrt](https://l10n.opensuse.org/projects/uyuni/spacewalk-abrt/): crash reporter. Do not translate, this will probably be removed soon.

## YaST module

* [susemanager](https://l10n.opensuse.org/projects/uyuni/susemanager/)

## Documentation

* [docs ROOT](https://l10n.opensuse.org/projects/uyuni/docs-root-master/)
* [docs installation](https://l10n.opensuse.org/projects/uyuni/docs-installation-master/)
* [docs upgrade](https://l10n.opensuse.org/projects/uyuni/docs-upgrade-master/)
* [docs client-configuration](https://l10n.opensuse.org/projects/uyuni/docs-client-configuration-master/)
* [docs retail](https://l10n.opensuse.org/projects/uyuni/docs-retail-master/)
* [docs salt](https://l10n.opensuse.org/projects/uyuni/docs-salt-master/)
* [docs administration](https://l10n.opensuse.org/projects/uyuni/docs-administration-master/)
* [docs reference](https://l10n.opensuse.org/projects/uyuni/docs-reference-master/)
* [docs quickstart-public-cloud](https://l10n.opensuse.org/projects/uyuni/docs-quickstart-public-cloud-master/)
* [docs quickstart-sap](https://l10n.opensuse.org/projects/uyuni/docs-quickstart-sap-master/)
* [docs large-deployments](https://l10n.opensuse.org/projects/uyuni/docs-large-deployments-master/)
* [docs architecture](https://l10n.opensuse.org/projects/uyuni/docs-architecture-master/)
