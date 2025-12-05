# Last update

December 5th, 2025

# What this guide is about

1. How to create the code to add a new version of a GNU/Linux distribution we already have in Uyuni
2. How to create the code to add a new GNU/Linux distribution which is based on an GNU/Linux distribution and version we in Uyuni
3. What pieces of the documentation you need to change depending on the following points above

If you are able to create the code and documentation and and submit PRs, it's already a big step forward, even if it's not 100% complete! :-)

# What this guide is NOT about (at least for now)

- How to add a new GNU/Linux distribution that does not use `RPM`/`DEB` as packaging format
- How to add a new GNU/Linux distribution that does not use `apt`/`yum`/`dnf`/`zypper` as the package management tool
- How to build the Salt Bundle for this distribution or new version of an existing distribution
- How to build the Client tools for this distribution or new version of an existing distribution
- How to fully test that your code is working:
  - This will not even be possible if you are adding a new version of a OS, if you can't reuse an existing build of the Salt Bundle
  - Still, there will be some hints included for cases where you can resuse an existing bundle!

# Prerequisites

- You are familiar with GNU/Linux
- You can understand code from programming languages even if you're not familiar with them. Depending on the case, we'll using a bit of:
  - Python
  - Salt states (SLS)
  - SQL scripts for PostgreSQL
  - Bash
  - SPEC files (and OBS)
  - AsciiDoc
  - Java
- You are familiar with Git and GitHub, or at least willing to learn on your own, so you can end up preparing a fork and a Pull Request
- If you will be doing some testing, you have access to a machine powerful enough to deploy a VM for the server on the bare minimal requirements, as well as at least one VM with the OS you are adding (ideally three so you can test things quicker)

You do not need to be a super experienced Software Engineer for this, do not worry! Pre-sales, Release Engineers, and Engineering Managers we already able to do this kind of contributions! :-)

# Step 1: Is the GNU/Linux distribution you intend to add compatible with anything we already have?

## Why is this important?
Keep in mind that nowadays a lot of GNU/Linux distributions are based on an existing one, or are even rebuilds, some cases with some extras

A few examples:
- Rocky Linux and Alma Linux are rebuilds of Red Hat Linux Enterprise
- Raspberry Pi OS for armh is a rebuild of Debian GNU/Linux, with a couple of extra repositories
- Raspberry Pi OS for arm64 is a Debian GNU/Linux with an extra repository
- Amazon Linux 2 (EoL in mid-2026) was based on CentOS7
- Amazon Linux 2023 is based on CentOS9
- Alibaba Cloud Linux based on CentOS
- openEuler is based on CentOS

This means such distributions could be added with little effort in terms of code, does not matter if they were added as completely new or as new versions.

