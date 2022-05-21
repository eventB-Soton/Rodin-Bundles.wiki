To update the Rodin Bundles, please follow the steps below:
1. [Fork and clone](https://github.com/eventB-Soton/Rodin-Bundles/wiki/Fork-rodin-bundles-repository) - Fork this repository and create a cloned local repository.
1. Update the Rodin platform base.
1. Update the features.
1. Create a pull request.
1. Create a release.

## Fork Repository
* [Fork](https://github.com/eventB-Soton/Rodin-Bundles/fork) this repository to your GitHub space
* Clone the forked repository to create a local repository.

## Update the Rodin Platform Base
* To update to the latest Rodin Platform, we need the latest developer package, which can be downloaded from the [Core Rodin Platform on SourceForge](https://sourceforge.net/projects/rodin-b-sharp/files/Core_Rodin_Platform/). Download the latest archive (i.e., the *zip* file with the name starting with *org.rodinp.dev*) from the latest Rodin Platform folder (e.g., *3.7*). Unzip the archive into a folder (**Note** the zip does not contain a folder so you should create the folder first).

* Update the *rodin-version* in *ac.soton.rodinp.releng/pom.xml* to match the version of the based Rodin Platform. For 3.7.0, it is *rodin-3.7.0.202204290954-46a4e4e99*

* Update the developer package in *ac.soton.rodinp.releng/pom.xml*. The entry is *<rodin-dev>* which should be the name of the folder where the developer package is unzipped.

* Update the Eclipse Releases Update Site to match the Eclipse version of the Rodin Platform, for example, for Rodin 3.7.0, it is *2021-12*

* Update the *<version>* number of the different bundles to match the version number of the Rodin Platform, and update the *<bundle-suffix>* accordingly.
    * For releases, edit *<version>* entry in *ac.soton.rodinp.releases/pom.xml*, e.g., for Rodin 3.7.0 to *<version>3.7.0-SNAPSHOT</version>*. Also edit *<bundle-suffix>* to the bundle version, e.g., *RL2206* for June 2022 build.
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

## Bug Reports/Improvements
If you notice a bug or have a good idea for improvement, please add it to the [Issues page](https://github.com/eventB-Soton/Rodin-Bundles/issues).