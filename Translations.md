# Translations

## Update and Pack translation files

### Web UI

Go to the git root directory

```bash
$> cd java
$> scripts/pack-i18n
...
TAR available at java/uyuni-java-xliff.tar.bz2
$> cd ../web/po
$> make update-po clean
$> cd ..
$> tar cfvj spacewalk-web-po.tar.bz2 po/*.po*
```