### Binary
You can download the [latest release binaries](https://github.com/eventB-Soton/Rodin-Bundles/releases/latest) directly for your operating systems. Currently, the binaries are for 64-bits Windows, Linux, and Mac OSX. You can extract the bundle from the downloaded archive and run the binary from there.

### Source build
In case you want to rebuild the bundle for your platform, you can clone this repository. Running *mvn clean verify* at the top level folder will build all bundles. Individual bundle (resp. Releases, Baseline, or Target) can be built by running *mvn clean verify* within the corresponding folder (resp. *ac.soton.rodinp.baseline*, *ac.soton.rodinp.releases*, *ac.soton.rodinp.target*.
