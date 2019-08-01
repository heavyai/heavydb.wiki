# Quickstart

- Install the dependencies mentioned in the [Dependencies](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Dependencies) page.
- [Download and Install](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#downloads-and-installation-instructions) the package.
- Read up about [Usage and Configuration](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#building)
- Initialize servers [using a wrapper](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#starting-using-the-startomnisci-wrapper) or [manually](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#starting-manually)
- [Load sample data.](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#working-with-data) Sample sets can be found in the [Data Set Library](https://community.omnisci.com/browse/new-item2).
- Perform a Sample Query

# Ready to Build?
| [Documentation](https://github.com/snowcrash007/omniscidb/wiki/OmniSciDB-Documentation)| [Contributing](https://github.com/omnisci/omniscidb/wiki/Contributing) | [Partner Marketplaces](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Partners) | [Tutorials & Demos](https://github.com/omnisci/omniscidb/wiki/Tutorials-&-Demos) |
| :--: | :--: | :--: | :--: |
| Developer Friendly Technical Documentation | Learn more about partner marketplaces. | Step-by-step getting started documentation | Important Links, community resources and updates |

# Downloads and Installation Instructions

OmniSci provides pre-built binaries for Linux for stable releases of the project:

| Distro | Package type | CPU/GPU | Download Link | Installation Guide |
| --- | --- | --- | --- | --- |
| CentOS | RPM | CPU | https://releases.omnisci.com/os/yum/stable/cpu | https://www.omnisci.com/docs/latest/4_centos7-yum-cpu-os-recipe.html |
| CentOS | RPM | GPU | https://releases.omnisci.com/os/yum/stable/cuda | https://www.omnisci.com/docs/latest/4_centos7-yum-gpu-os-recipe.html |
| Ubuntu | DEB | CPU | deb https://releases.omnisci.com/os/apt/ stable cpu | https://www.omnisci.com/docs/latest/4_ubuntu-apt-cpu-os-recipe.html |
| Ubuntu | DEB | GPU | deb https://releases.omnisci.com/os/apt/ stable cuda | https://www.omnisci.com/docs/latest/4_ubuntu-apt-gpu-os-recipe.html |
| * | tarball | CPU | https://releases.omnisci.com/os/tar/omnisci-os-latest-Linux-x86_64-cpu.tar.gz |  |
| * | tarball | GPU | https://releases.omnisci.com/os/tar/omnisci-os-latest-Linux-x86_64-cuda.tar.gz |  |

***

## Installation Videos
### Ubuntu
* [Installing OmniSci GPU Open Source for Ubuntu Using Apt](https://www.youtube.com/watch?v=I6M-NTdxFOk&list=PLZ1MRxWc9aVB72uRlhdQMaFHOM7YA3SON&index=9)
* [Installing OmniSci GPU Open Source for Ubuntu With a Tarball](https://www.youtube.com/watch?v=tmHLH_Lt16w&list=PLZ1MRxWc9aVB72uRlhdQMaFHOM7YA3SON&index=10)

### Centos
* [Installing OmniSci GPU Open Source for CentOS Using Yum](https://www.youtube.com/watch?v=SLrlh6r6cVg&list=PLZ1MRxWc9aVB72uRlhdQMaFHOM7YA3SON&index=11)
* [Installing OmniSci GPU Open Source for CentOS With a Tarball
](https://www.youtube.com/watch?v=i4NYp-1qU9g&list=PLZ1MRxWc9aVB72uRlhdQMaFHOM7YA3SON&index=12)

# Partner Marketplaces
Easily find installation guides, videos, quickstarts and more important resources on how to set up OmniSciDB on public cloud providers such as [AWS](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Partners#aws), [Google Cloud Platform](https://github.com/snowcrash007/omniscidb/wiki/OmniSciDB-Partners#google-cloud-platform), [Azure](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Partners#azure), [Docker](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Partners#docker) and more on the [Partner](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Partners) page.

# APIS, Interfaces & Projects
## APIS & Interfaces
* [omnisql](https://www.omnisci.com/docs/latest/3_omnisql.html): omnisql is the client-side SQL console that displays query results for SQL statements you submit to the OmniSciDB Server.
* [Thrift](https://www.omnisci.com/docs/latest/6_thrift.html): OmniSciDB uses [Apache Thrift](https://thrift.apache.org/) to generate client-side interfaces. Interface definitions can be found in the `$OMNISCI_PATH/omnisci.thrift` file.
* [JDBC](https://www.omnisci.com/docs/latest/6_jdbc.html):OmniSciDB supports [Java Database Connectivity](https://www.oracle.com/technetwork/java/javase/jdbc/index.html) (JDBC) connections. 
* [ODBC](https://www.omnisci.com/docs/latest/6_odbc.html): Open Database Connectivity (ODBC) is a standard application programming interface (API) for accessing database management systems (DBMS). OmniSciDB supports ODBC connections.
* [Vega](https://www.omnisci.com/docs/latest/6_vega.html): Vega is a powerful, data-driven tool for specifying visualizations. The JSON Vega specification describes your data source and visualization properties.
* [RJDBC](https://www.omnisci.com/docs/latest/6_rjdbc.html): OmniSciDB supports the R language using [RJDBC](https://www.rforge.net/RJDBC/). RJDBC is a package implementing DBI in R on the basis of JDBC. This allows the use of any database management system (DBMS) in R through the JDBC interface.

## Projects
In addition to OmniSciDB, there are other open source projects that connect to OmniSciDB based on programming language such as Javascript, Python and Julia.

* [MapD connector](https://github.com/omnisci/mapd-connector): A JavaScript library for connecting to a OmniSci GPU database and running queries.
* [PyMapD](https://github.com/omnisci/pymapd): Python client for OmniSci GPU-accelerated SQL engine and analytics platform
* [OmniSci.jl](https://github.com/omnisci/OmniSci.jl): Julia client for OmniSci GPU-accelerated SQL engine and analytics platform.

# Resources

* [OmniSci Platform Documentation](https://www.omnisci.com/docs/latest/)
* [Release Notes](https://www.omnisci.com/docs/latest/7_0_release.html)
* [OmniSci Downloads](https://www.omnisci.com/platform/downloads/)
* [Doxygen-generated documentation](http://doxygen.omnisci.com/)
* [Community](https://github.com/omnisci/omniscidb/wiki/Community-&-Resources) page