## Get the Latest Developer Package
To update to the latest Rodin Platform, we need the latest developer package
* Download the latest developer package from the [Core Rodin Platform on SourceForge](https://sourceforge.net/projects/rodin-b-sharp/files/Core_Rodin_Platform/). This is the `zip` file with the name starting with `org.rodinp.dev` from the latest Rodin Platform folder (e.g., `3.7`). Place the `zip` file at the top level folder.
* Unzip the archive into the `org.rodin.dev` folder (**Note** the zip does not contain a folder).
````
rm org.rodin.dev/*
unzip org.rodinp.dev-x.x.x-xxxxxxxxx.zip -d org.rodin.dev
````

## Update the Releases Bundle

### Update the Releases Bundle POM file
* Open `ac.soton.rodinp.releases/pom.xml` in your favourite editor.
* Update `<version>` attribute to match the version of the Rodin Platform using `SNAPSHOT` suffix, e.g., `<version>3.7.0-SNAPSHOT</version>` for Rodin 3.7.0.
* Update the '<bundle-suffix>' properties to match the build, e.g., '<bundle-suffix>RL2206</bundle-suffix>' for June 2020 Releases Bundle.

### Update the Releases Bundle Rodin.product file
* Download the latest [Rodin.product](https://sourceforge.net/p/rodin-b-sharp/rodincore/ci/master/tree/org.rodinp.platform/Rodin.product) from the RodinCore Git repository.

* Update the version of the product to match the latest Rodin version and the bundle suffix. For example, for Rodin 3.7.0 and June 2022 Releases Bundle, the 'product' entry is as follows.
````
<product name="Rodin Platform"
uid="org.rodinp.platform.product"
id="org.rodinp.platform.product"
application="org.eclipse.ui.ide.workbench"
version="3.7.0.202204290954-46a4e4e99-RL2206"
useFeatures="true"
includeLaunchers="true">
````

* Make sure '<configurations>' and '<launcherArgs>' entries are the same as the latest 'Rodin.product' downloaded earlier. For example, for Rodin 3.7.0, they are as follows.
````
   <launcherArgs>
      <vmArgs>-Dosgi.requiredJavaVersion=11
-Xms256m
-Xmx1024m
-XX:+UseG1GC
-XX:+UseStringDeduplication
--add-modules=ALL-SYSTEM
      </vmArgs>
   </launcherArgs>

   <configurations>
      <plugin id="org.apache.felix.scr" autoStart="true" startLevel="2" />
      <plugin id="org.eclipse.core.runtime" autoStart="true" startLevel="0" />
      <plugin id="org.eclipse.equinox.common" autoStart="true" startLevel="2" />
      <plugin id="org.eclipse.equinox.event" autoStart="true" startLevel="2" />
      <plugin id="org.eclipse.equinox.p2.reconciler.dropins" autoStart="true" startLevel="4" />
      <plugin id="org.eclipse.equinox.simpleconfigurator" autoStart="true" startLevel="1" />
      <plugin id="org.eclipse.update.configurator" autoStart="false" startLevel="4" />
   </configurations>
````

* Update the following feature versions. The latest versions of the features can be found in the corresponding update sites.
    * 'org.rodinp.platform': The latest version is in the Rodin platform.
    * 'org.eclipse.egit': *Eclipse 2021-12 - http://download.eclipse.org/releases/2021-12* (Git integration for Eclipse)



* Update the *rodin-version* in *ac.soton.rodinp.releng/pom.xml* to match the version of the based Rodin Platform. For 3.7.0, it is *rodin-3.7.0.202204290954-46a4e4e99*

* Update the Eclipse Releases Update Site to match the Eclipse version of the Rodin Platform, for example, for Rodin 3.7.0, it is *2021-12*

    * For baseline, edit *<version>* entry in *ac.soton.rodinp.baseline/pom.xml*, e.g., for Rodin 3.7.0 to *<version>3.7.0-SNAPSHOT</version>*. Also edit *<bundle-suffix>* to the bundle version, e.g., *BL2206* for June 2022 build.
    * For target, edit *<version>* entry in *ac.soton.rodinp.target/pom.xml*, e.g., for Rodin 3.7.0 to *<version>3.7.0-SNAPSHOT</version>*. Also edit *<bundle-suffix>* to the bundle version, e.g., *TG2206* for June 2022 build.

* Update the version of the bundles to match the latest Rodin Platform
    * Releases: *3.7.0.202204290954-46a4e4e99-RL2206*
    * Baseline: *3.7.0.202204290954-46a4e4e99-BL2206*
    * Target: *3.7.0.202204290954-46a4e4e99-TG2206*
* Update the feature version for *org.rodinp.platform* to the latest in the corresponding *Rodin.product* file for each bundle. For Rodin 3.7.0, it should be *3.7.0.qualifier*. For target bundle, the following features also need to be updated:
    * org.eventb.ide.source
    * org.rodinp.platform.source
    * org.rodinp.platform.tests.source
    * org.eclipse.sdk
    * org.eclipse.emf.sdk
    * org.eclipse.egit (also for Releases)

* Make sure `<configurations>` and `<launcherArgs>` are the same as the new `Rodin.product`
* Run *mvn clean verify* from the top folder level to build the bundles with the new Rodin Platform base.
