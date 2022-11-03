The tool tito with required changes to work with SUSE specials can be found at   https://download.opensuse.org/repositories/systemsmanagement:/Uyuni:/Utils/

You need to add the correct repository for your system, and then install `tito`:

```sh
sudo zypper addrepo --priority 100 obs://systemsmanagement:Uyuni:Utils systemsmanagement:Uyuni:Utils
sudo zypper refresh
sudo zypper install tito
```


