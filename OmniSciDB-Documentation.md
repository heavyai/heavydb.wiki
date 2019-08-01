# Quickstart

- Install the dependencies mentioned in the [Dependencies](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Dependencies) page.
- [Download and Install](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#downloads-and-installation-instructions) the package.
- Read up about [Usage and Configuration](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#building)
- Initialize servers [using a wrapper](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#starting-using-the-startomnisci-wrapper) or [manually](https://github.com/omniscidb/omnisci/wiki/OmniSciDB-Documentation/_edit#starting-manually)
- [Load sample data.](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation#working-with-data) Sample sets can be found in the [Data Set Library](https://community.omnisci.com/browse/new-item2).
- Perform a Sample Query

# Developing OmniSciDB: Table of Contents

* [Downloads and Installation Instructions](#downloads-and-installation-instructions)
* [Building](#building)
* [Testing](#testing)
* [Using](#using)
* [Working With Data](#working-with-data)
* [Code Style](#code-style)
* [Developing With Specific Programming Languages](#specific-programming-languages)
* [APIS, Interfaces & Projects](#apis-interfaces--projects)
* [Resources](#resources)
* [Contributing](#Contributing)
* [Need Help?](#NeedHelp?)
* [License](#license)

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

Learn more by visiting the [Setup](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Documentation/_edit#downloads-and-installation-instructions) page.

# Building

If this is your first time building OmniSciDB, check out the [Quickstart](#quickstart) above or visit the [Setup](https://github.com/omnisci/omniscidb/wiki/Setup) page for a setup checklist and additional resources. Additionally, there is a curated list of [known issues & limitations](https://www.omnisci.com/docs/latest/7_known_issues.html) of this project.

**Reminder: Before you begin building, install the appropriate [dependencies](https://github.com/omnisci/omniscidb/wiki/OmniSciDB-Dependencies).**

Once you have completed the installation guide listed in the [Downloads and Installation Instructions](#downloads-and-installation-instructions), you are ready to build.

OmniSciDB uses [CMake](https://cmake.org/) for its build system.

    mkdir build
    cd build
    cmake -DCMAKE_BUILD_TYPE=debug ..
    make -j 4

The following `cmake`/`ccmake` options can enable/disable different features:

- `-DCMAKE_BUILD_TYPE=release` - Build type and compiler options to use.
                                 Options are `Debug`, `Release`, `RelWithDebInfo`, `MinSizeRel`, and unset.
- `-DENABLE_ASAN=off` - Enable address sanitizer. Default is `off`.
- `-DENABLE_AWS_S3=on` - Enable AWS S3 support, if available. Default is `on`.
- `-DENABLE_CALCITE_DELETE_PATH=on` - Enable Calcite Delete Path. Default is `on`.
- `-DENABLE_CALCITE_UPDATE_PATH=on` - Enable Calcite Update Path. Default is `on`.
- `-DENABLE_CUDA=off` - Disable CUDA. Default is `on`.
- `-DENABLE_CUDA_KERNEL_DEBUG=off` - Enable debugging symbols for CUDA kernels. Will dramatically reduce kernel performance. Default is `off`.
- `-DENABLE_DECODERS_BOUNDS_CHECKING=off` - Enable bounds checking for column decoding. Default is `off`.
- `-DENABLE_FOLLY=on` - Use Folly. Default is `on`.
- `-DENABLE_IWYU=off` - Enable include-what-you-use. Default is `off`.
- `-DENABLE_JIT_DEBUG=off` - Enable debugging symbols for the JIT. Default is `off`.
- `-DENABLE_PROFILER=off` - Enable google perftools. Default is `off`.
- `-DENABLE_STANDALONE_CALCITE=off` - Require standalone Calcite server. Default is `off`.
- `-DENABLE_TESTS=on` - Build unit tests. Default is `on`.
- `-DENABLE_TSAN=off` - Enable thread sanitizer. Default is `off`.
- `-DENABLE_CODE_COVERAGE=off` - Enable code coverage symbols (clang only). Default is `off`.
- `-DENALBE_JAVA_REMOTE_DEBUG=on` - Enable Java Remote Debug. Default is `off`.
- `-DMAPD_DOCS_DOWNLOAD=on` - Download the latest master build of the documentation / `docs.mapd.com`. Default is `off`.
                              **Note:** this is a >50MB download.
- `-DPREFER_STATIC_LIBS=off` - Static link dependencies, if available. Default is `off`.

# Testing

OmniSciDB uses [Google Test](https://github.com/google/googletest) as its main testing framework. Tests reside under the [Tests](Tests) directory.

The `sanity_tests` target runs the most common tests. If using Makefiles to build, the tests may be run using:

    make sanity_tests

## AddressSanitizer

[AddressSanitizer](https://github.com/google/sanitizers/wiki/AddressSanitizer) can be activated by setting the `ENABLE_ASAN` CMake flag in a fresh build directory. At this time CUDA must also be disabled. In an empty build directory run CMake and compile:

    mkdir build && cd build
    cmake -DENABLE_ASAN=on -DENABLE_CUDA=off ..
    make -j 4

Finally run the tests:

    export ASAN_OPTIONS=alloc_dealloc_mismatch=0:handle_segv=0
    make sanity_tests

Additional testing and test scripts can be found by visiting [Tests](https://github.com/omniscidb/omniscidb/tree/master/Tests) folder.

## ThreadSanitizer

[ThreadSanitizer](https://github.com/google/sanitizers/wiki/ThreadSanitizerCppManual) can be activated by setting the `ENABLE_TSAN` CMake flag in a fresh build directory. At this time CUDA must also be disabled. In an empty build directory run CMake and compile:

    mkdir build && cd build
    cmake -DENABLE_TSAN=on -DENABLE_CUDA=off ..
    make -j 4

We use a TSAN suppressions file to ignore warnings in third party libraries. Source the suppressions file by adding it to your `TSAN_OPTIONS` env:

    export TSAN_OPTIONS="suppressions=/path/to/mapd/config/tsan.suppressions"

Finally run the tests:

    make sanity_tests

# Generating Packages

OmniSciDB uses [CPack](https://cmake.org/cmake/help/latest/manual/cpack.1.html) to generate packages for distribution. Packages generated on CentOS with static linking enabled can be used on most other recent Linux distributions.

To generate packages on CentOS (assuming starting from top level of the omniscidb repository):

    mkdir build-package && cd build-package
    cmake -DPREFER_STATIC_LIBS=on -DCMAKE_BUILD_TYPE=release ..
    make -j 4
    cpack -G TGZ

The first command creates a fresh build directory, to ensure there is nothing left over from a previous build.

The second command configures the build to prefer linking to the dependencies' static libraries instead of the (default) shared libraries, and to build using CMake's `release` configuration (enables compiler optimizations). Linking to the static versions of the libraries libraries reduces the number of dependencies that must be installed on target systems.

The last command generates a `.tar.gz` package. The `TGZ` can be replaced with, for example, `RPM` or `DEB` to generate a `.rpm` or `.deb`, respectively.

# Using
## Starting Using The StartOmniSci Wrapper

The [`startomnisci`](startomnisci) wrapper script may be used to start OmniSciDB in a testing environment. This script performs the following tasks:

- initializes the `data` storage directory via `initdb`, if required
- starts the main OmniSciDB server, `omnisci_server`
- offers to download and import a sample dataset, using the `insert_sample_data` script

Assuming you are in the `build` directory, and it is a subdirectory of the `omniscidb` repository, `startomnisci` may be run by:

    ../startomnisci

## Starting Manually

It is assumed that the following commands are run from inside the `build` directory.

Initialize the `data` storage directory. This command only needs to be run once.

    mkdir data && ./bin/initdb data

Start the OmniSciDB server:

    ./bin/omnisci_server
You can now start using the database. The `omnisql` utility may be used to interact with the database from the command line:

    ./bin/omnisql -p HyperInteractive

where `HyperInteractive` is the default password. The default user `admin` is assumed if not provided.

# Working With Data

Now that you're ready to start working with data, you can insert a sample dataset by running the `insert_sample_data` script in a new terminal:

    ../insert_sample_data

Additional data sets can be found in the [Data Set Library](https://community.omnisci.com/browse/new-item2).

## Loading Data
There are several possible ways to load data to OmniSci using SQL commands.

* [COPY FROM](https://www.omnisci.com/docs/latest/6_loading_data.html#copy-from)
* [SQLImporter](https://www.omnisci.com/docs/latest/6_loading_data.html#sqlimporter)
* [StreamInsert](https://www.omnisci.com/docs/latest/6_loading_data.html#streaminsert)
* [Importing AWS S3 Files](https://www.omnisci.com/docs/latest/6_loading_data.html#importing-aws-s3-files)
* [KafkaImporter](https://www.omnisci.com/docs/latest/6_loading_data.html#kafkaimporter)
* [StreamImporter](https://www.omnisci.com/docs/latest/6_loading_data.html#streamimporter)
* [HDFS with Sqoop](https://www.omnisci.com/docs/latest/6_loading_data.html#hdfs)

If you need a complete list and more detailed instructions, please visit the [OmniSci documentation](https://www.omnisci.com/docs/latest/6_loading_data.html).

## Exporting Data

COPY TO
`COPY ( <SELECT statement> ) TO '<file path>' [WITH (<property> = value, ...)];`

<file path> must be a path on the server. This command exports the results of any SELECT statement to the file. There is a special mode when <file path> is empty. In that case, the server automatically generates a file in <OmniSci Directory>/omnisci_export that is the client session id with the suffix .txt.

Access a table of available properties in the optional WITH clause and more detailed instructions on the [OmniSci documentation](https://www.omnisci.com/docs/latest/6_exporting_data.html).

## Adding Benchmarks
In order to report performance of queries or data import, you can use [MapD Benchmark Script](https://github.com/omnisci/omniscidb/tree/master/Benchmarks). These Python scripts leverage [pymapd](https://github.com/omnisci/pymapd) to query OmniSciDB.

## Adding Logger
Learn more about how to add a logger to OmniSciDB by using instructions in [Logger.md](https://github.com/omniscidb/omnisci/blob/master/docs/Logger.md).

# Code Style

Contributed code should compile without generating warnings by recent compilers on most Linux distributions. Changes to the code should follow the [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines).

## clang-format

A [`.clang-format`](https://clang.llvm.org/docs/ClangFormat.html) style configuration, based on the Chromium style guide, is provided at the top level of the repository. Please format your code using a recent version (8.0+ preferred) of ClangFormat before submitting.

To use:

    clang-format -i File.cpp

## clang-tidy

A [`.clang-tidy`](https://clang.llvm.org/extra/clang-tidy/) configuration is provided at the top level of the repository. Please lint your code using a recent version (6.0+ preferred) of clang-tidy before submitting.

`clang-tidy` requires all generated files to exist before running. The easiest way to accomplish this is to simply run a full build before running `clang-tidy`. A build target which runs `clang-tidy` is provided. To use:

    make clang-tidy

Note: `clang-tidy` may make invalid or overly verbose changes to the source code. It is recommended to first commit your changes, then run `clang-tidy` and review its recommended changes before amending them to your commit.

Note: the `clang-tidy` target uses the `run-clang-tidy.py` script provided with LLVM, which may depend on `PyYAML`. The target also depends on `jq`, which is used to filter portions of the `compile_commands.json` file.

# Specific Programming Languages

## Java

Overview:
* [JDBC Overview](https://github.com/omnisci/omniscidb/tree/master/java/omniscijdbc)
* [Thrift](https://github.com/omniscidb/omnisci/tree/master/java/thrift)
* [Utility](https://github.com/omniscidb/omnisci/tree/master/java/utility)

For more resources, please visit the primary resources for [Java](https://github.com/omnisci/omniscidb/tree/master/java).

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

* [Release Notes](https://www.omnisci.com/docs/latest/7_0_release.html)
* [OmniSci Platform Documentation](https://www.omnisci.com/docs/latest/)
* [OmniSci Downloads](https://www.omnisci.com/platform/downloads/)
* [Doxygen-generated documentation](http://doxygen.omnisci.com/)

# Contributing

Developers are encouraged to contribute to this open source project. Check out the [Contributing page](https://github.com/omnisci/omniscidb/wiki/Contributing) to learn more.

# Need Help?
If you have questions and would like to connect with the maintainers of this open source project, please visit the official [online forum and community.](https://community.omnisci.com/home) or access additional resources on our [Community](https://github.com/omnisci/omniscidb/wiki/Community-&-Resources) page.

# License

This project is licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).

The repository includes a number of third party packages provided under separate licenses. Details about these packages and their respective licenses is at [ThirdParty/licenses/index.md](ThirdParty/licenses/index.md).
