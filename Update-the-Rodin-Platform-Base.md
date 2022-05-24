* Update the feature version for *org.rodinp.platform* to the latest in the corresponding *Rodin.product* file for each bundle. For Rodin 3.7.0, it should be *3.7.0.qualifier*. For target bundle, the following features also need to be updated:
    * org.eventb.ide.source
    * org.rodinp.platform.source
    * org.rodinp.platform.tests.source
    * org.eclipse.sdk
    * org.eclipse.emf.sdk
    * org.eclipse.egit (also for Releases)

* Run *mvn clean verify* from the top folder level to build the bundles with the new Rodin Platform base.

* Update the following feature versions. The latest versions of the features can be found in the corresponding update sites.
    * 'org.rodinp.platform': The latest version is in the Rodin platform.
    * 'org.eclipse.egit': *Eclipse 2021-12 - http://download.eclipse.org/releases/2021-12* (Git integration for Eclipse)