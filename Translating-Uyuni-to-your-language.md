# Introduction

Uyuni is developed in English first and for a long time it has been available only in English. Since Uyuni is a fork of Spacewalk, it inherited partial translations but as they were not maintained, they were disabled.

In mid-2020, SUSE started to reintroduce localization capabilities into Uyuni, per request of SUSE Manager customers.

# Scope

A full translation of Uyuni comprises several "blocks":

* WebUI
* Command-line tools
* Documentation
* YaST module

Each of those blocks, in turn, comprises several pieces. Details to follow.

# Plan for translation

It is important to note translating Uyuni is not an "all or nothing" effort: you may translate progressively.

First of all, you should identify who your target user is:

* Does he use mostly the command-line tools? 
* The WebUI?
* Or maybe he would feel comfortable with using the WebUI and command-line tools in English, and he only wants the documentation to be translation?

Now that you know where to start, one piece of advice: prefer to translate full "blocks", i. e. do not translate a few pages of the WebUI, then some half the installation guide, then 30% of the core command-line tools "block". That kind of translation cannot be made available by default (and maybe not even shipped) because it's everything is incomplete.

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

* java
* java database
* java jsp
* java nav
* java template
* web master

## Command-line tools

* backend
* mgr-daemon
* spacewalk-client-tools
* yum-rhn-plugin
* spacewalk-abrt

## YaST module

* susemanager

## Documentation

* docs ROOT
* docs installation
* docs upgrade
* docs client-configuration
* docs retail
* docs salt
* docs administration
* docs reference
* docs quickstart-public-cloud
* docs quickstart-sap
* docs large-deployments
* docs architecture
