We do not work directly on this repository but will fork and contribute the changes via pull requests.

== Create a New Fork and Clone
Follow the steps below to create the fork and a local clone. You only need to do this once.

* [Fork](https://github.com/eventB-Soton/Rodin-Bundles/fork) this repository to your GitHub space

* [Clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) the forked repository to create a local repository.

* [Add a remote](https://docs.github.com/en/get-started/getting-started-with-git/managing-remote-repositories) name `eBSoton` to track the main repository, i.e. with the URL `git@github.com:eventB-Soton/Rodin-Bundles.git` (for SSH) or `https://github.com/eventB-Soton/Rodin-Bundles.git` (for HTTPS). From terminal, you can use the following command (for example with SSH) `git remote add eBSoton git@github.com:eventB-Soton/Rodin-Bundles.git`

Once finished, you will have a local repository that tracks the two remotes: (1) (by default) `origin`: the forked repository on your GitHub area, and (2) `eBSoton`: the main Rodin-Bundles repository on eventB-Soton.

== Update Existing Clone and Fork
If you use the existing fork and clone, make sure that they are up-to-date.

* Make sure that the local `main` branch is up-to-date with the `main` branch of the `eBSoton` remote

```
git pull eBSoton main
```