That is because nowadays the major effort for Uyuni is getting a build of Salt (used everywhere in Uyuni) in a bundle that is able to manage the relevant GNU/Linux Distribution. You can [learn a bit more about the Salt Bundle at the Uyuni Documentation](https://www.uyuni-project.org/uyuni-docs/en/uyuni/client-configuration/contact-methods-saltbundle.html#_what_is_salt_bundle).


## Try an existing build of the bundle

Therefore the first thing to evaluate is if your new distribution, or the new version for an existing distribution is already compatible with something we have.

1. Find if this distribution you want to add is based on something else
2. Try to match it with one of the distributions listed at https://www.uyuni-project.org/pages/stable-version.html#clienttools
3. Inspect the repository for that distribution, find the `venv-salt-minion` package. Where exactly depends on the repository format as well as the architecture you want to test.
4. Download the package and install it
5. Run `venv-salt-call --local pkg.list_repos` and Salt should report to you the list of repositories on the system.

Does it work? Then great! There are big chances that the rest of Salt as well as other packages in the client tools will just work!

Does it fail? Then carry on with the rest of the guide, but be aware you won't be able to test your changes for the time being. Don't feel discouraged, however, you will be doing a very important part of the job already, even without the tests!

# Step 2: Add repositories to `spacewalk-common-channels.ini`

Regardless of the situation with this new distribution, new channels will be needed. Even if the distribution reuses repositories from an existing distribution!

1. Inspect the list of repositories on a VM. How to do it depends on your distribution.
2. Add them to https://github.com/uyuni-project/uyuni/blob/master/utils/spacewalk-common-channels.ini

Even if it looks to be trivial, some things to keep in mind:
- Regarding what what repositories to add:
  - Add only repositories for binaries (no debuginfo or sources)
  - Add disable binary repositories
- Regarding to the structure of the file:
   - Definition for the channel and the repository are unified. So in other words, every definition at this file will create one channel with single repository.
   - We always define one repository as parent of all the others, which are children
- Regarding GPG keys:
  - DEB based systems do not need a GPG key specified
  - RPM based system do need a GPG key specified
  - If the child channels use the same GPG as the parent, you don't need to specify them each time. By not specifying it, the GPG key will be inherited automatically
  - For channels from the distribution, how to get the GPG depends on the distribution (sometimes is on the repositories, sometimes only locally...)
  - What's certain is that the client tools will for sure use a different one, so make sure you include it. You can get it from the repository for the client tools.
- Regarding architectures:
  - For RPM based systems, you can specify one channel with multiple architectures
  - For DEB based systems, each architecture must be on its own channel. So if you have two architectures you need to set of different channels. **TODO: Can't remember why, document if possible**
- Regarding substitutions
  - You will see it's possible to use [basic interpolation](https://docs.python.org/3/library/configparser.html#interpolation-of-values) (such as `%(base_channel)s`). Use it to make maintenance of the file easier.

## How to test your changes

Uyuni Server is now a Container, so you need to deploy `spacewalk-common-channels.ini` there. 

The easiest way is to push your changes to Git, get the URL for the RAW `spacewalk-common-channels.ini` file via the UI (or fill `https://raw.githubusercontent.com/<your_Github_username>/<your_repository_name>/<branch_name>/utils/spacewalk-common-channels.ini`, then from inside the container `curl <URL> -o /etc/rhn/spacewalk-common-channels.ini` to download the file to the right place.

Then you can call `spacewalk-common-channels` normally.

**IMPORTANT:** Take note of the channel names you will be using for adding them! You are going to need them later to generate the documentation.

## TODO: Talk about adding GPG keys for reposync, as it's a classical problem

# Step 3: Bootstrap repository definitions

When a client is onboarded to Uyuni, the usual way of doing it is using the WebUI, the API or the bootstrap script.

To do this, Uyuni generates a bootstrap repository that contains only the Salt Bundle and any require dependencies from the OS to be able to install it easily, so the process is fully automated.

1. Find out the what packages are required by the Bundle and not installed by default:
   - You can install a VM with the most minimalistic option the distribution allows, or as an alternative you could try with a container.
   - Install the RPM/DEB for the Salt Bundle bundle. If something is missing it will tell you.
   - Install missing dependencies until you can install the Salt bundle, taking notes during the process.
2. Add the bootstrap repository information to https://github.com/uyuni-project/uyuni/blob/master/susemanager/src/mgr_bootstrap_data.py
   - The file starts with list of packages. Depending on the kind of distribution you are trying to add, you can try to reuse an existing list.
   - In any case, you need to add a repository definition below, as part of the variable `DATA`.

Even if it looks to be trivial, some things to keep in mind:
- You need on repository definition for each architecture
- The repository name must end with `<ARCHITECTURE>-uyuni`
- `BASECHANNEL` will be the parent channel you added at `Step 2` and must end with `-<ARCHITECTURE>`
- Make sure you use the right `PKGLIST`, reusing an existing one if that was possible, or using the new one you added.
- `DEST` depends on the distribition. General format is `/pub/repositories/<OS>/<MAJORVERSION>/<MINOR_VERSION>/bootstrap/`
   - `<OS>` is calculated at https://github.com/uyuni-project/uyuni/blob/master/susemanager-utils/susemanager-sls/salt/bootstrap/init.sls (as `os_base`)
   - Major version is mandatory. For Rolling Release distributions the value is `0`
   - Minor version is optional, and mostly used for Distributions that maintain several minor versions in paralell (such as Ubuntu, openSUSE or SUSE Linux Enterprise)
   - There's no need to specify the architecture.
- If the repository will be DEB based, you need to to specify the type as `"TYPE": "deb"`
- Repositories not ending with `-uyuni` in the name are intended for SUSE Multi-Linux Manager, you don't need to worry about then.

## How to test your changes

Uyuni Server is now a Container, so you need to deploy `src/mgr_bootstrap_data.py` there. 

The easiest way is to push your changes to Git, get the URL for the RAW `mgr_bootstrap_data.py` file via the UI (or fill `https://raw.githubusercontent.com/<your_Github_username>/<your_repository_name>/<branch_name>/susemanager/src/mgr_bootstrap_data.py`, then from inside the container `curl <URL> -o /etc/rhn/spacewalk-common-channels.ini` to download the file to the right place.

Then you can call `mgr-bootstrap-repository` normally. Make sure you check all the bootstrap repositories you added.

# Step 4: Try to bootstrap

Now that we have repositories synced and bootstrap repositories, we need to try to bootstrap a client in three ways:
- [From WebUI as a regular Salt client](https://www.uyuni-project.org/uyuni-docs/en/uyuni/client-configuration/registration-webui.html)
- [From WebUI as a Salt SSH client (`Manage System Completely via SSH`)](https://www.uyuni-project.org/uyuni-docs/en/uyuni/client-configuration/registration-webui.html)
- [Using a bootstrap script at the future Uyuni client](https://www.uyuni-project.org/uyuni-docs/en/uyuni/client-configuration/registration-bootstrap.html).

Testing this does not require at this stage any special steps.

If any of the methods is failing, there can be several things that could be causing the problem.

## How to get the real failure

Sometimes the error can be clear on the logs, be it at the UI or the boostrap script.

But sometimes you get a more generic error, and you need to do some debugging, in particular if you are bootstrapping from UI.

The easiest way is to enable debguging for debugging WebUI issues is editing `/etc/salt/master.d/salt-ssh-logging.conf` at the Uyuni Server Container and change `log_level: warning` to `log_level: debug`.  Then restart the `salt-api` and `salt-master` services using `systemctl`.

When you bootstrap again, the log `/var/log/salt-ssh.log` at the future client will have way more information.

You could also inspect the logs `/var/log/salt/api` and `/var/log/salt/master` at the Uyuni Server, as well as the logs at `/var/log/rhn`

## Failures bootstrapping from WebUI

Most usual situations:

- Salt does not identify the new distribution.
  Assuming the Salt Bundle is installable, we recommend creating a new VM for a client to play around, install the Salt Bundle and calling `venv-salt-call --local get.grains` to inspect the Salt grains, in particular `os`, `oscodename`, `osrelease_info` and `os_family`.
  In particular, Salt defines a map of Families  at https://github.com/vzhestkov/salt-saltstack/blob/master/salt/grains/core.py
  If your new distribution is part of a family, but not correctly identified. You'd need a patch for Salt (something similar to https://github.com/saltstack/salt/pull/67796/files or even https://github.com/saltstack/salt/pull/66991/files if the new distribution is just a spin of another one). This is important because otherwise Salt identifies the distribution as something completely new. In most situations this all that's needed.
  **NOTE:** How to prepare a fix for Salt is out of the scope of this guide, but we encourage you to have a look [Salt Guide for Contributors](https://github.com/saltstack/salt/blob/master/CONTRIBUTING.rst)

- Salt identifies the new distribution, but the bootstrap repository URL is not calculated correctly
  Could be [`logic at the bootstrap salt states`](https://github.com/uyuni-project/uyuni/blob/master/susemanager-utils/susemanager-sls/salt/bootstrap/init.sls needs to be extended.

- Something else is failing on the Salt states
  Could be you need to adapt some other Salt states at https://github.com/uyuni-project/uyuni/tree/master/susemanager-utils/susemanager-sls/salt

In the last to cases, you can deploy your changes to test them in a way similar to the way you deployed changes for `Step 2` and `Step 3` (only paths on the server will be different, but you can use the `find` command to find them easily)

Salt SSH client do not have anything really special, 

## Failures bootstrapping from Bootstrap script

The bootstrap script uses some states WebUI uses, but not https://github.com/uyuni-project/uyuni/blob/master/susemanager-utils/susemanager-sls/salt/bootstrap/init.sls.

The logic for this is at https://github.com/uyuni-project/uyuni/blob/master/spacewalk/certs-tools/rhn_bootstrap_strings.py and it's quite similar, with the difference that it uses `/etc/os-release` to build the path for the Bootstrap repository.

In this case, you can deploy your changes to test them in a way similar to the way you deployed changes for `Step 2` and `Step 3`, with the path on the Server being in this case `/usr/lib/python3.6/site-packages/certs/rhn_bootstrap_strings.py`. Then follow the [Uyuni documentation](https://www.uyuni-project.org/uyuni-docs/en/uyuni/client-configuration/registration-bootstrap.html) as usual.

# Step 5: Run some smoke tests

If you could bootstrap at least one client, it's time to run some tests to verify that basic things are working, namely:

- Package management: try to install, remove and update a package
- Patching: see if Uyuni detects any patch to be applied to the client, and if you can apply said patch
  - Could be you need to wait a few days
  - Keep in mind not all GNU/Linux Distributions offer patches
- [Enable a formula](https://www.uyuni-project.org/uyuni-docs/en/uyuni/reference/systems/system-details/sd-formulas.html) (for example the one for locale) and adjust it (for locale: change the timezone to UTC or  adifferent one), then apply the highstate. Verify that there are no errors.
- Use [salt remote commands](https://www.uyuni-project.org/uyuni-docs/en/uyuni/reference/salt/salt-remote-commands.html) at least once

Take not of all results.

# TODO: Step 6: Documentation

The Uyuni documentation is stored at github.com/uyuni-project/uyuni-docs/

At this stage, you are ready to prepare a PR for the documentation.

1. Familiarize yourself with https://github.com/uyuni-project/uyuni-docs/blob/master/parameters.yml. It is important as you should always use a parameter when talking about the Distribution. For example at the doc you will be using `{oracle}` and not `Oracle Linux`
  - This is important as if for example Oracle changes the company name, we don't need to change doces of documents. We change just this file and a rebuild of the documentation will see the change.
2. If you new distribution is not there, you need to add at least one new parameter to that file. Say for example you want to add `My Awesome Linux`. You'd crate a key `myawesome`, with value `My Awesome Linux`.
3. All the other files you will need to change are at https://github.com/uyuni-project/uyuni-docs/tree/master/modules/client-configuration

There are now two possibilities:
1. You are adding just a new version of an Distribution that is already at Uyuni, so you need to modify.
   - `pages/clients-<distribution>.adoc`
   - `pages/supported-features-<distribution>.adoc`
   - `pages/supported-features.adoc`
2. You are adding a completely new Distribution (does not matter if it's based on something else, as long as it's not a spinoff), so you need to:
   - Create new files:
     - `pages/registration-overview-<distribution>.adoc`   
     - `pages/clients-<distribution>.adoc`
     - `pages/supported-features-<distribution>.adoc`
     - `pages/supported-features.adoc`
   - Add the files to the table of contents by changing:
     - `nav-client-configuration-guide.adoc`

Finally, in all cases, you need to add an entry to https://github.com/uyuni-project/uyuni-docs/blob/master/CHANGELOG.md

You should also render the documentation. How to do this, and a lot more of information about how to contribute to the Documentation is at the [Documentation Wiki](https://github.com/uyuni-project/uyuni-docs/wiki)

# TODO: Step 7: Bonus, identify package vendors via GPG keys

# TODO: Step 8: Testsuite and tests

# TODO: Step 9: Bonus, Java