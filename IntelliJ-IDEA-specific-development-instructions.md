## Get started
 - IntelliJ requires `libgthread-2_0-0`, so make sure to have it installed: `sudo zypper in libgthread-2_0-0`
 - Install IntelliJ IDEA Community
   - The recommended way is using the jb toolbox (https://www.jetbrains.com/toolbox/) if you use this to install it, it makes upgrading easier. IntelliJ cannot upgrade itself, nor can you upgrade by un-tarring the new version.  But the toolbox makes upgrades easy.  
   - Alternatively, download and install IntelliJ IDEA Community from [the official site](https://www.jetbrains.com/idea/)
   
 - locate the file `idea64.vmoptions` and check (or if the case update) the ram being at list 4Gb, check/update the entry in the file with `-Xmx4G`
 - run IntelliJ
 - click on *New* -> *Project from existing sources*, select the root directory (`uyuni`, or `Manager-5.2` or whatever it is)
 - accept project format defaults and auto-discovered source directories by clicking *Next*
 - from the Libaries list, uncheck all items
 - from the Modules list, only check the items corresponding to the following directories:
   - `uyuni/java/code` (change the name to `code`)
   - `uyuni/branding/java/code` (change the name to `branding`)
 - add an appropriate JDK location (currently ver 17) and click on *Finish*. On openSUSE the JDK path is `/etc/alternatives/java_sdk_17/`
 - enable automatic building:
   - click on *File* -> *Settings...* -> *Build, Execution, Deployment* -> *Compiler* and flag *Build project automatically*

 - configure import organization rules consistent with the project:
   - click on *File* -> *Settings...* -> *Editor* -> *Code Style* -> *Java* -> *Imports*

Either click on the cog icon > *Import Scheme* > *IntelliJ IDEA code style XML* and select the `<repo_root>/java/conf/intellij-codestyle.xml` file, or do the following changes:

     - check *Use single class import*
     - check *Layout static imports separately*
     - edit the *Import Layout* list to contain:
       - *import static all other imports*
       - *`<blank line>`*
       - *import com.redhat.rhn.**
       - *`<blank line>`*
       - *import com.suse.**
       - *`<blank line>`*
       - *import com.**
       - *`<blank line>`*
       - *import org.**
       - *`<blank line>`*
       - *import java.**
       - *`<blank line>`*
       - *import javax.**
       - *`<blank line>`*
       - *import all other imports*

## Run JUnit tests
 - click on *File* -> *Project Structure...* -> *Modules* -> `code` -> *Dependencies* -> *+* -> *Module dependency* -> *branding* -> *OK* to include branding classes and files in the build
 - click on *File* -> *Project Structure...* -> *Modules* -> `code` and mark the directory `webapp` as *Resources*
 - click on *Run* -> *Edit Configurations...* -> *Defaults* -> *JUnit* and edit the form on the right hand side panel
 - if you need to limit the tests to be run to a package, add the package name in *Package:*
 - select *In single module*
 - add the following *VM options:* `-ea -Drhn.config.dir=$MODULE_DIR$/../buildconf/test/ -Dlog4j.threshold=debug`
 - click *OK*
 - click on *Run* -> *Run: <PACKAGE NAME>*

## Debugging

 - to debug a remote instance:
   - click on *Run* -> *Edit Configurations...* -> *+* sign. Accept all defaults apart from *Host* and *Port*:
     - 8003 for Tomcat
     - 8001 for Taskomatic
     - 8002 for Search by default on sumaform

## Ivy integration
 - click on *File* -> *Settings...* -> *Plugins* -> *Browse repositories...* -> type "IvyIDEA" -> *Install* to install the Ivy plugin
   - click on *Restart IntelliJ IDEA* to activate the plugin
   - click on *File* -> *Project Structure...* -> *Modules* -> right click on `code` -> *+* -> *IvyIDEA* to enable the plugin for the project
   - click on *...* (top) to select the Ivy configuration path: `spacewalk/java/buildconf/ivy/ivy-suse.xml`
   - flag *Use module specific ivy settings*
   - click on *Use your own* (bottom) to select the Ivy configuration path: `spacewalk/java/buildconf/ivy/ivyconf.xml` and apply
 - click on *Tools* -> *IvyIDEA* -> *Resolve for all modules* to get updated Ivy dependencies

**When switching branches** that have different dependencies (notably, major versions) you will have to click on:
 - *Tools* -> *IvyIDEA* -> *Remove all resolved libraries*
 - *Tools* -> *IvyIDEA* -> *Resolve for all modules*
 - *Build* -> *Rebuild project*

## CheckStyle integration
 - click on *File* -> *Settings...* -> *Plugins* -> *Browse repositories...* -> type "CheckStyle-IDEA" -> *Install* to install the CheckStyle plugin
 - click on *Restart IntelliJ IDEA* to activate the plugin
 - click on *File* -> *Settings...* -> *Tools* -> *Checkstyle* and change *Checkstyle version* to the version in `buildconf/ivy/ivy-suse.xml` (currently 10.12.7), click on *Apply*
 - click on the *+* sign next to *Configuration File*
   - *Description*: SUSE Manager
   - select *Use a local Checkstyle file*, select `spacewalk/java/buildconf/checkstyle.xml`
   - flag *Store relative to project location*, click on *Next*
   - set the following values for properties:
     - `checkstyle.cache.file`: `<PATH_TO>/spacewalk/java/build/checkstyle.cache.src`
     - `checkstyle.header.file`: `<PATH_TO>/spacewalk/java/buildconf/LICENSE.txt`
     - `checkstyle.suppressions.file`: `<PATH_TO>/spacewalk/java/buildconf/checkstyle-suppressions.xml`
     - `javadoc.lazy`: `false`
     - `javadoc.method.scope`: `public`
     - `javadoc.type.scope`: `package`
   - click on *Finish*, then flag the file as *Active*, then click on *Apply* one more time
   - one new mini-tab will appear at the bottom of the screen with options

## Further settings to avoid CheckStyle violations

These are recommended IDE settings that help respecting style guidelines independent of the CheckStyle plugin:
 - enabling automatic import completion: click on *File* -> *Settings...* -> *Editor* -> *General* -> *Auto Import* -> *Insert imports on paste:* -> select *Always*. On the same form, check *Add unambiguous imports on the fly* and *Optimize imports on the fly (for current project)*
 - disabling "star imports": click on *File* -> *Settings...* -> *Editor* -> *Code Style* -> *Java* -> *Imports* -> *Class count to use import with '&ast;'* -> 999 and *Names count to use static import with '&ast;'* -> 999
 - wrapping and braces: *Settings...* -> *Editor* -> *Code Style* -> *Java* -> *Wrapping and Braces*. Under *'try' statement* check *'catch' on new line* and *'finally' on new line*; under *'if' statement* check *'else' on new line*

## SonarQube for IDE integration
Preliminary step: create access token on SonarCloud
* Go to SonarCloud Uyuni instance (https://sonarcloud.io/project/overview?id=uyuni-project_uyuni)
* Log In with GitHub credentials, accept all settings
* Go to upper left icon: Account / My Account / Access Tokens
* In Personal Tokens:
  * Enter token name: e.g. SonarCloudMyToken
  * Set expiration date (no expiration or others in the combo)
  * Generate Token
  * Copy token value to clipboard (**WARNING: Make sure you copy it now and store it in a safe place, you won't be able to see it again!**)

SonarQube for IDE installation in Intellij
On Intellij:
* File > Settings > Plugins
  * Install SonarQube for IDE

* File > Settings > Tools > SonarQube for IDE 
  * Click on “+” 
    * New Connection window
      * Enter connection name: e.g. Sonar Cloud Uyuni
      * Select SonarQube cloud
      * click Next

    * Token: paste token value previously created on https://sonarcloud.io/
      * click Next
    * Select uyuni-project organisation
      * click Next, Next, Create
    * On main window, click Apply

* File > Settings > Tools > SonarQube for IDE > Project Settings
  * Check box: Bind project to SonarQube (server, Cloud)
  * Connection: choose “Sonar Cloud Uyuni” connection
  * Project key: use `Search in list` button and choose “uyuni-project_uyuni”
  * Confirm

The appearance of how the plugin highlights the errors can be customised in Settings > Editor > Color Scheme > SonarQube for IDE.
The the effect, the color and the font can be personalised here.

## Faster deployments via `manager-build.xml`
 - change the output directory to enable quick `manager-build.xml` deploys:
   - click on *File* -> *Project Structure...* -> *Modules* -> `code` -> *Paths*, click on *Use module compile output path* and set:
   - *Output path* to `spacewalk/java/build/classes`
   - *Test output path* to `spacewalk/java/build/tests`
 - grab Ivy dependencies in the `spacewalk/lib` directory: `ant -f manager-build.xml ivy`
 - enable precompiled file use by adding a `precompiled=true` line in `buildconf/manager-developer-build.properties` (e.g. make a copy of `buildconf/manager-developer-build.properties.example`, then rename and edit the new file).
 - Note: If using `precompiled=true` make sure to set the `-parameters` compile argument in `IntelliJ > Settings > Build, Execution, Deployment > Compiler > Java Compiler > Additional command line parameters`. Otherwise parameter names cannot be resolved when using the HTTP over JSON API, which will lead to `No method exists with the matching parameters` message if using any method that requires any parameters to be passed.


## Issues
All imports red?  Try any the following:
```
File -> Synchronize
File -> Invalidate caches / Restart
```
