**[PackPack](https://github.com/packpack/packpack)** is our tool to build RPM and Debian packages from git repository using Docker.
Key features of **[PackPack](https://github.com/packpack/packpack)** are:

* Fast reproducible builds using Docker containers
* Semantic versioning based on annotated git tags
* Support for all major Linux distributions as targets

### Prerequisites

Install Docker using instructions from [docker.com](https://docs.docker.com/engine/installation/)

### Usage

Clean the git repository:

```
cd path/to/tarantool
git clean -f -x -d
git submodule foreach git clean -f -x -d
```

Build a package:

```
OS=centos DIST=6 packpack
```

That is it. See [README.md](https://github.com/packpack/packpack#getting-started) in packpack/packpack repo for additional details.
