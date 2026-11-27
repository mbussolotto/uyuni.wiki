# Requirements

- Python3
- osc package:

  `zypper in osc`
- tito:

  Install tito from https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Utils
- tito-wrapper:

  Clone the [repository](https://gitlab.suse.de/galaxy/tito-wrapper) (repo to be published in GitHub in the future) and call `tito-wrapper` from the root of the Git repository.

  I suggest you create a link to `tito-wrapper` at `~/bin`, so you can call it without specifying the path.

- An OBS account able to create projects at https://build.opensuse.org/project/show/systemsmanagement:Uyuni and submit packages to https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Stable

  ...and the account configured at `~/.osrc`, or at the place where you have the configuration file for `osc`

- [python-libarchive module](https://pypi.org/project/python-libarchive/) for Python3 installed (required by the tool [`uyuni-check-version`](https://github.com/uyuni-project/uyuni/blob/master/rel-eng/uyuni-check-version)

# Procedure

## Some days before the release

1. Check all the [tests](https://ci.suse.de/view/Manager/view/Uyuni/): everything should be green, in particular the acceptance testsuite or otherwise release must be approved by QA (later).
1. [Lock](https://github.com/uyuni-project/uyuni/settings/branch_protection_rules/2243617) the `master` branch (check the checkbox for `Restrict who can push to matching branches`)
1. [Lock](https://github.com/uyuni-project/uyuni-tools/settings/branch_protection_rules/37702039) the `main` branch for the uyuni-tools as well (check the checkbox for `Restrict who can push to matching branches`)
1.  Send an email to galaxy-devel informing that the branch `master` is locked, and adjust the topic on the slack `#team-susemanager` channel
1. Ask the Doc Squad:
   * a PR to https://src.opensuse.org/uyuni/uyuni-docs_en on branch uyuni-main
   * a PR for the main documention and ReportDB documentation at the [documentation repository, gh-pages branch](https://github.com/uyuni-project/uyuni-docs/tree/gh-pages)
   * a PR for the [documentation API repository, gh-pages branch](https://github.com/uyuni-project/uyuni-docs-api/tree/gh-pages). 
   * tell them which is going to be the Uyuni version to be released
   * tell them if there is an API version change. Developers should inform relengs, but if it's not the case the `rel-eng/uyuni-check-version` at the Git repository will show the info
1. Confirm that the documentation is ready.
1. After the branch freeze, ask Orion to prepare the PR for the code translations from `master-weblate` to `master`. If nobody from Orion is available, ask Pascal Arlt.
1. Verify if there is any important pending PR on the following:
   * https://src.opensuse.org/uyuni/UyuniTools/pulls
   * https://src.opensuse.org/uyuni/Uyuni/pulls
   * https://github.com/uyuni-project/uyuni/pulls
   * https://github.com/uyuni-project/uyuni-tools/pulls
1. Open a PR to bump the products and patterns files. This has to follow a specific procedure which is described here: https://src.opensuse.org/uyuni/Uyuni/src/branch/uyuni-main/README.md
1. Quick review changelogs with `tito-wrapper`, and request changes if needed.
1. Starting from the `master` branch at your local git clone (make sure it's updated!)
   * Adjust the version number in `web/conf/rhn_web.conf` (`web.version.uyuni`)
   * Check if the `susemanager-schema` package has a migration path to the new version (first check `schema/spacewalk/susemanager-schema.spec` and take note of the Version value (in format `X.Y.Z`), then see if there is a directory `schema/spacewalk/upgrade/susemanager-schema-X.Y.Z-to-susemanager-schema-X.Y.Z+1` with contents). E.g.: if current version for package is `4.4.10`, then after tagging the package version will be `4.4.11`, so there should be a folder `susemanager-schema-4.4.10-to-susemanager-schema-4.4.11`

     If not:
     * Create a new directory for the database migration scripts in `schema/spacewalk/upgrade`
     * Create an empty file called `.gitkeep` in it (otherwise the empty directory couldn't be added to git)
     * Add the directory to git, commit, push back to the remote of current branch
   * Check if the `susemanager-schema` package has a migration path between the last SUSE Manager version (as of today 4.3.X) and the latest version of the `susemanager-schema` there, and the newest `X.Y.0` version for `susemanager-schema` at Uyuni.

     For example, if latest SUSE Manager 4.3 schema version is `4.3.15`, and Uyuni schemas are `4.4.X`, then the following folder must exist in `master`: `susemanager-schema-4.3.15-to-susemanager-schema-4.4.0`

     If not:

     * Create a new directory for the database migration scripts in `schema/spacewalk/upgrade`
     * Create an empty file called `.gitkeep` in it (otherwise the empty directory couldn't be added to git)
     * Add the directory to git, commit, push back to the remote of current branch
   * Now repeat the same procedure, this time for the `uyuni-reportdb-schema` package (located at `schema/reportdb`). There must be migration paths to the new Uyuni reportdb schema versions, and to from the latest SUSE Manager.
   * Now you can start listing which packages need tagging:
     * `tito-wrapper -c`
        If there are errors, fix them. You can get more info about the commits for each package with `tito report --untagged-commits`, you can also focus on errors with `tito-wrapper -g`
     * Enter in every subproject that needs tagging and then:
       * Tag it:

         `tito tag`

         The entries for the changelog should be there when everybody followed this. All Bug, CVE and Fate numbers should be there.

         Notice an empty point is automatically created and you must remove it if you won't use it, as well as the empty line below it.
       * Follow the `tito` instructions: push tags to remote
1. Check that the job [uyuni-Master-releng-2obs](https://ci.suse.de/view/Manager/view/Uyuni/job/uyuni-Master-releng-2obs/) job has packaged the whole tagging and submitted the changes from `master` branch into https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Master (changes will propagate to the client tools for linked packages)
1. Run `rel-eng/uyuni-check-version` at the Git repository, to check what other packages need changes and adjust them.
1. Prepare the release notes PR, send it to be reviewed.
1. Merge the release notes PR, submit the release notes to [systemsmanagement:Uyuni:Master](https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Master)
1. Prepare the PR for the [website repository, master branch](https://github.com/uyuni-project/uyuni-project.github.io), including announcement at the main page, updates to the stable page, news page, new doc folder (PDFs) with doc and release notes.
1. Prepare the email announcement and the twitter announcement, add them as comments to this card.
1. Prepare a backup snapshot
    1. Prepare a new [snapshot project](https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Snapshots) as `systemsmanagement:Uyuni:Snapshots:YYYY.MM`. You can use [systemsmanagement:Uyuni:Snapshots:2023.03](https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Snapshots:2023.03) as base, but make sure you adjust the meta configuration to match the version and the expect Leap version used as base OS.
    1. Modify the [meta configuration](https://build.opensuse.org/projects/systemsmanagement:Uyuni:Stable/meta) for `systemsmanagement:Uyuni:Stable`, so the promotion is done against the new Snapshot. Change the `releasetarget` to the new snapshot version
    1. After the release to stable, we do a release to the snapshot target


## At the release date

1. Check all the [tests](https://ci.suse.de/view/Manager/view/Uyuni/): everything should be green, in particular the acceptance testsuite or otherwise release must be approved by QA.
1. Specifically, make sure everything is still [building](https://ci.suse.de/view/Manager/view/Uyuni/job/uyuni-Master-dev-at-obs/) and [server and proxy are installable](https://ci.suse.de/view/Manager/view/Uyuni/job/Uyuni-Master-releng-Media-Install-Test/).
1. Run `rel-eng/uyuni-check-version` at the Git repository, to make sure nothing is missing
1. Go to https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Master and https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Master:Other and the client projects until everything is built.
1. Release the Uyuni Packages, looping through them:
```
    osc release systemsmanagement:Uyuni:Master $package
```
1. Release the packages for the client tools: 
    ```
    osc release systemsmanagement:Uyuni:Master:CentOS7-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:ContainerUtils
    osc release systemsmanagement:Uyuni:Master:Debian12-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:Debian13-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:EL10-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:EL8-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:EL9-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:SLE12-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:SLE15-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:SLE16-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:SLMicro6-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:Tumbleweed-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:Ubuntu2204-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:Ubuntu2404-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:Ubuntu2604-Uyuni-Client-Tools
    osc release systemsmanagement:Uyuni:Master:openSUSE_Leap_16-Uyuni-Client-Tools
    ```
1. Wait until all packages are released, then release to the Snapshot:
    ``` 
    osc release systemsmanagement:Uyuni:Stable
    ```
    (No snapshots for the Uyuni Client Tools)

1. Merge the PRs for the site, the main doc and ReportDB, and the API doc.
1. Review that the [site](https://github.com/uyuni-project/uyuni-project.github.io/actions/workflows/pages/pages-build-deployment), [main doc and ReportDB](https://github.com/uyuni-project/uyuni-docs/actions/workflows/pages/pages-build-deployment), and the [API doc](https://github.com/uyuni-project/uyuni-docs-api/actions/workflows/pages/pages-build-deployment) were published
1. Create a git branch (`Uyuni-XXXX.YY`), and push it
1. Announce: mailing lists, twitter and Gitter (update the topic for the `users` channel)
1. [Unlock](https://github.com/uyuni-project/uyuni/settings/branch_protection_rules/2243617) the `master` branch (uncheck the checkbox for `Restrict who can push to matching branches`)
1. [Unlock](https://github.com/uyuni-project/uyuni-tools/settings/branch_protection_rules/37702039) the `main` branch of uyuni-tools (uncheck the checkbox for `Restrict who can push to matching branches`)
1. Send an email to galaxy-devel informing that the branch `master` is unlocked, and adjust the topic on the slack `#team-susemanager` channel

## 24h after the release
1. Update the [test container images](https://github.com/uyuni-project/uyuni/wiki/Build-test-container-images)
> :information_source: We wait 24h release to give time to the opensuse mirrors to be in sync.
