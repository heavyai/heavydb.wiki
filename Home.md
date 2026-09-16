# HeavyDB
HeavyAI, formerly OmniSciDB amd MapD Core, is an open source SQL-based, relational, columnar database engine powered by HeavyDB.  

In this wiki you will find documentation, resources and updates for developers working with (or contributing to) the [HeavyDB project](https://github.com/heavyai/heavydb). 

# HeavyDB Overview
HeavyDB is an open-source, GPU-accelerated database that is the foundation of the HeavyAI platform.  

![HeavyAI Architecture](https://app.buildwithfern.com/_next/image?url=https%3A%2F%2Ffdr-prod-docs-files-public.s3.us-east-1.amazonaws.com%2Fheavyai.docs.buildwithfern.com%2F5efbcf4b40abef2752420cf2d52c8ac0d9cba4a759d37855a2c7b1d8b0415112%2Fdocs%2Fassets%2FHeavyArchitecture_light.png%3FX-Amz-Algorithm%3DAWS4-HMAC-SHA256%26X-Amz-Content-Sha256%3DUNSIGNED-PAYLOAD%26X-Amz-Credential%3DAKIA6KXJSKKNFOCF7G4B%252F20260916%252Fus-east-1%252Fs3%252Faws4_request%26X-Amz-Date%3D20260916T191339Z%26X-Amz-Expires%3D604800%26X-Amz-Signature%3Dc432145ca0adb0c0b4e933020654965c222bde75edfef161ce911f68801f0a13%26X-Amz-SignedHeaders%3Dhost%26x-amz-checksum-mode%3DENABLED%26x-id%3DGetObject&w=1920&q=75)

## Brief Explanation of Architecture:

HeavyAI provides a comprehensive platform for data analysis.

* [HeavyDB](https://github.com/heavyai/heavydb/wiki/OmniSciDB-Overview): an open-source SQL engine. This project does not require a license.
* [Heavy Render](https://docs.nvidia.com/heavyai/overview#heavyrender): server-side rendering. 
* [Heavy Immerse](https://docs.nvidia.com/heavyai/immerse/introduction-to-immerse): web-based data visualization. 

For a complete and detailed overview, please visit the [HeavyAI Documentation website.](https://docs.nvidia.com/heavyai)

Additional information about the technical architecture can be found by visiting the [Architecture](https://github.com/heavyai/heavydb/wiki/Architecture) page.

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

