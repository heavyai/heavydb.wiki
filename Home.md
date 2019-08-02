# OmniSciDB
OmniSciDB, formerly MapD Core, is an open source SQL-based, relational, columnar database engine powered by [OmniSci](https://community.omnisci.com/home). 

In this wiki you will find documentation, resources and updates for developers working with (or contributing to) the [OmniSciDB project](https://github.com/omnisci/omniscidb/). 

# OmniSciDB Overview
OmniSciDB is an open-source, GPU-accelerated database that is the foundation of the OmniSci platform.  

![OmniSciDB Architecture](https://www.omnisci.com/contentassets/f4aca4cb63ef4b7b940d7c29d9111b3f/os_marketecture-diagram.png)

## Brief Explanation of Architecture:

Omnisci provides a comprehensive platform for data analysis.

* [OmniSciDB](https://github.com//omnisci/omniscidb/wiki/OmniSciDB-Overview): an open-source SQL engine. This project does not require a license, and does not include OmniSci Immerse or Rendering. 
* [OmniSci Render](https://www.omnisci.com/docs/latest/1_overview.html): server-side rendering. This functionality is only available in the licensed product.
* [OmniSci Immerse](https://www.omnisci.com/docs/latest/3_0_analytics.html): web-based data visualization. This functionality is only available in the licensed product.

For a complete and detailed overview, please visit the [OmniSci website.](https://www.omnisci.com/docs/latest/1_overview.html)

Additional information about the technical architecture can be found by visiting the [Architecture](https://github.com/omnisci/omniscidb/wiki/Architecture) page.

# Quickstart

- Install the dependencies mentioned in the [Dependencies](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Dependencies) page.
- [Download and Install](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#downloads-and-installation-instructions) the package.
- Read up about [Usage and Configuration](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#building)
- Initialize servers [using a wrapper](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#starting-using-the-startomnisci-wrapper) or [manually](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#starting-manually)
- [Load sample data.](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#working-with-data) Sample sets can be found in the [Data Set Library](https://community.omnisci.com/browse/new-item2).
- Perform a Sample Query

For complete [download and installation instructions](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#downloads-and-installation-instructions), please visit the [Documentation](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation) page.
***
# Navigating Around
| [OmniSciDB](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Overview) | [Documentation](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation) | [Setup](https://github.com/omnisci/omniscidb/wiki/Setup) | [Community & Resources](https://github.com/omnisci/omniscidb/wiki/Community-&-Resources) |
| :--: | :--: | :--: | :--: |
| Overview of OmniSciDB| Developer Friendly Technical Documentation | Step-by-step getting started documentation | Important links, community resources and updates |
***

# Downloads and Installation Instructions

Developers can find a complete list of resources, installation instructions, videos and resources for installing OmniSciDB by visiting the [Downloads](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Downloads) page or [Documentation](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation). 

Additional information on set up can be found by visiting the [Setup](https://github.com/omnisci/omniscidb/wiki/Setup) page.

### Pre-built binaries for Linux for stable releases of the project:

| Distro | Package type | CPU/GPU | Download Link | Installation Guide |
| --- | --- | --- | --- | --- |
| CentOS | RPM | CPU | https://releases.omnisci.com/os/yum/stable/cpu | https://www.omnisci.com/docs/latest/4_centos7-yum-cpu-os-recipe.html |
| CentOS | RPM | GPU | https://releases.omnisci.com/os/yum/stable/cuda | https://www.omnisci.com/docs/latest/4_centos7-yum-gpu-os-recipe.html |
| Ubuntu | DEB | CPU | deb https://releases.omnisci.com/os/apt/ stable cpu | https://www.omnisci.com/docs/latest/4_ubuntu-apt-cpu-os-recipe.html |
| Ubuntu | DEB | GPU | deb https://releases.omnisci.com/os/apt/ stable cuda | https://www.omnisci.com/docs/latest/4_ubuntu-apt-gpu-os-recipe.html |
| * | tarball | CPU | https://releases.omnisci.com/os/tar/omnisci-os-latest-Linux-x86_64-cpu.tar.gz |  |
| * | tarball | GPU | https://releases.omnisci.com/os/tar/omnisci-os-latest-Linux-x86_64-cuda.tar.gz |  |

***

# Contributing
Developers are encouraged to contribute to this open source project. Check out the [Contributing](https://github.com/omnisci/omniscidb/wiki/Contributing) page to learn more. 

## Need Help?
If you have questions and would like to connect with the maintainers of this open source project, please visit the official [online forum and community.](https://community.omnisci.com/home)

# Copyright & License
This project is licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).

The repository includes a number of third party packages provided under separate licenses. Details about these packages and their respective licenses is at [ThirdParty/licenses/index.md](https://github.com/omnisci/omniscidb/tree/master/ThirdParty).

