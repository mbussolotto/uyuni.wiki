# Requirements

- Python3
- An OBS account able to create projects at https://build.opensuse.org/project/show/systemsmanagement:Uyuni and submit packages to https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Stable
- The account configured at ~/.osrc

# Procedure

1. Get a green cucumber testsuite.
2. Lock master branch at https://github.com/uyuni-project/uyuni/settings/branch_protection_rules/2243617 (add yourself to Restrict who can push to matching branches)
3. Submit packages with https://ci.suse.de/view/Manager/view/Manager-Head/job/manager-Head-2obs/ and there should be no changes.
4. Go to https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Master and https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Master:Other and check if all packages are built.
4. Promote the packages with the help of `release-uyuni` script. For example if you want a new version 4.0.1 for openSUSE Leap 42.3 run:
   ```bash
   ./release-uyuni -u 4.0.1 -l 42.3
    ```
    Wait until the script is complete
5. Wait until both https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Stable and https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Snapshots:X.Y.Z (replace X.Y.Z with the version you are releasing) have all the packages built and without errors.
6. Lock the two projects with `osc lock`. For example for 4.0.1:
   ```bash
   osc lock systemsmanagement:Uyuni:Stable
   osc lock systemsmanagement:Uyuni:Snapshots:4.0.1
   ```
7. Announce the new release at twitter, IRC channel and uyuni-announce and uyuni-devel mailing lists.